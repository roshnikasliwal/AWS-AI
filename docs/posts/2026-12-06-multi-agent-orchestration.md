---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - Multi-agent
  - Orchestration
  - AWS Step Functions
  - MCP
readtime: 10
---

# Architecture: multi-agent orchestration without an agent maze

Multi-agent systems are useful when specialists need different tools, data, permissions, or evaluation criteria. They are costly and fragile when several general-purpose agents simply pass prose to one another. This architecture keeps one supervisor accountable for the task while giving each specialist a narrow contract.

<!-- more -->

!!! note "Service direction"
    Amazon Bedrock Agents is now Amazon Bedrock Agents Classic and is in maintenance mode for existing users. New architectures should evaluate code-defined agents on Amazon Bedrock AgentCore or another maintained orchestration approach rather than assuming new access to Agents Classic.

## Start with the reason to split

Create a specialist only when at least one boundary is materially different:

- data or tenant access;
- permitted tools and side effects;
- model or latency requirement;
- prompt and domain vocabulary;
- evaluation rubric;
- ownership and release cadence; or
- scaling and failure profile.

Do not create separate agents only because the business has separate departments. A deterministic function or tool is usually better for fixed calculations and API calls.

## Reference architecture

```mermaid
flowchart TB
    User["Authenticated user"] --> API["Application API"]
    API --> Supervisor["Supervisor agent"]

    Supervisor --> Router{Route task}
    Router --> Research["Read-only research specialist"]
    Router --> Ops["Operations specialist"]
    Router --> Policy["Policy / compliance specialist"]
    Router --> Workflow["Deterministic workflow"]

    Research --> RGateway["Read-only Gateway"] --> Knowledge["Knowledge and search tools"]
    Ops --> OGateway["Operations Gateway"] --> Actions["Operational tools"]
    Policy --> PGateway["Policy Gateway"] --> Rules["Rules and evidence"]
    Workflow --> Step["Step Functions / application workflow"]

    Research --> Results["Typed result envelope"]
    Ops --> Results
    Policy --> Results
    Step --> Results
    Results --> Supervisor --> Response["Answer or approval request"]

    Supervisor -. traces .-> Observe["Task-level observability"]
    Research -. traces .-> Observe
    Ops -. traces .-> Observe
    Policy -. traces .-> Observe
```

## Give the supervisor a limited job

The supervisor should:

1. classify the request;
2. break it into bounded subtasks;
3. select specialists from an allow-list;
4. execute independent work in parallel where safe;
5. detect missing, conflicting, or low-confidence results;
6. request approval before consequential actions; and
7. synthesize a response with source attribution.

The supervisor should not inherit every specialist's credentials. It delegates a subtask; the specialist uses its own identity and Gateway. This prevents a compromised supervisor prompt from directly exercising the union of all permissions.

Set hard limits for delegation depth, specialist calls, elapsed time, tokens, and cost. A specialist must not recursively invoke the supervisor unless the protocol explicitly prevents loops.

## Define typed contracts

Free-form prose between agents makes failures difficult to detect. Use a versioned result envelope:

```json
{
  "contractVersion": "1.0",
  "taskId": "task-123",
  "specialist": "operations-readonly",
  "status": "complete",
  "result": {},
  "evidence": [],
  "confidence": 0.0,
  "requiresApproval": false,
  "warnings": []
}
```

Validate the schema before the supervisor consumes it. Treat specialist output as untrusted input because it may contain retrieved prompt injection. Keep source evidence separate from model-written explanations.

Contracts should distinguish:

- completed work;
- partial results;
- denied access;
- retryable dependency failures;
- unsupported requests; and
- approval-required actions.

A specialist returning a fluent apology should not look like a successful task.

## Use deterministic orchestration where the path is known

An agent should choose among uncertain paths. It should not replace a state machine for a known business process.

Use AWS Step Functions or application workflow code when you know the required order, retries, compensation, timeout, and approval points. A supervisor can select and start that workflow, but the workflow should own durable state and recovery.

| Problem | Better fit |
| --- | --- |
| Classify a request among several domains | Supervisor agent |
| Gather evidence from independent sources | Parallel specialists |
| Run a fixed onboarding sequence | Deterministic workflow |
| Transfer money after approval | Transaction service and workflow |
| Explain conflicting evidence | Supervisor with cited specialist outputs |
| Retry an idempotent API | Workflow retry policy, not model reasoning |

## Isolate tools by specialist

Give each specialist only the tools needed for its domain. AgentCore Gateway can present separate tool catalogs and apply policies before calls.

A read-only research specialist should not see mutation tools. An operations specialist may inspect production but require approval before changes. A compliance specialist should read policy evidence without acquiring application-administration permissions.

Each tool must authorize the effective user, tenant, specialist workload, action, and resource. Routing to a specialist is not authorization.

## Parallelize carefully

Parallel execution reduces latency when subtasks are independent. It creates races when specialists modify shared state or rely on one another's results.

Safe parallel examples:

- search logs and metrics for the same incident;
- retrieve policy and product evidence;
- compare independent recommendations; and
- evaluate one proposed answer against several rubrics.

Sequential or workflow-managed examples:

- reserve inventory before payment;
- diagnose before remediation;
- acquire approval before action; and
- update a record after checking its version.

The supervisor should declare dependencies in its plan. Reject plans with cycles or unbounded fan-out.

## Resolve disagreement explicitly

Specialists can return contradictory evidence. Do not ask the supervisor to silently average it.

Use a resolution policy:

1. prefer authoritative sources identified by the data catalog;
2. compare timestamps and freshness objectives;
3. distinguish facts from recommendations;
4. request a targeted follow-up from one specialist;
5. route high-risk conflicts to a human; and
6. show unresolved disagreement in the final response.

A separate judge agent can help, but it adds another probabilistic decision and cost. Use deterministic source precedence whenever possible.

## Preserve end-to-end identity and traces

One user task should remain traceable across every handoff. Propagate:

- task and parent span identifiers;
- authenticated user and tenant context;
- supervisor and specialist versions;
- contract version;
- model, tool, and policy decisions;
- token and cost estimates; and
- business outcome.

Use span links for parallel specialists and record why each was selected. Evaluate both specialist quality and supervisor routing quality. A correct specialist cannot help if the supervisor never calls it.

## Test the collaboration graph

Include:

- requests that need one specialist;
- requests that require parallel specialists;
- ambiguous routing cases;
- overlapping specialist descriptions;
- unavailable and slow specialists;
- malicious text in specialist evidence;
- conflicting results;
- unauthorized action attempts;
- delegation loops and fan-out limits; and
- cost and latency ceilings.

Track routing precision, task completion, unnecessary specialist calls, handoff failures, tool denials, cost per task, and human escalation rate.

## Production checklist

- [ ] Every specialist has a distinct purpose and owner.
- [ ] Specialist responsibilities do not overlap unnecessarily.
- [ ] Handoffs use validated, versioned schemas.
- [ ] The supervisor does not hold specialist credentials.
- [ ] Known workflows use durable deterministic orchestration.
- [ ] Delegation depth, fan-out, time, tokens, and cost are bounded.
- [ ] Side effects require policy and, where needed, approval.
- [ ] Conflicting evidence follows a documented resolution policy.
- [ ] One trace connects the user request to every specialist and tool.
- [ ] Evaluation covers routing, specialists, synthesis, and end outcome.

## Official sources

- [Build multi-agent SRE assistants with AgentCore](https://aws.amazon.com/blogs/machine-learning/build-multi-agent-site-reliability-engineering-assistants-with-amazon-bedrock-agentcore/)
- [Multi-agent collaboration in Amazon Bedrock Agents Classic](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-multi-agent-collaboration.html)
- [Building an Agentic AI Platform on AgentCore](https://aws.amazon.com/blogs/machine-learning/building-an-agentic-ai-platform-on-amazon-bedrock-agentcore/)
- [AWS Step Functions documentation](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [AgentCore Gateway documentation](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service status, limits, security boundaries, and regional support before implementation.*
