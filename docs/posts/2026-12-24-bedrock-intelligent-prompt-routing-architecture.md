---
date: 2026-12-24
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Intelligent Prompt Routing
  - Cost Optimization
  - Evaluation
  - Model Selection
readtime: 7
---

# Architecture: adopting Amazon Bedrock intelligent prompt routing safely

Most GenAI traffic is a mix of easy and hard requests, and sending all of it to the largest model wastes money. Amazon Bedrock intelligent prompt routing offers one serverless endpoint that predicts, for each prompt, which model in a family will give the best response quality for the cost. This article covers how to adopt it: when it fits, how to configure a router, how to measure whether it helps, and which failure cases to test.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-24. Confirm supported models, Regions, default routers, API fields, quotas, and pricing in the Amazon Bedrock documentation before you commit to a design.

## What the feature does

According to the documentation, a prompt router sits in front of models from the same family. For each request it analyzes the prompt, predicts the response quality of each candidate model, and forwards the request to the model with the best combination of quality and cost. The response includes information about which model handled it.

Two kinds of router exist:

- **Default routers** are pre-configured by Amazon Bedrock and use select Amazon Nova and Meta Llama models. Which ones you see depends on the Region. The documentation recommends starting here.
- **Configured routers** let you pick the models, a fallback model, and a routing criterion. In the console you must choose exactly two models from the same family.

The routing criterion is a response quality difference. The fallback model is the anchor. If you set a 10% difference with Amazon Nova Lite as the fallback, the router moves to Amazon Nova Pro only when Nova Pro's predicted quality is more than 10% better.

## Known limits

The documentation lists several limits that decide whether this fits your workload:

- Routing is optimized for English prompts.
- The router cannot adjust its decisions using your application's own performance data.
- Routing may be suboptimal for unusual or specialized use cases, because effectiveness depends on its initial training data.
- Candidates must come from one model family, so it does not choose across providers.

## Reference architecture

```mermaid
flowchart TD
    App["Application"] --> Gate{"Route eligible?"}
    Gate -->|"English, mixed difficulty"| Router["Prompt router ARN as modelId"]
    Gate -->|"Needs a fixed model"| Fixed["Pinned model or inference profile"]
    Router --> Small["Lower-cost model"]
    Router --> Large["Higher-quality model"]
    Router --> Resp["Response with invoked model info"]
    Fixed --> Resp
    Resp --> Log["Log invoked model, tokens, latency"]
    Log --> Eval["Offline evaluation vs pinned baseline"]
    Eval --> Tune["Adjust quality difference or fallback model"]
    Tune --> Router
```

## Design decisions

### Start with a default router, then measure

Run a default router against a sample of real prompts in the playground, then compare it with a pinned model on your own evaluation set. The router is a cost lever only if quality holds on your tasks. Use the [evaluation and regression pipeline](2026-12-11-agent-evaluation-regression-pipeline.md) to score both paths with the same rubric, and compare cost per accepted answer, not just cost per request.

### Pick the fallback model as your quality floor

The fallback model is what you get when the criterion is not met, so choose the model whose quality you would accept for every request. Raising the response quality difference sends fewer requests to the alternative model, and lowering it sends more. Change one setting at a time and re-run the evaluation set after each change.

### Keep routing out of paths that need determinism

Because the chosen model can differ between calls, the same prompt may produce answers with different style, length, or tool-calling behavior. Pin a model for flows that depend on exact output formats, strict structured output, or regulated wording. See the [structured output validation post](2026-12-18-structured-output-validation-bedrock.md) for validating output regardless of the model, and the [prompt versioning post](2026-12-13-prompt-versioning-release-management.md) for tying prompt versions to models.

### Record which model answered every request

Store the invoked model identifier from each response next to token counts and latency. Without it you cannot explain a quality regression or a cost change. Check the API reference for the exact field that carries this information in the API you call. Combine it with the attribution approach in the [application inference profiles post](2026-12-21-bedrock-application-inference-profiles-cost-attribution.md). Confirm in the pricing documentation how routed requests are billed.

### Combine with caching and streaming carefully

Prompt caching is model-specific, so a request that lands on a different model than the previous one may not reuse a cached prefix. Test the cache hit rate with routing on before assuming savings add up. See the [prompt caching post](2026-12-22-bedrock-prompt-caching-architecture.md). Streaming works per request, so the time to first token can differ by chosen model, as covered in the [streaming post](2026-12-23-bedrock-streaming-responses-architecture.md).

### Revisit routers when models change

The documentation advises reviewing performance regularly to take advantage of new models. Schedule a periodic re-evaluation and check that your Regions still offer the router you depend on.

## Creating a configured router

The AWS CLI example in the documentation uses `create-prompt-router` with a model list, a fallback model, and a routing criterion:

```bash
aws bedrock create-prompt-router \
    --prompt-router-name my-router \
    --models '[{"modelArn": "arn:aws:bedrock:<region>::foundation-model/<model-a>"}]' \
    --fallback-model '{"modelArn": "arn:aws:bedrock:<region>::foundation-model/<model-b>"}' \
    --routing-criteria '{"responseQualityDifference": 0.5}'
```

Placeholders stand for your Region and model IDs. Check the current CLI reference for the exact argument shapes, because the documentation example and the console rules (exactly two models) may differ in detail. Use `GetPromptRouter` and `ListPromptRouters` to inspect routers.

## Failure cases to test

- Non-English prompts route poorly, because the feature is optimized for English.
- A specialized domain prompt is sent to the cheaper model and quality drops.
- Output format or tool-call behavior differs between the two candidate models and breaks a parser.
- A router is unavailable in a Region you fail over to. See the [resilient inference post](2026-12-17-resilient-bedrock-inference.md).
- Cost dashboards assume one model and miss the shift between models.
- A cached prefix is not reused after the request lands on the other model.
- A model update changes routing behavior without any change in your code.

## Operations checklist

- Keep a pinned-model baseline and compare quality and cost against it on a schedule.
- Log the invoked model, tokens, and latency for every routed request.
- Alert on a change in the share of traffic sent to each model.
- Gate router changes through the same release process as prompt changes.
- Document which routes are excluded from routing and why.
- Review the cost and latency options together using the [cost and latency post](2026-12-08-bedrock-cost-latency-optimization.md).

## Official sources

- [Understanding intelligent prompt routing in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-routing.html)
- [CreatePromptRouter API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_CreatePromptRouter.html)
- [GetPromptRouter API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetPromptRouter.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
