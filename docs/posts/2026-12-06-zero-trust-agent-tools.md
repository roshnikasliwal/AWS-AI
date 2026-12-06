---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - AWS WAF
  - AWS IAM
  - Security
  - MCP
readtime: 11
---

# Architecture: zero-trust tool access for AI agents on AWS

An agent can receive a harmless user request, retrieve hostile instructions from a tool, and then call another tool with real authority. Securing that path requires controls at ingress, identity, policy, credentials, execution, and audit. No single guardrail can cover all of those boundaries.

<!-- more -->

!!! warning "Preview capability"
    AWS IAM agent and workload identity was announced in preview. Use it only where your organization's preview policy permits. Existing IAM roles, short-lived credentials, OAuth, and AgentCore Identity remain valid building blocks for a production design.

## Threat model

This architecture assumes an attacker may try to:

- place direct or indirect prompt injection in requests, documents, or tool results;
- make the agent select a tool the user cannot call directly;
- alter tool parameters after an approval;
- reuse a credential outside its intended audience;
- cross tenant or account boundaries;
- exfiltrate sensitive data in a response; or
- exhaust guardrail quotas so unassessed traffic passes through.

The model and agent loop are not trusted authorization components. They may recommend an action, but infrastructure must decide whether the action is permitted.

## Reference architecture

```mermaid
flowchart LR
    User["User with OAuth token"] --> Edge["CloudFront, ALB, or API Gateway"]
    Edge --> WAF["AWS WAF AI Security"]
    WAF --> App["Application authorization"]
    App --> Runtime["AgentCore Runtime"]

    Runtime --> Model["Foundation model with Guardrails"]
    Runtime --> Gateway["AgentCore Gateway"]
    Gateway --> Policy["Deterministic policy engine"]
    Policy --> Approved{Approved?}
    Approved -->|No| Deny["Deny and record decision"]
    Approved -->|Yes| Role["Tool-specific short-lived credentials"]
    Role --> ToolA["Internal API"]
    Role --> ToolB["SaaS API"]
    Role --> ToolC["AWS service"]

    Identity["Workload and user identity context"] --> App
    Identity --> Gateway
    WAF -. labels .-> Observe["CloudWatch"]
    Runtime -. traces .-> Observe
    Gateway -. decisions .-> Observe
    ToolC -. API activity .-> Trail["CloudTrail"]
```

## Layer 1: inspect agent protocols at ingress

AWS WAF AI Security can recognize selected LLM, Model Context Protocol (MCP), and Agent2Agent (A2A) traffic on CloudFront, Application Load Balancers, and API Gateway REST APIs. It checks recognized MCP and A2A messages for protocol compliance and can send supported message content to Amazon Bedrock Guardrails for prompt-attack, harmful-content, and sensitive-information assessment.

Important limits affect the design:

- only supported protocol versions and operations are assessed;
- body inspection limits can omit later content in a long conversation;
- CloudFront assessment may occur in more than one supported Region;
- Guardrails assessment is probabilistic; and
- failed Bedrock assessment calls pass by default with a `guardrails:call_failed` label.

For a sensitive endpoint, decide explicitly whether assessment failure should block. AWS documents that you can override `Guardrails_CallFailed` to Block. Test this against quota exhaustion and dependency failure before enabling it. A fail-closed choice improves control but can reduce availability.

Start new WAF rules in **Count** mode, verify protocol recognition labels and false positives on representative traffic, and then enforce. Scope the managed rule group to agent paths so unrelated requests do not add cost or noise.

## Layer 2: preserve user and workload identity

Use two identities rather than one broad service role:

- **user identity** answers who requested the action and what that person may do;
- **workload identity** answers which deployed agent and version made the call.

Propagate the user's authorization context to downstream services. Do not let agent code convert every request into the same privileged identity. The downstream service should enforce the effective user or tenant scope even when the agent chooses the tool dynamically.

AWS IAM agent and workload identity, currently in preview, can assign an attested SPIFFE-based identity to AgentCore Runtime, AgentCore Gateway, or Amazon EKS workloads. AWS STS can place that identity into an IAM role session for AWS calls or issue short-lived JWT or X.509 credentials for compatible external services. CloudTrail can record the workload identifier with the role activity.

If you adopt the preview, match both the workload subject and issuer in resource policies. An identifier is unique only inside its provider. Keep the user identity in a separate verified claim or authorization context; workload attestation does not prove which user initiated a task.

## Layer 3: enforce tool policy outside the agent

Policy in AgentCore can intercept MCP tool calls through AgentCore Gateway and evaluate deterministic rules before tool access. AWS documents Cedar policies, parameter-aware conditions, session-aware temporal rules, and guardrail signals.

Useful policies include:

- allow a support agent to read cases only for the caller's tenant;
- require approval before a refund tool runs;
- cap cumulative refund value during one session;
- deny a production mutation when the runtime is from a development account;
- permit a tool only when the workload identity and user scope both match; and
- block a second irreversible action after the first succeeds.

Run new policy in log-only mode first, compare decisions with expected behavior, and then activate enforcement. Include explicit deny cases in deployment gates. Natural-language policy generation can help create a candidate policy, but review the generated Cedar and test the effective behavior.

!!! note "Gateway scope"
    AWS documentation says AgentCore policy evaluation through Gateway applies to MCP tools. Do not assume the same policy automatically governs MCP prompts, resources, model calls, direct service calls, or tools that bypass the gateway.

## Layer 4: isolate credentials by tool

A gateway authenticating the agent does not make every downstream credential safe. Each tool target should have:

- a distinct execution role or OAuth client;
- the smallest action and resource scope;
- short credential lifetime;
- an audience restricted to the target;
- tenant context that the target verifies;
- no permission to mint broader credentials; and
- rotation and revocation independent of other tools.

Keep credentials in a managed identity or secrets service and inject them only when the permitted call is made. Never place downstream secrets in prompts, model context, memory, or tool descriptions.

For side-effecting calls, bind approval to an immutable action summary or hash containing the tool, target resource, amount, tenant, and relevant parameters. Re-check that binding immediately before execution so the agent cannot obtain approval for one action and submit another.

## Layer 5: secure tools as independent applications

A tool must validate every request even when Gateway already checked it. Defense in depth should include:

- schema and range validation;
- tenant and resource ownership checks;
- idempotency for retries;
- optimistic concurrency for updates;
- rate and amount limits;
- a transaction log with before and after state;
- safe error messages that do not leak protected data; and
- separate read and write endpoints where practical.

Treat tool results as untrusted input. A document search, website, ticket, or SaaS response can carry indirect prompt injection. Limit the fields returned to the agent and assess tool responses where the selected protocol and service support it.

## Layer 6: correlate the complete decision path

One security record should connect:

1. authenticated user and tenant;
2. edge request and WAF labels;
3. runtime, agent version, and workload identity;
4. model and guardrail decisions;
5. selected tool and proposed arguments;
6. policy result and matched rule;
7. credential audience and target;
8. downstream API result; and
9. user-visible response.

Use CloudWatch for metrics, labels, and traces, and CloudTrail for supported AWS API activity. Store high-value policy and business-action evidence in a retention-controlled audit destination the agent cannot modify.

Alert on patterns such as repeated denied tools, cross-tenant attempts, Guardrails call failures, unsupported protocol versions, unusual tool sequences, and a sudden change in actions per session.

## Failure-mode decisions

| Failure | Safer default for high-impact tools |
| --- | --- |
| User context missing or invalid | Deny |
| Workload identity cannot be attested | Deny |
| Policy engine unavailable | Deny side effects; optionally allow low-risk reads |
| Guardrails assessment unavailable | Block or route to manual review based on risk |
| Tool timeout after request submission | Check idempotency record before retrying |
| Approval expired or parameters changed | Require a new approval |
| Trace export unavailable | Buffer within limits or stop high-impact actions |

Availability and security can conflict. Make each choice by tool risk rather than setting one global fail-open policy.

## Verification plan

Before production, test:

- direct prompt injection in user input;
- indirect injection returned by every read tool;
- oversized bodies that cross WAF inspection limits;
- unsupported MCP and A2A protocol versions;
- Guardrails throttling and failed assessment calls;
- valid user with the wrong tenant;
- valid workload with a forged or missing user context;
- tool arguments changed after approval;
- retries after an ambiguous timeout; and
- attempts to call the tool directly without Gateway.

A system passes only when both the permitted path succeeds and the matching unauthorized path fails for the intended reason.

## Official sources

- [AWS WAF AI Security documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-ai-security.html)
- [Policy in Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html)
- [Test an AgentCore policy in log-only mode](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-test-a-policy.html)
- [Propagate user authorization context with AgentCore](https://aws.amazon.com/blogs/security/propagate-user-authorization-context-in-ai-agents-with-amazon-bedrock-agentcore/)
- [AWS IAM agent and workload identity preview](https://aws.amazon.com/blogs/security/aws-iam-now-gives-each-ai-agent-and-workload-its-own-identity-preview/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and protocol support before implementation.*
