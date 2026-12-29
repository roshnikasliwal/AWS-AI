---
date: 2026-12-29
categories:
  - Architecture
tags:
  - Amazon Bedrock AgentCore
  - AgentCore Browser
  - Agent Security
  - Observability
  - Web Automation
readtime: 8
---

# Architecture: letting agents use websites safely with Amazon Bedrock AgentCore Browser

Some systems have no API. An agent that must fill a supplier portal form, read a dashboard, or check a status page needs a browser. Running that browser on an application server or a laptop mixes untrusted web content with your own network and credentials. Amazon Bedrock AgentCore Browser provides a managed, isolated browser for this job. This article covers the session model, the security and observability controls, and the design decisions that matter before an agent touches a real website.

<!-- more -->

!!! note "Verify before building"
    This article describes a design pattern. Information checked against the AWS documentation on 2026-12-29. Web Bot Auth is documented as a preview feature based on a draft IETF protocol, and its details may change. Confirm Region availability, quotas, and pricing in the AgentCore documentation before you commit to a design.

## What the service provides

According to the documentation, AgentCore Browser runs in a containerized environment that keeps web activity separate from your systems. Each session runs in a dedicated microVM with its own CPU, memory, and filesystem. When the session ends, the microVM is terminated and its memory is sanitized, so one user's session cannot read another's data.

The workflow has four steps:

1. Create a browser tool, or use the AWS managed browser with the ID `aws.browser.v1`.
2. Start a session. The default timeout is 15 minutes and the maximum is 8 hours. A single browser tool can run multiple sessions at once, up to 500.
3. Drive the browser through a WebSocket-based automation endpoint. Libraries such as Playwright, browser-use, Strands, or Nova Act can sit on top of it. A separate live view endpoint lets a person watch and take over.
4. Stop the session to release resources and avoid charges. Sessions also end when the timeout expires.

## Managed browser or custom browser

The managed browser is pre-created in each Region where AgentCore is available and uses the most restrictive default configuration. A custom browser lets you choose the network setting, session recording to Amazon S3, an IAM execution role, and managed browser policies. Session recording is available only for custom browsers. The documentation lists the public network mode as the supported network setting, and it points to VPC configuration for AgentCore tools when you need network-layer control.

## Reference architecture

```mermaid
flowchart TD
    User["User request"] --> Agent["Agent on AgentCore Runtime"]
    Agent --> Check{"Allowed task and site?"}
    Check -->|"no"| Refuse["Refuse or ask a human"]
    Check -->|"yes"| Start["StartBrowserSession on custom browser"]
    Start --> VM["Isolated session microVM"]
    Profile["Browser profile: saved cookies"] -.-> VM
    Policy["Managed enterprise policies from S3"] -.-> VM
    VM --> Proxy["Optional customer proxy with stable egress IP"]
    Proxy --> Web["Target website"]
    Agent <-->|"Automation stream"| VM
    Human["Operator"] <-->|"Live view"| VM
    VM -.-> Rec["Session recording in S3"]
    VM -.-> Metrics["CloudWatch metrics"]
    Agent --> Stop["StopBrowserSession"]
    Stop --> Result["Extracted data returned to the agent"]
```

## Design decisions

### Treat page content as untrusted input

A web page can contain text that tries to instruct the model. The browser isolation protects your infrastructure, but it does not stop the agent from reading and following such text. Keep the agent's permissions narrow, validate what it extracts before you act on it, and require approval for irreversible actions such as payments or account changes. See the [human-in-the-loop approval design](2026-12-10-human-in-the-loop-agent-approvals.md) and the [zero-trust tool design](2026-12-06-zero-trust-agent-tools.md).

### Give the browser role the least access

The execution role of a custom browser defines which AWS resources the browser tool can reach. For recording, the documentation lists `s3:PutObject`, `s3:ListMultipartUploadParts`, and `s3:AbortMultipartUpload` on the recording prefix, with an `aws:ResourceAccount` condition. The role's trust policy should name the `bedrock-agentcore.amazonaws.com` service and restrict `aws:SourceAccount` and `aws:SourceArn`. Separate the identities that create browsers from the identities that start sessions. A caller that only runs tasks needs `StartBrowserSession`, `StopBrowserSession`, and the stream actions on specific browser ARNs.

### Set the timeout to the task, not the maximum

The default timeout is 15 minutes. A longer timeout keeps a compromised or stuck session alive longer and keeps billing running. Choose a timeout from the measured duration of the task, stop the session explicitly in a `finally` block, and alert on sessions that reach their timeout.

```python
import boto3

REGION = "us-east-1"
dp = boto3.client("bedrock-agentcore", region_name=REGION)

BROWSER_ID = "aws.browser.v1"  # or the ID of your custom browser

def run_browser_task(task_fn):
    session = dp.start_browser_session(
        browserIdentifier=BROWSER_ID,
        name="invoice-status-check",
        sessionTimeoutSeconds=600,
    )
    session_id = session["sessionId"]
    try:
        # task_fn connects to the automation stream for this session,
        # for example through Playwright, and returns extracted data.
        return task_fn(session_id)
    finally:
        dp.stop_browser_session(
            browserIdentifier=BROWSER_ID,
            sessionId=session_id,
        )
```

Check the parameter names against the current SDK reference before you use this sketch.

### Reuse logins with browser profiles, and protect them

A browser profile saves cookies and local storage from a session. A later session that loads the profile stays logged in, so the agent does not repeat the sign-in. The documentation notes several behaviors to design around:

- Profile data is saved only when you call the save operation. Save before you end the session.
- A save overwrites the previous profile data.
- A profile applies only to sessions started after the save. Running sessions keep the state they started with.
- A profile can hold authentication cookies, so restrict `CreateBrowserProfile`, `GetBrowserProfile`, `SaveBrowserSessionProfile`, and `DeleteBrowserProfile` with IAM.

Use one profile per tenant or per user identity. A shared profile gives every caller the same logged-in account. This ties into the [multi-tenant isolation design](2026-12-06-multi-tenant-agentcore-saas.md) and the [delegated access design](2026-12-12-agent-identity-delegated-access.md).

### Enforce browser behavior with managed policies

Enterprise policies use the Chromium policy mechanism. You store JSON policy files in an S3 bucket in the same Region as the browser, and you can reference up to 10 files. Managed policies are set with `CreateBrowser`, apply to every session of that browser, and cannot be overridden. Recommended policies are set per session with `StartBrowserSession` and have lower precedence. The documentation's example managed file turns off autofill and password saving. Put the rules that must always hold, such as disabling the password manager, in managed policies. Keep per-task preferences in recommended policies.

### Use a proxy for stable egress, and a VPC for enforcement

Some sites allowlist IP addresses or force re-authentication when the source IP changes. AgentCore Browser can route traffic through your own HTTP or HTTPS proxy, which gives a known egress IP. Proxy credentials come from AWS Secrets Manager, and `GetBrowserSession` returns only the secret ARN. The documented limits shape the design:

- Proxy settings are applied as a Chromium flag at session start. They are a browser-level setting, not a network-level control, and the documentation says they do not guarantee that all traffic transits the proxy.
- Only HTTP and HTTPS proxies are supported, with basic authentication or none. SOCKS and NTLM are not supported.
- The limit is 5 proxies per session and 100 domain patterns per proxy. Both are adjustable.
- Connectivity is not validated when the session starts, so errors show up at runtime.

If you need guaranteed network-layer control, the documentation points to deploying the tool in your VPC.

### Plan for bot defenses

Anti-bot systems often block legitimate agents. Web Bot Auth, in preview, signs each request with a private key and adds `Signature`, `Signature-Agent`, and `Signature-Input` headers. Supported bot control vendors can verify the signature. The documentation states that it only helps on sites that use those vendors, and that site owners keep full control of their policies. Do not design a flow that assumes a CAPTCHA will never appear. Provide a human takeover path through live view, or fail the task cleanly. Respect each site's terms of use and robots policy.

### Record sessions for audit and debugging

Session recording captures DOM changes, user actions, console logs, Chrome DevTools Protocol events, and network events. Recordings go to your S3 bucket and can be replayed in the console. The session data has a 30-day retention TTL according to the documentation. Recordings can contain personal data, passwords typed into forms, and page content, so apply bucket encryption, access controls, and a lifecycle rule. Combine recordings with CloudWatch metrics and the traces described in the [AgentOps design](2026-12-06-agentops-observability-cost.md).

## Failure cases to test

- A page contains hidden text that tells the agent to visit another site or reveal data.
- The task exceeds the session timeout and the session ends mid-form.
- The agent code fails and never calls `StopBrowserSession`.
- A profile overwritten by a concurrent save loses a valid login.
- A shared profile exposes one user's account to another user's task.
- A site shows a CAPTCHA and the agent loops on it.
- The proxy is unreachable, and the first request fails at runtime.
- A recording bucket is readable by more principals than the agent role.
- The session count approaches the 500-session limit during a traffic spike.
- The agent submits a form twice after a retry.

## Operations checklist

- Each task type has an allowlist of sites and a maximum session timeout.
- Browser creation and session start use separate IAM roles with least privilege.
- The execution role trust policy restricts source account and source ARN.
- Managed policies cover rules that must never be disabled.
- Profiles are scoped per tenant or user, and profile access is audited.
- Sessions are stopped in a `finally` path, and timeouts raise an alert.
- Irreversible actions require approval, with a live view takeover available.
- Recordings are encrypted, access controlled, and expire on a schedule.
- Extracted data is validated before it reaches downstream systems.
- Preview features such as Web Bot Auth have a fallback plan.

## Official sources

- [Interact with web applications using Amazon Bedrock AgentCore Browser](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-tool.html)
- [AgentCore Browser fundamentals](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-resource-session-management.html)
- [Using Browser Tool](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-using-tool.html)
- [Session recording and replay](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-session-recording.html)
- [Using browser profiles](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-profiles.html)
- [Using browser proxies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-proxies.html)
- [Using browser enterprise policies](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-enterprise-policies.html)
- [Reducing CAPTCHAs with Web Bot Auth](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/browser-web-bot-auth.html)

*Editorial note: This independent architecture article summarizes and interprets official AWS material. Content was rephrased for compliance with licensing restrictions. Validate current service behavior, release status, regional availability, and limits before implementation.*
