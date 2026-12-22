---
date: 2026-12-22
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Prompt Caching
  - Latency
  - Cost Optimization
  - Agents
readtime: 7
---

# Architecture: designing prompts for Amazon Bedrock prompt caching

Agents and RAG applications often send the same long prefix on every call: system instructions, tool definitions, policy text, and retrieved reference documents. Amazon Bedrock prompt caching lets supported models reuse the processed form of that prefix, which can reduce input cost and latency on repeated requests. This article describes how to structure prompts and applications so the cache is used reliably.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-22. Confirm supported models, Regions, minimum cacheable token counts, cache lifetime, and pricing in the Amazon Bedrock documentation before you commit to a design.

## How prompt caching works

You mark one or more cache checkpoints in a request. Bedrock caches the prompt content that comes before each checkpoint. A later request that begins with an identical prefix can read from the cache instead of reprocessing that content. According to the documentation, caches are short-lived and the lifetime is refreshed when the cache is used. Cache reads and writes are billed differently from regular input tokens, and a model only caches a prefix that meets its minimum token count.

The key consequence is that matching is by exact prefix. Any change before a checkpoint, even a timestamp, produces a cache miss.

## Reference architecture

```mermaid
flowchart TD
    Request["User request"] --> Builder["Prompt builder"]
    Builder --> Static["Static prefix: instructions, tool schemas, policies"]
    Builder --> Semi["Semi-static: retrieved documents for the session"]
    Builder --> Dynamic["Dynamic suffix: user turn, timestamps"]
    Static --> Checkpoint1["Cache checkpoint 1"]
    Semi --> Checkpoint2["Cache checkpoint 2"]
    Checkpoint1 --> Model["Amazon Bedrock model"]
    Checkpoint2 --> Model
    Dynamic --> Model
    Model --> Usage["Usage metrics: cache read and write tokens"]
    Usage --> Dashboard["Cache hit rate dashboard"]
```

## Design decisions

### Order content from stable to volatile

Put content that never changes first, content that changes per session next, and content that changes per request last. Place checkpoints at the boundaries. Keep timestamps, request IDs, and user names out of the cached prefix, or move them to the end.

### Keep tool definitions deterministic

Agents that send tool schemas on every turn benefit most from caching, but only if the schemas serialize identically each time. Sort tools and keys in a fixed order and avoid generating descriptions dynamically. For shared tool catalogs, see the [MCP gateway post](2026-12-16-mcp-tool-gateway-agentcore.md).

### Decide whether the prefix is large enough

Caching only applies above a model-specific minimum token count, and writing to the cache can cost more than a normal request. Prompts that are short, or that are rarely repeated within the cache lifetime, may not benefit. Measure before enabling it everywhere.

### Treat multi-turn conversations as growing prefixes

In a chat or agent loop, each turn extends the previous one. Moving a checkpoint to the end of the latest completed turn lets the next turn reuse the whole history. Pair this with the summarization approaches in the [agent memory post](2026-12-09-agent-memory-architecture.md) so the prefix does not grow without bound.

### Separate tenants and sensitive content

Do not place one tenant's data in a prefix that another tenant's requests share. Build prefixes per tenant or per session, and review the data handling statements in the AWS documentation for your compliance needs. The [multi-tenant SaaS post](2026-12-06-multi-tenant-agentcore-saas.md) covers isolation patterns.

## A minimal sketch

```python
import boto3

runtime = boto3.client("bedrock-runtime")

SYSTEM_RULES = open("system_rules.txt").read()  # large, stable text


def ask(model_id: str, reference_text: str, question: str) -> tuple[str, dict]:
    resp = runtime.converse(
        modelId=model_id,
        system=[
            {"text": SYSTEM_RULES},
            {"cachePoint": {"type": "default"}},
        ],
        messages=[
            {
                "role": "user",
                "content": [
                    {"text": reference_text},
                    {"cachePoint": {"type": "default"}},
                    {"text": question},
                ],
            }
        ],
    )
    answer = resp["output"]["message"]["content"][0]["text"]
    return answer, resp["usage"]
```

Treat the code as a starting point. Field names and supported checkpoint positions can differ by model and API, so check them against the current SDK and Converse documentation.

## Failure cases to test

- A dynamic value, such as the current time, inserted before a checkpoint, so every request misses.
- A prefix below the model's minimum token count, so no cache is created.
- Traffic too sparse to hit the cache before it expires.
- A tool list that changes order between requests.
- Switching to a model or inference profile that does not support caching.
- Cached content that includes data one tenant should not share with another.

## Operations checklist

- Record cache read and write token counts from the response usage data for every call.
- Track the cache hit rate per prompt template and alarm on sudden drops after a release.
- Include prefix changes in your prompt release process, as described in the [prompt versioning post](2026-12-13-prompt-versioning-release-management.md).
- Compare cost before and after enabling caching, using the techniques in the [cost and latency post](2026-12-08-bedrock-cost-latency-optimization.md).
- Re-check supported models and limits when you change models.

## Official sources

- [Prompt caching for faster model inference](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
