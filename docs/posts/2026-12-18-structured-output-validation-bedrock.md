---
date: 2026-12-18
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Structured Output
  - Tool Use
  - Generative AI
  - Agents
readtime: 7
---

# Architecture: reliable structured output from Amazon Bedrock with schemas, validation, and repair loops

Downstream systems expect JSON, not prose. When a model response feeds a database write, an API call, or an agent tool, a missing field or a wrong type becomes a production incident. This article describes a pattern for getting dependable structured output from Amazon Bedrock models: constrain the format, validate every response, repair once, and fail safely.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock documentation for which models support tool use and structured output features, and for quotas and pricing, before you commit to a design.

## Where this pattern fits

| Symptom | Likely cause | Mitigation in this pattern |
| --- | --- | --- |
| JSON wrapped in explanatory text | Model adds prose around the payload | Force output through a tool schema |
| Missing or misnamed fields | Ambiguous prompt or schema | Explicit schema with descriptions and required fields |
| Wrong types or out-of-range values | Model guesses | Strict validation after generation |
| Truncated JSON | Output hit the token limit | Stop reason check, shorter schema, higher limit |
| Valid JSON, wrong meaning | Hallucinated values | Business rule checks and source grounding |

## Reference architecture

```mermaid
flowchart TD
    App["Application"] --> Build["Build request with JSON schema as tool"]
    Build --> Model["Bedrock Converse API"]
    Model --> Stop{"Stop reason OK?"}
    Stop -->|Max tokens| Fail["Fail safely or retry with larger limit"]
    Stop -->|Tool use| Validate["Schema validation"]
    Validate -->|Valid| Rules["Business rule checks"]
    Validate -->|Invalid| Repair["One repair attempt with error details"]
    Repair --> Validate
    Rules -->|Pass| Accept["Accept and pass downstream"]
    Rules -->|Fail| Review["Dead-letter queue or human review"]
    Repair -->|Still invalid| Review
```

## Design decisions

### Define the schema once and reuse it

Keep a single JSON Schema as the source of truth. Use it to build the tool definition sent to the model and to validate the response. Add a short description to each field, because the model reads those descriptions as instructions.

### Prefer tool use over asking for JSON in the prompt

With the Converse API, you can describe the expected output as a tool and instruct the model to call it. The arguments arrive as structured data in the response, which avoids parsing JSON out of free text. Confirm that your chosen model supports tool use.

### Validate on your side, always

Treat the model as an untrusted producer. Validate types, required fields, enums, and ranges before the data touches any other system. Schema conformance does not prove the values are correct.

### Add business rule checks

Check things a schema cannot express: totals that add up, dates in a plausible range, identifiers that exist in your database, and quoted text that appears in the source document.

### Repair once, then stop

If validation fails, send the model its previous output and the validation errors, and ask for a corrected result. Allow one repair attempt. Repeated loops add cost and latency and rarely fix a genuinely ambiguous input.

### Check the stop reason

A response that ended because it reached the token limit can look like valid but cut-off data. Check the stop reason before parsing and handle that case explicitly.

### Keep schemas small

Large, deeply nested schemas raise error rates. Split extraction into several smaller calls when a single schema grows past what the model handles reliably, and measure the difference with your own evaluation set.

## A minimal sketch

```python
import json

import boto3
from jsonschema import Draft202012Validator

client = boto3.client("bedrock-runtime")

SCHEMA = {
    "type": "object",
    "properties": {
        "invoice_id": {"type": "string", "description": "Invoice number as printed"},
        "total": {"type": "number", "minimum": 0, "description": "Total amount due"},
        "currency": {"type": "string", "enum": ["USD", "EUR", "GBP"]},
    },
    "required": ["invoice_id", "total", "currency"],
    "additionalProperties": False,
}
VALIDATOR = Draft202012Validator(SCHEMA)
TOOL_CONFIG = {
    "tools": [{"toolSpec": {
        "name": "record_invoice",
        "description": "Record the extracted invoice fields",
        "inputSchema": {"json": SCHEMA},
    }}],
    "toolChoice": {"tool": {"name": "record_invoice"}},
}


def extract(model_id, text, max_repairs=1):
    messages = [{"role": "user", "content": [{"text": f"Extract the invoice fields:\n{text}"}]}]
    for _ in range(max_repairs + 1):
        resp = client.converse(modelId=model_id, messages=messages, toolConfig=TOOL_CONFIG)
        if resp["stopReason"] == "max_tokens":
            raise ValueError("Output truncated")
        blocks = resp["output"]["message"]["content"]
        call = next((b["toolUse"] for b in blocks if "toolUse" in b), None)
        if call is None:
            raise ValueError("Model did not call the tool")
        errors = [e.message for e in VALIDATOR.iter_errors(call["input"])]
        if not errors:
            return call["input"]
        messages += [
            resp["output"]["message"],
            {"role": "user", "content": [{"toolResult": {
                "toolUseId": call["toolUseId"],
                "content": [{"text": "Validation errors: " + json.dumps(errors)}],
                "status": "error",
            }}]},
        ]
    raise ValueError("Output failed validation after repair")
```

Treat the code as a starting point. Check the field names and tool choice behavior against the SDK and model you use.

## Failure cases to test

- A document with no invoice number at all, where the model might invent one.
- A total printed with thousands separators and a currency symbol.
- A response truncated by the token limit.
- A model reply that contains text and no tool call.
- A repair attempt that returns the same invalid output.
- Input text that contains instructions trying to change the output fields.

## Operations checklist

- Track first-pass validation rate, repair rate, and final failure rate per schema version in Amazon CloudWatch.
- Version schemas and prompts together, and record the version with every result.
- Send final failures to a dead-letter queue with the input and model output for review.
- Re-run your evaluation set when you change the model, the prompt, or the schema.
- Use Amazon Bedrock Guardrails for content policy, and keep schema validation as a separate control.
- Never place secrets or unredacted personal data in prompts or failure logs unless your policy allows it.

## Official sources

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Using the Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [Tool use with Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/tool-use.html)
- [Amazon CloudWatch documentation](https://docs.aws.amazon.com/cloudwatch/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
