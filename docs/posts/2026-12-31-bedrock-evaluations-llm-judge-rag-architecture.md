---
date: 2026-12-31
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Bedrock Evaluations
  - LLM-as-a-judge
  - RAG
  - Knowledge Bases
readtime: 8
---

# Architecture: scoring models and RAG systems with Amazon Bedrock Evaluations

Teams usually pick a model or a retrieval setup by reading a few outputs and trusting their gut. That breaks down when you compare three models, two chunking strategies, and a prompt change in the same week. Amazon Bedrock Evaluations runs a fixed dataset through the system you want to test and has a second model score the results. This article covers the evaluation job types, what the datasets and built-in metrics look like, and the decisions that make the scores trustworthy.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-31. Supported evaluator and generator models, Regions, quotas, and pricing change over time, so confirm them in the current documentation before you commit to a design.

## What the service provides

According to the documentation, Amazon Bedrock evaluations assess Amazon Bedrock models and knowledge bases, and also models and RAG sources that run outside Amazon Bedrock. The documentation describes four kinds of jobs:

- **Programmatic model evaluation** runs a built-in or custom prompt dataset and computes metrics such as semantic robustness.
- **Human-based model evaluation** sends responses to a team of workers, such as employees or subject-matter experts.
- **Judge-model evaluation** uses a second LLM to score responses and explain each score.
- **RAG evaluation** uses an LLM to score how well a knowledge base or other RAG source retrieves information and generates answers.

This article focuses on the two LLM-based types, because they are the ones you can run on every change.

## Reference architecture

```mermaid
flowchart TD
    Change["Change: model, prompt, chunking, or knowledge base"] --> Pipeline["CI or scheduled pipeline"]
    Dataset["JSONL dataset in Amazon S3"] --> Pipeline
    Pipeline --> Job["Bedrock evaluation job"]
    Job --> Gen["Generator model or knowledge base"]
    Gen --> Judge["Evaluator model scores each response"]
    Judge --> Report["Scores and explanations in S3 output bucket"]
    Report --> Gate["Compare with baseline"]
    Gate -->|Pass| Release["Promote change"]
    Gate -->|Fail| Review["Inspect low-scoring prompts"]
    External["Responses from a non-Bedrock system"] -.-> Dataset
```

## Design decisions

### Pick the job type that matches the question

For a model or prompt comparison, use a judge-model job. The job needs two models: a generator that answers your prompts and an evaluator that scores the answers. You can select a Bedrock model as the generator, or you can supply your own inference responses in the dataset. In the second case Bedrock skips the invoke step and only scores what you provide, which lets you test systems that run outside Bedrock.

For a knowledge base, use a RAG evaluation. The documentation defines two variants:

- **Retrieve only** scores the retrieved passages.
- **Retrieve and generate** scores the retrieved passages and the answer that a response generator model produces from them.

Run retrieve only first. If retrieval is poor, no generator or prompt change will fix the answers. This pairs well with the retrieval-first testing advice in the [GraphRAG design](2026-12-30-bedrock-knowledge-bases-graphrag-architecture.md).

### Choose metrics that match the failure you fear

The built-in metrics for judge-model jobs include correctness, completeness, faithfulness, helpfulness, logical coherence, relevance, following instructions, professional style and tone, harmfulness, stereotyping, and refusal. Each metric uses its own prompt for the evaluator model.

For RAG evaluations the documentation lists separate sets:

| Job type | Built-in metrics |
| --- | --- |
| Retrieve only | Context relevance, context coverage |
| Retrieve and generate | Correctness, completeness, helpfulness, logical coherence, faithfulness, citation precision, citation coverage, harmfulness, stereotyping, refusal |

Context coverage needs ground truth in the dataset. Pick a small set that maps to real risks. A support bot that must cite sources needs the citation metrics. A summarizer that must not invent facts needs faithfulness. You can also define custom metrics for business rules, although the list of evaluator models that support custom metrics differs from the built-in list. Check both lists.

### Build the dataset like a test suite

Datasets live in Amazon S3 as JSON Lines files, with up to 1,000 prompts per job. For a judge-model job, each line has a `prompt`, and optionally a `referenceResponse` and a `category`. The documentation says the reference response is used for the correctness and completeness metrics, and that these metrics also work without it. The `category` field produces scores per category, so use it to separate, for example, billing questions from policy questions.

```json
{"prompt": "What is the refund window for annual plans?", "category": "billing", "referenceResponse": "Annual plans can be refunded within 30 days of purchase."}
```

The example is illustrative. When you bring your own responses, each line also carries `modelResponses` with one `response` and a `modelIdentifier`, and judge-model jobs accept one unique identifier per job. Take prompts from real traffic, add the failures you have seen, and keep the set under version control. The [evaluation and regression pipeline](2026-12-11-agent-evaluation-regression-pipeline.md) article covers how to grow and gate on such a set.

### Treat the judge as a versioned dependency

The evaluator model decides every score, so changing it changes your baseline. The documentation lists supported evaluator models, including Amazon Nova, Anthropic Claude, OpenAI, Meta Llama, and Mistral models, and notes that cross-Region inference profiles are supported for the listed models. Choose a judge, record its model ID, and re-baseline when you change it. Prefer a judge that is not the same model as the generator, because a model may rate its own style more kindly. Spot check the explanations that come with the scores. The console shows explanations for the first five prompts, and the full report goes to the S3 bucket you name.

### Keep human review for what the judge cannot settle

LLM judges scale well and are consistent, but they inherit model bias. Use human-based jobs, or a manual sample, for new domains, for safety-sensitive categories, and for prompts where the judge's explanation looks shaky. Note that CORS configuration on the output bucket is required for human-based jobs but, per the documentation, not for LLM-as-a-judge jobs.

### Protect the data and the budget

A job reads your prompts and, for RAG, your documents' content, and writes results to S3. Give the job's service role access only to the dataset prefix, the output prefix, and the specific models and knowledge base it needs. Evaluation calls the generator and the evaluator for every prompt, so cost grows with dataset size, number of metrics, and number of models compared. Run the full set on release candidates and a smaller smoke set on every pull request. See the [cost attribution design](2026-12-21-bedrock-application-inference-profiles-cost-attribution.md) to tag and report this spend separately from production traffic.

## Failure cases to test

- The evaluator model is retired or swapped, and scores shift without any product change.
- The dataset has more than 1,000 prompts and the job is rejected.
- Reference responses are stale, and correct answers score as wrong.
- A metric needs ground truth, such as context coverage, and the dataset omits it.
- The judge and generator are the same model, and scores look better than user feedback suggests.
- The average score holds steady while one category regresses.
- A RAG answer scores well on helpfulness but cites the wrong passage.
- Bring-your-own responses use two different model identifiers in one judge-model job.
- The evaluation role can read buckets or knowledge bases it does not need.

## Operations checklist

- A versioned S3 dataset exists with categories and reference responses where they matter.
- Each job type is chosen for its question: judge model, retrieve only, or retrieve and generate.
- Metrics map to named product risks, and custom metrics cover business rules.
- The evaluator model ID is recorded, and baselines are rebuilt when it changes.
- Scores are reported per category, not only as a global average.
- A smoke dataset runs on each change and the full dataset runs before release.
- Humans review a sample of low and high scoring responses each cycle.
- The job role has least-privilege access, and results buckets are encrypted.
- Evaluation spend is tagged and reviewed.

## Official sources

- [Evaluate the performance of Amazon Bedrock resources](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html)
- [Evaluate model performance using another LLM as a judge](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-judge.html)
- [Evaluate the performance of RAG sources using Amazon Bedrock evaluations](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-kb.html)
- [Use metrics to understand model performance](https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-metrics.html)
- [Use metrics to understand RAG system performance](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html)
- [Create a prompt dataset for a judge-model evaluation job](https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-prompt-datasets-judge.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
