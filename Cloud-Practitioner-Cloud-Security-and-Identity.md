# 🛡️ Domain 2: Cloud Security & Identity

> **Identity is the new perimeter.** In modern cloud architecture, security is no longer just about building a tall firewall around a data center. It is about strictly controlling identity federation, encrypting data at rest and in transit, and using automated machine learning to detect active threats.

---

## 🏛️ 1. Identity, Federation, & Directory Services



Instead of forcing users to create a new username and password just for AWS, enterprise companies use **Federation** to connect their existing corporate logins to the cloud.

| Service / Tool | Primary Purpose | Key Exam "Trigger" |
| :--- | :--- | :--- |
| **Identity Federation** | Single Sign-On (SSO). | Use "existing credentials" to access AWS. |
| **SAML 2.0** | Enterprise Federation. | Connecting **Active Directory (AD)** to AWS. |
| **Web Identity** | Social Federation. | Login via **Google, Apple, or Meta**. |
| **AWS Cognito** | App Identity. | Provides Auth for mobile/web apps via **User Pools**. |
| **IAM Identity Center** | Centralized SSO. | Successor to AWS SSO; manages **multi-account** access. |
| **AD Connector** | Networking Proxy. | Connects on-prem AD to AWS **without** syncing data. |
| **AWS Managed AD** | Cloud-native AD. | A real Microsoft AD domain controller running **on AWS**. |

### 🗺️ Architectural Topology: How SSO Federation Works
*How a corporate employee uses their existing Windows login to access an AWS VPC.*

```mermaid
graph LR
    User[Corporate Employee] -->|1. Logs in with Windows ID| AD[On-Prem Active Directory]
    AD -->|2. Authenticates via SAML| STS[AWS STS <br> Security Token Service]
    STS -.->|3. Issues Temporary Token| User
    User -->|4. Accesses Cloud| VPC[(AWS VPC Resources)]
```

---

## 🔐 2. Secrets & Encryption Management

Hardcoding passwords into your application code is the fastest way to get hacked. AWS provides managed vaults to store and encrypt these secrets.

| Service | Encryption Type | Use Case | Key Distinction |
| :--- | :--- | :--- | :--- |
| **Parameter Store** | Symmetric (via KMS) | Config data, standard passwords. | **Free/Low cost**; no built-in rotation. |
| **Secrets Manager** | Symmetric (via KMS) | Database credentials, API keys. | Costs money; **Automatic Rotation** of secrets. |
| **AWS KMS** | Symmetric/Asymmetric | Key Management Service. | **Software-based** multi-tenant keys. |
| **AWS CloudHSM** | Symmetric/Asymmetric | Hardware Security Module. | **Dedicated, Physical hardware**; Single-tenant. |
| **AWS ACM** | Asymmetric | SSL/TLS Certificates. | Encrypts data **In Transit** (HTTPS) for ALBs/CloudFront. |

---

## 🔎 3. The "Security Detection" Quadrant

AWS has specific tools for finding vulnerabilities *before* an attack, detecting threats *during* an attack, and investigating the root cause *after* an attack.

| Service | Stage | Focus Area | Analogy |
| :--- | :--- | :--- | :--- |
| **Amazon Inspector** | **BEFORE** | Scans EC2/Lambda for software vulnerabilities. | The **Building Inspector** checking locks. |
| **Amazon GuardDuty** | **DURING** | Intelligent active threat detection (uses ML). | The **Security Guard** watching for intruders. |
| **Amazon Detective** | **AFTER** | Root cause investigation using log graphs. | The **Forensic Lab** analyzing the crime scene. |
| **Amazon Macie** | **PREVENT** | Scans S3 buckets for exposed PII/PHI. | The **Auditor** finding sensitive papers left out. |

---

## 🧱 4. Edge Security & Firewalls



| Service | Layer (OSI) | Primary Protection | Key Feature |
| :--- | :--- | :--- | :--- |
| **AWS WAF** | **Layer 7** | SQL Injection, Cross-Site Scripting (XSS). | Filters **specific web requests** hitting an ALB/API Gateway. |
| **AWS Shield** | **Layer 3/4** | DDoS Attacks (Distributed Denial of Service). | **Standard** is free; **Advanced** ($3k/mo) provides access to the Shield Response Team (SRT). |
| **Network Firewall** | **Layer 3-7** | VPC-level traffic filtering. | High-performance **Stateful** inspection across subnets. |
| **Route 53 Resolver** | **DNS** | DNS Exfiltration. | Filters **Outbound DNS queries** to block malicious domains. |

---

## 📋 5. Security Posture & Compliance Tools

* **AWS Security Hub:** The central dashboard. It aggregates findings from GuardDuty, Inspector, and Macie to give you a single "pane of glass" view of your security posture across all AWS accounts.
* **AWS Artifact:** The compliance portal. This is where you download AWS's official SOC and PCI reports to prove to your auditors that the underlying AWS infrastructure is legally compliant.
* **AWS RAM (Resource Access Manager):** Allows you to create a resource (like a subnet or transit gateway) in one account and securely share it with other AWS accounts in your Organization, reducing duplication.