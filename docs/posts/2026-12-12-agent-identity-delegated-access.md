---
date: 2026-12-12
categories:
  - Architecture
tags:
  - Agentic AI
  - Amazon Bedrock AgentCore
  - Identity
  - OAuth
  - Security
readtime: 8
---

# Architecture: agent identity and delegated access to user data on AWS

An agent that reads a user's calendar, files, or tickets needs to act with that user's permissions and no more. Sharing one service account across all users turns every prompt injection into a data breach. This article describes a pattern where the agent has its own identity and receives short-lived, user-scoped tokens for each downstream call.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock AgentCore Identity, Amazon Cognito, and AWS IAM documentation for supported identity providers, OAuth flows, quotas, Regional availability, and pricing before you commit to a design.

## Three identities to keep apart

| Identity | Who it represents | Typical credential |
| --- | --- | --- |
| User | The person making the request | Token from your identity provider |
| Agent | The workload that runs the agent | IAM role or workload identity |
| Downstream service | The SaaS or internal API being called | OAuth access token scoped to the user |

Most incidents come from collapsing these into one. The agent should prove who it is, show on whose behalf it acts, and receive only the scopes that the task needs.

## Reference architecture

```mermaid
flowchart LR
    User["User"] --> IdP["Identity provider"]
    IdP -->|User token| App["Application front end"]
    App --> Runtime["Agent runtime"]
    Runtime --> Identity["Agent identity service"]
    Identity --> Vault["Token vault"]
    Identity -->|Consent needed| Consent["User consent screen"]
    Consent --> Vault
    Vault -->|Scoped access token| Runtime
    Runtime --> Gateway["Tool gateway"]
    Gateway --> API["Downstream API"]
    Gateway --> Audit["Audit log"]
```

## Design decisions

### Authenticate the user at the edge

Validate the user's token before the request reaches the agent, and pass the verified user ID in the session context. Never let the model supply or change the user ID.

### Give the agent its own workload identity

Run the agent under a dedicated IAM role or workload identity. Grant it permission to request tokens and invoke approved tools, and nothing on the data itself. Data access comes from the user-scoped token.

### Use three-legged OAuth for user data

When a tool needs a user's data in a third-party service, send the user through a one-time consent step. Store the resulting refresh token in a managed token vault, keyed by user and agent. The agent receives only short-lived access tokens.

### Request the narrowest scope per tool

Map each tool to the minimum scopes it needs, such as read-only calendar for a scheduling lookup. Request write scopes only in tools that write, and combine them with an approval step for sensitive actions.

### Use machine-to-machine tokens for shared data

For data that does not belong to one user, such as a product catalog, use a client credentials flow with a separate low-privilege client. Keep it apart from user-delegated flows.

### Enforce at the gateway, not in the prompt

Put checks in the tool gateway: token audience, scope, tenant, and rate limits. A system prompt that says "only access the current user's data" is guidance to the model, not an access control.

## Failure cases to test

- User revokes consent while a session is active.
- Refresh token expires or the provider rotates keys.
- Prompt injection asks the agent to call a tool with another user's ID.
- A tool receives a token with a broader scope than it requested.
- A background job runs after the user's session ends.

## Security and operations checklist

- Log the user ID, agent ID, tool, scope, and decision for every call, without logging token values.
- Set short access token lifetimes and rotate client secrets.
- Encrypt the token vault with a customer managed AWS KMS key where supported.
- Provide a way for users to view and revoke connected services.
- Alert on token requests with unusual scopes or volume.
- Review scope mappings whenever a tool changes.

## Official sources

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Cognito documentation](https://docs.aws.amazon.com/cognito/)
- [AWS IAM documentation](https://docs.aws.amazon.com/iam/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
