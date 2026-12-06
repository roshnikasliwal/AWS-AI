---
date: 2026-12-06
categories:
  - Architecture
tags:
  - AWS Context
  - Amazon Aurora
  - Amazon Athena
  - Amazon S3 Tables
  - AI agents
readtime: 9
---

# Architecture: a governed enterprise data agent with AWS Context

An enterprise data agent needs more than retrieval. It must understand company-specific terms, choose between live and historical data, respect the user's permissions, control exploratory query cost, and show where an answer came from. This architecture separates semantic context from data execution so each can be governed independently.

<!-- more -->

!!! warning "Preview dependencies"
    AWS Context is generally available according to AWS's re:Invent 2026 announcement. Amazon Athena powered by DuckDB and Aurora PostgreSQL integration with Amazon S3 Tables were announced in preview. Keep preview features off the critical production path unless your organization accepts their support and change model.

## The three-plane design

A governed data agent has three distinct planes:

1. **Semantic plane:** business terms, relationships, rules, ownership, and lineage.
2. **Data plane:** operational records, historical tables, documents, and query engines.
3. **Agent control plane:** identity, planning, tool authorization, budgets, evaluation, and traces.

Combining these into one vector index makes the first demo easy, but it weakens provenance and forces every question through the same retrieval method. A semantic graph should tell the agent what a concept means and which source is authoritative. The query layer should retrieve the actual permitted records.

## Reference architecture

```mermaid
flowchart LR
    User["Authenticated analyst"] --> App["Agent application"]
    App --> Plan["Planner with query budget"]

    subgraph Semantic["Semantic plane"]
        Context["AWS Context"]
        Terms["Business terms and policies"]
        Lineage["Source and lineage metadata"]
        Terms --> Context
        Lineage --> Context
    end

    subgraph Operational["Operational data"]
        Aurora["Aurora PostgreSQL"]
    end

    subgraph Historical["Historical analytics"]
        Tables["S3 Tables / Apache Iceberg"]
        Catalog["AWS Glue Data Catalog"]
        Athena["Athena powered by DuckDB"]
        Tables --> Catalog --> Athena
    end

    Plan -->|"1. resolve meaning"| Context
    Plan -->|"2a. current state"| Aurora
    Plan -->|"2b. trends and history"| Athena
    Aurora -. "preview replication" .-> Tables
    Context -. "permitted source map" .-> Aurora
    Context -. "permitted source map" .-> Athena

    Plan --> Evidence["Answer with citations and query evidence"]
    Evidence --> User
    Plan -. "traces, cost, policy" .-> Audit["CloudWatch and audit store"]
```

## Start every task with identity

Authenticate the person before the agent plans a query. Carry the user's identity and authorization context through every tool call rather than replacing it with a broad agent role.

The agent needs its own workload identity for service-to-service calls, but that identity should not erase the user's permissions. Downstream authorization should be able to answer both:

- **Which workload made this call?**
- **On whose behalf did it act?**

Use the narrower of workload and user permissions. Do not ask the model to decide whether a user may see a table or document. Enforce access in IAM and the downstream data service.

## Use AWS Context to resolve meaning, not to bypass data controls

AWS describes AWS Context as a permission-aware graph that connects business concepts, rules, relationships, and source data. In this design, the agent asks Context questions such as:

- What does “active customer” mean for this business unit?
- Which dataset owns the official revenue metric?
- Which timestamp and currency rules apply?
- Is this dashboard derived from the same source as the finance table?
- Which source should answer a live balance question?

The result guides planning. It does not grant access to the underlying record. The query still runs against Aurora, Athena, or another source with the caller's effective permissions.

Treat changes to high-impact definitions like code changes. Require an owner, review, effective date, version history, and test cases. A semantic error can produce a confident wrong answer even when every SQL query is technically correct.

## Route live and historical questions differently

Use **Aurora** for current transactional state and bounded operational lookups. Examples include an order's present status, an account's current configuration, or a case assigned to a specific queue.

Use **Athena over S3 Tables** for historical exploration, trends, joins across time, and large scans. The preview Aurora PostgreSQL integration with S3 Tables can replicate operational data into Apache Iceberg tables while handling schema changes. This avoids placing analytical query load on the production database.

A planner should classify the question before generating SQL:

| Question shape | Preferred path | Guardrail |
| --- | --- | --- |
| One entity's current state | Aurora read-only tool | Indexed predicates and row limit |
| Aggregation across history | Athena | Scan and execution budget |
| Definition or ownership | AWS Context | Return source and version |
| Mixed current and historical | Separate bounded queries | Join results in the agent, not production OLTP |
| Write or correction | Dedicated command tool | Approval, idempotency, and audit |

Do not give a general text-to-SQL tool write permissions. Separate query tools from command tools so the authorization boundary remains obvious.

## Put a budget around exploration

An agent may issue dozens of follow-up queries for one question. Budget the whole task rather than each query in isolation.

Useful controls include:

- maximum planning iterations;
- maximum SQL statements per task;
- Athena workgroup scan limits and timeouts;
- required partition predicates for large tables;
- per-query row and result-size limits;
- cancellation when the user's request ends;
- cached semantic lookups with explicit freshness; and
- a maximum cost estimate that triggers clarification or human approval.

AWS states that Athena powered by DuckDB can improve speed and cost compared with Athena engine version 3 for some large datasets. Treat those figures as a benchmark to verify with your schemas, file sizes, partitions, and query mix.

## Return evidence with the answer

A trustworthy response should preserve an evidence bundle:

- authenticated actor and agent version;
- business definitions and policy versions used;
- selected source and why it was selected;
- generated query or tool arguments;
- query execution identifier and timestamp;
- rows or documents used to form the answer;
- transformations applied after retrieval; and
- uncertainty, missing definitions, and stale sources.

Show users concise citations. Retain the fuller evidence for diagnosis and audit. If the agent cannot resolve a business term or finds conflicting definitions, it should ask for clarification rather than silently choose one.

## Failure and freshness design

Decide how the system behaves when each plane is unavailable:

| Failure | Recommended behavior |
| --- | --- |
| AWS Context unavailable | Allow only pre-approved, unambiguous queries or stop |
| Operational database unavailable | Do not represent replicated history as live state |
| Replication lag exceeds objective | Label historical results with the last synchronized time |
| Athena timeout or scan budget exceeded | Return a partial plan and ask to narrow the question |
| Source permission denied | Report the access boundary without revealing protected metadata |
| Conflicting business definitions | Stop and route to the named data owner |

Freshness is part of correctness. Put the source timestamp, replication watermark, and semantic definition version into the trace and, where useful, the user response.

## Production-readiness checklist

- [ ] Every request begins with authenticated user context.
- [ ] Semantic lookup and data access are separately authorized.
- [ ] Read tools and write tools use different roles and policies.
- [ ] Historical queries cannot overload the operational database.
- [ ] Query count, scan volume, time, and cost are bounded per task.
- [ ] Definitions have owners, versions, and regression cases.
- [ ] Responses retain source, query, and freshness evidence.
- [ ] Preview dependencies have an exit path or production substitute.
- [ ] Evaluations include ambiguous terms, stale data, denied rows, and conflicting sources.

## Official sources

- [AWS helps agents do more with your data](https://aws.amazon.com/blogs/aws/aws-helps-agents-do-more-with-your-data/)
- [Amazon Athena documentation](https://docs.aws.amazon.com/athena/)
- [Amazon S3 Tables documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html)
- [AWS Glue Data Catalog documentation](https://docs.aws.amazon.com/glue/latest/dg/catalog-and-crawler.html)
- [Amazon Aurora documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Verify release status, regional availability, quotas, and pricing before implementation.*
