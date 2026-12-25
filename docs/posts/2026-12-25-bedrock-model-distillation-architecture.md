---
date: 2026-12-25
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Model Distillation
  - Cost Optimization
  - Evaluation
  - Invocation Logs
readtime: 7
---

# Architecture: turning production traffic into a cheaper model with Amazon Bedrock Model Distillation

Once a GenAI feature works well on a large model, the next question is usually cost and latency. Amazon Bedrock Model Distillation transfers knowledge from a larger teacher model to a smaller, faster student model for one specific use case. This article covers how to feed it from production traffic, how to gate the result, and how to roll the distilled model out safely.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-25. Confirm supported teacher and student models, Regions, data limits, inference options, and pricing in the Amazon Bedrock documentation before you commit to a design.

## How distillation works

According to the documentation, distillation is a single workflow. Amazon Bedrock generates responses from the teacher model, applies data synthesis techniques to improve them, and fine-tunes the student model on the result. The augmented dataset is split into training and validation sets, and only the training set is used to fine-tune the student.

You choose one of two ways to supply data:

- **Your own prompts.** Prompts are stored as `.jsonl` files. You can add a few labeled prompt-response pairs, which Bedrock can use as golden examples when it asks the teacher for more responses.
- **Invocation logs.** With invocation logging enabled, existing teacher responses stored in Amazon S3 can be the training data. You can use prompts only, in which case Bedrock regenerates the teacher responses, or prompt-response pairs, in which case it reuses the logged responses. For pairs, the teacher model in the job must match the model in the log, or the logs are not used.

The documentation states that only you can access the distilled model, and that Bedrock does not use your data to train other models for public use.

## Reference architecture

```mermaid
flowchart TD
    App["Application"] --> Teacher["Teacher model via Converse or InvokeModel"]
    Teacher --> Meta["requestMetadata: use case, prompt version"]
    Teacher --> Logs["Invocation logs in Amazon S3"]
    Logs --> Filter["Filter by requestMetadata"]
    Filter --> Review["Redact and review data"]
    Review --> Job["Distillation job"]
    Job --> Student["Distilled student model"]
    Student --> Eval["Compare with teacher on eval set"]
    Eval --> Gate{"Meets quality and cost bar?"}
    Gate -->|"Yes"| Canary["Canary traffic share"]
    Gate -->|"No"| Data["Improve prompts and data"]
    Data --> Job
    Canary --> Prod["Production route"]
    Prod --> Teacher
```

## Design decisions

### Tag traffic when you log it

The documentation says you can add `requestMetadata` to `InvokeModel` or `Converse` calls and later filter invocation logs on it when you create the job. Set metadata from day one: the use case, the prompt version, and the tenant tier if relevant. Without it, the log mixes unrelated tasks, and a student trained on a mixture rarely beats the teacher on any one of them. The [application inference profiles post](2026-12-21-bedrock-application-inference-profiles-cost-attribution.md) covers a complementary way to separate workloads.

### Distill one narrow task at a time

Distillation improves the student for a specific use case. Classification, extraction, routing, and fixed-format summarization are natural candidates. Open-ended assistants with many intents are a poor fit, so keep those on the larger model, possibly behind [intelligent prompt routing](2026-12-24-bedrock-intelligent-prompt-routing-architecture.md).

### Treat logs as training data

Invocation logs contain real user input. Before a job reads them, apply the same controls you use for any training data: redact personal data, drop failed or rejected responses, and remove prompts from tenants that have not agreed to this use. Use responses that passed your [output validation](2026-12-18-structured-output-validation-bedrock.md) or human review, because the student learns the teacher's mistakes along with its strengths.

### Choose prompts only or prompt-response pairs deliberately

Prompt-response pairs avoid new teacher inference but lock you to the logged responses. Prompts only let Bedrock apply data synthesis, which the documentation notes may increase the dataset to a maximum of 15,000 prompt-response pairs and is billed at the teacher's on-demand inference rates. Estimate that cost before you start.

### Gate on your own evaluation set

Hold out an evaluation set that never enters the job. Score teacher and student with the same rubric using the [evaluation and regression pipeline](2026-12-11-agent-evaluation-regression-pipeline.md). Decide the bar in advance, for example quality within an agreed margin of the teacher at a lower cost per accepted answer.

### Roll out with a canary

Send a small share of traffic to the distilled model and compare quality, latency, and cost against the teacher. Keep the teacher route available for rollback. Pair this with the [resilient inference](2026-12-17-resilient-bedrock-inference.md) fallback design. Check the documentation for how to set up inference for a custom model, because it differs from calling a base model.

### Plan for refresh

A distilled model reflects the data and prompts at training time. When the prompt version, the product, or the teacher changes, schedule a new job. Tie the model version to the prompt version as described in the [prompt versioning post](2026-12-13-prompt-versioning-release-management.md).

## Failure cases to test

- The teacher in the job differs from the teacher in the logs, so prompt-response pairs are ignored.
- Metadata filters match too little or too much data.
- Logs contain personal data that ends up in the training set.
- The student matches the teacher on the evaluation set but fails on rare inputs from production.
- A prompt change makes the training distribution stale.
- Data synthesis raises teacher inference spend above the estimate.
- Tool-calling or structured output behavior differs from the teacher and breaks a parser.

## Operations checklist

- Enable invocation logging and set `requestMetadata` on every call for the target use case.
- Keep a frozen evaluation set outside the training data.
- Record teacher, student, data snapshot, and job settings for every distilled model.
- Track cost per accepted answer for teacher and student side by side.
- Keep the teacher route ready for rollback during and after the canary.
- Review the combined options in the [cost and latency post](2026-12-08-bedrock-cost-latency-optimization.md).

## Official sources

- [Customize a model with distillation in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-distillation.html)
- [Monitor model invocation using CloudWatch Logs and Amazon S3](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
