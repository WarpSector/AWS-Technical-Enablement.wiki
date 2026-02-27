Welcome to the AWS-Self-Enablement wiki!

# ☁️ Amazon Elastic Compute Cloud (EC2) Architecture

> **Compute is the engine of the Cloud.** Amazon EC2 provides secure, resizable virtual machines (IaaS) in the cloud, allowing you to scale capacity horizontally or vertically to meet traffic demands.

## 🗺️ Architectural Topology: The EC2 Ecosystem
*How an EC2 instance sits within the AWS Infrastructure:*

```mermaid
graph TD
    subgraph Region [AWS Region]
        subgraph VPC [Virtual Private Cloud]
            ALB[Application Load Balancer]
            subgraph AZ [Availability Zone]
                subgraph Subnet [Public or Private Subnet]
                    ASG[Auto Scaling Group]
                    EC2_1[EC2 Instance]
                    EC2_2[EC2 Instance]
                    ASG -. Monitors & Scales .-> EC2_1
                    ASG -. Monitors & Scales .-> EC2_2
                end
            end
            ALB ==> ASG
        end
    end
    CloudWatch((Amazon CloudWatch)) -. Health Checks .-> ASG