Welcome to the AWS-Self-Enablement wiki!

# ☁️ Amazon Elastic Compute Cloud (EC2) Architecture

> **Compute is the engine of the Cloud.** Amazon EC2 provides secure, resizable virtual machines (IaaS) in the cloud, allowing you to scale capacity horizontally or vertically to meet traffic demands.

## 🗺️ Architectural Topology: The EC2 Ecosystem
*How an EC2 instance sits within the AWS Infrastructure:*

```mermaid
graph TD
    subgraph Region [AWS Region]
        subgraph VPC [Virtual Private Cloud]
                    IGW[Internet Gateway]
            subgraph AZ [Availability Zone]
                subgraph Subnet [Public Subnet]
                    ALB[Application Load Balancer]
                    ASG[Auto Scaling Group]
                    EC2_1[EC2 Instance]
                    EC2_2[EC2 Instance]
                    ASG -. Monitors & Scales .-> EC2_1
                    ASG -. Monitors & Scales .-> EC2_2
                end
            end
                    IGW ==> ALB            
                    ALB ==> ASG
        end
    end
    CloudWatch((Amazon CloudWatch)) -. Health Checks .-> ASG
```

---

## 🏛️ AWS Compute Service Matrix

| Service | Compute Type | Management Level | Scaling Style | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon EC2** | Virtual Machines (IaaS) | **High** (You manage OS) | Manual or ASG | Legacy apps, full OS control. |
| **AWS Lambda** | Serverless Functions | **Zero** (No servers) | Automatic (per event) | Event-driven code, max 15-min tasks. |
| **AWS Fargate** | Serverless Containers | **Zero** (No servers) | Automatic (per task) | Microservices without managing EC2. |
| **Amazon ECS / EKS**| Container Orchestration| **Medium** (Orchestration)| Managed Clusters | Managing thousands of Docker containers. |
| **Elastic Beanstalk**| Platform (PaaS) | **Low** (Upload & Run) | Automated | Rapid web app deployment. |
| **Amazon Lightsail** | Virtual Private Server | **Very Low** (Simple UI) | Fixed / Predictable | Small websites, blogs, dev labs. |
| **AWS Batch** | Batch Computing | **Low** (Job-based) | Dynamic | Scientific/data jobs. |

---

## 🏗️ Resilience: High Availability (HA) vs. Fault Tolerance (FT)

**Core Philosophy:** In the cloud, we don't try to prevent failure; we architect to survive it. High Availability is about **recovering fast**, while Fault Tolerance is about **never stopping.**

| Feature | High Availability (HA) | Fault Tolerance (FT) |
| :--- | :--- | :--- |
| **User Experience** | A brief "hiccup" or refresh (seconds). | **Zero disruption** (invisible to the user). |
| **Mechanism** | **Self-healing** (ASG) + **Failover** (ALB). | **Active-Active** redundancy (1:1 duplicates). |
| **Design Goal** | Resilience via **Automated Recovery**. | Resilience via **Total Redundancy**. |
| **Infrastructure** | Usually **Multi-AZ** (Single Region). | Often **Multi-Region** (Global). |
| **Cost** | Efficient (Pay for what you need). | **Expensive** (Paying for 2x everything). |
| **Analogy** | A car with a **spare tire** in the trunk. | A car with **dual engines** running at once. |

> 💡 **ARCHITECT PRO-TIP:** If a scenario demands **"Zero Downtime"** or **"Mission Critical"**, lean toward Fault Tolerance. If it demands **"Minimize Downtime"** or **"Cost-effective"**, lean toward High Availability.

---

## ⚙️ EC2 Core Concepts & Architecture

### Virtualization & The Hypervisor
EC2 works via virtualization technology. The physical server uses virtualization software (like Xen, KVM), which creates a **hypervisor**. This layer abstracts the physical hardware and allocates CPU, memory, and networking into isolated Virtual Machines (VMs).
* **Portability:** Resolves the limitation of having the OS tied to a specific piece of hardware.
* **Density:** Allows you to run multiple VMs on the same physical server.

### Amazon Machine Images (AMI)
When you launch an EC2 instance, you must select an AMI. This is the **blueprint** that specifies the OS, resources, and pre-installed applications.
* **Community AMIs:** Free, created by other AWS users.
* **AWS Marketplace AMIs:** Paid, packaged with licensed software.
* **Custom AMIs:** Built by you. *(Best Practice: Install software, configure, then snapshot. It acts as a golden image for fast deployment).*
* ⚠️ **Note:** AMIs are **Region-locked**. You must copy them to other Regions to deploy them globally.

### Bootstrapping & Metadata
* **User Data:** A script that the instance automatically executes when it first boots up (e.g., automatically downloading Apache web server upon launch).
* **Instance Metadata:** Data about the EC2 instance that can be used to configure or manage the running instance (accessed via `http://169.254.169.254/latest/meta-data`).
* ⚠️ **Security Warning:** Metadata and User Data are **not encrypted**.

---

## 📈 Scaling Mechanics

Scaling is NOT automatic by default. You must configure Auto-Scaling Groups (ASGs).

### Stateful vs. Stateless Architecture
* **Stateful:** Records information, creates a session record, "remembers" the user. Harder to scale.
* **Stateless:** Does not record session info locally. Easy to scale horizontally.

### Scaling Strategies
1. **Vertical Scaling (Scale Up):** Adding more CPU/RAM to a single instance. This is disruptive (requires stopping the instance).
2. **Horizontal Scaling (Scale Out):** Adding more instances to distribute the workload. This is the core of cloud elasticity.

### Auto-Scaling Groups (ASGs)
ASGs automatically add or terminate EC2 instances in response to demand, maintaining **High Availability**.
* EC2 sends "health checks" to **CloudWatch**.
* CloudWatch monitors CPU utilization and triggers an alarm.
* The ASG receives the signal and scales out/in based on rules (Target Tracking, Step Scaling, or Scheduled).

---

## 💰 EC2 Pricing Models

| Pricing Model | The "Vibe" | Best Use Case | Cost Benefit |
| :--- | :--- | :--- | :--- |
| **On-Demand** | Flexible & Spiky | New apps, Dev/Test, Unpredictable traffic. | No commitment; pay-per-second. |
| **Savings Plans** | Long-term Commitment | Consistent spend across EC2, Fargate, Lambda. | **Up to 72% off**. |
| **Reserved (RI)** | Predictable & Steady | 24/7 databases or stable legacy apps. | Up to 75% off. |
| **Spot** | High-Risk / Low-Cost | Batch jobs, stateless apps, "Interruptible" work. | **Up to 90% off**. |
| **Dedicated Host** | Full Hardware Control | Compliance, strict licensing (BYOL). | Most expensive. |