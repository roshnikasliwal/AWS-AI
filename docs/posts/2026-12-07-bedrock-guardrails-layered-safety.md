---
date: 2026-12-07
categories:
  - Architecture
tags:
  - Amazon Bedrock Guardrails
  - Amazon Bedrock
  - GenAI
  - Safety
  - Agents
readtime: 8
---

# Architecture: layered safety for GenAI apps with Amazon Bedrock Guardrails

A system prompt that says "never reveal personal data" is a request, not a control. Amazon Bedrock Guardrails lets you enforce policies on model input and output outside the prompt, so the same rules apply across applications and models.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Guardrails documentation for available policy types, supported languages, the ApplyGuardrail API behavior, quotas, Regional availability, and pricing before you commit to a design.

## What Guardrails gives you

A guardrail is a versioned configuration. Depending on what you enable, it can filter harmful content, deny topics, filter words, detect sensitive information, and check responses for grounding against source material. You can attach a guardrail to model invocations, or call it directly through the ApplyGuardrail API to check text from any source, including models hosted outside Bedrock.

## Reference architecture

```mermaid
flowchart LR
    User["User"] --> App["Application"]
    App --> In["Guardrail: input check"]
    In -->|Blocked| Msg["Safe refusal message"]
    In -->|Allowed| Ctx["Retrieve context and build prompt"]
    Ctx --> Model["Foundation model"]
    Model --> Out["Guardrail: output check"]
    Out -->|Blocked or masked| Msg
    Out -->|Allowed| Resp["Response to user"]
    In -. findings .-> Logs["Logs and metrics"]
    Out -. findings .-> Logs
    Logs --> Review["Tuning and review"]
```

## Design decisions

### Check both directions

Input checks stop prompt attacks and off-topic requests before they cost model tokens. Output checks catch leaks and unsafe text that the model produced anyway. Retrieved documents and tool results also enter the prompt, so consider checking them too, because they are untrusted input.

### Treat guardrails as one layer

Guardrails reduce risk but do not remove it. Keep least-privilege IAM roles, tool authorization, input validation, and human approval for risky actions. A guardrail should never be the only thing between a model and a destructive action.

### Version and promote like code

Create numbered guardrail versions and reference a fixed version in production. Test a draft against your evaluation set, then promote. Manage the configuration in infrastructure as code so changes are reviewed.

### Choose block or mask deliberately

For sensitive information, masking can keep a conversation useful while removing identifiers. Blocking is safer when any exposure is unacceptable. Pick per data type and document the reason.

### Plan for streaming

Streaming responses are checked differently from complete responses. Test the behavior your latency and safety requirements need, and read the current documentation for the available modes.

## Testing and tuning

- Build a test set with benign requests, borderline requests, known attacks, and prompts containing sensitive data.
- Measure false positives (legitimate requests blocked) as well as misses.
- Re-run the set whenever you change filter strengths, topics, or the model.
- Review logged findings regularly and adjust thresholds with evidence.

## Security and cost checklist

- Restrict who can edit or delete guardrails with IAM.
- Avoid storing raw blocked content in logs longer than your policy allows.
- Return a generic refusal message that does not reveal the policy details.
- Measure added latency and guardrail cost per request in a pilot.
- Tag guardrail resources by team and application.

## Official sources

- [Amazon Bedrock Guardrails documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
