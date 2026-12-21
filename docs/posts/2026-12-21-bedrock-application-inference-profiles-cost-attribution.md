---
date: 2026-12-21
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Inference Profiles
  - Cost Allocation
  - FinOps
  - Multi-tenant
readtime: 7
---

# Architecture: per-tenant cost attribution with Bedrock application inference profiles

When several teams, tenants, or features share one AWS account, the Amazon Bedrock bill shows usage by model but not by owner. Application inference profiles address this. You create a profile for a model, tag it, and invoke the model through the profile's ARN, so usage and cost can be tracked per profile. This article describes how to use them for chargeback and budget control.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-21. Confirm current model support, Regions, quotas, tagging behavior, and pricing in the Amazon Bedrock documentation before you commit to a design.

## What an application inference profile is

According to the Amazon Bedrock documentation, you can create an application inference profile for one Region by specifying a foundation model, or for multiple Regions by specifying a cross-Region (system-defined) inference profile. Usage and cost for requests made through the profile are tracked. The `CreateInferenceProfile` call requires `inferenceProfileName` and `modelSource`. It also accepts `description`, `tags`, and `clientRequestToken`. The response returns an `inferenceProfileArn` that you pass as the model identifier when invoking the model.

## Reference architecture

```mermaid
flowchart TD
    Platform["Platform provisioning job"] --> Create["CreateInferenceProfile with tags"]
    Create --> Registry["Profile registry: tenant to ARN"]
    Request["Tenant request"] --> App["Application"]
    App --> Registry
    Registry --> Invoke["Invoke model with profile ARN"]
    Invoke --> Bedrock["Amazon Bedrock"]
    Bedrock --> Metrics["CloudWatch metrics by profile"]
    Bedrock --> Billing["Cost allocation tags in billing"]
    Metrics --> Alarm["Budget and anomaly alarms"]
    Billing --> Report["Chargeback report"]
```

## Design decisions

### Choose the unit of attribution

A profile per tenant gives the cleanest chargeback but increases the number of resources to manage. A profile per feature or team is cheaper to operate. Pick the unit your finance process uses, and encode it in tags such as `tenant`, `team`, `feature`, and `environment`. For tenant isolation patterns beyond cost, see the [multi-tenant SaaS post](2026-12-06-multi-tenant-agentcore-saas.md).

### Tag at creation and activate the tags for billing

Attach tags when you create the profile. To see them in cost reports, activate them as cost allocation tags in AWS Billing. Tags do not appear in cost data until they are activated, and they apply only going forward, so activate them before the first month you need a report.

### Resolve the profile in one place

Keep a registry that maps a tenant or feature to a profile ARN, and have a single client wrapper look it up. Application code should never hard-code ARNs. A missing mapping should fail the request rather than fall back to an untagged model ID, because the fallback hides spend.

### Combine with cross-Region routing deliberately

A profile built on a cross-Region profile tracks usage across the Regions that profile routes to. Confirm those Regions are acceptable for your data residency rules, as discussed in the [resilient inference post](2026-12-17-resilient-bedrock-inference.md).

### Restrict who can call what

Grant each workload IAM permission to invoke only its own profile ARN. This keeps one tenant's code from consuming another tenant's attribution. Check the documentation for the exact resources your policy must allow, because invoking through a profile can also require access to the underlying model.

## A minimal sketch

```python
import boto3

control = boto3.client("bedrock")
runtime = boto3.client("bedrock-runtime")


def create_profile(tenant: str, model_arn: str) -> str:
    resp = control.create_inference_profile(
        inferenceProfileName=f"{tenant}-chat",
        modelSource={"copyFrom": model_arn},
        tags=[
            {"key": "tenant", "value": tenant},
            {"key": "environment", "value": "prod"},
        ],
    )
    return resp["inferenceProfileArn"]


def ask(profile_arn: str, text: str) -> str:
    resp = runtime.converse(
        modelId=profile_arn,
        messages=[{"role": "user", "content": [{"text": text}]}],
    )
    return resp["output"]["message"]["content"][0]["text"]
```

Treat the code as a starting point. Parameter names and response shapes can change, so check them against the current SDK reference.

## Failure cases to test

- A request for a tenant with no registered profile.
- A tenant role that tries to invoke another tenant's profile.
- Tags that were never activated as cost allocation tags, so the report is empty.
- A profile created on a cross-Region profile that includes a Region your policy does not allow.
- A model change that requires creating a new profile and updating the registry without downtime.
- Quota or throttling limits reached by one tenant while others are idle.

## Operations checklist

- Create profiles through infrastructure as code, with required tags enforced by a policy check.
- Alarm on invocation count, token usage, and throttles per profile.
- Compare the chargeback report with the total Bedrock bill each month, and investigate untagged spend.
- Delete profiles for offboarded tenants after confirming no traffic remains.
- Review the [cost and latency post](2026-12-08-bedrock-cost-latency-optimization.md) for ways to reduce the spend you are now able to see.
- Review the [AgentOps post](2026-12-06-agentops-observability-cost.md) for tracing and cost attribution across agent tool calls.

## Official sources

- [Create an application inference profile](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-create.html)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)
- [Organizing and tracking costs using AWS cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
