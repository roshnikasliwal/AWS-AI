---
date: 2026-12-09
categories:
  - Architecture
tags:
  - Agentic AI
  - Amazon Bedrock AgentCore
  - Agent Memory
  - GenAI
  - Context Engineering
readtime: 8
---

# Architecture: short-term and long-term memory for AI agents on AWS

An agent that forgets everything between turns is a chatbot with tools. An agent that remembers everything is slow, expensive, and a privacy risk. This article describes a memory design that separates what an agent needs within a session from what it should keep across sessions.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock AgentCore documentation for the memory features available, supported extraction strategies, retention settings, quotas, Regional availability, and pricing before you commit to a design.

## Two kinds of memory

| Memory type | Scope | Typical content | Lifetime |
| --- | --- | --- | --- |
| Short-term | One session | Recent turns, tool results, working state | Hours to days |
| Long-term | Across sessions | User preferences, facts, summaries of past work | Weeks to years, with expiry rules |

Short-term memory keeps a conversation coherent. Long-term memory lets the agent personalize answers and avoid asking the same question twice.

## Reference architecture

```mermaid
flowchart LR
    User["User"] --> Agent["Agent runtime"]
    Agent --> Recall["Retrieve relevant memories"]
    Recall --> LTM["Long-term memory store"]
    Agent --> STM["Session event log"]
    Agent --> Model["Foundation model on Amazon Bedrock"]
    Model --> Agent
    STM --> Extract["Asynchronous extraction job"]
    Extract --> Filter["PII and policy filter"]
    Filter --> LTM
    LTM --> Expire["Expiry and deletion rules"]
    Agent --> Trace["Traces and audit log"]
```

## Design decisions

### Write to memory asynchronously

Extraction of facts and summaries from a session does not need to block the user's response. Record raw events during the session, then run extraction after the turn or after the session ends. This keeps latency low and lets you retry failed extractions.

### Retrieve, do not dump

Put only the few memories relevant to the current request into the prompt. Retrieve by semantic similarity and by metadata such as user ID and topic. Large memory dumps raise token cost and can distract the model.

### Namespace memory by identity

Store memories under a namespace that includes the tenant and user. Enforce the namespace in the retrieval call using the caller's authenticated identity, not a value the model supplies. This prevents one user's memories from reaching another.

### Treat memory as untrusted input

A memory written from a past conversation can contain text an attacker planted, such as instructions embedded in a web page the agent summarized. Place retrieved memories in a clearly marked section of the prompt, and do not let them change tool permissions or system instructions.

### Plan for correction and deletion

Users need a way to view, correct, and delete what the agent remembers. Build deletion paths early, including removal from derived summaries, since regulations and customer contracts often require them.

## Metrics to track

- Memory retrieval latency at p50 and p95
- Share of responses that used at least one retrieved memory
- Extraction failure rate and backlog
- User corrections and deletions per week
- Quality score on an evaluation set with and without memory

## Security and operations checklist

- Filter personal data and secrets before writing to long-term memory.
- Encrypt memory stores with customer-managed AWS KMS keys where policy requires it.
- Apply least-privilege AWS IAM permissions to the agent role for memory read and write.
- Set retention periods and automatic expiry for each memory type.
- Log memory reads and writes for audit, without logging sensitive values.
- Test for cross-user leakage with automated evaluation cases.

## Official sources

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
