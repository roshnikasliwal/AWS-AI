---
date: 2027-01-01
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - AgentCore Policy
  - AgentCore Gateway
  - Cedar
  - Agent Security
readtime: 8
---

# Architecture: deterministic tool authorization with Policy in Amazon Bedrock AgentCore

A prompt that says "never refund more than $500" is a request to the model, not a control. The model can misread it, forget it, or be talked out of it. Policy in Amazon Bedrock AgentCore moves that rule out of the prompt and the agent code and into an engine that checks every tool call at the AgentCore Gateway. This article covers how the pieces fit together, how to write and roll out policies safely, and which settings to review before production.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2027-01-01. Policy in AgentCore is a newer capability, so supported Regions, policy language features, quotas, and pricing can change. Confirm them in the current documentation before you commit to a design.

## What the service provides

According to the documentation, you create a policy engine, store policies in it, and associate it with one or more AgentCore Gateways. The Gateway intercepts agent traffic and evaluates each request against the policies before it allows access to a tool. Because the check runs at the Gateway boundary, it does not depend on how the agent is built.

Key points from the documentation:

- Policies use Cedar, the open-source authorization language. Policy in AgentCore also supports Dogwood, an open-source language that is compatible with Cedar, and the documentation recommends writing Dogwood so a rule can later gain session or guardrail conditions without migration.
- Evaluation is deny by default. A request is allowed only when at least one permit policy applies and no forbid policy applies. Forbid wins over permit.
- The principal is either an `AgentCore::OAuthUser`, built from the JWT `sub` claim with claims available as tags, or an `AgentCore::IamEntity` for callers that use IAM authorization.
- Policies can be written in natural language. The service generates candidate policies, validates them against the tool schema, and uses automated reasoning to flag policies that are overly permissive, overly restrictive, or can never be satisfied.
- Decisions are logged, and the service integrates with CloudWatch metrics and logs for auditing.

## Reference architecture

```mermaid
flowchart TD
    User["User or calling app"] --> IdP["Identity provider (OAuth) or IAM"]
    IdP --> Agent["Agent on AgentCore Runtime or elsewhere"]
    Agent -->|"Tool call with session ID header"| GW["AgentCore Gateway"]
    GW --> Engine["Policy engine"]
    Authoring["Author: Cedar, Dogwood, or natural language"] --> Validate["Schema checks and automated reasoning"]
    Validate --> Engine
    Guard["Guardrail check (optional)"] -.-> Engine
    Engine -->|"Permit"| Target["Gateway target: Lambda, OpenAPI, Smithy"]
    Engine -->|"Deny"| Deny["Denied tool call"]
    Engine --> Logs["CloudWatch metrics and logs"]
```

## Design decisions

### Keep authorization out of the agent

Agent code and prompts are the parts an attacker can influence through injected text. The Gateway check is not. The documentation states that moving security controls outside agent code reduces the risk of bypass through agent manipulation. Treat the prompt as guidance for behavior and the policy engine as the source of truth for what is allowed.

This complements the identity design in the [delegated access article](2026-12-12-agent-identity-delegated-access.md) and the [zero-trust tool design](2026-12-06-zero-trust-agent-tools.md), which put authentication and network controls in front of the same Gateway.

### Write policies around who, what, and when

The documentation frames every policy as three elements: who can act, which tool or operation, and under what conditions. A refund rule from the documentation's natural language example shows the shape:

```cedar
permit(
  principal is AgentCore::OAuthUser,
  action == AgentCore::Action::"RefundTool___process_refund",
  resource == AgentCore::Gateway::"arn:aws:bedrock-agentcore:us-west-2:123456789012:gateway/refund-gateway"
)
when {
  principal.hasTag("username") &&
  principal.getTag("username") == "refund-agent" &&
  context.input.amount < 500
};
```

Tool names in actions are the target name and tool name joined by three underscores. The condition reads the tool's input parameters through `context.input`, so rules can depend on the arguments the agent chose, not only on which tool it called.

Use forbid policies for rules that must never be overridden, such as compliance limits or an emergency shutdown. A broad permit written later by someone else cannot undo a forbid.

### Use temporal conditions for rules that span calls

A stateless policy sees one request. Some rules need history: an approval must come before a payment, an action can run only a few times, or a running total must stay under a budget. The documentation describes temporal policies for this. They are written in Dogwood and evaluated against a policy session, a group of related Gateway calls under one session ID.

Points to design for:

- You generate the session ID and send it in the `x-amzn-bedrock-agentcore-policy-session-id` header on every request, starting with the first. The Gateway does not create one for you.
- If the engine contains a temporal policy, requests without a session ID fail with a validation error.
- Temporal operators include `formerly within`, `since within`, and the aggregations `count` and `sum` over matching events in a time window.

The documentation's example permits a payment disbursement only when an approval for the same claim arrived within the previous hour. This pairs naturally with the approval flow in the [human-in-the-loop design](2026-12-10-human-in-the-loop-agent-approvals.md): the approval becomes an event the policy can check instead of a flag the agent code must remember.

### Add guardrail signals where content matters

Policies can also condition on a guardrail result. The documentation lists three guardrail types: content filters, prompt attack detection, and sensitive information detection. Each returns a confidence score or detections, and the policy decides whether to permit, forbid, or suppress a response based on a threshold. Guardrails can be backed by Amazon Bedrock Guardrails or by a registered third-party provider. Regional availability differs by guardrail kind, so check the table in the documentation. The gateway execution role needs the `bedrock:InvokeGuardrailChecks` permission for this. For the guardrail service itself, see the [layered safety design](2026-12-07-bedrock-guardrails-layered-safety.md).

### Roll out in LOG_ONLY first

The policy engine attached to a Gateway has two enforcement modes. In `LOG_ONLY`, policies are evaluated and the result is logged, but every tool call succeeds. In `ENFORCE`, decisions are applied. Attach a new or changed policy set in `LOG_ONLY`, read the would-be denials in the logs against real traffic, then switch to `ENFORCE`.

Note the security consequence stated in the documentation: anyone with `bedrock-agentcore:UpdateGateway` can change the mode to `LOG_ONLY` or remove the policy engine configuration, and no separate key protects that field. Grant this permission only to trusted administrators.

### Validate before you attach

Schema checks always run to confirm that a policy matches the Cedar schema generated for your Gateway. Semantic validation with automated reasoning can be controlled with the `validationMode` parameter. Generated natural language policies deserve a human read even after validation, because the documentation notes that natural language is flexible but security rules must be precise. Keep approved policies in source control and deploy them through the same review path as application code.

### Set up the two IAM roles

The documentation separates two roles. The gateway execution role is assumed by the Gateway at runtime and needs `bedrock-agentcore:AuthorizeAction`, `bedrock-agentcore:PartiallyAuthorizeActions`, and `bedrock-agentcore:GetPolicyEngine`. Without them, attaching an engine fails with an internal server error and all tool calls are denied. A separate resource management role is for administrators who create and manage Gateways and policy engines. Scope both to specific policy engine and Gateway ARNs instead of wildcards.

## Failure cases to test

- A tool call with no matching permit is denied, including tools added to the Gateway later.
- A forbid policy overrides a broader permit for the same tool.
- A call with an amount just above and just below a numeric limit behaves as expected.
- Requests to an engine with temporal policies omit the session ID and fail with a validation error.
- A second session does not see events from the first session.
- The execution role is missing a policy permission, and tool calls are denied.
- An engine left in `LOG_ONLY` in production, so forbid policies do not block anything.
- A user without the required claim or scope in the JWT is denied.
- A natural language policy is broader than the author intended.

## Operations checklist

- Every tool the agent can reach goes through a Gateway with a policy engine attached.
- Policies are written in Dogwood or Cedar, reviewed, and stored in source control.
- Forbid policies cover rules that must never be overridden.
- Session IDs are generated per conversation or workflow and sent on every call.
- New policies run in `LOG_ONLY` and are promoted after the logs are reviewed.
- Enforcement mode shows `ENFORCE` in production, and an alarm covers changes to it.
- `UpdateGateway` is limited to trusted principals.
- Gateway execution and resource management roles are scoped to named resources.
- Policy decisions feed CloudWatch dashboards and audit reviews.
- Policy tests run in the [evaluation pipeline](2026-12-11-agent-evaluation-regression-pipeline.md) with allowed and denied cases.

## Official sources

- [Policy in Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html)
- [Core concepts](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-core-concepts.html)
- [Temporal policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-temporal.html)
- [Guardrails in policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-guardrails-in-policies.html)
- [Writing policies in natural language](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-natural-language.html)
- [Validate and test policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-validate-policies.html)
- [Policy enforcement modes](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-enforcement-modes.html)
- [AgentCore Gateway and Policy IAM permissions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-permissions.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
