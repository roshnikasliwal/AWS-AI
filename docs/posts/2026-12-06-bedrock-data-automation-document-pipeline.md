---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock Data Automation
  - Amazon Bedrock
  - GenAI
  - Document processing
  - Amazon S3
readtime: 8
---

# Architecture: an intake pipeline for documents and media with Bedrock Data Automation

Most GenAI projects stall on unstructured input: scanned forms, PDFs, images, audio, and video. Amazon Bedrock Data Automation (BDA) turns that content into structured output through one managed API, so you do not need to chain OCR, speech, and prompt code for each file type.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current BDA documentation for supported file formats, size limits, output schema, Regional availability, and pricing before you commit to a design.

## What BDA gives you

BDA processes documents, images, audio, and video and returns structured results. You describe what you want extracted with a **blueprint** (a schema of fields and instructions) or use standard output. A **project** groups the configuration that is applied to incoming files.

The pipeline below treats BDA as an extraction step and keeps validation, approval, and downstream writes in your own code.

## Reference architecture

```mermaid
flowchart LR
    Source["Upload or partner feed"] --> Raw["S3 raw bucket"]
    Raw --> Event["S3 event to EventBridge"]
    Event --> Flow["Step Functions workflow"]
    Flow --> BDA["Bedrock Data Automation project"]
    BDA --> Out["S3 output bucket"]
    Out --> Validate["Validation Lambda"]
    Validate --> Ok{Valid and confident?}
    Ok -->|Yes| Store["DynamoDB or database"]
    Ok -->|No| Review["Human review queue"]
    Review --> Store
    Store --> Agent["Bedrock agent or knowledge base"]
    Flow -. metrics .-> Observe["CloudWatch"]
```

## Design decisions

### Keep raw and extracted data separate

Write BDA output to its own bucket or prefix. Keep the original file unchanged so you can reprocess it when a blueprint improves. Enable versioning and encryption with a customer managed KMS key where policy requires it.

### Validate before you trust

Model-based extraction can be wrong. Add deterministic checks after BDA:

- required fields are present;
- dates, currency, and identifiers match expected formats;
- totals equal the sum of line items;
- confidence values meet a threshold you set per field; and
- the document type matches what the sender claimed.

Send failures to a human review queue instead of dropping them or writing guesses into a system of record.

### Make the workflow idempotent

Use the object key and version ID as the idempotency key. A retried event must not create a second record. Step Functions retries with backoff handle throttling, and a dead-letter queue catches repeated failures.

### Separate extraction from action

Let BDA produce data. Let a Bedrock agent or application decide what to do with it, behind the same authorization and approval controls you use for any tool call. An extracted instruction inside a document is data, not a command.

## Security and cost checklist

- Give the workflow role read access to the raw bucket and write access to the output prefix only.
- Treat document text as untrusted input when it later reaches a model prompt.
- Redact or tokenize sensitive fields before they enter logs or search indexes.
- Tag projects and buckets by team so spend is attributable.
- Run a sample batch first to measure cost per document and review rate.

## Testing plan

Build a labeled sample set that includes clean files, poor scans, rotated pages, unexpected languages, and files of the wrong type. Track field-level accuracy and the share routed to review. Re-run the set whenever you change a blueprint.

## Official sources

- [Amazon Bedrock Data Automation documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/bda.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Step Functions documentation](https://docs.aws.amazon.com/step-functions/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
