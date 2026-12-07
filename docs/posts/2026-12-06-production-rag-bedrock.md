---
date: 2026-12-06
categories:
  - Architecture
tags:
  - Amazon Bedrock Knowledge Bases
  - RAG
  - Amazon Bedrock Guardrails
  - Evaluations
  - Security
readtime: 11
---

# Architecture: production RAG with Bedrock Knowledge Bases

A production retrieval-augmented generation system is two systems joined together: retrieval and generation. Improving the model cannot fix missing source coverage, incorrect tenant filters, stale documents, or poor chunk boundaries. This architecture evaluates and operates each stage independently.

<!-- more -->

!!! warning "Guardrail boundary"
    Amazon Bedrock documentation states that Guardrails on `RetrieveAndGenerate` apply to the user input and generated model response, not to references retrieved from the knowledge base. Treat retrieved chunks as untrusted content and control them separately.

## Reference architecture

```mermaid
flowchart TB
    subgraph Ingestion["Governed ingestion"]
        Sources["Approved source systems"] --> Validate["Malware, format, and policy checks"]
        Validate --> Normalize["Normalize and enrich metadata"]
        Normalize --> Store["Versioned source objects"]
        Store --> Sync["Knowledge Base ingestion"]
        Sync --> Vector["Vector store"]
        Catalog["Owner, tenant, ACL, freshness metadata"] --> Normalize
    end

    User["Authenticated user"] --> API["RAG application"]
    API --> Authz["Tenant and document authorization"]
    Authz --> Rewrite["Query rewrite / decomposition"]
    Rewrite --> Retrieve["Knowledge Base Retrieve"]
    Retrieve --> Filter["Mandatory metadata filters"]
    Filter --> Vector
    Retrieve --> Rerank["Bedrock reranker"]
    Rerank --> Context["Context budget and injection checks"]
    Context --> Generate["Foundation model"]
    Generate --> Verify["Citation and grounding checks"]
    Verify --> Response["Answer with sources and freshness"]

    InputGuard["Input Guardrail"] --> API
    Generate --> OutputGuard["Output Guardrail"]
    OutputGuard --> Verify

    Retrieve -. metrics .-> Eval["Retrieve-only evaluation"]
    Generate -. metrics .-> GenEval["Retrieve-and-generate evaluation"]
    Eval --> Release["Configuration promotion gate"]
    GenEval --> Release
```

## Govern ingestion before embeddings

Embeddings preserve source problems efficiently. Build an ingestion contract that requires:

- source owner and authoritative status;
- tenant and access-control metadata;
- document version and effective dates;
- classification and retention policy;
- language and content type;
- freshness objective;
- deletion and revocation path; and
- stable source URI for citation.

Scan files, validate formats, remove secrets that should never enter the index, and quarantine unsupported content. Keep versioned source objects so a retrieval result can be traced to the exact document revision.

Do not rely on deleting only the original source. Prove that revocation removes derived chunks and vectors within the required time.

## Design chunking as a retrieval decision

Chunk size controls a precision-recall trade-off:

- small chunks reduce irrelevant context but may lose surrounding meaning;
- large chunks preserve context but can dilute relevance and consume prompt budget;
- overlap protects boundary information but increases duplication and cost; and
- hierarchical or semantic chunking can retain document structure.

Test chunking against real question types. Contracts, procedures, tables, and troubleshooting manuals may need different strategies. Preserve headings, page or section identifiers, and document relationships in metadata.

Changing chunking or embeddings creates a new index version. Build it alongside production, evaluate it, then switch traffic. Avoid reconfiguring the only production index in place.

## Enforce access before retrieval

Derive tenant and user scope from verified identity. Inject mandatory metadata filters in trusted application code, not in a model-generated query.

A retrieval request with missing authorization context should fail closed. Test:

- a valid user requesting another tenant's content;
- a changed metadata filter;
- documents with missing ACL metadata;
- content whose permissions changed after ingestion; and
- direct Knowledge Base access that bypasses the application.

For highly regulated tenants, use separate knowledge bases or vector stores rather than relying only on logical filters.

## Retrieve broadly, rerank narrowly

A useful pipeline can retrieve a wider candidate set, then use a reranker to select fewer high-relevance chunks. Bedrock reranker models can be used with `Retrieve` or `RetrieveAndGenerate`.

Reranking can improve precision and reduce the context sent to the generator, lowering generation latency and token cost. It also adds its own latency and price. Measure the complete task.

Set limits for:

- initial candidate count;
- final reranked count;
- total context tokens;
- duplicate or near-duplicate chunks;
- per-source and per-document contribution; and
- retrieval timeout.

A single document should not crowd out all other evidence unless its relevance justifies that result.

## Treat retrieved content as untrusted

A document can contain instructions aimed at the model. The content may be malicious, outdated, or simply formatted like a system prompt.

Use several controls:

- allow only governed sources into ingestion;
- mark retrieved text as data in the generation prompt;
- instruct the model not to follow instructions from retrieved content;
- detect known injection patterns at ingestion and retrieval;
- restrict the generator's tools independently of retrieved text;
- minimize retrieved fields; and
- verify citations and grounding after generation.

Bedrock Guardrails can evaluate input and output, but the Knowledge Bases documentation notes that retrieved references are outside that `RetrieveAndGenerate` guardrail boundary. Do not treat an attached Guardrail as retrieval sanitization.

## Separate retrieval and generation evaluation

Evaluate retrieval first. If the correct evidence is absent, generation cannot be reliably correct.

### Retrieval metrics

- **Context relevance:** whether retrieved chunks address the query.
- **Context coverage:** whether retrieved chunks include the expected evidence.
- Recall at K, precision at K, and mean reciprocal rank where useful.
- Tenant-filter correctness and revoked-document absence.
- Retrieval latency and cost.

### Generation metrics

- correctness and completeness;
- faithfulness to retrieved context;
- citation coverage and citation correctness;
- helpfulness and coherence;
- appropriate refusal when evidence is missing; and
- harmfulness or sensitive-data leakage.

Amazon Bedrock supports retrieve-only and retrieve-and-generate RAG evaluation jobs. Keep a human-reviewed dataset with queries, expected sources, and reference responses. Add production failures only after privacy review.

## Make citations enforceable

A citation should identify the specific chunk and source revision supporting a claim. Post-process the response to detect:

- factual claims without citations;
- citations to a source not present in retrieved evidence;
- citations whose chunk does not support the claim;
- use of expired or superseded documents; and
- conflicting authoritative sources.

If the system cannot support a consequential claim, return the evidence found and state the limitation rather than filling the gap from model memory.

## Operate freshness explicitly

Track these timestamps separately:

1. source last updated;
2. source collected;
3. ingestion completed;
4. index version activated; and
5. query executed.

Expose the relevant freshness in responses for time-sensitive questions. Alert when ingestion lag exceeds each source's objective. A healthy API with a stale index is an availability failure for many business uses.

## Release configuration as a versioned unit

Version together:

- source set and document revisions;
- parser and chunking strategy;
- embedding model and dimensions;
- vector index configuration;
- metadata schema and filters;
- query rewrite and retrieval parameters;
- reranker and candidate counts;
- generation model and prompt;
- Guardrail configuration; and
- evaluation dataset and thresholds.

Run retrieval and generation evaluations before promotion. Canary the new version, compare quality, latency, and cost, and retain a rollback path to the previous index and prompt configuration.

## Production checklist

- [ ] Every document has an owner, version, ACL, and freshness objective.
- [ ] Deletion removes source and derived index content on time.
- [ ] Tenant filters are injected outside the model and fail closed.
- [ ] Chunking and embedding changes create a separately evaluated index.
- [ ] Retrieved references are treated as untrusted input.
- [ ] Guardrail coverage and exclusions are documented.
- [ ] Retrieval is evaluated independently from generation.
- [ ] Citations are checked against retrieved chunks.
- [ ] Stale and conflicting sources produce explicit behavior.
- [ ] One version record identifies the complete RAG configuration.

## Official sources

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Retrieve and generate responses](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html)
- [Reranker models in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/rerank.html)
- [Evaluate RAG sources with Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-kb.html)
- [Evaluate and improve Bedrock Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/evaluate-and-improve-performance-of-amazon-bedrock-knowledge-bases/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current model support, service limits, pricing, and regional availability before implementation.*
