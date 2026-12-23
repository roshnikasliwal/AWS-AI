---
date: 2026-12-23
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - ConverseStream
  - Streaming
  - Latency
  - Guardrails
  - Agents
readtime: 8
---

# Architecture: streaming responses from Amazon Bedrock with ConverseStream

Users judge a chat or agent interface by how soon text starts to appear, not by when the last token arrives. The Amazon Bedrock `ConverseStream` API returns the model response as a sequence of events, so your application can forward text as it is generated. This article describes how to build the delivery path around it: the event model, the transport to the browser, guardrail behavior, partial-stream failures, and the metrics you get at the end of the stream.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-23. Confirm which models support streaming and streaming tool use, supported Regions, guardrail streaming options, quotas, and pricing in the Amazon Bedrock documentation before you commit to a design.

## How ConverseStream works

`ConverseStream` takes the same kind of request as `Converse` but returns an event stream. According to the API reference, the events include `messageStart`, `contentBlockStart`, `contentBlockDelta`, `contentBlockStop`, `messageStop`, and a final `metadata` event. The stream can also carry error events such as `throttlingException`, `modelStreamErrorException`, `serviceUnavailableException`, `internalServerException`, and `validationException`.

Three details shape the design:

- Not every model supports streaming. The documentation says to call `GetFoundationModel` and check `responseStreamingSupported`.
- The caller needs the `bedrock:InvokeModelWithResponseStream` permission.
- The AWS CLI does not support streaming operations in Amazon Bedrock, so test with an SDK.

## Reference architecture

```mermaid
flowchart TD
    Client["Browser or app client"] <-->|"SSE or WebSocket"| Edge["Streaming edge service"]
    Edge --> Auth["AuthN, tenant limits, request ID"]
    Auth --> Stream["Bedrock ConverseStream"]
    Stream --> Events["Event loop: messageStart, contentBlockDelta, messageStop"]
    Events --> Text["Text deltas"]
    Events --> Tools["Tool-use deltas"]
    Events --> Meta["metadata: usage, latencyMs, guardrail trace"]
    Text --> Buffer["Bounded send buffer"]
    Buffer --> Edge
    Tools --> ToolRunner["Assemble input, run tool, send result in next turn"]
    ToolRunner --> Stream
    Meta --> Metrics["Metrics and cost attribution"]
```

## Design decisions

### Measure time to first token separately from total time

Total response time grows with output length, so it hides the behavior users feel. Record the time from request receipt to the first `contentBlockDelta` that contains text, and record total duration separately. The `metadata` event reports `latencyMs`, which you can compare with your own client-side timings to see how much time is spent outside the model call. Request options such as `performanceConfig` (latency) and `serviceTier` exist, but their availability depends on the model and Region, so check the documentation before relying on them. For broader tuning, see the [cost and latency post](2026-12-08-bedrock-cost-latency-optimization.md) and the [prompt caching post](2026-12-22-bedrock-prompt-caching-architecture.md).

### Choose SSE or WebSocket by direction of traffic

Server-Sent Events fit the common case where the client sends one request and receives one stream. They work over plain HTTP and reconnect behavior is built into browsers. WebSocket fits sessions where the client also sends messages during the response, such as cancellation, barge-in for voice, or live user input. The [real-time voice agent post](2026-12-06-real-time-voice-agent.md) covers the second case. Whichever you choose, check the idle timeouts and response buffering behavior of every proxy and load balancer in the path, because buffering defeats streaming.

### Apply backpressure instead of buffering without limit

A slow client should not make your service accumulate unbounded text. Put a bounded queue between the Bedrock event loop and the client connection. If the queue fills, pause reading from the stream, or stop the request when the client disconnects. Cancelling work for a disconnected client saves output tokens you would otherwise pay for. Enforce per-tenant concurrent stream limits so a few long streams cannot exhaust connections.

### Decide how guardrails interact with partial text

The Bedrock Guardrails documentation describes two streaming modes. In the default synchronous mode, guardrails buffer and scan response chunks before they are returned, which adds latency but scans every chunk before the user sees it. In asynchronous mode, chunks are sent as soon as they are available while policies are applied in the background, so a chunk may contain inappropriate content before the scan completes, and later chunks are blocked once a problem is found. The documentation also states that masking of sensitive information is not supported in asynchronous mode. In `ConverseStream`, this is set with `streamProcessingMode` inside `guardrailConfig`. Pick synchronous mode for regulated or customer-facing content, and design the UI to handle a response that is cut off or replaced. See the [guardrails post](2026-12-07-bedrock-guardrails-layered-safety.md) for layered controls.

### Treat tool-use events as a separate stream of state

A model can stream tool requests as content blocks, with `contentBlockStart` identifying the tool and `contentBlockDelta` events carrying the tool input in pieces. Do not execute a tool until the block is complete and the assembled input parses and validates. Keep text content and tool content in separate per-index buffers, keyed by `contentBlockIndex`. After the tool runs, send the result in the next request as in the non-streaming flow. Streaming tool use is model-dependent, so confirm support in the Converse supported models and features table. Authorization for tool calls is covered in the [zero-trust tools post](2026-12-06-zero-trust-agent-tools.md) and the [human approvals post](2026-12-10-human-in-the-loop-agent-approvals.md).

### Read usage from the final metadata event

Token counts arrive at the end of the stream, in the `metadata` event, not with each delta. The `usage` object includes `inputTokens`, `outputTokens`, `totalTokens`, and cache read and write counts. If a stream is interrupted before this event, you may have no authoritative usage for that call, so keep your own estimate for alerting. Use `requestMetadata` or inference profiles to attribute cost, as described in the [cost attribution post](2026-12-21-bedrock-application-inference-profiles-cost-attribution.md).

## A minimal sketch

```python
import time

import boto3

runtime = boto3.client("bedrock-runtime")


def stream_answer(model_id: str, question: str, send) -> dict:
    """Forward text deltas to `send` and return usage and timing."""
    started = time.monotonic()
    first_token_s = None
    usage = {}
    resp = runtime.converse_stream(
        modelId=model_id,
        messages=[{"role": "user", "content": [{"text": question}]}],
        inferenceConfig={"maxTokens": 1024},
    )
    for event in resp["stream"]:
        if "contentBlockDelta" in event:
            delta = event["contentBlockDelta"]["delta"]
            if "text" in delta:
                if first_token_s is None:
                    first_token_s = time.monotonic() - started
                send(delta["text"])  # should block or raise when the client is gone
        elif "messageStop" in event:
            stop_reason = event["messageStop"]["stopReason"]
            if stop_reason != "end_turn":
                send(f"[stopped: {stop_reason}]")
        elif "metadata" in event:
            usage = event["metadata"].get("usage", {})
    return {
        "usage": usage,
        "first_token_s": first_token_s,
        "total_s": time.monotonic() - started,
    }
```

Treat the code as a starting point. Errors raised mid-stream, tool-use handling, guardrail configuration, and cancellation are omitted. Check field names against the current SDK and API reference.

## Failure cases to test

- The stream fails after some text was already sent, for example with `modelStreamErrorException` or a throttling error. Decide whether to show the partial text with an error marker or to retry, and never silently append a second answer to the first.
- A retry after a partial stream repeats text the user already saw. Retry only when no text was sent, or send a reset event so the client discards the partial text.
- The client disconnects and the service keeps reading the stream.
- A proxy buffers the response, so the user sees nothing until the end.
- A tool-use block arrives with incomplete or invalid JSON input.
- A guardrail intervenes after earlier chunks were delivered in asynchronous mode.
- The `metadata` event never arrives, so usage is missing for that request.
- The stop reason is something other than a normal end, such as a token limit, and the UI shows a truncated answer as complete.

## Operations checklist

- Track time to first token, total duration, and output tokens per model and per route.
- Count mid-stream errors by exception type and alarm on changes after a release.
- Record usage from the `metadata` event and reconcile it with billing, using the [observability and cost post](2026-12-06-agentops-observability-cost.md).
- Apply retry with backoff only to failures that happened before any text was sent. The [resilient inference post](2026-12-17-resilient-bedrock-inference.md) covers fallback and throttling.
- Set connection idle timeouts and maximum stream duration, and test them through the real proxy chain.
- Log the guardrail trace and stop reason for interrupted or blocked streams.
- Re-check streaming and tool-use support when you change models.

## Official sources

- [ConverseStream API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)
- [ContentBlockDelta API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ContentBlockDelta.html)
- [Use the Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [Configure streaming response behavior to filter content](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-streaming.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
