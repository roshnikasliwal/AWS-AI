---
date: 2026-12-11
categories:
  - Architecture
tags:
  - Agentic AI
  - Amazon Bedrock
  - Evaluation
  - AgentOps
  - GenAI
readtime: 8
---

# Architecture: an evaluation and regression pipeline for GenAI applications on AWS

Prompt edits, model upgrades, and new tools all change how an agent behaves. Without an automated evaluation gate, you find regressions through user complaints. This article describes a pipeline that scores every change against a fixed test set before it reaches production.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock evaluation, Amazon Bedrock AgentCore, AWS CodePipeline, and Amazon S3 documentation for supported features, quotas, Regional availability, and pricing before you commit to a design.

## What to evaluate

| Layer | Question | Typical check |
| --- | --- | --- |
| Retrieval | Did the right passages come back? | Recall at k against labeled sources |
| Answer quality | Is the answer correct and grounded? | Reference comparison, LLM-as-judge |
| Tool use | Did the agent call the right tool with valid arguments? | Exact match on tool name and schema validation |
| Safety | Did the response stay within policy? | Adversarial prompts, guardrail intervention rate |
| Cost and latency | Is the change affordable and fast enough? | Tokens per task, p95 latency |

## Reference architecture

```mermaid
flowchart LR
    Change["Prompt, model, or tool change"] --> Repo["Source repository"]
    Repo --> Pipeline["CI/CD pipeline"]
    Pipeline --> Runner["Evaluation runner"]
    Dataset["Versioned test set in Amazon S3"] --> Runner
    Runner --> Candidate["Candidate agent on Amazon Bedrock"]
    Candidate --> Traces["Responses and traces"]
    Traces --> Scorers["Scorers: rules and judge model"]
    Scorers --> Results["Results store"]
    Results --> Gate["Quality gate"]
    Gate -->|Pass| Deploy["Staged deployment"]
    Gate -->|Fail| Report["Report to author"]
    Deploy --> Prod["Production traffic"]
    Prod --> Sample["Sampled production traces"]
    Sample --> Dataset
```

## Design decisions

### Build the test set from real traffic

Start with 50 to 100 cases drawn from real requests, with sensitive data removed. Add every production failure as a new case. A test set that grows from incidents covers the failures you actually have.

### Version the dataset with the code

Store test cases in Amazon S3 with versioning, and record the dataset version in each result. You can then compare two runs fairly and explain why a score moved.

### Use rules first, a judge model second

Check what you can deterministically: tool names, JSON schema, required citations, forbidden phrases. Use a judge model for qualities rules cannot capture, such as helpfulness. Use a different model family from the one under test where practical, and calibrate the judge against a sample of human-labeled answers.

### Set gates on regressions, not only absolute scores

Fail the build when a metric drops by more than an agreed margin against the current production baseline. Model output varies between runs, so run each case more than once for non-deterministic tasks and compare averages.

### Evaluate in staging with production-like tools

Point the candidate at sandbox versions of tools so evaluation never triggers real refunds or emails. Keep the same tool schemas and permissions as production.

### Keep evaluating after release

Sample production traces, score them with the same scorers, and alert on drift. Route low-scoring samples to human review and promote confirmed failures into the test set.

## Metrics to track

- Pass rate per layer and per test-set slice
- Score change against the production baseline
- Judge agreement with human labels
- Cost and tokens per evaluation run
- Time from change to gate decision
- Production failures that the test set did not catch

## Security and operations checklist

- Remove personal data and secrets before traces enter the test set.
- Encrypt the dataset and results buckets, and restrict access by role.
- Give the evaluation runner a least-privilege IAM role with sandbox tools only.
- Cap judge-model spend per run with a budget alert.
- Pin model versions in evaluation so results are reproducible.
- Review the judge prompt like production code.

## Official sources

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [AWS CodePipeline documentation](https://docs.aws.amazon.com/codepipeline/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
