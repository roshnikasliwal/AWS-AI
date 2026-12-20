---
date: 2026-12-20
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - Code Interpreter
  - AI Agents
  - Sandboxing
  - Security
readtime: 7
---

# Architecture: safe code execution for agents with AgentCore Code Interpreter

Agents that analyze data, convert files, or check their own arithmetic often need to run code. Running model-written code inside your application process is risky, because the code is untrusted input. Amazon Bedrock AgentCore Code Interpreter provides an isolated, managed environment where an agent can execute code and return the results. This article describes how to wrap that capability with the controls a production agent needs: input staging, output validation, session lifecycle, and audit.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Check the current Amazon Bedrock AgentCore documentation for supported languages, session limits, network options, quotas, Regions, and pricing before you commit to a design.

## When code execution helps

| Task | Code execution a good fit? | Reason |
| --- | --- | --- |
| Statistics over a CSV the user uploaded | Yes | Models are unreliable at arithmetic over large tables |
| Chart generation | Yes | Output is a file, not text |
| File format conversion | Yes | Deterministic libraries beat free-form generation |
| Looking up a customer record | No | Use a governed tool with typed inputs |
| Calling internal APIs | No | Use a gateway with authorization, as in the [MCP tool gateway post](2026-12-16-mcp-tool-gateway-agentcore.md) |

## Reference architecture

```mermaid
flowchart TD
    User["User request"] --> Agent["Agent runtime"]
    Agent -->|Plan includes computation| Policy["Execution policy check"]
    Policy --> Stage["Stage input files from S3"]
    Stage --> Session["Code Interpreter session"]
    Session --> Run["Run model-written code"]
    Run --> Collect["Collect stdout and output files"]
    Collect --> Validate["Validate and size-limit output"]
    Validate --> Agent
    Session --> Close["Stop session"]
    Policy --> Audit["Audit log"]
    Run --> Audit
    Validate --> Audit
```

## Design decisions

### Treat generated code as untrusted

The sandbox is the security boundary, so keep it the only place model-written code runs. Do not `exec` generated code in the agent process, a Lambda function with broad permissions, or a build host.

### Stage only what the task needs

Copy the specific files the user supplied into the session. Do not mount a whole bucket. Keep credentials for your own systems out of the session, so the code cannot reach data it was not given.

### Decide network access deliberately

Check which network modes the service offers. Default to the most restrictive option. If a task needs a package that is not preinstalled, prefer a vetted, pre-approved set over open internet access from generated code.

### Scope sessions to a user and a task

Create a session per conversation or per task, tag it with the user and tenant, and stop it when the task ends. Do not share one session across users, because files and variables persist within a session. For tenant isolation patterns, see the [multi-tenant SaaS post](2026-12-06-multi-tenant-agentcore-saas.md).

### Put limits around execution

Set a timeout per call and a cap on calls per task. Reject outputs above a size threshold. A model stuck in a retry loop should hit your budget before it hits your invoice.

### Validate what comes back

Output files and text go back into the model context or to the user. Check file types, scan for sensitive data where your policy requires it, and parse structured results against a schema, as described in the [structured output post](2026-12-18-structured-output-validation-bedrock.md).

### Require approval for risky tasks

Reading a user's own file and computing a sum is low risk. Writing results to a system of record is not. Route those writes through the [approval flow](2026-12-10-human-in-the-loop-agent-approvals.md) instead of letting the sandbox write directly.

## A minimal sketch

```python
import boto3

client = boto3.client("bedrock-agentcore")

MAX_OUTPUT_BYTES = 200_000


def run_snippet(code: str, user_id: str):
    session = client.start_code_interpreter_session(
        codeInterpreterIdentifier="aws.codeinterpreter.v1",
        name=f"task-{user_id}",
        sessionTimeoutSeconds=900,
    )
    session_id = session["sessionId"]
    try:
        resp = client.invoke_code_interpreter(
            codeInterpreterIdentifier="aws.codeinterpreter.v1",
            sessionId=session_id,
            name="executeCode",
            arguments={"language": "python", "code": code},
        )
        chunks = []
        for event in resp["stream"]:
            chunks.append(str(event))
            if sum(len(c) for c in chunks) > MAX_OUTPUT_BYTES:
                raise ValueError("Output exceeds limit")
        return "".join(chunks)
    finally:
        client.stop_code_interpreter_session(
            codeInterpreterIdentifier="aws.codeinterpreter.v1",
            sessionId=session_id,
        )
```

Treat the code as a starting point. Operation names, parameters, and the response shape can differ from this sketch, so check them against the current SDK reference.

## Failure cases to test

- Generated code that loops forever or allocates large amounts of memory.
- Code that tries to read files you did not stage.
- Code that attempts outbound network calls when network access should be blocked.
- A session that is not stopped because the agent crashed mid-task.
- An output file that is far larger than expected or has a mismatched file type.
- Two users whose requests arrive at the same time, to confirm that no state is shared.
- A prompt that asks the model to print environment variables or credentials.

## Operations checklist

- Always stop sessions in a `finally` block, and run a sweeper for sessions older than your maximum task time.
- Log the code, session ID, user, tenant, and result size for every execution. Redact sensitive values.
- Alarm on execution error rate, timeout rate, and sessions per user.
- Give the agent's IAM role only the permissions to start, invoke, and stop sessions.
- Re-run your evaluation set when you change the model or the execution policy.
- Review the [AgentOps post](2026-12-06-agentops-observability-cost.md) for tracing and cost attribution across tool calls.

## Official sources

- [Amazon Bedrock AgentCore documentation](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/)
