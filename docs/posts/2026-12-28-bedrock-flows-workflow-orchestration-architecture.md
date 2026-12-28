---
date: 2026-12-28
categories:
  - Architecture
tags:
  - Amazon Bedrock
  - Bedrock Flows
  - Workflow Orchestration
  - Bedrock Guardrails
  - Prompt Management
readtime: 8
---

# Architecture: orchestrating prompts, knowledge bases, and agents as versioned workflows with Amazon Bedrock Flows

Many generative AI features are not one model call. They are a sequence: classify the request, retrieve context, draft an answer, call a function, apply safety checks. Amazon Bedrock Flows lets you define that sequence as a graph of nodes and run it through one API. This article covers the building blocks, how to release a flow safely, how to observe it, and where the documented limits and preview features change the design.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-28. Some capabilities described here, such as flow executions, multi-turn conversations, and the inline code node, are documented as preview releases and subject to change. Confirm Region and model support, quotas, and pricing in the Amazon Bedrock Flows documentation before you commit to a design.

## What a flow is

According to the documentation, a flow consists of a name, a description, permissions, a set of nodes, and connections between them. When you invoke a flow, the input travels through the nodes until it reaches an output node, and the response carries the final output. You can build a flow in the visual Flow builder in the console or manage it through the APIs.

Two connection types exist. A data connection sends the output of one node to the input of another. A conditional connection sends data to a downstream node only if a condition in a condition node is met. Each node input uses an expression to pick the relevant part of the whole upstream input, and Amazon Bedrock validates the result against the declared data type at runtime.

Pricing follows the resources you use. A flow with a prompt node is charged for the model invocation it makes, as the documentation states.

## Node types and what they are for

| Group | Node | Use |
| --- | --- | --- |
| Logic | Flow input, flow output | Every flow has exactly one input node. A flow can have several output nodes when it has several branches. |
| Logic | Condition | Routes to different branches based on expressions. A default outcome is required. |
| Logic | Iterator, collector | Process array items one by one, then gather the results into an array. |
| Logic | DoWhile loop | Repeat a body of nodes while a condition holds. `maxIterations` defaults to 10 and must be positive. |
| Data | Prompt | Runs a prompt defined inline or taken from Prompt management. Supports a guardrail. |
| Data | Agent | Calls an Amazon Bedrock agent. |
| Data | Knowledge base | Queries a knowledge base. A guardrail applies only when the node generates a response from retrieved results. |
| Data | S3 storage, S3 retrieval | Write to and read from Amazon S3. |
| Data | Lambda function | Runs your code in AWS Lambda, including in another account with extra setup. |
| Data | Inline code | Runs Python 3 in an AWS managed environment with no internet access. Preview release. |
| Data | Lex | Sends an utterance to an Amazon Lex bot. |

The iterator node processes items sequentially, not in parallel. Plan latency accordingly for large arrays.

## Reference architecture

```mermaid
flowchart TD
    Req["Application request"] --> Alias["InvokeFlow on a production alias"]
    Alias --> Ver["Immutable flow version N"]
    Ver --> In["Flow input node"]
    In --> Cls["Prompt node: classify intent"]
    Cls --> Cond{"Condition node"}
    Cond -->|"policy question"| KB["Knowledge base node with guardrail"]
    Cond -->|"order lookup"| Fn["Lambda node: read order data"]
    Cond -->|"default"| Gen["Prompt node with guardrail"]
    Fn --> Fmt["Prompt node: write the reply"]
    KB --> Out["Flow output node"]
    Fmt --> Out
    Gen --> Out
    Out --> Resp["Streamed response events"]
    Ver -.-> Trace["Trace events per node"]
    Trace -.-> Logs["Your logging and dashboards"]
    Draft["DRAFT and test alias"] --> Tests["Regression tests"]
    Tests --> Promote["Create version, move alias"]
    Promote --> Alias
```

## Design decisions

### Choose a flow when the sequence is fixed

A flow fits workflows where you know the steps in advance and want each one visible and testable. An agent fits tasks where the model should decide which tools to call. The two combine: an agent node lets a flow delegate one step to an agent. For the broader choice between patterns, see the [multi-agent orchestration design](2026-12-06-multi-agent-orchestration.md).

### Put conditions and defaults first

Before a test run, Amazon Bedrock verifies that all nodes are connected, at least one output node exists, input and output types match, and condition expressions are valid with a default outcome. These checks fail fast, but they do not check content quality. A classifier prompt that returns an unexpected label falls through to the default branch. Make the default branch a safe one, such as a general answer with a guardrail or a clarifying question.

### Apply guardrails at the node level

The documentation lists two nodes that accept a `guardrailConfiguration`: the prompt node and the knowledge base node. For the knowledge base node, the guardrail applies only when the node uses `RetrieveAndGenerate`, so a `modelId` is required. A flow is therefore not covered end to end by default. Nodes such as Lambda, agent, and inline code have no guardrail setting in this list. If a Lambda node returns text that goes straight to the user, add a prompt node with a guardrail after it or validate in your application. See the [layered Guardrails design](2026-12-07-bedrock-guardrails-layered-safety.md).

### Bound every loop

A DoWhile node stops when its condition turns false or when `maxIterations` is reached. The default is 10. Set a value that matches the cost you accept, because each pass through a prompt node is a model call. Treat hitting the limit as a result your flow handles, for example by routing to a fallback output.

### Release with versions and aliases

When you create a flow, you get a working draft (`DRAFT`) and a test alias (`TSTALIASID`) that points to it. Versions are numbered from 1 and are immutable snapshots. An alias points to a version, and your application calls `InvokeFlow` on the alias. To roll back, point the alias to an earlier version. This is the same release discipline described in [prompt versioning](2026-12-13-prompt-versioning-release-management.md), and it applies to prompts used by prompt nodes too.

```python
import boto3

runtime = boto3.client("bedrock-agent-runtime")

def run_flow(flow_id, alias_id, text):
    resp = runtime.invoke_flow(
        flowIdentifier=flow_id,
        flowAliasIdentifier=alias_id,
        inputs=[{
            "content": {"document": text},
            "nodeName": "FlowInputNode",
            "nodeOutputName": "document",
        }],
        enableTrace=True,
    )
    outputs, traces, reason = [], [], None
    for event in resp["responseStream"]:
        if "flowOutputEvent" in event:
            outputs.append(event["flowOutputEvent"]["content"]["document"])
        elif "flowTraceEvent" in event:
            traces.append(event["flowTraceEvent"])
        elif "flowCompletionEvent" in event:
            reason = event["flowCompletionEvent"]["completionReason"]
    return outputs, traces, reason
```

A flow with several output nodes can return several `flowOutputEvent` objects. Check the `completionReason` before you trust the result. The multi-turn documentation shows `SUCCESS` and `INPUT_REQUIRED` as values.

### Use traces as the observability source

Set `enableTrace` to true and each output event arrives with a `flowTraceEvent`. The documentation describes three event types: node input, node output, and condition node result. Each includes the node name and a timestamp, and events downstream of an iterator carry an `iterationIndex`. Store the node name, the satisfied condition names, and the duration between input and output events. These show which branch ran and where time went. Feed them into the dashboards described in the [AgentOps design](2026-12-06-agentops-observability-cost.md). Traces contain node inputs and outputs, so treat them as sensitive data.

### Pick the invocation mode by duration

A synchronous `InvokeFlow` call runs until the flow finishes or times out at one hour. Flow executions, a preview feature, run a flow asynchronously. Individual nodes can run up to five minutes and the entire flow up to 24 hours. You start one with `StartFlowExecution`, poll `GetFlowExecution` for `Running`, `Succeeded`, `Failed`, `TimedOut`, or `Aborted`, and read results with `ListFlowExecutionEvents`. Finished executions are deleted after 90 days. Inline code nodes are not supported in asynchronous execution. For the surrounding queue and callback design, see [event-driven async agent workflows](2026-12-14-event-driven-async-agent-workflows.md).

### Handle multi-turn input deliberately

In the multi-turn preview, an agent node can pause the flow to ask the user for more information. The stream then contains a `FlowMultiTurnInputRequestEvent` followed by a completion event whose reason is `INPUT_REQUIRED`. Your client keeps the `executionId` and calls `InvokeFlow` again with the answer. Your code must handle this loop, or the user sees a flow that ends without an answer. The documentation notes that its sample client does not manage other agent requests, such as Lambda function calls.

## Failure cases to test

- A classifier returns an unexpected label, and the flow takes the default branch.
- A Lambda node returns unfiltered text that reaches the user without a guardrail.
- A DoWhile loop reaches `maxIterations` without meeting its goal.
- A large array in an iterator node makes the flow exceed the one-hour synchronous limit.
- A type mismatch between a node output and the next node input fails at runtime.
- The alias points to the working draft in production, so edits change live behavior.
- A client ignores `INPUT_REQUIRED` and treats the response as final.
- An asynchronous execution ends as `TimedOut` or `Failed`, and no one polls the status.
- Trace data is logged in plain text and exposes user content.
- A flow is updated while an asynchronous execution runs. Use the execution snapshot to see which definition ran.

## Operations checklist

- Production applications call an alias that points to a numbered version.
- Every condition node has a default outcome that is safe.
- Prompt and knowledge base nodes that produce user-facing text have a guardrail.
- Every DoWhile node has an explicit `maxIterations` and a fallback path.
- Regression tests run against the draft before a version is created, using the approach in the [evaluation pipeline](2026-12-11-agent-evaluation-regression-pipeline.md).
- Clients handle `flowCompletionEvent` reasons, including `INPUT_REQUIRED`.
- Traces are stored with access controls and a retention period.
- The flow service role has least-privilege access to each node's resource.
- Preview features are tracked and have a fallback plan.
- Model invocation cost per node is monitored, because each prompt node is billed as a model call.

## Official sources

- [Build an end-to-end generative AI workflow with Amazon Bedrock Flows](https://docs.aws.amazon.com/bedrock/latest/userguide/flows.html)
- [Key definitions for Amazon Bedrock Flows](https://docs.aws.amazon.com/bedrock/latest/userguide/key-definitions-flow.html)
- [Node types for your flow](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-nodes.html)
- [Include guardrails in your flow](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-guardrails.html)
- [Test a flow](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-test.html)
- [Track each step in your flow by viewing its trace](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-trace.html)
- [Deploy a flow using versions and aliases](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-deploy.html)
- [Run flows asynchronously with flow executions](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-create-async.html)
- [Converse with an Amazon Bedrock flow](https://docs.aws.amazon.com/bedrock/latest/userguide/flows-multi-turn-invocation.html)
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
