---
date: 2026-12-19
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Batch Inference
  - Amazon S3
  - Generative AI
  - Cost Optimization
readtime: 7
---

# Architecture: offline GenAI workloads with Amazon Bedrock batch inference

Not every model call needs an answer in two seconds. Classifying a backlog of support tickets, summarizing an archive, or generating embeddings for a document library can run in the background. Amazon Bedrock batch inference accepts a file of prompts from Amazon S3, processes them asynchronously, and writes the results back to S3. This article describes a pipeline around that capability, including input preparation, job tracking, result reconciliation, and retries.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock documentation for which models and Regions support batch inference, job size limits, quotas, and pricing before you commit to a design.

## When batch fits

| Workload | Batch a good fit? | Reason |
| --- | --- | --- |
| Nightly classification of new records | Yes | No user is waiting |
| One-time summarization of an archive | Yes | Large volume, flexible deadline |
| Bulk evaluation runs against a test set | Yes | Results are needed as a set |
| Chat or voice assistants | No | Needs low latency and streaming |
| Agent tool calls inside a user session | No | Each step depends on the previous one |

Batch jobs are typically priced below on-demand inference for supported models. Confirm the current discount on the Amazon Bedrock pricing page.

## Reference architecture

```mermaid
flowchart TD
    Src["Source data in S3 or database"] --> Prep["Prepare step: build JSONL records"]
    Prep --> In["S3 input prefix"]
    Prep --> Ledger["Job ledger in DynamoDB"]
    In --> Job["Bedrock model invocation job"]
    Job --> Out["S3 output prefix"]
    Job --> Event["EventBridge job state change"]
    Event --> Recon["Reconcile step"]
    Out --> Recon
    Recon -->|Valid records| Store["Results store"]
    Recon -->|Failed records| Retry["Retry batch or on-demand fallback"]
    Retry --> In
    Recon --> Ledger
```

## Design decisions

### Give every record a stable ID

Each line in the input file carries a `recordId` and a `modelInput` object. Use your own business key as the `recordId`, so you can join results back to source rows without relying on file order.

### Keep the model input format consistent

The `modelInput` body uses the same request format as the model's normal invocation API. Build it with the same code path that your online application uses, so prompts do not drift between batch and real-time modes.

### Split work into right-sized jobs

Jobs have minimum and maximum record counts and file size limits. Split large backlogs into several jobs below the limit, and track each one separately so a single failure does not block the rest.

### Track jobs in a ledger

Store the job ARN, input and output locations, record count, status, and submission time in a table such as Amazon DynamoDB. The ledger makes the pipeline restartable and answers "what ran, and what is still pending" without searching S3.

### React to job state with events

Use Amazon EventBridge to receive job state changes instead of polling in a loop. When a job reaches a terminal state, trigger the reconcile step. Check the documentation for the exact event name and fields.

### Reconcile record by record

The output file contains one line per record, with either model output or an error. Validate each output the same way you would for a real-time call, as described in the [structured output post](2026-12-18-structured-output-validation-bedrock.md). Accept valid records, and collect the rest for a retry.

### Retry selectively

Resubmit only failed records in a smaller follow-up job. For a few stragglers that need results quickly, fall back to on-demand calls with the retry and backoff logic from the [resilient inference post](2026-12-17-resilient-bedrock-inference.md).

### Scope the service role tightly

The job runs with an IAM service role that needs read access to the input prefix, write access to the output prefix, and permission to invoke the chosen model. Grant nothing broader, and use a customer managed key for the bucket if your data policy requires it.

## A minimal sketch

```python
import json
from datetime import datetime, timezone

import boto3

s3 = boto3.client("s3")
bedrock = boto3.client("bedrock")


def write_input(bucket, key, records):
    lines = []
    for record_id, text in records:
        lines.append(json.dumps({
            "recordId": record_id,
            "modelInput": {
                "anthropic_version": "bedrock-2023-05-31",
                "max_tokens": 300,
                "messages": [{"role": "user", "content": [
                    {"type": "text", "text": f"Classify this ticket:\n{text}"}
                ]}],
            },
        }))
    s3.put_object(Bucket=bucket, Key=key, Body="\n".join(lines).encode("utf-8"))


def submit(model_id, role_arn, bucket, in_key, out_prefix):
    name = "tickets-" + datetime.now(timezone.utc).strftime("%Y%m%d%H%M%S")
    resp = bedrock.create_model_invocation_job(
        jobName=name,
        modelId=model_id,
        roleArn=role_arn,
        inputDataConfig={"s3InputDataConfig": {"s3Uri": f"s3://{bucket}/{in_key}"}},
        outputDataConfig={"s3OutputDataConfig": {"s3Uri": f"s3://{bucket}/{out_prefix}"}},
    )
    return resp["jobArn"]
```

Treat the code as a starting point. The `modelInput` schema depends on the model family, so check the field names against the model you use.

## Failure cases to test

- An input file with a duplicate or missing `recordId`.
- A record whose prompt exceeds the model's context window.
- A job that completes with a mix of successful and failed records.
- A job that fails before processing, for example because of a role permission error.
- A reconcile step that runs twice for the same job event.
- An output file that lacks records the input contained.

## Operations checklist

- Make the reconcile step idempotent, keyed on job ARN and `recordId`.
- Alarm on jobs that stay in a non-terminal state longer than your expected window.
- Track success rate, cost per thousand records, and turnaround time per job in Amazon CloudWatch.
- Set a lifecycle rule on the input and output prefixes so old files expire.
- Re-run a sample of results through your evaluation set when you change the model or prompt.
- Do not place secrets or unredacted personal data in input files unless your policy allows it.

## Official sources

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Batch inference in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference.html)
- [Amazon EventBridge documentation](https://docs.aws.amazon.com/eventbridge/)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
