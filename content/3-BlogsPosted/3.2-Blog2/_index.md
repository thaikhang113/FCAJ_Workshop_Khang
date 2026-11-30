---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# HOW MUCH AUTONOMY SHOULD TEAMS HAVE ON AWS WHILE KEEPING ACCESS UNDER CONTROL?

> **Author:** Hau Trung Thanh  
> **Published Date:** 11/29/2026  
> **Original Post on AWS Study Group:** [View on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2353352982096327/)

When learning AWS IAM, creating Users, Roles, and attaching Policies only solves the first step. In an enterprise with multiple departments and AWS Accounts, the harder question is: how do we let **Development** deploy apps without touching Production, let **Finance** view costs without reading customer data, and let **Security** audit systems without holding admin rights over everything?

Routing every permission request through a central admin team slows delivery down, while granting `AdministratorAccess` everywhere creates massive security gaps. Based on AWS best practices, the right architectural model is **Centralized Governance, Decentralized Execution**.

---

### 1. Grant Permissions by Job Function, Not Just Department Name

Consider an e-commerce enterprise with **Development, Operations, Security, Finance, Data Engineering**, and **Platform Engineering** teams:
* **Development** needs to create and update apps within the Development environment.
* **Operations** needs CloudWatch Logs access and approved operational actions.
* **Data Engineering** operates strictly within assigned data pipelines.
* **Finance** accesses Billing and Cost Explorer.
* **Security** inspects configurations, investigates findings, and reads audit logs.
* **Platform** manages shared foundations and organizational guardrails.

Granting broad admin access reduces immediate `AccessDenied` errors, but dramatically widens the **blast radius** during account compromise or human error. Credential leakage leads to unauthorized access and data exposure, and allowing users to edit policies or attach privileged roles introduces **privilege escalation** risks. Permissions must be tied to specific tasks, resources, environments, and conditions.

---

### 2. Separate Human Identities from Workload Identities

* **Workforce (Humans):** Favor **Identity Federation** and **AWS IAM Identity Center** over long-lived IAM User access keys. Employees sign in via corporate IdP with MFA, use **Permission Sets** mapped to target-account IAM Roles, and receive short-lived **temporary credentials** via **AWS STS**.
* **IAM Users & Groups:** Reserve IAM Users for legacy cases where federation isn't supported. IAM Groups organize IAM Users only—they cannot contain IAM Roles.
* **Workloads & CI/CD:** Use EC2 instance roles, Lambda execution roles, ECS task roles, EKS Pod Identity / IRSA, and OIDC federation for external CI/CD pipelines.
* **AI Agents:** Treat AI Agents as **workload identities**. Each agent must have its own scoped execution role aligned with its runtime, data, and allowed tools—never inheriting the deployer's admin privileges.
* *Note:* Temporary credentials shrink the exposure window, but **never replace least privilege**—an overly broad short-lived session can still cause severe damage.

---

### 3. Granting Access and Setting Boundaries Are Two Different Things

![AWS Organizations Multi-Account Governance and IAM Architecture](/images/3-BlogsPosted/blog2-iam-governance-architecture.jpg)

In a **Multi-Account** setup managed by **AWS Organizations**, accounts are grouped into **Organizational Units (OUs)** (e.g., Development, Production, Security, Log Archive). Each policy layer serves a distinct purpose:

* **Permissions Policy** defines what a role can do; **Trust Policy** defines which principal can assume the role and under what conditions.
* **Service Control Policy (SCP):** Sets the maximum permission boundary for member accounts. SCPs **never grant permissions**, do not apply to the management account, and do not restrict service-linked roles.
* **Permissions Boundary:** Caps the maximum permissions identity-based policies can grant to an IAM User or Role (also never grants access by itself). When delegating role creation to developers with a required boundary, you must also restrict editing/detaching the boundary itself.
* **Resource-based Policies & ABAC:** Resource policies (such as S3 bucket policies) enforce access at the resource level. ABAC scales permissions via tags, provided permission-bearing tags are protected from unauthorized modification.

---

### 4. Policy Evaluation Is Not Always a Simple Intersection

* Every request starts with an **implicit deny**. An `Allow` grants access, while an **explicit deny** in any applicable policy always overrides `Allow`.
* Identity-based permissions are bounded by permissions boundaries, session policies, and organizational SCPs.
* Within the same account, access can be granted via either identity-based or resource-based policies. Direct grants to an IAM User ARN or role session ARN in a resource policy behave differently from standard intersection rules (though explicit denies still apply).
* **Cross-account** access generally requires permission on both the principal side and the resource/trust side, plus **Resource Control Policies (RCPs)** where enabled.
* When troubleshooting `AccessDenied`, always inspect the exact principal, action, resource, request context, and applicable policies instead of attaching broader permissions by trial and error.

---

### 5. Mapping Departments to Concrete Access Flows

In practice, Development deploys only into the Development Account (Production uses dedicated approval pipelines); Operations reads scoped CloudWatch Logs; Finance accesses Billing/Cost Explorer within approved account scope; Security performs read-only audits; and Data Engineering accesses assigned datasets and pipelines.

Example policy statement restricting a deployment role to pass (`iam:PassRole`) only one approved execution role to AWS Lambda:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassApprovedRoleToLambda",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/app-dev/OrderProcessor",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

* This statement restricts `iam:PassRole` to a single target ARN and only to `lambda.amazonaws.com` (the passed role must reside in the same account as the receiving service).
* *Crucial caveat:* If a developer can modify the code of a Lambda function running with a high-privilege role, they can indirectly leverage that role's permissions—so `PassRole` controls must be paired with workload permissions governance.

---

### 6. Common Pitfalls to Check Before Scaling

* Replace broad `AdministratorAccess` with task-specific roles and eliminate shared IAM Users for proper auditability.
* Revoke hardcoded/leaked access keys and migrate to federation or workload roles.
* Periodically prune unused permissions using **IAM Access Analyzer** (detecting unintended public/cross-account access, validating policies, and generating activity-based policies—always review and test before deploying).
* Configure **AWS CloudTrail** properly (note: there is no standalone `PassRole` CloudTrail event; audit the create/update events of the receiving service).
* **For AI Agents:** System prompts only guide behavior—actual access boundaries must be enforced at the **IAM** and tool layers, with explicit approval steps for sensitive actions.

---

### Conclusion

The true value of enterprise IAM lies in **delegating autonomy while preserving clear accountability boundaries**: teams get the permissions they need, guardrails remain tamper-resistant, and audit trails stay complete.

---

### References

* [IAM Security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
* [IAM Identity Center Permission Sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)
* [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
* [Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
* [Service Control Policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
* [Granting a user permissions to pass a role to an AWS service (`iam:PassRole`)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)
