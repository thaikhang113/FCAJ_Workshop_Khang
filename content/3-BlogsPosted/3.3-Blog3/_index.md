---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON BEDROCK AGENTCORE HARNESS FOR ENTERPRISES: EMPOWERING EACH DEPARTMENT TO FRAME ITS OWN AI AGENT

> **Author:** Cao Thai Khang  
> **Published Date:** 11/29/2026  
> **Original Post on AWS Study Group:** [View on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2353321138766178/)

Previously, I explored **AgentCore Harness** on **Amazon Bedrock** from an individual perspective: one builder, one agent, one small lab. Today, let’s zoom out to the enterprise level: what happens when an entire company wants to roll out AI agents across every department? Is Harness mature enough to let each team build its own agent without breaking enterprise governance? The answer is **yes**—and that is precisely what Harness was designed for.

---

### 1. The Enterprise Challenge: Everyone Needs Agents, Not Fragmented Silos

Picture a company with 5 departments—**HR, Finance, Customer Support, Operations**, and **Engineering**:
* **HR** needs an agent to screen CVs, summarize candidates, and look up internal policies.
* **Finance** needs an agent to reconcile invoices, check receivables, and compile reports.
* **Customer Support** needs an agent to look up orders, handle complaints, and draft replies.
* **Operations** needs an agent to monitor logs, detect anomalies, and recommend remediation.
* **Engineering** needs an agent to read API docs, write scripts, and validate configurations.

If every team builds agents using different frameworks, custom memory layers, and ad-hoc orchestration loops, the company ends up with 5 disconnected silos—no visibility into which APIs are called, who can invoke which agent, or whether sensitive data leaks across departments. This is not a *"how smart is the model"* problem; it is an **operations and governance** problem.

**AgentCore Harness** turns agent creation from "writing orchestration code" into **governed declarative configuration**: each department defines its own harness while running on a shared runtime, identity, and observability platform.

---

### 2. One Harness per Department: Customization Within Shared Guardrails

A Harness cleanly decouples each department's **domain knowledge** from shared cloud infrastructure using declarative fields (`model`, `system prompt`, `tools`, `skills`, `memory`):

* **Models & Tools:** Centrally governed by Platform/CCoE (approved models and allowlisted tools only).
* **Skills:** Where each department owns its domain logic—markdown guides and scripts loaded from **built-in AWS Skills, Git (HTTPS), Amazon S3**, or **filesystem paths**.
* **System Prompt:** Defines the agent's persona and departmental context.

HR maintains leave/policy skills, Finance maintains reconciliation skills, and Support maintains refund skills in their own S3 buckets, while Platform/CCoE operates runtime, memory, identity, and gateway centrally—achieving **controlled self-service**.

---

### 3. Five Guardrail Layers Keeping Every Harness Within Bounds

1. **Session Isolation:** Each harness session runs inside an isolated **Firecracker microVM** with dedicated CPU, memory, and filesystem—preventing cross-department data leakage when Finance and HR agents run concurrently.
2. **Identity & Execution Role (Outbound Auth):** Each harness uses its own IAM execution role defining exactly which S3 buckets, Lambda functions, or databases it can reach.
3. **Inbound Auth (Caller Verification):** Supports **SigV4 (IAM)** or **OAuth JWT** (Amazon Cognito, Auth0, Okta, or OIDC). Mapping IAM policies or JWT scopes ensures Sales users cannot invoke Finance or HR agents.
4. **AgentCore Gateway & Tool Access:** Placing tools behind **AgentCore Gateway** acts as a policy enforcement and centralized audit checkpoint so each department's agent can invoke only its authorized tools.
5. **Observability:** Full execution traces flow to **Amazon CloudWatch**, giving platform teams visibility into usage, tool invocations, and anomalies.

---

### 4. Concrete Example: One Platform, Three Departmental Harnesses

![Amazon Bedrock AgentCore Harness Multi-Department Enterprise Governance Architecture](/images/3-BlogsPosted/blog3-bedrock-harness-architecture.jpg)

Inside an e-commerce enterprise:

* **Customer Support Harness:**
  * **Model:** Claude Haiku (cost-efficient, low-latency chat).
  * **Skill:** `cs-refund-policy` (refund rules, timelines, exceptions).
  * **Tools:** `lookup_order`, `check_refund_status` (via Gateway).
  * **Execution Role:** Read-only on `orders` table + invoke `refund-check` Lambda.
  * **Inbound Auth:** OAuth JWT via Cognito (`cs-team` group only).
* **Operations Harness:**
  * **Model:** Claude Sonnet (stronger reasoning for log analysis).
  * **Skill:** `ops-runbook` (incident response procedures, alert thresholds).
  * **Tools:** `read_cloudwatch_logs`, `describe_ecs_service` (via Gateway).
  * **Execution Role:** Read-only log/resource inspection (no mutating permissions).
  * **Inbound Auth:** SigV4 (IAM) restricted to `ops-oncall` role.
* **HR Harness:**
  * **Model:** Claude Haiku.
  * **Skill:** `hr-policy-dictionary` (internal policy glossary, department codes, workflows).
  * **Tools:** `search_hr_docs` (RAG via Knowledge Base).
  * **Execution Role:** Read-only on `hr-docs` S3 bucket, no external calls.
  * **Inbound Auth:** OAuth JWT via Cognito (`hr-team` group only).

All three are provisioned through the same `CreateHarness` / `InvokeHarness` pattern: Platform manages roles, auth, gateway, and observability, while each department iterates independently on its S3-hosted skills and prompts.

---

### 5. Practical Implementation Takeaways

* **Never let "self-service" turn into "self-governance":** Teams author skills and prompts, while Platform approves models, tools, and execution roles.
* **Version and review Skills:** Because business logic changes frequently, store skills in Git or versioned S3 buckets with a review workflow before promoting updates.
* **Enable logging and Cost Allocation Tags from Day 1:** Turn on CloudWatch traces and tag by department (`team:cs`, `team:hr`, `team:ops`) so governance ties directly to budget accountability.

---

### 6. Conclusion

**Amazon Bedrock AgentCore Harness** provides an enterprise-grade operating model for AI agents: each department frames its own domain agent while preserving session isolation, bidirectional (inbound & outbound) access control, gateway enforcement, and centralized observability.

---

### References

* [Amazon Bedrock AgentCore Developer Guide – AgentCore harness](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness.html)
* [Amazon Bedrock AgentCore Developer Guide – Harness tools](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-tools.html)
* [Config, Not Code: Build and Deploy an AI Agent on AWS with the AgentCore Harness – AWS Builder Center](https://builder.aws.com/content/3KPizpxtEYd5pqtt8dOpZKkdpz7/config-not-code-build-and-deploy-an-ai-agent-on-aws-with-the-agentcore-harness)
* [AWS::BedrockAgentCore::Harness – CloudFormation Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-bedrockagentcore-harness.html)
