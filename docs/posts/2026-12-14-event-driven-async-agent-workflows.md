---
date: 2026-12-14
categories:
  - Architecture
tags:
  - Agentic AI
  - Amazon Bedrock
  - AWS Step Functions
  - Amazon EventBridge
  - Amazon SQS
readtime: 7
---

# Architecture: event-driven, long-running agent workflows on AWS

Interactive chat fits a request and response model. Many agent jobs do not: reviewing a contract batch, reconciling invoices, or researching a topic can run for minutes and call many tools. This article describes a pattern that runs agent work asynchronously with queues, a workflow engine, and explicit job state.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current documentation for Amazon Bedrock, AWS Step Functions, Amazon EventBridge, and Amazon SQS for quotas, timeouts, Regional availability, and pricing before you commit to a design.

## When to go asynchronous

| Signal | Why it matters |
| --- | --- |
| Job runs longer than a typical API timeout | A synchronous caller will time out or retry and duplicate work |
| Work fans out across many documents or records | Parallel steps finish faster and fail independently |
| A step needs a human decision | The workflow must pause without holding a connection open |
| Model or tool calls are rate limited | A queue smooths bursts instead of failing requests |

## Reference architecture

```mermaid
flowchart LR
    Client["Client or event source"] --> API["API or EventBridge rule"]
    API --> Queue["SQS queue with dead-letter queue"]
    Queue --> Start["Job starter"]
    Start --> SFN["Step Functions workflow"]
    SFN --> Plan["Plan step: Bedrock model"]
    Plan --> Map["Map state: parallel work items"]
    Map --> Agent["Agent or model call per item"]
    Agent --> Tools["Tools and data sources"]
    Map --> Review{"Needs approval?"}
    Review -->|Yes| Human["Human task with callback token"]
    Review -->|No| Collect["Collect results"]
    Human --> Collect
    Collect --> Store["Job table and result store"]
    Store --> Notify["EventBridge completion event"]
```

## Design decisions

### Make every job a record

Create a job record with an ID, input reference, status, owner, and timestamps before any work starts. Return the job ID to the caller, who polls or subscribes to a completion event. Store large inputs and outputs in Amazon S3 and keep only references in the record.

### Use a queue in front of the workflow

A queue absorbs bursts and lets you cap concurrency to stay under model quotas. Configure a dead-letter queue and an alarm on its depth so failed starts are visible.

### Let the workflow own control flow

Keep retries, branching, timeouts, and fan-out in the workflow definition rather than in agent prompts. The model decides content; the workflow decides order and limits. Use a map state to process items in parallel with a maximum concurrency setting.

### Make steps idempotent

Queues and retries can deliver the same work twice. Derive an idempotency key from the job ID and item ID, and check it before any tool call that writes data or sends a message.

### Bound each agent step

Set a maximum number of tool calls, a token budget, and a timeout for each step. When a step exceeds a bound, fail it with a clear reason instead of letting it loop.

### Pause for people with callbacks

For approvals, send a task token to the reviewer's channel and let the workflow wait. Add a timeout and a defined outcome, such as reject or escalate, so jobs never wait forever.

### Handle partial failure

In a fan-out job, one failed item should not discard the rest. Record per-item status, return successful results, and offer a retry for failed items only.

## Failure cases to test

- The same queue message is delivered twice.
- One item in a batch of 500 fails repeatedly.
- The model returns throttling errors during a burst.
- A reviewer never responds.
- A tool succeeds but the workflow fails before recording it.
- The caller cancels a job that is already running.

## Security and operations checklist

- Give the workflow, the job starter, and each tool its own least-privilege IAM role.
- Carry the end user's identity in the job record so tools enforce that user's permissions.
- Encrypt queues, tables, and buckets with customer managed keys where policy requires it.
- Emit metrics for queue age, job duration, per-item failure rate, and token cost per job.
- Propagate the job ID in logs and traces so one job can be followed end to end.
- Set retention on job records and results to match data handling rules.

## Official sources

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Step Functions documentation](https://docs.aws.amazon.com/step-functions/)
- [Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/)
- [Amazon SQS documentation](https://docs.aws.amazon.com/sqs/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
