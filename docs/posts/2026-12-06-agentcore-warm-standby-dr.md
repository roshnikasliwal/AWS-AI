---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - Disaster recovery
  - Multi-Region
  - Reliability
  - AgentCore Memory
readtime: 11
---

# Architecture: warm-standby disaster recovery for AgentCore

Amazon Bedrock AgentCore manages availability inside an AWS Region. Cross-Region recovery remains an application responsibility. A workable design must recover more than Runtime: identity, gateway targets, policies, memory, quotas, observability, and downstream tools all need a tested standby path.

<!-- more -->

!!! warning "Cross-Region inference is not disaster recovery"
    Cross-Region inference can change where inference is processed. It does not replicate AgentCore resources or their stored data. This design uses separate regional stacks and explicit state replication.

## Start with recovery objectives

Define recovery targets per capability before selecting services:

- **RTO:** time from the first meaningful failure signal until the standby serves production.
- **RPO:** age of the oldest state change that may be lost.
- **Minimum service:** features that must work during recovery.
- **Degraded features:** capabilities that may be disabled, such as long-term memory or third-party OAuth tools.

A stateless question-answering agent may accept an empty conversation after failover. An agent executing a multi-step financial workflow needs durable task state and idempotent tools. Those are different recovery systems even if both use AgentCore Runtime.

## Why warm standby

Warm standby keeps a functional secondary regional stack under continuous synthetic validation. It costs more than backup and restore or pilot light, but avoids the state-conflict problem of active-active agents.

In active-active, two Regions can accept turns and tool actions for the same conversation. Without session affinity and conflict resolution, each Region develops a different history. Warm standby keeps one writer active and changes ownership during promotion.

## Reference architecture

```mermaid
flowchart TB
    Client["Clients"] --> DNS["Route 53 failover name"]
    Control["ARC Region switch plan"] --> DNS

    subgraph Primary["Primary Region"]
        PEdge["Regional API / invoker"]
        PRuntime["AgentCore Runtime"]
        PMemory["AgentCore Memory"]
        PGateway["Gateway + policy"]
        PTools["Regional tools"]
        PCanary["Synthetic canary"]
        PEdge --> PRuntime
        PRuntime <--> PMemory
        PRuntime --> PGateway --> PTools
        PCanary --> PEdge
    end

    subgraph Standby["Warm standby Region"]
        SEdge["Regional API / invoker"]
        SRuntime["AgentCore Runtime"]
        SMemory["AgentCore Memory"]
        SGateway["Gateway + policy"]
        STools["Regional tools"]
        SCanary["Synthetic canary"]
        SEdge --> SRuntime
        SRuntime <--> SMemory
        SRuntime --> SGateway --> STools
        SCanary --> SEdge
    end

    DNS --> PEdge
    DNS -. "after promotion" .-> SEdge
    PMemory -->|"LTM stream"| Replicator["Kinesis + idempotent consumer"] --> SMemory
    PRuntime -->|"STM dual write"| SMemory
    Active["Versioned active-Region record"] --> PEdge
    Active --> SEdge
    PCanary -. alarms .-> Ops["Operations and runbook"]
    SCanary -. alarms .-> Ops
```

## Deploy matching regional stacks

Use one infrastructure definition with regional parameters. Deploy the same immutable agent version to both Regions. For container images, replicate the image and compare digests. Do not copy primary resource identifiers into standby configuration.

The standby needs its own:

- Runtime and endpoints;
- Memory and strategy identifiers;
- Gateway, targets, authorizer, rate limits, and policy engine;
- workload identities and credential providers;
- KMS keys and secrets;
- callback URLs registered with external identity providers;
- observability destinations, canaries, and alarms;
- regional entry point and AWS WAF rules; and
- quotas sized for full production traffic.

Validate that every downstream target is reachable from the standby. A healthy Runtime that cannot call its tools is not a viable recovery environment.

## Put an invoker between clients and Runtime

Use a request layer you own in each Region. The invoker can:

- authenticate clients;
- read the versioned active-Region record;
- reject or redirect requests received in the inactive Region;
- attach stable actor and session identifiers;
- implement bounded retries and idempotency; and
- expose one health contract to canaries.

Route 53 changes can be delayed by client and resolver caches. An active-Region record lets both invokers change behavior quickly while DNS converges. Promotion must update the record and routing in a controlled order.

Do not connect a CloudWatch alarm directly to only the DNS switch. A complete promotion also changes memory replication direction, write capture, and regional ownership.

## Replicate memory according to business value

AgentCore Memory stores two types of state:

- **Short-term memory (STM):** raw conversation events and tool-call data.
- **Long-term memory (LTM):** extracted preferences, facts, and summaries.

Choose independently:

| Replication | Standby experience | Trade-off |
| --- | --- | --- |
| Neither | New conversation with no remembered context | Lowest complexity and fastest recovery |
| LTM only | Preferences and extracted facts, but not latest turns | Streaming and extraction lag affect RPO |
| STM only | Conversation can be rebuilt | Dual-write latency and higher recovery reads |
| Both | Best conversational continuity | Highest complexity; still not zero data loss |

For LTM, AgentCore Memory record streaming can send lifecycle events to Kinesis. An idempotent consumer writes equivalent records into standby Memory and maintains source-to-standby record ID mappings for updates and deletes.

For STM, the application dual-writes each event using stable actor ID, session ID, timestamp, and idempotency token. On failover, the new Runtime session rebuilds conversation history from standby events.

Neither method preserves in-process task state. Checkpoint durable workflow state, approvals, pending tool calls, and irreversible-action records in a replicated application store.

## Prevent replication loops

Replicate in only one direction at a time:

1. During normal operation, primary copies to standby.
2. Before moving traffic, stop or fence primary-to-standby writes.
3. Promote standby and begin capturing standby changes for failback.
4. Reconcile changes into the recovered primary.
5. Stop reverse capture before restoring primary-to-standby replication.

Every consumer must tolerate retries. Derive idempotency tokens from source records rather than generating random tokens on each attempt. Alarm on stream publication failures, consumer lag, failed batch records, and abandoned STM writes.

Measure RPO from the oldest unreplicated change, not only average lag.

## Design the promotion runbook

A safe promotion sequence is application-specific, but it should cover:

1. Confirm the incident is regional rather than an application deployment failure.
2. Freeze planned releases and high-impact actions.
3. Verify standby canary, quotas, identities, gateways, tools, and memory lag.
4. Fence replication toward standby and prepare reverse capture.
5. Update the versioned active-Region record.
6. Execute the ARC Region switch plan.
7. Confirm real sessions, memory continuity, and idempotent tool behavior.
8. Notify operators and record the precise recovery timestamp.

Automation reduces RTO only when it performs the whole sequence. Give planned changes a temporary suppression or guard so a deployment cannot trigger an unintended promotion.

## Size for the reconnect burst

Failover creates a synchronized workload spike. Users reconnect, sessions reload memory, and agents call tools at nearly the same time.

Check standby quotas for:

- new Runtime session creation;
- active concurrent sessions;
- AgentCore data-plane requests;
- Memory record and event reads;
- Gateway tool calls;
- foundation-model throughput; and
- Browser or Code Interpreter sessions where used.

Load-test the standby at the expected reconnect rate, not only steady-state requests per second. Request quota increases before the incident.

## Test failback before launch

Failback is another migration, not a return to normal by default. The recovered primary must receive everything accepted by standby, including memory, files, task state, and business actions.

A useful readiness sequence includes:

- dark launch with canaries in both Regions;
- synthetic memory creates, updates, deletes, and conversations;
- standby quota and reconnect stress;
- a controlled regional fault and full promotion drill;
- operation on standby long enough to create state;
- deliberate conflict handling; and
- failback with no duplicate tool effects.

Stop a drill if latency, errors, replication lag, or continuity exceed the documented thresholds. Record actual RTO and RPO rather than assuming the design meets them.

## Recovery checklist

- [ ] Both Regions run the same immutable agent artifact.
- [ ] Region-specific IDs, keys, identities, and callback URLs are correct.
- [ ] Standby Gateway, policy, and every target work end to end.
- [ ] Canaries exercise a meaningful agent path each minute.
- [ ] Memory replication is idempotent and observable.
- [ ] Workflow state exists outside process memory.
- [ ] Side-effecting tools use idempotency keys.
- [ ] Standby quotas support the full reconnect burst.
- [ ] Promotion changes replication and routing in the correct order.
- [ ] Failback and conflict handling have been exercised.

## Official sources

- [Building custom disaster recovery for AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/disaster-recovery-resiliency.html)
- [Replicating AgentCore Memory across Regions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/disaster-recovery-memory.html)
- [Operating disaster recovery for AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/disaster-recovery-operate.html)
- [Validating AgentCore disaster recovery and failback](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/disaster-recovery-validate.html)
- [AWS disaster recovery strategies](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, regional availability, quotas, and recovery requirements before implementation.*
