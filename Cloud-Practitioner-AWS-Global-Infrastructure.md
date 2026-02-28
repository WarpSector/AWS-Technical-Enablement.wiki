# 🌍 Domain 3: AWS Global Infrastructure & Edge Computing

> **The physical foundation of the Cloud.** AWS Global Infrastructure is the highly available, fault-tolerant network of data centers that powers all AWS services. Understanding how to deploy across Regions, Availability Zones, and Edge Locations is the key to minimizing latency and surviving localized failures.

---

## 🏛️ The Core Infrastructure: Regions & AZs



| Component | Scope | Analogy | Key Characteristics |
| :--- | :--- | :--- | :--- |
| **Region** | Geographic Area | The "Island" | Completely isolated. Used for **Data Residency** and local compliance. |
| **Availability Zone (AZ)** | Within a Region | The "Building" | One or more data centers. Independent failure zones (Failover). |
| **Data Center** | Within an AZ | The "Server Room" | Redundant power/cooling. The actual physical hardware. |
| **VPC** | Regional | The "Property Line" | Spans all AZs in a Region. Your isolated virtual network. |

### Regions & AZ Architecture
* **Regions:** Physically isolated from other Regions but connected via the massive AWS Global Fiber Network.
* **Availability Zones (AZs):** Each Region has at least two AZs. They are physically isolated from each other (miles apart to prevent a single event like a flood from taking out both), but connected with redundant, low-latency, high-throughput connections.

---

## 🚦 Internet Traffic Flow (The VPC Deep Dive)

Understanding how a user request physically reaches your server is the core of cloud networking. 



### The 6-Step Ingress Flow:
1. Internet traffic flows into an **AWS Region**.
2. Traffic hits the boundary of the **Virtual Private Cloud (VPC)**.
3. Traffic enters the VPC through the **Internet Gateway (IGW)**.
4. Traffic is routed into a specific **Availability Zone (AZ)**.
5. Traffic enters a **Public Subnet** (external traffic cannot directly access private subnets).
6. Traffic reaches the **EC2 instance** (e.g., a Web Server) living inside that subnet.

> ⚠️ **SECURITY NOTE: Private Subnets**
> Private subnets are completely invisible to the open internet. If an app in a private subnet (like a database) needs to talk to the internet, it must route its request *out* through a **NAT Gateway** sitting in the public subnet. Administrators access private subnets securely via **AWS Systems Manager** (modern approach) or a **Bastion Host / Jump Box** (legacy approach).

### 🗺️ Logical Architecture: VPC Subnet Routing

```mermaid
graph TD
    Internet((Internet)) --- IGW[Internet Gateway]

    subgraph Region [AWS Region]
        IGW --- VPC
        
        subgraph VPC [AWS VPC Regional]
            
            subgraph AZ1 [Availability Zone A]
                subgraph PubSub1 [Public Subnet A Zonal]
                    Web1[Web Server A]
                end
                subgraph PrivSub1 [Private Subnet A Zonal]
                    DB1[Database A - Primary]
                end
            end

            subgraph AZ2 [Availability Zone B]
                subgraph PubSub2 [Public Subnet B Zonal]
                    Web2[Web Server B]
                end
                subgraph PrivSub2 [Private Subnet B Zonal]
                    DB2[Database B - Standby]
                end
            end

        end
    end

    %% Connections
    Web1 -. "Reads/Writes" .-> DB1
    Web2 -. "Reads/Writes" .-> DB2
    Web1 <== "Active-Active Traffic" ==> Web2
```

---

## 🛰️ The Edge & Hybrid Ecosystem

To achieve single-digit millisecond latency, AWS extends its infrastructure out of the massive Regional data centers and pushes it closer to the end-user.

| Service | The "Vibe" | Primary Target | Pro-Tip / Key Feature |
| :--- | :--- | :--- | :--- |
| **Edge Location** | Content Caching | Global users (CloudFront) | **Smallest & Most Numerous.** Used to cache static assets. |
| **Local Zone** | City Computing | Metro areas (NYC, LA) | **City Edge.** High-perf compute (Gaming/Media) near users. |
| **Wavelength** | 5G Mobile | Cellular Devices | **Telecom Edge.** AWS hardware sitting inside 5G carrier networks. |
| **AWS Outposts** | On-Premises | Corporate Data Centers | **The Rack.** You provide floor space; AWS provides the hardware. |

### Ecosystem Deep Dive

* **AWS Outposts:** A fully managed service that brings native AWS infrastructure into your own physical building. *Responsibility:* AWS ships, installs, and manages the server rack; the customer provides the power, cooling, and floor space. Ideal for strict local data residency.
* **AWS Local Zones:** Places compute, storage, and database services close to large population centers. Perfect for real-time gaming, live media production, and AR/VR.
* **AWS Wavelength Zones:** Embeds AWS compute/storage directly inside the 5G networks of telecom providers (like Verizon or Vodafone). Bypasses the public internet entirely for ultra-low latency mobile apps (e.g., connected autonomous vehicles).
* **AWS Edge Locations:** The global network of Points of Presence (PoPs) that power **Amazon CloudFront** (the CDN). Instead of a user in London downloading an image from a server in Virginia, they download a cached copy directly from the London Edge Location.

### 🗺️ Logical Architecture: The Extended Network

```mermaid
graph TD
    %% Define Styles
    classDef region fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:#fff;
    classDef extension fill:#232f3e,stroke:#ff9900,stroke-width:1px,color:#fff;

    subgraph Parent_Region [Core AWS Region]
        direction TB
        AZ1[Availability Zone A]
        AZ2[Availability Zone B]
    end

    %% Extension Services
    LZ[Local Zone]:::extension
    WZ[Wavelength Zone]:::extension
    OP[AWS Outposts]:::extension
    EL[Edge Location]:::extension

    %% Connections
    Parent_Region --- LZ
    Parent_Region --- WZ
    Parent_Region --- OP
    Parent_Region --- EL

    %% Descriptions
    LZ_Text[Metro Compute] -.-> LZ
    WZ_Text[5G Mobile Edge] -.-> WZ
    OP_Text[On-Premises Hardware] -.-> OP
    EL_Text[CDN / CloudFront Cache] -.-> EL
```