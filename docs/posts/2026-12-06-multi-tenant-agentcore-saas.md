---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - SaaS
  - Multi-tenancy
  - Security
  - Cost allocation
readtime: 10
---

# Architecture: multi-tenant SaaS agents with AgentCore

A shared agent runtime can reduce cost, but compute isolation alone does not make a SaaS agent tenant-safe. Tenant identity must survive every hop through memory, retrieval, tools, telemetry, and billing. This architecture uses a pooled default with explicit escape hatches for tenants that need dedicated boundaries.

<!-- more -->

!!! info "Architecture scope"
    This reference design focuses on isolation decisions, not a complete SaaS control plane. Verify current Amazon Bedrock AgentCore availability, limits, and feature status in each target Region. Information was checked on December 6, 2026.

## Choose isolation per layer

SaaS isolation is not one global switch. Choose a pattern for each resource:

| Pattern | Description | Best fit | Cost and complexity |
| --- | --- | --- | --- |
| **Pool** | Tenants share resources with logical isolation | Many small tenants with similar requirements | Lowest infrastructure cost; highest authorization-test burden |
| **Silo** | Each tenant receives dedicated resources | Regulated or large enterprise tenants | Strongest resource boundary; highest operational cost |
| **Bridge** | Shared reasoning with selected dedicated data, gateway, memory, or tools | Mixed customer portfolio | Balanced, but routing and lifecycle management are more complex |

A practical default is pooled Runtime with session isolation, pooled Gateway with tenant-aware policy, and tenant-partitioned data. Move a tenant to dedicated Memory, Gateway, data stores, or an entire stack when regulation, customization, performance, or contractual isolation requires it.

## Reference architecture

```mermaid
flowchart TB
    subgraph Control["SaaS control plane"]
        Catalog["Tenant catalog"]
        Entitlements["Tier and feature entitlements"]
        Placement["Pool / silo placement"]
        Metering["Usage and cost ledger"]
    end

    User["Tenant user"] --> IdP["Identity provider"]
    IdP --> API["SaaS API and tenant resolver"]
    API --> Runtime["Shared AgentCore Runtime"]

    Runtime --> Memory["AgentCore Memory"]
    Runtime --> Gateway["AgentCore Gateway"]
    Runtime --> Model["Tier-approved model"]

    Gateway --> Policy["Tenant-aware policy"]
    Policy --> Tools["Shared tools"]
    Policy --> Dedicated["Tenant-dedicated tools"]

    Runtime --> RAG["Knowledge retrieval"]
    RAG --> SharedData["Shared store with tenant partition"]
    RAG --> SiloData["Dedicated tenant store"]

    Catalog --> API
    Entitlements --> API
    Placement --> API
    Runtime -. "tenant-tagged telemetry" .-> Metering
    Gateway -. "tool usage" .-> Metering
```

## Establish tenant context once

The SaaS edge should derive tenant context from a verified identity token and control-plane record. Do not trust a tenant identifier supplied only in a request body or prompt.

A useful internal context contains:

- immutable tenant ID;
- user subject and role;
- subscription tier and feature entitlements;
- data residency and Region placement;
- isolation mode for runtime, memory, retrieval, and tools;
- limits for tokens, requests, concurrent sessions, and tool actions; and
- correlation ID for audit and cost attribution.

Sign or protect this context, then propagate only the fields each service needs. The agent may read entitlements to decide which experience to offer, but infrastructure must enforce those entitlements independently.

## Keep user, tenant, and agent identities distinct

A multi-tenant request carries at least three principals:

1. **User:** the person or system initiating the task.
2. **Tenant:** the organization that owns the data and bill.
3. **Agent workload:** the deployed software making downstream calls.

Use on-behalf-of delegation when a downstream service supports it. Exchange the user's inbound token for a short-lived token scoped to one target and operation. This preserves the caller while preventing the agent from receiving every permission held by the user.

At each boundary, validate issuer, audience, expiry, tenant claim, and allowed scope. Never infer tenant solely from a model-selected tool argument.

## Pool Runtime, isolate sessions

AgentCore Runtime provides isolated sessions, which makes a pooled runtime viable for many SaaS workloads. The application still owns tenant-safe behavior:

- create a new session boundary for the correct user and tenant;
- never cache tenant data in process-global objects;
- avoid shared temporary filenames or unscoped caches;
- include tenant context in every downstream request;
- reset model and tool configuration between requests; and
- test concurrent sessions from different tenants.

For a silo tenant, route through the SaaS control plane to a dedicated Runtime and IAM role. Keep the public API stable so placement can change without changing the client.

## Partition memory twice

Naming a memory namespace with a tenant ID is organization, not authorization. Use both:

- **logical partitioning:** composite actor and namespace paths such as tenant, user, and agent purpose; and
- **infrastructure enforcement:** scoped credentials, resource policies, or Gateway policy that prevents access outside the authorized actor and namespace.

AgentCore Memory uses actor and session identifiers for short-term memory organization. If Memory is fronted by AgentCore Gateway, fine-grained policy can restrict callers to their own actor and allowed operations. Restrict direct access so clients cannot bypass the gateway policy.

Do not place global product knowledge and tenant conversations in the same writable namespace. Shared knowledge should have a separate owner and release process.

## Enforce tenant filters below retrieval

A pooled knowledge base or vector store must inject tenant filters outside model-generated queries. Apply the boundary in the retrieval service or data access policy, then sanitize results before they return to the agent.

For relational and key-value data, prefer a partition key, row-level policy, or IAM condition that includes tenant identity. Test missing, malformed, and conflicting tenant context. A query without a tenant predicate should fail rather than scan all tenants.

Use dedicated stores for tenants whose contracts prohibit shared persistence, even if metadata filtering is technically available.

## Gate tools by entitlement and data scope

The tool catalog presented to an agent should contain only tools available to that tenant and tier. Hiding a tool definition reduces accidental use but is not authorization. AgentCore Gateway and Policy can independently evaluate identity, tool, and input parameters before invocation.

Each tool should revalidate tenant ownership. Useful controls include:

- tenant-specific downstream credentials;
- attribute-based access control on resource keys;
- per-tier action and amount limits;
- tenant-aware rate limits;
- approval for high-impact operations; and
- idempotency keys scoped by tenant and action.

A shared tool Lambda with one broad execution role is a common escape from otherwise sound isolation. Use scoped role sessions or dedicated roles so a compromised handler cannot query another tenant by changing a parameter.

## Control noisy neighbors

Apply quotas at several points:

| Layer | Example control |
| --- | --- |
| SaaS API | Requests and concurrent sessions per tenant |
| Runtime | Per-tier timeout and maximum iterations |
| Model | Token budget, model choice, and requests per minute |
| Gateway | Tool-call rate and allowed targets |
| Retrieval | Query count, result size, and scan budget |
| Memory | Event size, retention, and operation rate |

Reserve dedicated capacity or move high-volume tenants to siloed components when pool limits would penalize others. Throttling should identify the tenant responsible and return a tenant-safe error rather than degrading every customer.

## Attribute cost at tenant and task level

Resource tags are useful for siloed stacks but cannot split a pooled runtime bill by tenant. Add tenant identity to structured usage events and OpenTelemetry baggage at the trusted request boundary.

Capture per task:

- model and input, output, and cache tokens;
- Runtime duration and compute;
- Memory and Gateway usage;
- tools, retries, and external API cost;
- evaluation cost; and
- task outcome.

Reconcile operational estimates with billing data. Use estimated cost for real-time limits and optimization, and billing-grade sources for invoices or chargeback.

## Isolation verification matrix

Test every shared layer with two tenants at the same time:

- Tenant A's token with Tenant B's path, actor ID, session ID, and data key.
- Valid user identity with a changed tenant header.
- Missing tenant context at Runtime and Gateway.
- Tool arguments that name another tenant's resource.
- Retrieval without a metadata or row filter.
- Memory access through and around the intended gateway.
- Premium tool requests from a standard-tier tenant.
- Rate exhaustion by one tenant while another remains healthy.
- Logs, traces, caches, and error messages for cross-tenant leakage.

A positive test is not enough. Each permitted path needs an adversarial cross-tenant twin that fails at the intended boundary.

## Official sources

- [Building multi-tenant agents with Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/building-multi-tenant-agents-with-amazon-bedrock-agentcore/)
- [Pool model multi-tenancy with AgentCore](https://aws.amazon.com/blogs/machine-learning/shared-infrastructure-isolated-tenants-pool-model-multi-tenancy-with-amazon-bedrock-agentcore/)
- [Access AgentCore Memory through a gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-gateway-connector.html)
- [Fine-grained access control for AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-gateway-fgac.html)
- [AgentCore Memory organization](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory-organization.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate service behavior, quotas, pricing, and regional support before implementation.*
