---
date: 2026-12-16
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - Model Context Protocol
  - Agentic AI
  - Tool Integration
  - AWS Lambda
readtime: 7
---

# Architecture: a shared tool gateway for agents with MCP and AgentCore

When several agents each wire up their own connections to internal APIs, tool definitions drift, credentials spread, and nobody can say which agent called what. This article describes a pattern that puts tools behind one gateway, exposed through the Model Context Protocol (MCP), using Amazon Bedrock AgentCore Gateway as the front door.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current documentation for Amazon Bedrock AgentCore Gateway for supported target types, authentication options, quotas, Regional availability, and pricing before you commit to a design.

## Where this pattern fits

| Situation | Problem without a gateway | What the gateway adds |
| --- | --- | --- |
| Many agents, shared APIs | Duplicated tool code and schemas | One catalog of tools |
| Mixed agent frameworks | Each framework needs its own adapter | One MCP interface |
| Sensitive back ends | Credentials held by each agent | Central credential handling |
| Audit requirements | Scattered call logs | One place to record tool calls |

## Reference architecture

```mermaid
flowchart LR
    Agent["Agent runtime"] -->|MCP request with user token| GW["Tool gateway"]
    GW --> Authn["Validate token and caller identity"]
    Authn --> Policy["Check tool policy for this agent and user"]
    Policy -->|Allowed| Route["Route to target"]
    Policy -->|Denied| Deny["Return explicit denial"]
    Route --> Fn["Lambda function target"]
    Route --> Api["Internal REST API target"]
    Route --> Saas["Third-party SaaS target"]
    GW --> Log["Audit log and metrics"]
    Fn --> Log
    Api --> Log
    Saas --> Log
```

## Design decisions

### Publish tools as a catalog, not as code

Describe each tool once with a name, a plain-language purpose, and an input schema. Models choose tools from these descriptions, so write them for the model: say when to use the tool and when not to.

### Authenticate the caller and the end user

The gateway should know which agent is calling and on whose behalf. Pass the user's token through rather than letting the agent act with a broad service identity, so downstream systems can apply the user's own permissions.

### Apply policy before routing

Decide per agent and per user which tools are visible and callable. Hiding tools a user cannot use also keeps them out of the model's context, which reduces wrong tool choices.

### Keep targets small and single-purpose

A tool that does one thing is easier to describe, test, and permission. Avoid a catch-all tool that accepts free-form commands.

### Validate inputs at the target

Treat model-generated arguments as untrusted input. Validate types, ranges, and allowed values in the target, and return structured errors the model can act on.

### Version tools deliberately

Add a version to each tool definition. Introduce breaking changes as a new tool or version, and keep the old one until agents have moved.

## Failure cases to test

- A tool call with arguments that fail schema validation.
- An expired or missing user token.
- A target that times out or returns a partial result.
- A tool description that causes the model to pick the wrong tool.
- A retry that repeats a write operation.
- A tool removed from the catalog while an agent session is active.

## Security and operations checklist

- Use separate least-privilege IAM roles for each target.
- Store third-party credentials in AWS Secrets Manager, not in tool definitions.
- Require idempotency keys for tools that change data.
- Log the agent ID, user ID, tool name, and request ID for every call, and redact sensitive arguments.
- Set per-tool timeouts and rate limits.
- Emit metrics for call count, error rate, latency, and denials per tool.
- Review tool descriptions as part of change control, since they influence model behavior.

## Official sources

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [AWS Lambda documentation](https://docs.aws.amazon.com/lambda/)
- [AWS Secrets Manager documentation](https://docs.aws.amazon.com/secretsmanager/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
