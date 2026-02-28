# 🔐 Domain 2: Security & Compliance (IAM & Access Control)

> **Security in the cloud is Job Zero.** Before you deploy a server or write a line of code, you must establish who (Authentication) is allowed to do what (Authorization). AWS Identity and Access Management (IAM) is the central nervous system for cloud security.

---

## 🏛️ 1. IAM Core Components



| Component | Purpose | The "Exam Logic" |
| :--- | :--- | :--- |
| **User** | Individual account for humans/apps. | Default = **Zero Permissions** (Implicit Deny). |
| **Group** | Collective of users with the same job function. | Add Users to Groups; apply Policies to Groups. |
| **Role** | Temporary identity assumed by services/users. | Use **Roles** instead of Access Keys for AWS services (e.g., EC2). |
| **Policy** | JSON document defining Allowed/Denied actions. | An **Explicit Deny** always overrides an Allow. |

---

## 🗺️ Architectural Topology: How IAM Connects

*A visual breakdown of how humans use Groups and machines use Roles to achieve authorization.*

```mermaid
graph LR
    subgraph Human Access
        U1[IAM User 1] ---> G[IAM Group <br> e.g., Developers]
        U2[IAM User 2] ---> G
        G ---> P1{IAM Policy <br> Allow EC2 Access}
    end
    
    subgraph Machine Access
        EC2[Amazon EC2 <br> Application] ---> R[IAM Role <br> AppPermissions]
        R ---> P2{IAM Policy <br> Allow S3 Read}
    end
```

---

## 🛡️ 2. Credential Types & MFA

AWS provides different keys for different doors. You must know when to use a password versus when to use an access key.

| Credential | Use Case | Security Note |
| :--- | :--- | :--- |
| **Password** | Logging into the AWS Management Console (Web UI). | Enforce a strong **Password Policy** across the account. |
| **Access Keys** | Programmatic access (CLI, SDK, API). | Consists of an **Access Key ID + Secret Access Key.** |
| **MFA** | Multi-Factor Authentication. | Combines "What you know" (Password) with "What you have" (Token). |
| **Root User** | The email used to create the AWS account. | Has unstoppable power. **Lock it away and do not use it for daily tasks.** |

---

## 📖 3. The IAM Best Practices Masterclass

If you are asked an exam question about how to secure an AWS environment, the answer is almost always found in this list.

* **Lock Away the Root User:** Use the Root account *only* for initial setup or billing changes. Enable MFA immediately, delete its Access Keys, and create a separate IAM Admin user for daily tasks.
* **Enforce Least Privilege:** Users, Groups, and Roles should only be granted the absolute minimum permissions required to perform their specific job—nothing more.
* **Never Share Accounts:** Every individual human gets their own IAM User. This ensures actions can be accurately audited via AWS CloudTrail.
* **Use Groups for Scale:** Do not attach policies directly to individual users (Inline Policies). Instead, put users in a Group (e.g., "HR" or "Devs") and attach the policy to the Group.
* **Use Roles for Services:** Never hardcode Access Keys into an application running on an EC2 instance. Instead, assign an IAM **Role** to the EC2 instance so it can securely and temporarily access other services.
* **Rotate Credentials:** Change passwords and Access Keys regularly, and delete credentials for users who have left the company.
* **Service Control Policies (SCPs):** Used in AWS Organizations to set the *maximum* available permissions across entire member accounts. (Note: SCPs do not *grant* permissions; they act as a boundary or guardrail).

> 💡 **ARCHITECT PRO-TIP:** > * Users have **Passwords**.
> * Services have **Roles**.
> * Groups have **Users**.