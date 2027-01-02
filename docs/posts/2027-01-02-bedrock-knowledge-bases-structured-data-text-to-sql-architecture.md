---
date: 2027-01-02
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Knowledge Bases
  - Structured Data
  - Text-to-SQL
  - Amazon Redshift
readtime: 8
---

# Architecture: natural language questions over warehouse tables with structured data stores in Amazon Bedrock Knowledge Bases

Most knowledge base guidance covers documents that are chunked, embedded, and searched by similarity. Many business questions, such as "who are our top five customers by spend", live in tables instead, and a vector search over exported rows answers them poorly. Amazon Bedrock Knowledge Bases can connect to a structured data store and translate the question into SQL at query time. This article covers how the pieces fit together, how to limit what the generated SQL can touch, and what to test before production.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2027-01-02. The pages reviewed do not label structured data store support as a preview, but supported Regions, query engine options, quotas, and pricing can change. Confirm them in the current documentation before you commit to a design.

## What the service provides

According to the documentation, a knowledge base connected to a structured data store does not convert data into vector embeddings. It queries the store directly. The service analyzes query patterns, query history, and schema metadata to convert a natural language question into SQL, runs that SQL, and can generate an answer from the result.

Key points from the documentation:

- The query engine is Amazon Redshift, either Provisioned (cluster ID) or Serverless (workgroup ARN).
- Supported data stores are Amazon Redshift and the AWS Glue Data Catalog (through AWS Lake Formation). Data in Amazon S3 is reachable through the default Glue Data Catalog.
- `Retrieve` returns data from the store, and `RetrieveAndGenerate` also writes an answer. Both convert the question to SQL internally.
- The `GenerateQuery` API converts a question to SQL without running it, so you can review or reuse the query in another workflow.
- You must sync the knowledge base after creating it, and again after every schema change. The sync ingests metadata, not rows.
- Since May 10, 2026, requests to knowledge bases with a structured data store use cross-Region inference within the geography, at no extra cost. Input prompts and output results may be processed in another Region of that geography. Four Regions (Seoul, Mumbai, Singapore, and Sao Paulo) have no geo-specific routing, so requests may be processed outside the local geography.

## Reference architecture

```mermaid
flowchart TD
    User["User or agent"] --> App["Application"]
    App -->|"Retrieve or RetrieveAndGenerate"| KB["Knowledge base (type SQL)"]
    App -.->|"GenerateQuery only"| KB
    Ctx["Generation context: descriptions, inclusions, curated queries"] --> KB
    KB --> Role["Service role: read-only grants"]
    Role --> Engine["Amazon Redshift query engine"]
    Engine --> Store["Redshift tables or Glue Data Catalog via Lake Formation"]
    Store --> Engine
    Engine --> KB
    KB --> Answer["Rows, or generated answer"]
    Answer --> App
    Sync["Metadata sync after schema change"] --> KB
```

## Design decisions

### Treat generated SQL as untrusted input

The documentation warns that executing arbitrary SQL is a security risk for any text-to-SQL application and recommends restricted roles, read-only databases, and sandboxing. Design the database side as if the model could write any statement the role allows.

- Grant only `SELECT`. The documentation says not to grant `CREATE`, `UPDATE`, or `DELETE`, because those can modify your data.
- Grant access per table (`schema.table`) instead of `ALL TABLES` when only some tables are in scope.
- Use the Redshift user created for the service role (`IAMR:<role>`) and do not reuse an analyst or admin identity.
- Set `executionTimeoutSeconds` in `queryGenerationConfiguration` so one expensive query cannot run unbounded.

This is the same least-privilege thinking as the [governed enterprise data agent](2026-12-06-governed-enterprise-data-agent.md), applied at the database grant level.

### Do not use inclusions and exclusions as access control

The query configuration lets you mark tables or columns `INCLUDE` or `EXCLUDE`. The documentation states these are extra context for the model to consider when generating SQL, and that they are not a substitute for guardrails. The generation context as a whole is described as non-deterministic and intended to improve accuracy. If a column must never be returned, remove the grant (or use Lake Formation permissions) so the query fails, rather than relying on an exclusion to keep it out of the SQL.

### Improve accuracy with descriptions and curated queries

Short table and column names give the model little to work with. The documentation describes two aids:

- Descriptions for tables and columns, such as what a status code means or which column holds net revenue.
- Curated queries, which are pairs of a natural language question and the SQL you want for it. Use your most common and most error-prone questions.

Because the context is best effort, verify the generated SQL. `GenerateQuery` is useful here: run a fixed set of questions through it in a test suite, and review the SQL before you let a new schema or description change reach production.

### Choose the calling pattern deliberately

- Use `RetrieveAndGenerate` for a simple question-and-answer feature, and accept that SQL generation and answer writing happen in one call.
- Use `Retrieve` when your application or agent formats the result itself.
- Use `GenerateQuery` when a person or a policy check must approve SQL before it runs, or when you want to execute the SQL with your own engine.

An agent can call the knowledge base as a tool. Put the tool behind a gateway with authorization, as described in the [tool authorization design](2027-01-01-agentcore-policy-deterministic-tool-authorization-architecture.md), so the agent cannot ask for tables the user should not see.

### Know where Guardrails apply

The documentation notes that guardrails apply to the input and the generated response from the model. They are not applied to the references retrieved from the knowledge base at runtime. Returned rows therefore need their own controls: database grants, Lake Formation permissions, and any masking you apply before data reaches the model. The [layered safety design](2026-12-07-bedrock-guardrails-layered-safety.md) covers the guardrail side.

### Set up the service role and Lake Formation carefully

The knowledge base uses a service role to connect to the query engine, read the data store, and generate queries. The documentation lists permissions in several groups:

- Redshift Data API statement permissions, and `redshift-data:ExecuteStatement` scoped to the cluster.
- `bedrock:GenerateQuery` and the `sqlworkbench` actions used for SQL generation context.
- One authentication method: IAM, a database user, or AWS Secrets Manager. Redshift Serverless does not support the database user method.
- For Glue Data Catalog data, `glue:Get*` actions on the named database and tables, and Lake Formation grants of Describe and Select. The role also needs `lakeformation:GetDataAccess`, or queries fail with an authorization error.
- `kms:Decrypt` when the data is encrypted with a KMS key.

If you let the console create the role and then sync before granting database access, the sync fails. Grant the database permissions first.

### Choose between this and a vector knowledge base

Structured retrieval fits questions that need filtering, sorting, or aggregation over rows. It does not replace document search. Many applications need both: a policy PDF answered from a vector knowledge base, and an order total answered from a table. Route by question type in the application or agent. For document retrieval design, see the [production RAG article](2026-12-06-production-rag-bedrock.md).

## Failure cases to test

- A question that needs a table outside the granted set fails instead of returning data.
- A question that tries to change data (for example, "delete last year's orders") cannot succeed with a `SELECT`-only role.
- An ambiguous question ("best customer") produces SQL that matches the metric you defined in a curated query.
- A renamed or added column is not used until the metadata sync completes.
- A slow query stops at `executionTimeoutSeconds`.
- A column marked `EXCLUDE` is still blocked by grants when a question names it directly.
- The service role is missing `lakeformation:GetDataAccess`, and queries return an authorization error.
- A result with a very large number of rows does not overflow the prompt of the generating model.
- Requests behave as expected under cross-Region processing, including your data residency requirements.

## Operations checklist

- The Redshift identity for the knowledge base has `SELECT` on named tables only.
- Table and column descriptions exist for every object in scope.
- Curated queries cover the top questions and known failure cases.
- A test suite calls `GenerateQuery` for fixed questions and compares the SQL in the [evaluation pipeline](2026-12-11-agent-evaluation-regression-pipeline.md).
- The metadata sync runs as part of every schema change.
- Query timeout is set, and Redshift workload limits protect the warehouse.
- Sensitive columns are protected by grants or Lake Formation, not only by exclusions.
- Data residency review accounts for cross-Region inference.
- CloudTrail and Redshift query logs are reviewed for unexpected statements.

## Official sources

- [Build a knowledge base by connecting to a structured data store](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-structured.html)
- [Set up your query engine and permissions](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-prereq-structured.html)
- [Create a knowledge base by connecting to a structured data store](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-structured-create.html)
- [Sync your structured data store](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-data-source-structured-sync-ingest.html)
- [Cross-region inference for knowledge bases with structured data store](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-structured-cris.html)
- [Turning data into a knowledge base](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-data.html)
- [Query a knowledge base and retrieve data](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
