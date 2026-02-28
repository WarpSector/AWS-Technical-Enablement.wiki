# 🧭 Domain 1: The Cloud Adoption Framework (CAF)

> **Technology is easy; people are hard.** While the Well-Architected Framework tells your engineers *how* to build cloud infrastructure, the Cloud Adoption Framework (CAF) tells your C-Suite how to restructure the entire company to survive the migration. It aligns business outcomes with technical execution.



---

## 🏢 1. The Six Perspectives of CAF

AWS divides the Cloud Adoption Framework into two distinct groups: **Business Capabilities** (focusing on strategy and people) and **Technical Capabilities** (focusing on execution and operations).

### 📊 The Business Group
| Perspective | Core Focus | Key Stakeholders & Exam Triggers |
| :--- | :--- | :--- |
| **Business** | ROI, IT Strategy, Business Value. | **C-Level Execs**, Finance, "Align IT to business goals." |
| **People** | Training, HR, Organizational Change. | **HR**, Management, "Upskilling," "Culture shift." |
| **Governance** | Risk Management, Compliance, Portfolio mgmt. | **CIO, Risk/Compliance Officers**, "Mitigate risk." |

### 🛠️ The Technical Group
| Perspective | Core Focus | Key Stakeholders & Exam Triggers |
| :--- | :--- | :--- |
| **Platform** | Architecture, Data Structures, Provisioning. | **CTO, Cloud Architects**, "Legacy to Modern." |
| **Security** | Access Control (IAM), Data Protection. | **CISO, SecOps**, "Encryption," "Access management." |
| **Operations** | Day-to-Day Management, Performance. | **IT Ops Managers**, "System health," "Incident response." |

---

## 🗺️ Architectural Topology: The CAF Mindmap

*A clean, neutral visualization of the organizational shift required for cloud adoption.*

```mermaid
%%{init: {'theme': 'neutral'}}%%
mindmap
  root((AWS CAF))
    Business
    People
    Governance
    Platform
    Security
    Operations
```

---

## 🚨 Deep Dive: The Ultimate Exam Trap (CAF vs. WAF)

One of the most common tricks on the CCP exam is confusing the Cloud Adoption Framework (CAF) with the Well-Architected Framework (WAF). 

* If the question talks about **organizational change, HR, training employees, or C-level business alignment**, the answer is **CAF**.
* If the question talks about **how to design a database, fault tolerance, or reducing latency**, the answer is **WAF**.