# 🤝 Domain 1: The Shared Responsibility Model

> **You cannot outsource accountability.** When you move to the cloud, AWS takes on the heavy lifting of physical security and hypervisor maintenance. However, how you configure your applications, who you give access to, and how you encrypt your data remains entirely your responsibility. 



---

## ⚖️ 1. The Golden Rule of AWS Security

The entire model can be summarized in one sentence:
* **AWS is responsible for security OF the Cloud.**
* **The Customer is responsible for security IN the Cloud.**

### 🏢 Security OF the Cloud (AWS)
AWS manages the physical hardware, the facilities, and the foundational software.
* **Global Infrastructure:** Regions, Availability Zones (AZs), and Edge Locations.
* **Physical Security:** Guards, fences, biometric locks on the data centers.
* **Hardware:** Racking and stacking Compute, Storage, and Database servers.
* **Virtualization:** Managing the hypervisors that split physical servers into virtual ones.

### 👤 Security IN the Cloud (Customer)
The customer manages everything they build, put, or configure inside the AWS environment.
* **Customer Data:** You are ALWAYS responsible for your data.
* **Access Control:** IAM users, groups, roles, and MFA policies.
* **Encryption:** Client-side and server-side data encryption.
* **Configuration:** OS patching (for EC2), firewall rules (Security Groups), and network routing.

---

## 🗺️ Architectural Topology: The Line in the Sand

*A visual representation of the security boundary.*

```mermaid
%%{init: {'theme': 'neutral'}}%%
graph TD
    subgraph Customer Responsibility [Security IN the Cloud]
        C1[Customer Data & IAM]
        C2[App Code & Configuration]
        C3[OS Patching & Firewall Rules]
    end
    
    subgraph AWS Responsibility [Security OF the Cloud]
        A1[Compute / Storage / Database / Network]
        A2[Hardware & Hypervisor]
        A3[Regions / AZs / Edge Locations]
    end
    
    C3 ===|The Line of Responsibility| A1
```

---

## 🔄 2. The Responsibility Shift (IaaS vs. PaaS vs. SaaS)

As you move from managing raw infrastructure (IaaS) to using managed services (PaaS/SaaS), AWS takes on more of the operational burden.

| Component | IaaS (e.g., EC2) | PaaS (e.g., RDS, Lambda) | SaaS (e.g., AWS Marketplace) |
| :--- | :--- | :--- | :--- |
| **Physical Hardware** | AWS 🔒 | AWS 🔒 | AWS 🔒 |
| **Virtualization Layer** | AWS 🔒 | AWS 🔒 | AWS 🔒 |
| **OS Patching** | **YOU 👤** | AWS 🔒 | AWS 🔒 |
| **Runtime / DB Engine** | **YOU 👤** | AWS 🔒 | AWS 🔒 |
| **App Configuration** | **YOU 👤** | **YOU 👤** | AWS 🔒 (mostly) |
| **IAM / Access Control** | **YOU 👤** | **YOU 👤** | **YOU 👤** |
| **Customer Data** | **YOU 👤** | **YOU 👤** | **YOU 👤** |

> 🚨 **ARCHITECT EXAM TRAP:** > If a question asks who is responsible for updating the guest operating system on an Amazon EC2 instance, it is **ALWAYS** the customer. If it asks who updates the OS for an Amazon RDS database, it is **ALWAYS** AWS.