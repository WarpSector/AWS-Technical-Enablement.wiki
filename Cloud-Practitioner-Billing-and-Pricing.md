# 💰 Domain 4: Billing, Pricing, & Support Tiers

> **Cloud financial management (FinOps) is a core architectural pillar.** The cloud's primary advantage is shifting from CapEx (buying physical servers upfront) to OpEx (paying only for what you consume). Understanding how to optimize, forecast, and monitor these costs is critical.

---

## 🏛️ 1. Compute Purchasing Models



| Model | The "Vibe" | Best Use Case | Max Discount |
| :--- | :--- | :--- | :--- |
| **On-Demand** | No Commitment | Short-term, spiky, or unpredictable workloads. | 0% (Baseline) |
| **Spot Instances** | Bidding/Spare | Fault-tolerant, batch, or background jobs. | **Up to 90%** |
| **Savings Plans** | Consistent Spend | 1-3 yr commitment to **$/hour** spend (EC2/Fargate/Lambda). | **Up to 72%** |
| **Reserved (RI)** | Predictable Usage | Steady-state, 24/7 apps; specific Region/Family. | **Up to 75%** |
| **Dedicated Host** | Full Control | Compliance, strict per-socket licensing. | Highest Cost |

---

## 🛡️ 2. Service-Specific Billing Dimensions

AWS bills different services based on very specific metrics. Knowing *what* triggers a charge is crucial for preventing unexpected bills.

| Service | Primary Billing Factors | Key "Watch-Out" |
| :--- | :--- | :--- |
| **Amazon EC2** | **Clock hours**, Instance Type, and **Data Transfer Out**. | **Inbound** traffic is almost always free. |
| **Amazon S3** | Storage Class, GB stored, and Request counts (PUT/GET). | Charge is per-GB **stored** per month. |
| **Amazon EBS** | **Provisioned Volume size** (GB per month). | Pay for the **size provisioned**, even if the drive is empty. |
| **Amazon RDS** | Instance uptime, DB engine, and storage capacity. | Billed by **server-running hours**. |
| **Amazon DynamoDB**| Reads/Writes (Capacity) and Data Storage. | Serverless; pay per **request** or provisioned capacity. |
| **AWS Lambda** | Number of Requests + **Execution Duration** (ms). | Billed by the **millisecond** of run time. |

---

## 🚀 3. Account & Cost Management Tools



| Tool | Function | Exam Keyword |
| :--- | :--- | :--- |
| **AWS Organizations** | **Consolidated Billing**; sharing volume discounts. | **"One Bill," "Multi-account."** |
| **AWS Cost Explorer** | Visualizes historical trends and **forecasts** costs. | **"Visualize," "Analyze," "Daily/Monthly."** |
| **AWS Budgets** | Sets **alerts** for current or forecasted cost/usage. | **"Alerts," "Thresholds," "Proactive."** |
| **Pricing Calculator** | Generates upfront cost **estimates** for projects. | **"Estimate," "Pre-deployment."** |

---

## 🗺️ Architectural Topology: Consolidated Billing

*How AWS Organizations allows multiple AWS accounts to combine their usage to achieve tiered volume pricing discounts.*

```mermaid
graph TD
    subgraph AWS Organizations
        MA[Management Account <br> Pays the Single Bill]
        
        MA ---|Consolidated Billing| Acc1[Member Account 1 <br> Dev Team]
        MA ---|Consolidated Billing| Acc2[Member Account 2 <br> Prod Team]
        MA ---|Consolidated Billing| Acc3[Member Account 3 <br> Data Team]
    end
    
    Volume[Combined Usage = Volume Pricing Discounts] -.-> MA
```

---

## 🔍 Deep Dive: Cost Management Differentiation

### AWS Cost Explorer vs. AWS Budgets
A common trap on the exam is confusing these two services. 
* Use **AWS Cost Explorer** when you need to *look back* (or forecast) to see **where** your money went. It creates visual graphs and detailed Cost and Usage Reports (CUR). 
* Use **AWS Budgets** when you need a *proactive alarm*. It actively monitors your spend and sends an email/SNS notification the second your spending crosses a threshold (e.g., "Alert me if my EC2 costs hit $500 this month").

### AWS Pricing Calculator
Used **before** you build anything. You input your expected architecture (e.g., 5 EC2 instances, 1 RDS database, 100GB of S3 storage), and it generates an estimated monthly bill.

### Free Tier Nuances
The AWS Free Tier has three distinct categories:
1. **Always Free:** Never expires (e.g., 1 million AWS Lambda requests per month).
2. **12 Months Free:** Expires one year after account creation (e.g., 750 hours of t2.micro EC2 usage per month).
3. **Trials:** Short-term free access (e.g., 2-month trial of Amazon Redshift).