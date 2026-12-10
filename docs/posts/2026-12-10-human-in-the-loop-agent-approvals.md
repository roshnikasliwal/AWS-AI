---
date: 2026-12-10
categories:
  - Architecture
tags:
  - Agentic AI
  - Amazon Bedrock AgentCore
  - Human in the Loop
  - AWS Step Functions
  - GenAI
readtime: 8
---

# Architecture: human-in-the-loop approvals for AI agent actions on AWS

Agents that can only read data are low risk. Agents that issue refunds, change infrastructure, or send email need a control point where a person can approve, edit, or reject the action. This article describes an approval design that pauses the agent, records the decision, and resumes the workflow safely.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock, Amazon Bedrock AgentCore, AWS Step Functions, and Amazon SNS documentation for supported features, quotas, Regional availability, and pricing before you commit to a design.

## When to require approval

| Action risk | Example | Control |
| --- | --- | --- |
| Read-only | Search a knowledge base | No approval, log the call |
| Reversible write | Create a draft ticket | Automatic, with audit log |
| Costly or external | Send customer email, issue refund over a limit | Human approval |
| Irreversible or privileged | Delete data, change IAM policy | Approval from a named role, plus a second reviewer |

Decide the risk tier of each tool when you register it, not at runtime. A model should not decide whether its own action needs approval.

## Reference architecture

```mermaid
flowchart LR
    User["User"] --> Agent["Agent runtime"]
    Agent --> Model["Foundation model on Amazon Bedrock"]
    Model --> Proposal["Proposed tool call"]
    Proposal --> Policy["Policy check by risk tier"]
    Policy -->|Low risk| Tool["Tool execution"]
    Policy -->|High risk| Workflow["Approval workflow"]
    Workflow --> Notify["Notify reviewer"]
    Notify --> Reviewer["Human reviewer"]
    Reviewer --> Decision["Approve, edit, or reject"]
    Decision --> Workflow
    Workflow -->|Approved| Tool
    Workflow -->|Rejected| Agent
    Tool --> Audit["Audit log"]
    Decision --> Audit
```

## Design decisions

### Pause with a durable workflow

Do not hold a model session open while waiting for a person. Store the proposed action and agent state, then use a workflow service such as AWS Step Functions with a task token to wait for a decision. The wait can last minutes or days without consuming compute.

### Show the reviewer exact parameters

Present the tool name, the exact arguments, the user request that led to it, and the agent's stated reason. Reviewers who see only a summary approve actions they do not understand. Let reviewers edit arguments, and validate the edited values again before execution.

### Bind the approval to the action

Tie each approval to a hash of the tool name and arguments. If the arguments change after approval, the approval is void. This prevents a model or a later step from swapping the payload.

### Authenticate reviewers independently

The reviewer signs in through your identity provider, not through the agent's session. Check that the reviewer holds the required role, and that the requester cannot approve their own request.

### Handle timeouts and rejection

Set an expiry on every request. On timeout or rejection, return a clear result to the agent so it can tell the user what happened and offer another path. Do not retry a rejected action automatically.

### Measure approval fatigue

If reviewers approve nearly everything within seconds, the control is not working. Tune risk tiers so that approvals are rare enough to get real attention.

## Metrics to track

- Approval requests per day by tool and risk tier
- Median time to decision and timeout rate
- Rejection and edit rate
- Share of actions that ran without approval, by tier
- Incidents traced to an approved action

## Security and operations checklist

- Execute approved actions with a least-privilege AWS IAM role scoped to the tool.
- Store approval records in an append-only, encrypted store.
- Block self-approval and require separate reviewers for the highest tier.
- Redact secrets and personal data in reviewer notifications.
- Test that edited arguments are re-validated before execution.
- Alert on actions that bypass the policy check.

## Official sources

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [AWS Step Functions documentation](https://docs.aws.amazon.com/step-functions/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
