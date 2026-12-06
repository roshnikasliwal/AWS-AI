---
date: 2026-12-02
categories:
  - AWS re:Invent
tags:
  - Amazon Bedrock
  - AI agents
  - AWS Context
  - Amazon Athena
  - Security
readtime: 8
---

# AWS re:Invent 2026: the AI announcements builders should know

AWS used re:Invent 2026 to fill gaps around production AI agents: model choice, policy enforcement, cost controls, business context, data access, security, and infrastructure. Here is the practical view of the most important launches.

<!-- more -->

!!! info "Release status matters"
    This roundup separates generally available services from previews where AWS stated a status. Preview services can change and might have limited regional availability or require approval.

<div class="status-grid" markdown>
<div class="status-card" markdown>
**4**
<span>announcement themes</span>
</div>
<div class="status-card" markdown>
**GA + preview**
<span>mixed release status</span>
</div>
<div class="status-card" markdown>
**Dec. 2, 2026**
<span>information checked</span>
</div>
</div>

## Agent platforms gain controls around the model

The central story is no longer only model capability. AWS is adding services that govern what agents may do, route requests across models, and show what each agent costs.

- **Amazon Ergo** is a new open-weight model for software engineering and agent workflows. It is generally available through Amazon Bedrock, and AWS says customers can also run or customize its weights on their own infrastructure or with Amazon SageMaker AI.
- **Smart routing in Amazon Bedrock** selects among supported models within Anthropic or OpenAI model families according to request complexity and model strengths. A shadow mode lets teams inspect routing decisions before using them for production traffic.
- **Amazon Bedrock Gateway** is in limited preview. It centralizes model access, identity integration, budgets, and detailed cost allocation.
- **AWS Greenlight** is in preview. It converts organizational policies into deterministic rules and evaluates agent actions outside the agent itself.
- **AWS IAM for agents** gives an agent its own identity, so teams can define access and attribute actions to that agent.

The practical shift is from prompt-level guardrails toward controls that sit outside the model. That design matters for high-impact workflows because a model cannot override an independently enforced authorization rule.

[Read AWS's agent announcement](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/){ .md-button }

## AgentCore adds per-agent cost visibility

Amazon Bedrock AgentCore now estimates costs across agents, sessions, and AWS accounts. In preview, AWS Agent Registry presents fleet-level usage and cost, while AgentCore Observability breaks estimates down by session, trace, span, model inference, compute, memory, gateway, and tools. Teams can connect the estimates to Amazon CloudWatch alarms.

AWS lists this preview in US East (N. Virginia), US East (Ohio), and US West (Oregon). AWS also reduced the stated price of AgentCore built-in evaluators by 10 times and custom evaluators by 3 times.

Why it matters: token totals do not explain the full cost of an agent that invokes several models and tools. Session- and trace-level estimates give teams a better unit for investigating expensive workflows and allocating spend.

[Read the AgentCore update](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/){ .md-button }

## Data services are being reshaped for agents

AWS announced a group of database and analytics capabilities designed for workloads that create resources quickly, issue many exploratory queries, and need business-specific meaning.

### Aurora and S3 Tables

Several Amazon Aurora features entered preview:

- database branching for isolated copies of Aurora PostgreSQL databases;
- data groups for packing isolated databases into shared Aurora PostgreSQL capacity;
- database cluster groups for scaling Aurora MySQL across clusters; and
- continuous replication from Aurora PostgreSQL into Amazon S3 Tables as Apache Iceberg tables.

These features target both coding agents that repeatedly create and change environments and runtime agents that need operational and historical data.

### Athena powered by DuckDB

Amazon Athena powered by DuckDB is in preview. AWS reports that it can run queries up to twice as fast as Athena engine version 3 and cost up to 50% less for large datasets. DuckDB Scales, also in preview, can distribute larger queries across multiple servers.

Those economics are relevant to agents because one user question may produce many exploratory queries. Lower cost per query can translate into deeper exploration before the agent returns an answer.

### AWS Context

AWS Context is generally available. It builds a permission-aware graph of business terms, rules, relationships, and source data. Agents query that graph for task-specific context, and results remain traceable to their sources.

This tackles a common failure mode: a model may understand a general business term but not an organization's exact definition. Shared context also reduces the need to maintain separate prompt files or knowledge mappings for every agent.

[Read AWS's data announcement](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/){ .md-button }

## Developer and security tooling moves closer to the agent workflow

AWS also connected agent development to deployment and security operations:

- a redesigned **AWS Amplify** combines managed hosting, PostgreSQL-backed data, and authentication, with preview and production environments;
- **shared Kiro Crew for Teams** provides a team workspace for persistent development agents;
- **AWS Emulator** runs AWS-compatible SDK and CLI calls locally without an AWS account or network connection;
- **AWS Lambda Web Functions** runs conventional framework web servers and supports concurrent requests per environment;
- **AWS Continuum** adds capabilities for software supply chains, threats, and agent discovery, with release status varying by capability;
- **AWS Assurance** is generally available for continuous evidence collection and compliance mapping; and
- **AWS WAF AI Security managed rules** protect LLM, Model Context Protocol (MCP), and Agent2Agent (A2A) endpoints against malformed messages and model-specific attacks.

Together, these launches aim to shorten the path from agent-written code to a deployed application while increasing independent checks around dependencies, endpoints, permissions, and compliance evidence.

[Read the developer announcement](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/){ .md-button }
[Read the security announcement](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/){ .md-button }

## What to evaluate before adopting these launches

1. **Confirm availability.** Check each service's current release status, region list, quotas, and access process. Several capabilities in this roundup are previews.
2. **Measure complete task cost.** Compare cost per successful task, including model calls, tools, memory, runtime, evaluation, and failed attempts.
3. **Keep policy enforcement independent.** Prefer controls evaluated outside the model for actions with financial, security, or data-access consequences.
4. **Test with your context.** Benchmark models, routing, and context retrieval against representative internal workflows rather than relying only on public benchmarks.
5. **Plan for auditability.** Preserve identities, traces, policy decisions, source attribution, and evaluation results before expanding an agent's authority.

## Official sources

- [AWS re:Invent category on the AWS News Blog](https://aws.amazon.com/blogs/aws/category/events/reinvent/)
- [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/), published December 1, 2026
- [Amazon Bedrock AgentCore cost visibility update](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/), published December 1, 2026
- [AWS helps agents do more with your data](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/), published December 2, 2026
- [AWS builds new paths from idea to app for developers](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/), published December 1, 2026
- [AWS is making a higher standard of security possible](https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/), published December 1, 2026

*Editorial note: This independent article summarizes official AWS announcements. Content was rephrased for compliance with licensing restrictions. Product status, availability, and pricing can change; verify them in the linked AWS sources before making production decisions.*
