---
date: 2026-12-08
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Prompt Caching
  - Intelligent Prompt Routing
  - GenAI
  - Cost Optimization
readtime: 8
---

# Architecture: cutting GenAI cost and latency on Amazon Bedrock

Most GenAI bills are dominated by input tokens and by sending every request to the largest model. Amazon Bedrock offers several levers to reduce both: prompt caching, model routing, batch inference, and right-sized model selection. This article shows how to combine them without losing quality.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock documentation for which models support prompt caching, how Intelligent Prompt Routing chooses between models, batch inference discounts, quotas, Regional availability, and pricing before you commit to a design.

## The levers

| Lever | What it reduces | Best fit |
| --- | --- | --- |
| Prompt caching | Latency and cost of repeated prompt prefixes | Long system prompts, shared documents, agent tool definitions |
| Intelligent Prompt Routing | Cost of sending easy requests to a large model | Mixed-difficulty traffic within one model family |
| Batch inference | Unit cost for work that is not interactive | Classification, summarization, and enrichment jobs |
| Model right-sizing | Cost and latency overall | Narrow tasks that a smaller model handles well |
| Output limits | Output tokens | Any use case with predictable answer length |

## Reference architecture

```mermaid
flowchart LR
    Client["Client"] --> API["Application API"]
    API --> Class{"Interactive?"}
    Class -->|No| Batch["Batch inference job"]
    Batch --> S3["Results in Amazon S3"]
    Class -->|Yes| Build["Build prompt: stable prefix first"]
    Build --> Router["Model selection or prompt router"]
    Router --> Small["Smaller model"]
    Router --> Large["Larger model"]
    Small --> Cache["Prompt cache"]
    Large --> Cache
    Cache --> Resp["Response"]
    Resp --> Metrics["Token, latency, and cost metrics"]
    Metrics --> Eval["Quality evaluation set"]
```

## Design decisions

### Put stable content first

Prompt caching works on a repeated prefix. Place the system prompt, tool definitions, and reference documents at the start, and the user's question at the end. Any change early in the prompt can invalidate the cached portion, so avoid inserting timestamps or request IDs near the top.

### Route by difficulty, then measure

A router can send simple questions to a cheaper model and hard ones to a stronger model. Start with a labeled sample of your real traffic. Compare answer quality and cost with and without routing before you enable it for all users.

### Separate interactive and offline work

If nobody is waiting for the answer, use batch inference instead of paying for low-latency capacity. Nightly document enrichment, bulk tagging, and evaluation runs are common candidates.

### Cap output deliberately

Set a maximum output length and ask for concise formats such as JSON with fixed fields. Output tokens usually cost more than input tokens and add directly to latency.

### Keep a quality gate

Every optimization changes behavior. Maintain an evaluation set and run it when you change the model, the prompt, the cache layout, or the routing rules. Do not accept a cost saving that fails the gate.

## Metrics to track

- Input, output, and cached token counts per request
- Cache hit rate by prompt template
- Time to first token and total latency, at p50 and p95
- Cost per successful task, not only cost per request
- Share of traffic handled by each model

## Security and operations checklist

- Do not place one tenant's private data in a prefix that is shared with other tenants.
- Apply the same guardrails and logging policy regardless of which model the router selects.
- Set budgets and alarms on token usage per application.
- Tag resources by team and workload for cost allocation.
- Review quotas before launch, since throttling hurts latency more than model choice.

## Official sources

- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
