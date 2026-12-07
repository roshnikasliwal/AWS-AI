---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - AgentOps
  - Observability
  - Evaluations
  - FinOps
readtime: 10
---

# Architecture: AgentOps observability, evaluation, and cost control

A conventional service can return HTTP 200 while an agent quietly chooses the wrong tool, loops through expensive model calls, or produces a fluent but incorrect result. AgentOps must join infrastructure health, behavioral quality, policy decisions, and cost at the level of one user task.

<!-- more -->

!!! info "Cost data has different purposes"
    AgentCore cost visibility provides operational estimates for investigation and alerting. Estimates are not invoices and may not include discounts. Use billing-grade sources for finance and chargeback reconciliation.

## Four questions for every task

An operational system should answer:

1. **Did the task complete?** Business outcome and deterministic checks.
2. **Was the result good?** Quality evaluators and human feedback.
3. **Was the path safe?** Identity, policy, tool, and guardrail decisions.
4. **Was the cost acceptable?** Total and marginal cost of the successful outcome.

A latency dashboard alone cannot answer any of these completely.

## Reference architecture

```mermaid
flowchart LR
    User["User task"] --> App["Application"] --> Runtime["AgentCore Runtime"]
    Runtime --> Model["Model calls"]
    Runtime --> Memory["Memory"]
    Runtime --> Gateway["Gateway and tools"]

    Runtime -. "OTEL spans" .-> Telemetry["CloudWatch / OTEL pipeline"]
    Model -. "tokens and latency" .-> Telemetry
    Memory -. "operations" .-> Telemetry
    Gateway -. "tool and policy decisions" .-> Telemetry

    Telemetry --> Trace["Task-level trace"]
    Trace --> Eval["Online evaluations"]
    Trace --> Cost["Estimated task cost"]
    Trace --> SLO["Outcome and latency SLOs"]

    Eval --> Alert["Alerts and release gates"]
    Cost --> Alert
    SLO --> Alert

    Billing["Cost Explorer and CUR"] --> Reconcile["Finance reconciliation"]
    Cost --> Reconcile
    Feedback["User and reviewer feedback"] --> Dataset["Evaluation dataset"]
    Trace --> Dataset
    Dataset --> Offline["Offline regression evaluation"]
    Offline --> Pipeline["Deployment promotion gate"]
```

## Define the unit of operation

Use a **task** as the primary unit, not an individual model invocation. One task may include planning, retrieval, several model calls, memory operations, tool retries, and evaluation.

Create a stable task identifier at ingress and propagate it through OpenTelemetry trace context. Associate:

- tenant and user pseudonymous identifiers;
- agent, prompt, tool, and model versions;
- session and runtime endpoint;
- model token counts and cache usage;
- memory reads and writes;
- tool arguments, results, retries, and policy decisions;
- evaluator scores and rule assertions;
- final business outcome; and
- cost estimate.

Do not put secrets, raw credentials, or unrestricted sensitive content in spans. Apply redaction before telemetry leaves the workload and set retention by data classification.

## Model the trace around decisions

A useful trace shows why the agent acted, not only that calls occurred. Recommended spans include:

1. request authentication and tenant resolution;
2. planning or supervisor decision;
3. retrieval and context assembly;
4. model inference with model and token attributes;
5. proposed tool call;
6. policy evaluation;
7. downstream tool execution;
8. memory operation;
9. final response generation; and
10. asynchronous quality evaluation.

Record bounded inputs such as tool name, argument schema validity, result status, and resource class. Store sensitive payloads separately or not at all.

For multi-agent systems, use span links for handoffs and preserve the original task identifier. A new trace for every specialist makes end-to-end failure and cost difficult to reconstruct.

## Combine deterministic and probabilistic evaluation

Use three evaluation layers:

| Layer | Examples | Where it runs |
| --- | --- | --- |
| **Deterministic** | Correct tool, denied forbidden action, valid citation, schema match | Tests, release pipeline, and production assertions |
| **Model-based** | Helpfulness, groundedness, relevance, task completion | Batch, on-demand, and sampled online evaluation |
| **Human** | High-risk review, user feedback, adjudication of evaluator disagreement | Review workflow and curated datasets |

AgentCore Evaluations supports built-in and custom evaluators over trace data. Treat model-based scores as signals with calibrated thresholds, not proof. Measure evaluator agreement against human-labeled examples and track drift when the judge model or rubric changes.

Release gates should include known success cases, known refusal cases, tool failures, adversarial inputs, and cost ceilings. Run the deployed endpoint so tests include real identity, policy, gateway, and model configuration.

## Build outcome-based SLOs

Separate infrastructure and behavior indicators:

### Infrastructure indicators

- request availability;
- first-token and end-to-end latency;
- Runtime errors and throttles;
- tool timeout and retry rates;
- memory and gateway errors; and
- telemetry delivery health.

### Behavioral indicators

- successful task completion;
- correct tool selection;
- grounded answer rate;
- policy-compliant action rate;
- user correction or abandonment rate; and
- evaluation score distribution.

A task can pass infrastructure SLOs and fail behavior SLOs. Alert differently: infrastructure failures often route to operations, while quality regressions may require prompt, model, retrieval, or evaluation owners.

## Attribute the full cost

Agent cost spans several primitives:

- model input, output, and cache tokens;
- Runtime CPU and memory;
- AgentCore Memory and Gateway;
- Browser and Code Interpreter;
- downstream APIs and data queries; and
- online evaluations.

AgentCore cost visibility can estimate cost by span, trace, session, and agent when supported telemetry is available. Use it to locate the action that caused a cost change and publish metrics for alarms.

For Amazon Bedrock inference, AWS documents three complementary attribution methods:

| Source | Best use | Main limitation |
| --- | --- | --- |
| IAM principal attribution in billing data | Chargeback and financial reporting | Delayed |
| Model invocation logs | Near-real-time investigation | Requires log configuration and queries |
| OTEL spans and metrics | Continuous operational alerting | Depends on instrumentation and sampling |

Give each agent Runtime a distinct IAM role. This improves least privilege, CloudTrail attribution, and billing separation at the same time.

## Alert on cost per successful outcome

Total daily spend can rise because the product succeeds and usage grows. More useful alarms include:

- cost per completed task;
- tokens per successful task;
- tool calls per task;
- retry cost as a percentage of total;
- evaluation cost per production task;
- cost by tenant, workflow, model, and agent version; and
- spend on tasks that ended in error or abandonment.

Pair absolute limits with anomaly detection. A prompt or tool-description change can increase context tokens on every request without triggering an immediate service error.

Use task budgets during execution. The orchestrator can switch to a smaller model, reduce exploration, ask the user to narrow the request, require approval, or stop when the remaining budget cannot support a useful result.

## Close the feedback loop

Turn production evidence into safer releases:

1. Sample traces by outcome, cost, evaluator disagreement, and risk rather than uniformly.
2. Remove or mask sensitive data before dataset creation.
3. Classify failures by model, prompt, retrieval, tool, policy, or dependency.
4. Add representative failures to a versioned regression dataset.
5. Run offline evaluation against the proposed release.
6. Deploy to a small endpoint or tenant cohort.
7. Compare quality, latency, safety, and cost before full promotion.

Keep evaluation datasets separate from live memory. A user correction may improve a future test case, but it should not automatically become global agent behavior without review.

## Avoid observability failure modes

- **High-cardinality metrics:** Keep tenant, session, and task IDs in traces or logs, not metric dimensions.
- **Trace sampling hides expensive failures:** Retain errors, policy denials, high-cost tasks, and evaluator failures at higher rates.
- **Payload logging leaks data:** Record metadata by default and gate payload access.
- **Evaluator drift looks like agent drift:** Version evaluator, rubric, and threshold with every score.
- **Estimated cost becomes an invoice:** Reconcile with Cost Explorer or Cost and Usage Report before chargeback.
- **Telemetry outage goes unnoticed:** Monitor the collector, delivery lag, dropped spans, and evaluator backlog.

## Dashboard by audience

| Audience | Primary view |
| --- | --- |
| Product owner | Task completion, user feedback, cost per outcome |
| Agent engineer | Trace paths, model/tool versions, evaluator failures |
| Operations | Availability, latency, errors, throttles, dependency health |
| Security | Identity, policy denials, unusual tool sequences, audit gaps |
| FinOps | Cost by agent, team, tenant, model, and successful outcome |
| Release reviewer | Regression comparison and residual-risk evidence |

A single dashboard for all audiences usually hides the decisions each group needs to make.

## Production checklist

- [ ] Every request has a stable task ID across agent and tool handoffs.
- [ ] Agent, prompt, model, tool, and evaluator versions are recorded.
- [ ] Sensitive telemetry is redacted before export.
- [ ] Deterministic and model-based evaluations cover success and refusal paths.
- [ ] Behavioral SLOs are separate from infrastructure SLOs.
- [ ] Cost includes inference and AgentCore primitives.
- [ ] Finance estimates reconcile with billing-grade data.
- [ ] Alerts identify the responsible agent, version, and tenant scope.
- [ ] High-cost and low-quality traces feed a reviewed regression dataset.
- [ ] Telemetry and evaluation pipeline health are monitored.

## Official sources

- [AgentOps with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/agentops-operationalize-agentic-ai-at-scale-with-amazon-bedrock-agentcore/)
- [AgentCore cost visibility overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/acv-about-agent-cost-visibility.html)
- [Monitor per-agent costs with CloudWatch](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-per-agent-cost.html)
- [Amazon Bedrock AgentCore Evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/evaluations.html)
- [Configure AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability-configure.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Verify current service behavior, estimate coverage, pricing, quotas, and regional support before implementation.*
