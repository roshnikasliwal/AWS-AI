---
date: 2026-12-30
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Knowledge Bases
  - GraphRAG
  - Amazon Neptune Analytics
  - RAG
readtime: 8
---

# Architecture: answering multi-hop questions with GraphRAG in Amazon Bedrock Knowledge Bases

Vector search returns the chunks that look most like the question. That works when the answer sits in one passage. It works less well when the answer depends on facts spread across several documents, such as which suppliers are affected by a policy change that is described in a different file. Amazon Bedrock Knowledge Bases offers a managed GraphRAG option that stores a graph of entities and relationships in Amazon Neptune Analytics next to the embeddings. This article covers how it works, what it limits, and the decisions to make before you adopt it.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-30. The pages I read did not label GraphRAG as a preview feature, but confirm release status, Region availability, model support, quotas, and pricing in the current documentation before you commit to a design. Supported graph construction models change over time.

## What the service provides

According to the documentation, GraphRAG is integrated into Amazon Bedrock Knowledge Bases and uses Amazon Neptune Analytics for graph and vector storage. You do not need existing graph infrastructure or graph modeling skills. During ingestion, the knowledge base extracts entities, facts, and relationships from the documents in your Amazon S3 bucket, then creates and updates the graph for you.

Neptune Analytics is a graph database for analytical queries that touch large parts of a graph. It keeps the graph in memory and runs vector search within graph traversals, so one openCypher query can find similar items and then follow their connections.

At query time, the knowledge base starts with a vector search and then:

1. Retrieves graph nodes or chunk identifiers linked to the chunks that the search returned.
2. Expands those chunks by traversing the graph and reading their details from the graph database.
3. Passes the enriched context to the model, focused on the entities and connections that matter.

The documentation lists the benefit as better cross-document reasoning for questions that need several logical steps, which can improve accuracy and reduce hallucinations.

## Reference architecture

```mermaid
flowchart TD
    Docs["Documents in Amazon S3"] --> Sync["Ingestion job"]
    Sync --> Extract["Graph construction model: entities and relationships"]
    Sync --> Embed["Embeddings model"]
    Extract --> Graph["Neptune Analytics graph"]
    Embed --> Graph
    User["User question"] --> App["Application"]
    App --> Retrieve["Retrieve or RetrieveAndGenerate"]
    Retrieve --> Vec["Vector search for relevant chunks"]
    Vec --> Graph
    Graph --> Expand["Graph traversal to linked chunks and entities"]
    Expand --> Context["Enriched context"]
    Context --> Answer["Foundation model answer with citations"]
    Answer --> App
    Eval["Evaluation set of multi-hop questions"] -.-> App
```

## Design decisions

### Decide whether the questions need a graph

GraphRAG adds an extraction step at ingestion and a graph store to pay for and operate. Start with the [production RAG design](2026-12-06-production-rag-bedrock.md) and measure it on your real questions. Move to GraphRAG when failures come from answers that need facts from several documents, not from poor chunking or missing content. Keep a set of single-passage and multi-hop questions so you can compare both approaches with the same [evaluation pipeline](2026-12-11-agent-evaluation-regression-pipeline.md).

### Choose the graph construction model deliberately

You pick a foundation model for graph construction when you create the knowledge base or configure a data source. Selecting one enables contextual enrichment automatically. The documentation says supported choices include Claude Haiku 4.5 and the Amazon Nova family with text input, and some models are available only through cross-Region inference profiles. It also warns that models reach end of life, and gives Claude 3 Haiku, which has moved to Legacy status, as an example. Treat the model as a versioned dependency. You can change it later with `UpdateDataSource`, so record which model built the current graph and plan a re-sync when you change it.

```bash
aws bedrock-agent update-data-source \
    --knowledge-base-id <knowledge-base-id> \
    --data-source-id <data-source-id> \
    --name <data-source-name> \
    --data-source-configuration '{"type":"S3","s3Configuration":{"bucketArn":"arn:aws:s3:::<bucket-name>"}}' \
    --vector-ingestion-configuration '{"contextEnrichmentConfiguration":{"type":"BEDROCK_FOUNDATION_MODEL","bedrockFoundationModelConfiguration":{"modelArn":"<model-arn>","enrichmentStrategyConfiguration":{"method":"CHUNK_ENTITY_EXTRACTION"}}}}'
```

This sketch follows the pattern in the documentation. Check the parameter names against the current CLI reference before you use it.

### Plan around the documented limits

The documentation lists these considerations:

- Options to customize how the graph is built are not supported.
- Autoscaling is not supported for Neptune Analytics graphs.
- Amazon S3 is the only supported data source.
- Each data source can hold up to 1,000 files. You can request an increase to a maximum of 10,000, or split the bucket into folders of up to 1,000 files each.
- With hierarchical chunking, GraphRAG returns child chunks only. It does not swap them for parent chunks, so results carry detailed text without the broader parent context.

If your corpus lives in a wiki, a database, or a SaaS tool, you need an export step into S3 first. If you rely on parent chunks for context, test retrieval quality with your chunking strategy before you choose it.

### Keep the embeddings and the graph consistent

The vector dimensions of the embeddings model must match the dimensions set when the Neptune Analytics graph was created. If you use the quick create option, the console creates the vector store for you. If you bring your own graph, set the dimensions first, then record the graph ARN, vector index, and the field mappings for text and metadata. Changing the embeddings model later means a new graph with matching dimensions and a full ingestion.

### Separate build-time and query-time access

Ingestion needs the knowledge base service role, which gets permissions for the chosen graph construction model. Applications need only retrieval permissions on the specific knowledge base ARN. Do not give the application role `bedrock:StartIngestionJob` or rights to the graph. The knowledge base is a read path for the application and a write path for a pipeline, and the IAM roles should reflect that. For source documents with different audiences, see the access considerations in the [multi-tenant isolation design](2026-12-06-multi-tenant-agentcore-saas.md), because graph expansion can connect content across the documents in one knowledge base. Use separate knowledge bases where audiences must not mix.

### Control cost and clean up in the right order

A Neptune Analytics graph is a resource that keeps running and billing. The documentation says that deleting a knowledge base does not delete the underlying graph, and extra charges can continue until you delete the graph yourself. Delete the knowledge base first and then the graph, or set the data source deletion policy to `RETAIN` if you want to delete the graph first without causing failures. Put this order in your teardown scripts and your infrastructure as code. Tag graphs so unused ones show up in cost reports, as described in the [cost attribution design](2026-12-21-bedrock-application-inference-profiles-cost-attribution.md).

### Test retrieval before generation

Call `Retrieve` and inspect what comes back before you judge the final answer. Compare the returned context with and without graph expansion on your multi-hop questions. If the context is wrong, a better prompt will not fix it. For production behavior such as timeouts and fallbacks, reuse the patterns in the [resilient inference design](2026-12-17-resilient-bedrock-inference.md).

## Failure cases to test

- A question needs two facts from different files, and only one chunk is returned.
- The graph construction model reaches end of life and ingestion starts failing.
- The embeddings dimensions do not match the graph, and creation fails.
- The data source exceeds 1,000 files and ingestion stops short.
- A knowledge base is deleted and the graph keeps running and billing.
- Hierarchical chunking returns child chunks that lack the surrounding context.
- Two audiences share one knowledge base and a traversal connects restricted content.
- A document is updated in S3 but the data source was not synced.
- Entity extraction merges or splits entities incorrectly, and an answer cites the wrong relationship.
- The application role has ingestion permissions it does not need.

## Operations checklist

- A baseline comparison exists between plain vector RAG and GraphRAG on real multi-hop questions.
- The graph construction model and its lifecycle status are recorded and reviewed.
- Embeddings dimensions match the Neptune Analytics graph.
- The document count per data source is below the limit, or a limit increase is approved.
- The pipeline role handles ingestion, and the application role has retrieval only.
- Knowledge bases are split where audiences or tenants must not share context.
- Teardown deletes the knowledge base before the graph, or uses the `RETAIN` policy.
- Sync runs on a schedule or on S3 change events, and failures raise an alert.
- Graph resources are tagged and appear in cost reports.
- The Region and any cross-Region inference profile match data residency rules.

## Official sources

- [Build a knowledge base with Amazon Neptune Analytics graphs](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-graphs.html)
- [Create an Amazon Bedrock knowledge base with Amazon Neptune Analytics graphs](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-build-graphs-build.html)
- [What is Neptune Analytics?](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/what-is-neptune-analytics.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
