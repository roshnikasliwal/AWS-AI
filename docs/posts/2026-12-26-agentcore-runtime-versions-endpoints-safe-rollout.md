---
date: 2026-12-26
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - AgentCore Runtime
  - Release Management
  - Strands Agents
  - Sessions
readtime: 7
---

# Architecture: releasing agents safely with AgentCore Runtime versions, endpoints, and platform V2

An agent is code plus a model plus tools, and a bad release can change all three at once. Amazon Bedrock AgentCore Runtime gives you immutable versions, named endpoints, and per-session microVMs, which are enough building blocks for a controlled rollout. This article covers how to combine them, and what the V2 platform version changes about deployment and cold starts.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-26. Confirm Region support, platform version behavior, limits, and pricing in the Amazon Bedrock AgentCore documentation before you commit to a design.

## The building blocks

According to the AgentCore Runtime documentation, these are the pieces that matter for releases:

- **Runtime.** A containerized application that hosts your agent or tool code. It has a unique identity and is versioned. You can write the agent with frameworks such as LangGraph, CrewAI, or Strands Agents, and deploy with the AgentCore CLI, the AgentCore SDK, or the AWS SDKs.
- **Version.** An immutable snapshot of the runtime configuration. Version 1 is created with the runtime. Each change to the container image, protocol settings, or network settings creates a new version.
- **Endpoint.** An addressable ARN that points at one version. The `DEFAULT` endpoint is created automatically and always moves to the newest version. You can create custom endpoints with `CreateAgentRuntimeEndpoint`, for example for dev, test, and prod, and update them without downtime.
- **Session.** An interaction context identified by a `runtimeSessionId`. Each session runs in its own microVM with isolated CPU, memory, and filesystem. A session can live up to 8 hours and ends after 15 minutes of inactivity.

The documentation notes that session state is ephemeral. Use AgentCore Memory when context must outlive a session, as described in the [agent memory post](2026-12-09-agent-memory-architecture.md).

## Reference architecture

```mermaid
flowchart TD
    CI["CI build and tests"] --> Image["Container image in Amazon ECR"]
    Image --> Update["Update runtime: new immutable version"]
    Update --> Default["DEFAULT endpoint follows newest version"]
    Default --> Eval["Run evaluation set against DEFAULT"]
    Eval --> Gate{"Passes quality bar?"}
    Gate -->|"No"| Fix["Fix and rebuild"]
    Gate -->|"Yes"| Stage["Point staging endpoint at new version"]
    Stage --> Prod["Point prod endpoint at new version"]
    Prod --> Watch["Observe traces, errors, cost"]
    Watch -->|"Regression"| Back["Point prod endpoint at previous version"]
```

## Design decisions

### Never let clients call DEFAULT in production

Because `DEFAULT` moves automatically, every update changes what it serves. Use it as the test target for the newest build. Give production callers a custom endpoint that you move on purpose. Rollback then becomes an endpoint update to the previous version number, not a rebuild.

### Treat configuration and image as one release unit

A version captures the full configuration, so the container image tag, protocol, and network mode travel together. Pin the image by an immutable tag or digest and record it with the version number in your release log. Pair this with [prompt versioning](2026-12-13-prompt-versioning-release-management.md) so a version can be traced to the prompt set it shipped with.

### Gate promotion on an evaluation run

Run your evaluation set against the `DEFAULT` endpoint before any custom endpoint moves. The [evaluation and regression pipeline](2026-12-11-agent-evaluation-regression-pipeline.md) describes the scoring and thresholds. Promote only when the new version meets the bar.

### Understand what an endpoint move does to live sessions

The documentation says a request resolves to the version that its endpoint references. It also says sessions preserve context within a microVM. Test, rather than assume, how an in-flight conversation behaves when you move the endpoint, and design the agent so that a restart of an execution environment is survivable. State that matters belongs in AgentCore Memory or your own datastore.

### Choose the platform version deliberately

Each runtime has a platform version, V1 or V2. New runtimes default to V2, except in AWS GovCloud (US-West), where V2 is not available. Per the documentation:

| Topic | V1 | V2 |
| --- | --- | --- |
| Start behavior | Pool of pre-warmed instances, best effort. Cold starts grow with image size when the pool is empty. | Starts from a snapshot of your prepared environment. Cold starts stay consistent regardless of concurrency or image size. |
| Container image size | Up to 2 GB | Up to 10 GB compressed |
| Create or update time | Seconds | Several minutes, because the snapshot is prepared |
| Billing | Not described here | Charges follow what the agent actively uses by default, with an optional committed baseline at a lower rate |
| Session pinning | Not available | On by default for microVMs. A session created with a user identity rejects requests from other users |
| CPU architecture | ARM64 | ARM64 by default, x86_64 optional in a subset of Regions |

The CPU architecture cannot be changed after creation. Build your image for the architecture you choose, for example `linux/amd64` for x86_64.

### Make your agent snapshot-friendly on V2

The snapshot is taken when your health check first passes, for example when `GET /ping` succeeds. If you configure a build warmup hook, it is taken after the hook's `memory` call instead. The documentation advises reporting healthy as soon as the server can accept requests and doing initialization in the warmup hook, so that the snapshot captures a fully initialized agent. If the health check does not pass in time, the create or update fails. Read the V2 optimization guide before you move a large agent, because restoring from a snapshot changes how you structure startup code.

### Poll for terminal status in your pipeline

Create and update calls return while the runtime is still `CREATING` or `UPDATING`. Calling update or delete in that window returns `ConflictException`. Have your pipeline poll `get_agent_runtime` until the status is `READY` or ends in `FAILED`, and allow several minutes on V2.

```python
import time

def wait_until_ready(client, agent_runtime_id):
    while True:
        status = client.get_agent_runtime(agentRuntimeId=agent_runtime_id)["status"]
        if status == "READY" or status.endswith("FAILED"):
            return status
        time.sleep(5)
```

## Failure cases to test

- The new version passes the health check but fails on the first real tool call.
- A production caller still targets `DEFAULT` and receives an untested build.
- An update is started while the previous one is still running and returns `ConflictException`.
- Initialization work runs before the health check and pushes a V2 build past its time limit.
- A large image works on V2 but is rejected when someone recreates the runtime on V1, where the limit is 2 GB.
- A rollback moves the endpoint, but a downstream tool contract changed and the old version now fails.
- An endpoint ends in `UPDATE_FAILED` and the pipeline treats it as success.

## Operations checklist

- Production traffic uses a custom endpoint, never `DEFAULT`.
- Every version is logged with its image digest, prompt version, and evaluation result.
- Promotion and rollback are both a single endpoint update in the pipeline.
- The pipeline waits for `READY` and fails on any `*_FAILED` status.
- Startup work runs in the warmup hook on V2, not before the health check.
- Rollback is rehearsed in staging, including a check of tool compatibility.
- Traces and cost are compared before and after each promotion, using the [AgentOps design](2026-12-06-agentops-observability-cost.md).

## Official sources

- [How AgentCore Runtime works](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-how-it-works.html)
- [AgentCore Runtime versions and endpoints](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agent-runtime-versioning.html)
- [Optimize your agent for AgentCore Runtime V2](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-v2-optimize.html)
- [Deploying Strands Agents to Amazon Bedrock AgentCore Runtime](https://strandsagents.com/latest/documentation/docs/user-guide/deploy/deploy_to_bedrock_agentcore/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
