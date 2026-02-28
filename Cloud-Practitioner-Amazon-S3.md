# 🪣 Domain 3: Amazon S3 & AWS Storage Ecosystem

> **Storage is the memory of the Cloud.** Understanding the difference between Block, File, and Object storage is critical for architecting scalable, cost-effective, and highly available applications.

---

## 🏛️ Storage Types: The Master Comparison



| Service | Category | Data Type | Key Mnemonic | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Amazon S3** | Object | Files | **"Sand in a bucket"** | Static assets, backups, "11 9's" durability. |
| **Amazon EBS** | Block | Blocks | **"Local Hard Drive"** | OS volumes for EC2. Replicated within 1 AZ. |
| **Instance Store** | Block | Blocks | **"Internal SSD"** | Ephemeral, ultra-fast, temporary data. |
| **Amazon EFS** | File | Files | **"Shared Network Drive"** | Shared Linux files across multiple AZs. |
| **Amazon FSx** | File | Files | **"Specialized Drive"** | **Lustre** (High Perf) or **Windows** (SMB). |
| **Storage Gateway** | Hybrid | Mixed | **"The Bridge"** | Connecting on-prem to Cloud storage. |
| **Snowball Edge** | Edge | Objects/EBS | **"Briefcase Server"** | Moving TB/PB of data or remote computing. |

### 🗺️ Logical Architecture: How Compute Attaches to Storage

```mermaid
graph TD
    subgraph Region [AWS Region]
        
        S3[(Amazon S3 <br> Object Storage)]:::s3style
        
        subgraph VPC [Virtual Private Cloud]
            
            EFS[(Amazon EFS <br> Shared File Storage)]:::efsstyle
            
            subgraph AZ1 [Availability Zone A]
                EC2_1[EC2 Instance]
                EBS_1[(EBS Volume <br> Block Storage)]:::ebsstyle
                EC2_1 --- EBS_1
                EC2_1 -. "Mounts via NFS" .-> EFS
            end
            
            subgraph AZ2 [Availability Zone B]
                EC2_2[EC2 Instance]
                EBS_2[(EBS Volume <br> Block Storage)]:::ebsstyle
                EC2_2 --- EBS_2
                EC2_2 -. "Mounts via NFS" .-> EFS
            end
        end
        
        %% Connections to S3
        EC2_1 -. "API Calls (HTTP)" .-> S3
        EC2_2 -. "API Calls (HTTP)" .-> S3
    end

    %% Styles
    classDef ebsstyle fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff;
    classDef efsstyle fill:#4CAF50,stroke:#232f3e,stroke-width:2px,color:#fff;
    classDef s3style fill:#F44336,stroke:#232f3e,stroke-width:2px,color:#fff;
```

---

## 📦 Deep Dive: Storage Fundamentals

### 1. Block-Based Storage (Amazon EBS & Instance Store)
* **How it works:** Think of this as a physical hard drive (HDD or SSD). It is mounted directly to a single computer.
* **Amazon EBS:** Exists as volumes within a specific AZ. It is automatically replicated *within* that single AZ. If the attached EC2 instance is terminated, the EBS volume (and its data) survives.
* **Instance Store:** Physically attached to the host server running the EC2 instance. It is ultra-fast but **ephemeral**. If the EC2 instance is stopped or terminated, the data is wiped forever.
* **EBS Snapshots:** Point-in-time, incremental backups of EBS volumes. *Architect Pro-Tip: Snapshots are stored in S3, not in the AZ.*

### 2. File-Based Storage (Amazon EFS & FSx)
* **How it works:** Network file systems with directories and a file hierarchy (a tree with branches).
* **Amazon EFS:** A shared file system that can be mounted to hundreds of EC2 instances simultaneously across multiple AZs. *Note: Uses the NFS protocol and is designed for Linux.*
* **Amazon FSx:** Used when you need specialized file systems. Use **FSx for Windows** for native Windows SMB workloads, or **FSx Lustre** for High-Performance Computing (HPC) and machine learning. 

### 3. Object-Based Storage (Amazon S3)
* **How it works:** No directories, no hierarchy. Files are uploaded as "objects" into a flat container called a "bucket." Accessed via the internet using HTTP/REST APIs.
* **Durability vs. Availability:** S3 is designed for **99.999999999% ("11 9's") Durability**. This means if you store 10 million objects, you expect to lose 1 object every 10,000 years. Availability refers to system uptime, while Durability refers to data survival.

> 💡 **ARCHITECT PRO-TIP:** S3 Buckets must have a **globally unique name** across all of AWS, not just your account.

---

## 🛡️ S3 Storage Class "Speed-Dial"

S3 offers different tiers to optimize costs based on how frequently you need to access your data. 



| Storage Class | Use Case | Latency | Durability / AZs |
| :--- | :--- | :--- | :--- |
| **Standard** | Frequent Access | Milliseconds | 11 9's / 3+ AZs |
| **Intelligent-Tiering** | Unknown / Variable Access | Milliseconds | 11 9's / 3+ AZs |
| **Standard-IA** | Infrequent (Not touched for 30+ days) | Milliseconds | 11 9's / 3+ AZs |
| **One Zone-IA** | Non-critical IA data (Reproducible) | Milliseconds | **11 9's / 1 AZ only** |
| **Glacier Instant** | Archived but needs immediate access | Milliseconds | 11 9's / 3+ AZs |
| **Glacier Flexible** | Normal Archive (Requires retrieval request) | 1 min – 12 hrs | 11 9's / 3+ AZs |
| **Glacier Deep** | Compliance/Legal (WORM compliance) | 12 – 48 hrs | 11 9's / 3+ AZs |

### Advanced S3 Features
* **Versioning:** Keeps multiple variants of an object in the same bucket. Protects against accidental deletion or overwrites.
* **Replication:** Can be Cross-Region (CRR) or Same-Region (SRR). *Note: Versioning must be enabled to use replication.*
* **Lifecycle Policies:** Automated rules that transition objects between storage classes (e.g., move to Glacier after 90 days) or expire them permanently.
* **S3 Object Lock:** Applies a "Write-Once-Read-Many" (WORM) policy, preventing an object from being deleted or overwritten for a fixed amount of time (critical for regulatory compliance).

---

## 🚚 Hybrid & Edge Storage

When you need to move massive amounts of data into the Cloud, or bridge the gap between on-premise hardware and AWS.

* **AWS Storage Gateway:** A hybrid cloud storage service that gives your on-premises applications access to virtually unlimited cloud storage. It acts as "The Bridge" (File, Volume, or Tape gateways).
* **AWS Snow Family:** * **Snowcone:** Small, rugged, edge-computing device.
  * **Snowball Edge:** A briefcase-sized device used to physically transport petabytes of data into S3, bypassing the internet.
  * **Snowmobile:** A literal 45-foot shipping container pulled by a semi-truck, used to transport up to 100PB of data. 

> 💡 **DISASTER RECOVERY (AWS DRS):** AWS Elastic Disaster Recovery continuously replicates your on-premises servers into a "staging area" in AWS. In the event of a disaster, it automatically provisions the resources in a recovery subnet, minimizing downtime.