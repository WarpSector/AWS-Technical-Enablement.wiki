# 🏢 Domain 2: Cloud Management & Compliance

> **Scale requires governance.** When an enterprise has 500 developers deploying infrastructure across dozens of AWS accounts, you cannot manage security manually. You must use centralized governance, automated compliance auditing, and pre-approved service catalogs to maintain order.

---

## 🏛️ 1. Centralized Management & Governance



| Service | Primary Function | Key Architectural Hook |
| :--- | :--- | :--- |
| **AWS Organizations** | Centralizes management of multiple accounts. | **SCPs** and **Consolidated Billing**. |
| **AWS Control Tower** | Sets up a secure, multi-account **Landing Zone**. | Automatic governance/security guardrails. |
| **AWS Service Catalog** | Manages catalogs of approved IT services. | Deploy only pre-approved "stacks" (Prevents Shadow IT). |
| **AWS Systems Manager** | Unified UI for operational management. | **Patch Manager**, **Session Manager**, **Run Command**. |

### 🗺️ Architectural Topology: Multi-Account Governance
*How AWS Organizations applies top-down governance using Service Control Policies (SCPs).*

```mermaid
graph TD
    subgraph AWS Organizations hierarchy
        Root[Management Account <br> Pays the Consolidated Bill]
        
        Root ---> OU1[Production OU <br> Organizational Unit]
        Root ---> OU2[Development OU <br> Organizational Unit]
        
        OU1 ---> SCP1{SCP Guardrail <br> Deny all regions except US-East-1}
        OU2 ---> SCP2{SCP Guardrail <br> Limit EC2 to t2.micro only}
        
        SCP1 ---> Acc1[Prod Account A]
        SCP2 ---> Acc2[Dev Account B]
    end
```

### Deep Dive: AWS Systems Manager (SSM)


SSM is the ultimate operational tool for managing fleets of EC2 instances and on-premise servers without needing to log into each one individually.
* **Session Manager:** Connect securely to instances directly from your browser *without* needing SSH keys, RDP passwords, or open inbound ports.
* **Patch Manager:** Automate the rollout of OS and software patches across thousands of instances simultaneously.
* **Run Command:** Execute scripts across your entire fleet at once.

---

## 🛡️ 2. Monitoring, Compliance & Health



| Service | Purpose | Exam Keyword |
| :--- | :--- | :--- |
| **AWS Config** | Audits/records resource configurations over time. | **"Compliance Audit,"** **"Desired State."** |
| **AWS Trusted Advisor** | Automated guidance against AWS Best Practices. | **"Cost/Security/Performance checks."** |
| **Personal Health DB** | Specific impact to YOUR account/resources. | **"Personalized view,"** **"Impacts YOU."** |
| **Service Health DB** | Global status of all AWS services. | **"Public status,"** **"General Availability."** |

### Deep Dive: Auditing & Optimization

* **AWS Config:** If a security group is accidentally opened to the public internet, AWS Config is the service that detects the configuration change, flags it as "Non-Compliant," and can even trigger a Lambda function to automatically close the port (Auto-Remediation).
* **AWS Trusted Advisor:** Think of this as your automated cloud consultant. It scans your entire AWS environment and gives you a green/yellow/red score across five pillars:
  1. **Cost Optimization** (e.g., "You have 3 idle load balancers, delete them.")
  2. **Performance**
  3. **Security** (e.g., "MFA is not enabled on your Root account!")
  4. **Fault Tolerance**
  5. **Service Limits** (e.g., "You are about to hit your max limit of VPCs.")

### Deep Dive: The Health Dashboards
* **AWS Service Health Dashboard:** The public website showing the general uptime of AWS services globally. (e.g., "Is Amazon S3 down in us-east-1?")
* **AWS Personal Health Dashboard:** A private dashboard inside your account. It tells you if an AWS outage is specifically affecting *your* deployed resources, or it warns you about scheduled maintenance on the physical hardware hosting your EC2 instances.