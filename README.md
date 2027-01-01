# AWS AI News

An independent MkDocs publication covering AWS artificial intelligence and machine learning service announcements and architecture. The site starts with AWS re:Invent 2026 news and practical reference designs for production agents, enterprise data, secure tools, SaaS isolation, disaster recovery, AgentOps, multi-agent orchestration, RAG, real-time voice, evaluation pipelines, agent identity, prompt release management, multimodal content pipelines, and shared MCP tool gateways.

## What is included

- Material for MkDocs blog with search, archives, categories, tags, light mode, and dark mode
- AWS re:Invent 2026 AI announcement roundup
- Production agent platform architecture using Amazon Bedrock AgentCore
- Governed enterprise data agent architecture using AWS Context
- Zero-trust agent tool architecture using AgentCore Gateway, AWS WAF, and AWS IAM
- Multi-tenant SaaS agent architecture with pool, silo, and bridge isolation
- Warm-standby disaster recovery architecture for AgentCore
- AgentOps architecture for observability, evaluation, and cost control
- Multi-agent supervisor and specialist orchestration architecture
- Production RAG architecture with Bedrock Knowledge Bases
- Real-time voice agent architecture with Amazon Nova 2 Sonic
- Layered safety architecture with Amazon Bedrock Guardrails
- Short-term and long-term memory architecture for AI agents
- Human-in-the-loop approval architecture for agent actions
- Evaluation and regression pipeline architecture for GenAI applications
- Agent identity and delegated user access architecture
- Prompt versioning and safe release architecture for GenAI applications
- Multimodal content pipeline architecture with Amazon Bedrock Data Automation
- Shared tool gateway architecture for agents with MCP and Amazon Bedrock AgentCore
- Offline GenAI workload architecture with Amazon Bedrock batch inference
- Per-tenant cost attribution with Amazon Bedrock application inference profiles
- Prompt design for Amazon Bedrock prompt caching
- Streaming responses from Amazon Bedrock with ConverseStream
- Safe adoption of Amazon Bedrock intelligent prompt routing
- Production-traffic distillation with Amazon Bedrock Model Distillation
- Safe agent releases with AgentCore Runtime versions, endpoints, and platform V2
- Verifying LLM answers against business rules with Automated Reasoning checks in Bedrock Guardrails
- Orchestrating prompts, knowledge bases, and agents as versioned workflows with Amazon Bedrock Flows
- Safe web browsing for agents with Amazon Bedrock AgentCore Browser
- Multi-hop question answering with GraphRAG in Amazon Bedrock Knowledge Bases and Amazon Neptune Analytics
- Scoring models and RAG systems with LLM-as-a-judge in Amazon Bedrock Evaluations
- Deterministic tool authorization for agents with Policy in Amazon Bedrock AgentCore
- Original Mermaid architecture diagrams
- Independent-publication and trademark disclaimers
- Strict build validation
- GitHub Actions workflow for GitHub Pages

## Run locally

Python 3.11 or newer is required.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --requirement requirements.txt
mkdocs serve
```

Open `http://127.0.0.1:8000/AWS-AI/`.

## Validate a production build

```bash
mkdocs build --strict
```

The generated site is written to `site/`, which is excluded from version control.

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` builds and deploys the site whenever a change reaches `main`. Before the first deployment, set the repository's Pages source to **GitHub Actions** under **Settings → Pages**.

The configured site URL is:

`https://roshnikasliwal.github.io/AWS-AI/`

## Add a post

Create a Markdown file under `docs/posts/` with front matter like this:

```yaml
---
date: 2026-12-02
categories:
  - AWS re:Invent
tags:
  - Amazon Bedrock
---

# Post title

A short introduction shown on the post page.

<!-- more -->

The rest of the article.
```

Use official sources, state whether features are generally available or in preview, and include the date on which the information was checked.

## Disclaimer

This project is not affiliated with, sponsored by, or endorsed by Amazon Web Services. Amazon Web Services, AWS, and AWS service names are trademarks of Amazon.com, Inc. or its affiliates.
