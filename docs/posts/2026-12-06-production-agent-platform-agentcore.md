---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - AI agents
  - Platform engineering
  - Multi-account
readtime: 10
---

# Architecture: a production agent platform on Amazon Bedrock AgentCore

A successful agent proof of concept proves that a model can call a tool. A production platform must also isolate teams, control model and tool access, evaluate releases, attribute cost, and recover from failures. This reference architecture separates those responsibilities instead of rebuilding them inside every agent.

<!-- more -->

!!! info "Architecture status"
    This is an independent reference design, not an AWS service blueprint. Confirm the availability of every AgentCore capability in your target AWS Region. Information was checked on December 6, 2026.

## The design goal

Use a **federated platform model**:

- a platform team owns approved models, tools, templates, policies, and release contracts;
- product teams own their agent behavior, prompts, data, evaluations, and service objectives; and
- each product runs in an isolated workstream cell that can deploy and fail independently.

A single shared agent account is simpler initially, but it concentrates permissions and makes cost, quotas, rollback, and incident ownership harder to separate. A cell per product, regulated boundary, or environment costs more to operate but keeps the blast radius explicit.

## Reference architecture

```mermaid
flowchart TB
    subgraph Org["AWS organization"]
        subgraph Platform["Agent platform account"]
            Catalog["Versioned agent templates"]
            Registry["Approved model and tool catalog"]
            Guardrails["Guardrails and policy baselines"]
            Pipeline["Platform release pipeline"]
        end

        subgraph Cell["Product workstream account"]
            App["Application / API"]
            Runtime["AgentCore Runtime"]
            Memory["AgentCore Memory"]
            Gateway["AgentCore Gateway"]
            Eval["Evaluation pipeline"]
            Tools["Product tools and data"]
        end

        subgraph Ops["Security and operations accounts"]
            Logs["CloudTrail and retained logs"]
            Observe["CloudWatch fleet observability"]
            Cost["Budgets and cost allocation"]
        end
    end

    User["Authenticated user"] --> App --> Runtime
    Runtime <--> Memory
    Runtime --> Gateway --> Tools
    Runtime --> Model["Approved foundation model"]
    Catalog --> Eval
    Registry --> Gateway
    Guardrails --> Runtime
    Pipeline --> Eval --> Runtime
    Runtime -. telemetry .-> Observe
    Gateway -. audit .-> Logs
    Cell -. allocation tags .-> Cost
```

## Separate the control plane from execution

The **platform control plane** should publish versioned interfaces rather than handle every deployment ticket. Its responsibilities include:

- approved agent templates and base container images;
- model, Region, guardrail, and quota admission;
- an inventory of approved tool targets and owners;
- baseline identity and authorization policies;
- release evidence requirements; and
- fleet-level telemetry and cost standards.

The **workstream cell** contains the resources whose lifecycle belongs to one product team:

- AgentCore Runtime and its execution role;
- actor-scoped AgentCore Memory;
- AgentCore Gateway and only the team's approved targets;
- product tools, data stores, encryption keys, alarms, and budgets; and
- evaluation cases tied to the product's business outcomes.

This split lets the platform team change a standard deliberately while product teams release agent behavior independently inside that standard.

## Choose Runtime or the managed harness deliberately

AWS documents two execution choices:

| Choose | When it fits | Main trade-off |
| --- | --- | --- |
| **AgentCore harness** | A conventional agent loop can be declared through model, instructions, tools, memory, and limits | Less code and faster changes, but less control over orchestration patterns |
| **AgentCore Runtime** | You need a particular framework, graph, workflow, lifecycle hook, or bidirectional stream | Full control, but your team owns the orchestration code and integrations |

Runtime supplies hosting concerns such as isolation, scaling, sessions, authentication gating, and observability plumbing. It does not replace the agent loop. The harness runs a managed loop inside Runtime and exposes common capabilities through configuration.

Do not choose Runtime only because it appears more flexible. Choose it when a tested requirement needs that flexibility. Every custom loop adds failure handling, context management, retries, and instrumentation that the product team must maintain.

## Keep model access and tool access distinct

Model inference and tool execution have different risks:

- **Model access** needs model and Region allow-lists, token and rate limits, guardrails, and cost attribution.
- **Tool access** needs caller identity, target allow-lists, parameter-aware authorization, credentials, and auditable business actions.

Treat them as separate paths even if one gateway product can front both. A request allowed to use a model should not automatically gain permission to issue a refund, query payroll, or mutate infrastructure.

AgentCore Gateway can present approved tools to an agent and connect policy enforcement to tool calls. Give each target a narrowly scoped execution role. Avoid a gateway-wide role that accumulates all downstream permissions.

## Make evaluation a release gate

A unit test of agent code cannot prove the behavior of the deployed system. The promotion pipeline should invoke the deployed nonproduction endpoint and collect evidence for:

1. task success against representative cases;
2. tool selection and argument correctness;
3. expected refusals and denied tools;
4. cross-account and cross-tenant isolation;
5. latency, model usage, and cost per successful task;
6. behavior during dependency failure and throttling; and
7. rollback to the previous runtime version.

AgentCore Evaluations can score traces with built-in or custom evaluators. Pair probabilistic quality scores with deterministic assertions. For example, an LLM judge can assess answer helpfulness, while a direct assertion verifies that an unapproved tool call was denied.

The strongest boundary tests have an **authorized call and an adversarial twin**. Test that the approved model works, then test that another model fails. Test that a product tool works, then invoke a tool outside the cell's subscription and require denial.

## Design observability around a task

Infrastructure metrics alone cannot answer whether an agent is useful. Correlate one user task across:

- application request and authenticated actor;
- runtime session and agent version;
- model calls and token usage;
- memory reads and writes;
- gateway decisions and tool calls;
- policy decisions;
- evaluator results; and
- estimated cost.

Use a shared task or correlation identifier in traces and structured logs. Product teams need detailed traces for diagnosis. Central operations teams usually need aggregated health, quota, cost, and policy signals without write access to product resources.

## Reliability boundaries

Plan recovery at the cell level before planning a global active-active platform:

- make runtime versions immutable and keep a known-good endpoint;
- define whether memory is disposable, reconstructable, or business-critical;
- set timeouts and bounded retries separately for models and tools;
- use idempotency keys for tools with side effects;
- stop retry storms when a dependency is throttled;
- test cancellation while tools are running; and
- document regional dependencies for Runtime, Memory, Gateway, identity, policy, and observability.

For disaster recovery, restore the smallest useful service first. A stateless agent with read-only tools may recover without conversational memory. An agent managing a long-running business process might require durable workflow state outside agent memory.

## Suggested ownership model

| Concern | Platform team | Product team |
| --- | --- | --- |
| Approved models and Regions | Owns policy | Selects from approved set |
| Agent template and base image | Publishes versions | Pins and upgrades |
| Prompts and orchestration | Sets boundaries | Owns behavior |
| Tool registry | Governs metadata and admission | Owns tool implementation |
| Evaluation framework | Defines required evidence | Owns cases and thresholds |
| Fleet observability | Owns aggregation | Owns product diagnosis |
| Cost standards | Defines tags and budgets | Owns spend and optimization |
| Incident response | Handles platform failures | Handles agent and product failures |

## Adoption sequence

1. Build one nonproduction workstream cell with one model and two low-risk tools.
2. Prove identity, an allowed tool call, and a denied tool call.
3. Add trace correlation and cost allocation before adding more teams.
4. Gate promotion on deployed-runtime evaluations and rollback evidence.
5. Run a failure exercise for model throttling, tool timeout, and memory unavailability.
6. Automate cell creation from the same versioned baseline.
7. Add a second team only after the first cell can be retired without residual resources.

## Official sources

- [Building an Agentic AI Platform on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/)
- [AgentCore harness vs. Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-vs-runtime.html)
- [Amazon Bedrock AgentCore Evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)
- [Resource-based policies for AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html)
- [AgentCore disaster recovery guidance](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/disaster-recovery-resiliency.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate service status, quotas, pricing, and regional support before implementation.*
