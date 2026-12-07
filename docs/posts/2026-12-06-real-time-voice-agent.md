---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Nova 2 Sonic
  - Amazon Bedrock AgentCore
  - Voice AI
  - WebSocket
  - Real-time
readtime: 10
---

# Architecture: real-time voice agents with Nova 2 Sonic

A voice agent is a long-lived, bidirectional media system, not a text chatbot with a microphone. Production design must manage audio streaming, turn-taking, interruption, tool latency, session renewal, identity, and fallback while keeping the conversation natural.

<!-- more -->

!!! info "Session duration"
    Current Amazon Nova 2 Sonic documentation states an eight-minute connection limit and points to a connection-renewal and conversation-continuation pattern. Verify this limit and supported Regions when implementing the design.

## Choose unified or cascaded speech

Two common architectures are available:

| Pattern | Flow | Strength | Trade-off |
| --- | --- | --- | --- |
| **Unified speech-to-speech** | Audio → model → audio | Natural turn-taking and lower conversational latency | Less independent control over transcription, reasoning, and voice stages |
| **Cascaded** | Speech-to-text → model/agent → text-to-speech | Component choice, inspectable intermediate text, easier substitution | More network hops and orchestration latency |

Amazon Nova 2 Sonic provides bidirectional speech-to-speech streaming and tool use. Use a cascaded design when you need a specialized transcription model, strict transcript processing, a particular voice engine, or independent scaling and fallback at each stage.

## Reference architecture

```mermaid
flowchart LR
    User["Browser / mobile / call channel"] --> Edge["Authenticated WebSocket edge"]
    Edge --> Runtime["AgentCore Runtime voice session"]
    Runtime <--> Sonic["Nova 2 Sonic bidirectional stream"]

    Sonic -->|"tool request"| Router["Tool router"]
    Router --> Gateway["AgentCore Gateway"]
    Gateway --> Read["Read-only tools"]
    Gateway --> Action["Transactional tools"]
    Action --> Approval["Confirmation / approval"]

    Runtime <--> State["Durable conversation checkpoint"]
    Runtime -. "audio and turn metrics" .-> Observe["Observability"]
    Gateway -. "tool and policy traces" .-> Observe

    Renew["Session renewal controller"] --> Runtime
    Fallback["Text or human fallback"] --> Edge
```

## Keep credentials off the client where practical

The client needs an authenticated channel, but it should not receive broad AWS credentials or downstream API secrets.

A common flow is:

1. user authenticates with the application's identity provider;
2. application authorizes voice-agent access and creates a short-lived session;
3. client opens a protected WebSocket to the regional voice runtime or trusted edge;
4. runtime verifies user and tenant context;
5. runtime opens the Bedrock bidirectional stream using its workload identity; and
6. tools receive scoped user and workload context through Gateway.

If the browser connects directly using temporary AWS credentials, constrain the role to the exact Runtime action and resource, keep lifetime short, and prevent access to unrelated AWS services.

## Treat the audio path as concurrent pipelines

The session handles several loops at once:

- capture and encode user audio;
- send audio chunks without blocking playback;
- receive model events;
- queue and play output audio;
- detect interruption and stop stale playback;
- execute tool calls asynchronously;
- checkpoint transcripts and task state; and
- monitor connection health.

Use bounded queues. When the network or client cannot keep up, decide whether to drop old audio, pause capture, reduce quality, or end the session. Unbounded buffering increases latency until the conversation is unusable.

Nova 2 Sonic examples use 16 kHz mono PCM input and 24 kHz mono PCM output. Keep resampling at the edge and test actual devices, browsers, telephony codecs, and noisy environments.

## Design turn-taking and interruption

Voice users expect to interrupt. On a barge-in event:

1. stop client playback immediately;
2. cancel or ignore audio already queued for the previous response;
3. mark the interrupted response in session state;
4. decide whether in-flight read tools may finish;
5. prevent unconfirmed write tools from continuing; and
6. start the next user turn with clear context.

Never treat speech playback as confirmation of a consequential action. Require an explicit confirmation turn and bind it to a structured action summary such as item, quantity, price, account, and total.

## Keep tool calls out of the audio critical path

Tools create unpredictable pauses. Reduce perceived latency by:

- prefetching safe context at session start;
- running independent read tools in parallel;
- providing a short acknowledgement before a longer lookup;
- setting strict tool timeouts;
- caching stable data with freshness rules;
- returning partial options when one dependency is slow; and
- separating read tools from transactional tools.

The model can request a tool, but application code should validate its schema and policy before execution. Gateway should enforce user, tenant, tool, and parameter authorization.

For writes, use idempotency keys. A WebSocket reconnect or ambiguous timeout must not place the order, transfer funds, or book an appointment twice.

## Renew sessions without losing the conversation

The documented Nova 2 Sonic connection limit requires renewal for longer conversations. Do not wait for the server to terminate unexpectedly.

Before the limit:

1. create a compact, structured checkpoint containing user identity reference, conversation summary, confirmed facts, pending action, and last completed tool result;
2. open the replacement model stream;
3. initialize it with the approved system instructions and checkpoint;
4. move new input to the replacement connection;
5. drain or discard old output deterministically; and
6. close the old stream.

Keep raw durable workflow state outside the model summary. The summary is context, not a transaction log.

Test renewal during silence, user speech, model speech, tool execution, and confirmation. The user should not experience duplicated audio or repeated actions.

## Separate conversation memory from business state

Conversation state includes transcripts, preferences, and recent context. Business state includes cart contents, reservation holds, payment status, and approval records.

Store business state in authoritative backend services. The voice agent reads and changes it through tools. Do not rely on the model's conversational memory as the source of truth.

Retain audio and transcripts only when policy and user notice permit it. Consider:

- consent and recording notification;
- regional storage requirements;
- encryption and retention;
- redaction of payment or health information;
- deletion requests; and
- access controls for replay.

## Define fallback behavior

Voice sessions fail differently from request-response APIs. Plan for:

| Failure | Fallback |
| --- | --- |
| Poor audio or repeated recognition failure | Ask for repetition, switch to text, or show structured choices |
| Model stream disconnect | Renew from checkpoint and explain the brief interruption |
| Tool timeout | Offer retry or continue without the unavailable feature |
| Transaction ambiguity | Query authoritative status before retrying |
| Authentication expiry | Pause actions and renew identity without losing non-sensitive context |
| Safety or policy block | Explain the boundary and offer a permitted path |
| Repeated system failure | Transfer to a human with a concise, user-approved summary |

A human handoff should carry verified context and completed steps, not force the user to repeat everything.

## Measure conversational quality

Track technical and experience metrics:

- connection success and unexpected termination;
- time to first audio response;
- end-of-speech to first output audio;
- audio underruns and buffer depth;
- interruption detection and stale-audio duration;
- tool latency and timeout rate;
- task completion and confirmation errors;
- renewal success;
- fallback and human-transfer rate; and
- cost per completed conversation.

Evaluate across accents, speaking rates, background noise, device types, languages, interruptions, and long pauses. Include tool names and confirmation phrases likely to be misheard.

## Production checklist

- [ ] Client credentials are short-lived and narrowly scoped.
- [ ] Audio input, output, model events, and tools run in bounded concurrent loops.
- [ ] Barge-in stops stale audio and unsafe pending actions.
- [ ] Read and transactional tools use separate policies.
- [ ] Every write is idempotent and explicitly confirmed.
- [ ] Session renewal is tested during every conversation phase.
- [ ] Business state is external to model context.
- [ ] Recording, transcript, retention, and redaction policies are implemented.
- [ ] Text and human fallback preserve approved context.
- [ ] Latency and quality tests cover real channels and noisy conditions.

## Official sources

- [Omnichannel ordering with AgentCore and Nova 2 Sonic](https://aws.amazon.com/blogs/machine-learning/omnichannel-ordering-with-amazon-bedrock-agentcore-and-amazon-nova-2-sonic/)
- [Getting started with Amazon Nova 2 Sonic](https://docs.aws.amazon.com/nova/latest/nova2-userguide/sonic-getting-started.html)
- [Amazon Nova Sonic bidirectional streaming API](https://docs.aws.amazon.com/nova/latest/userguide/speech-bidirection.html)
- [Building voice agents on AWS](https://docs.aws.amazon.com/solutions/building-voice-agents-on-aws/)
- [AgentCore Gateway documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Verify current model behavior, connection limits, supported audio formats, pricing, and regional availability before implementation.*
