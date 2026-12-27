---
date: 2026-12-27
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Bedrock Guardrails
  - Automated Reasoning
  - Responsible AI
  - Compliance
readtime: 8
---

# Architecture: verifying LLM answers against business rules with Automated Reasoning checks in Bedrock Guardrails

Content filters and topic policies decide whether text is allowed. They cannot tell you whether an answer about parental leave or loan eligibility is correct under your own rules. Automated Reasoning checks in Amazon Bedrock Guardrails fill that gap. They validate natural language against a formal policy and return structured findings that your application can act on. This article covers the workflow, the finding types, and the design choices that decide whether the feature works in production.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-27. Confirm Region support, limits, and pricing in the Amazon Bedrock Guardrails documentation before you commit to a design.

## What the feature does and does not do

According to the documentation, Automated Reasoning checks use mathematical techniques to validate natural language content against policies you define. They can detect statements that contradict the policy, point out unstated assumptions when a response is correct but incomplete, and explain why an accurate statement is correct by citing the rules that support it.

The documentation also lists what they do not do:

- No prompt injection protection. Pair them with content filters.
- No support for encoded or obfuscated text such as Base64. If any part of the submission is encoded, the whole submission might not be evaluated.
- No off-topic detection. Use topic policies for that.
- No streaming support. You must validate complete responses.
- English (US) only.
- A `VALID` result covers only the parts of the input that map to policy variables.

Automated Reasoning checks are generally available in US East (N. Virginia), US West (Oregon), US East (Ohio), EU (Frankfurt), EU (Paris), EU (Ireland), and Asia Pacific (Sydney). They operate in detect mode only. They return findings and do not block content, so your application decides what to do with each result. For the layers that do block, see the [layered Guardrails design](2026-12-07-bedrock-guardrails-layered-safety.md).

## How the check works

A policy is a resource in your account with three parts: formal logic rules, a schema of variables, and optional custom types (enums). You create it by uploading a source document, such as an HR handbook. The service extracts rules and variables from it and generates a fidelity report. The report gives coverage and accuracy scores from 0.0 to 1.0 and links each rule and variable back to statements in your document.

At runtime each check has two steps:

1. **Translate.** Several foundation models convert the question and answer into variable assignments. This step uses LLMs and can contain errors. The agreement among the models becomes a confidence score.
2. **Validate.** An SMT solver checks the translated logic against your rules. The documentation describes this step as mathematically sound.

The documentation draws a debugging conclusion from this split. When a result looks wrong and you trust your rules, look at the translation first. Variable descriptions are the main lever for translation quality.

## Reference architecture

```mermaid
flowchart TD
    Doc["Source document: rules in plain language"] --> Build["Build policy: rules, variables, fidelity report"]
    Build --> Test["Test with generated scenarios and Q&A tests"]
    Test --> Ver["Save immutable policy version"]
    Ver --> GR["Guardrail references the policy version"]
    User["User question"] --> LLM["LLM drafts answer"]
    LLM --> Apply["ApplyGuardrail with question and answer"]
    GR --> Apply
    Apply --> Find{"Aggregate finding"}
    Find -->|"VALID"| Serve["Serve answer, log supporting rules"]
    Find -->|"INVALID or SATISFIABLE"| Rewrite["Rewrite with findings, then re-validate"]
    Find -->|"TRANSLATION_AMBIGUOUS"| Ask["Ask the user to clarify"]
    Find -->|"IMPOSSIBLE or TOO_COMPLEX"| Fallback["Fallback answer and policy review"]
    Rewrite --> Apply
```

## Design decisions

### Use it where rules interact

The documentation points to regulated industries and complex rule sets such as mortgage approvals, insurance eligibility, and employee benefits, where several conditions combine to determine an outcome. It also advises keeping each policy focused on one domain. Use one policy for HR benefits and a separate one for loan rules, not one large policy for everything. Variable count drives validation latency, so smaller policies are also faster.

### Write variable descriptions for the translation step

Supported variable types are `BOOL`, `INT`, `NUMBER`, and custom enum types. The documentation gives an example. A vague description such as "How long the employee has worked" may not convert "2 years" to 24 months. A description that states the unit and the conversion removes that ambiguity. Good descriptions state the unit, list the phrasings users really use, and describe boundary values. Remove duplicate variables such as `tenureMonths` and `monthsOfService`, and delete variables that no rule uses.

Write most rules as if-then implications. A bare assertion becomes an axiom that is always true, and it can make legitimate inputs return `IMPOSSIBLE`.

### Handle every finding type

Each validation returns findings, and the aggregate result is the worst one in this order: `TRANSLATION_AMBIGUOUS`, `IMPOSSIBLE`, `INVALID`, `SATISFIABLE`, `VALID`. The documentation recommends the following actions.

| Result | Meaning | Typical action |
| --- | --- | --- |
| `VALID` | Claims follow from the rules | Serve the answer. Log `supportingRules` for audit. Check untranslated premises and claims. |
| `INVALID` | Claims contradict the rules | Do not serve. Rewrite using `contradictingRules`, or block. |
| `SATISFIABLE` | True under some conditions, false under others | Compare the true and false scenarios, add the missing conditions, or ask the user. |
| `IMPOSSIBLE` | Premises contradict each other or the policy | Check the input for contradictions, then review the policy. |
| `TRANSLATION_AMBIGUOUS` | Models disagreed on the interpretation | Improve descriptions, merge overlapping variables, or ask the user. |
| `TOO_COMPLEX` | Input exceeded processing capacity | Shorten the input or simplify and split the policy. |
| `NO_TRANSLATIONS` | Some content could not be mapped to variables | Add variables if the content is relevant. Filter it earlier if it is off-topic. |

Treat `NO_TRANSLATIONS` and untranslated claims as a warning. The documentation's example is a policy with no variable for a fake doctor's note. The claim can come back valid because the note was never modeled.

### Choose the API and tag the content

The documentation calls `ApplyGuardrail` the recommended integration path, because you control what is validated and when. It does not append a model response, so you must include at least one agent-side block. Otherwise the request returns a `ValidationException`. Qualifiers set the role. `query` marks user-side input, and `guard_content` (or no qualifier) marks content to validate.

With `Converse`, Automated Reasoning checks run only when the request has at least one `guardContent` block. Plain text blocks are skipped, and the response reports `automatedReasoningPolicyUnits: 0`. A common mistake is to attach the guardrail to `Converse` with plain text and assume the check ran. Alert on that value in your tests.

### Close the loop with a rewrite, with a hard limit

The documentation describes a rewriting loop. When the result is `INVALID` or `SATISFIABLE`, send the original answer, the findings, and the policy context to the LLM, then validate again. Set a hard maximum, typically 2 to 5 iterations, and fall back to a safe message when it is reached. For `TRANSLATION_AMBIGUOUS`, `SATISFIABLE`, or `IMPOSSIBLE`, the better move is often to ask the user a clarifying question.

```python
import boto3

runtime = boto3.client("bedrock-runtime")

def check(guardrail_id, version, question, answer):
    resp = runtime.apply_guardrail(
        guardrailIdentifier=guardrail_id,
        guardrailVersion=version,
        source="OUTPUT",
        content=[{"text": {"text": f"User: {question}\nAssistant: {answer}"}}],
    )
    findings = []
    for assessment in resp.get("assessments", []):
        ar = assessment.get("automatedReasoningPolicy", {})
        findings.extend(ar.get("findings", []))
    return findings  # each finding has exactly one key, such as valid or invalid
```

Each finding is a union with exactly one key: `valid`, `invalid`, `satisfiable`, `impossible`, `translationAmbiguous`, `tooComplex`, or `noTranslations`. The documentation's own example sends the question and answer as one text block. Use `query` and `guard_content` qualifiers when you need to control which part is treated as user-side input.

### Release the policy like code

A policy has a `DRAFT` version and numbered immutable versions. A guardrail can reference either. Reference a numbered version in production so that edits to the draft do not change deployed behavior. The documentation says you can automate deployment with CloudFormation or CI/CD pipelines. Keep the tests that mimic real user questions and likely model answers in the pipeline, as described in the [evaluation and regression pipeline](2026-12-11-agent-evaluation-regression-pipeline.md), and gate version promotion on them. The same discipline applies as in [prompt versioning](2026-12-13-prompt-versioning-release-management.md).

### Plan for latency, cost, and data location

Validation adds latency, and it grows with the number of variables. Charges apply per validation request regardless of result, so cache results for identical inputs where that is appropriate. Automated Reasoning uses cross-Region inference for policy building, testing, and runtime validation. According to the documentation, requests stay within a geography: the United States, the European Union, or Australia. Source documents are limited to 5 MB and 50,000 characters, and you can split larger documents and merge the sections into one policy.

## Failure cases to test

- The guardrail is attached to `Converse` with plain text only, and no check runs.
- The answer contains a Base64 fragment, and the whole submission is skipped.
- A vague variable description produces frequent `TRANSLATION_AMBIGUOUS` results.
- A bare assertion in a rule makes valid inputs return `IMPOSSIBLE`.
- A `VALID` result hides an untranslated claim that was never checked.
- The rewrite loop never converges and exceeds the iteration limit.
- A streamed response is sent to the user before the full answer can be validated.
- A draft policy edit changes production behavior because the guardrail points at `DRAFT`.
- The policy source document is out of date, and answers are consistent with obsolete rules.

## Operations checklist

- Each policy covers one domain and has an owner.
- Variable descriptions state units, synonyms, and boundary values.
- The fidelity report is reviewed by a subject matter expert before release.
- Tests cover both rule logic and translation with realistic questions.
- Production guardrails reference a numbered policy version.
- The application has an explicit action for every finding type.
- Untranslated premises and claims are logged and reviewed.
- The rewrite loop has a maximum iteration count and a fallback message.
- Content filters and topic policies run alongside these checks.
- Validation latency, request volume, and the share of non-`VALID` results are monitored, using the [AgentOps design](2026-12-06-agentops-observability-cost.md).

## Official sources

- [What are Automated Reasoning checks in Amazon Bedrock Guardrails?](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html)
- [Automated Reasoning checks concepts](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-reasoning-checks-concepts.html)
- [Integrate Automated Reasoning checks in your application](https://docs.aws.amazon.com/bedrock/latest/userguide/integrate-automated-reasoning-checks.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
