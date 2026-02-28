# 🌐 Domain 3: AWS Networking & Content Delivery

> **Networking is the central nervous system of the Cloud.** It defines how your resources communicate with the internet, with your on-premises data centers, and with each other. Mastering VPCs, routing, and firewalls is the foundation of AWS architecture.

---

## 🏛️ 1. The "Traffic Management" Trio



| Service | Level (OSI) | Analogy | Key "Trigger" Word |
| :--- | :--- | :--- | :--- |
| **Route 53** | **Global / DNS** | The Phonebook | **"Domain Registration," "Health Checks," "Global Routing."** |
| **ELB (ALB)** | **Layer 7 (App)** | The Smart Hostess | **"HTTP/HTTPS," "Path-based routing," "Microservices."** |
| **ELB (NLB)** | **Layer 4 (Trans)** | The Fast Toll Booth | **"TCP/UDP," "Static IPs," "Ultra-low latency."** |
| **ELB (GLB)** | **Layer 3 (Net)** | The Customs Agent | **"Firewalls," "3rd-party appliances," "Geneve protocol."** |

### Deep Dive: Route 53 (DNS)
Route 53 is AWS's highly available and scalable Domain Name System (DNS) web service. It translates human-readable domain names (like `www.example.com`) into the IP addresses (like `192.0.2.1`) that computers use to connect to each other.
* **Core Functions:** Domain registration, DNS routing, and Health Checking.
* **Routing Policies:** * *Simple:* standard routing to a single resource.
  * *Failover:* routes to a secondary standby resource if the primary is unhealthy.
  * *Geolocation/Geoproximity:* routes based on the geographic location of your users.
  * *Latency:* routes users to the AWS Region that provides the fastest response time.

---

## 🛡️ 2. The "VPC Security" Layers



| Security Tool | Level | State | Protected Resource | Rule Type |
| :--- | :--- | :--- | :--- | :--- |
| **Network ACL** | Subnet | **Stateless** | Subnet boundaries | Allow and **Deny** |
| **Security Group** | Instance | **Stateful** | EC2 Instances | **Allow only** |
| **WAF** | Application | Stateful | ALB / CloudFront | Blocks **SQL Injection / XSS** |

### Understanding "State"
* **Stateful (Security Groups & WAF):** The firewall "remembers" the connection. If you allow an incoming request (ingress), the firewall automatically allows the response (egress) to go back out, regardless of outbound rules.
* **Stateless (Network ACLs):** The firewall has no memory. Every single packet of data crossing the subnet boundary is evaluated against the rules, both on the way in *and* on the way out. You must explicitly allow both inbound and outbound traffic.

---

## 🗺️ Architectural Topology: The VPC Flow

Understanding the flow of traffic from the open internet down to a secured database is the most critical concept in AWS networking.

```mermaid
graph TD
    Internet((Internet)) --- IGW[Internet Gateway]
    
    subgraph VPC [Virtual Private Cloud]
        IGW --- Router[VPC Router]
        
        subgraph AZ1 [Availability Zone A]
            subgraph PubSub1 [Public Subnet]
                NACL_Pub[Network ACL] --- ALB[Application Load Balancer]
                ALB --- NAT[NAT Gateway]
            end
            
            subgraph PrivSub1 [Private Subnet]
                NACL_Priv[Network ACL] --- SG_App[App Security Group]
                SG_App --- EC2[App EC2 Instance]
                EC2 --- SG_DB[DB Security Group]
                SG_DB --- RDS[(RDS Database)]
            end
        end
        
        Router ==> NACL_Pub
        NAT -. "Egress only" .-> IGW
        ALB ==> NACL_Priv
        EC2 -. "Internet Access" .-> NAT
    end
```

### Key VPC Concepts
* **Virtual Private Cloud (VPC):** A logically isolated virtual network dedicated to your AWS account. It exists at the **Regional** level.
* **Subnets:** Segments of a VPC's IP address range (CIDR block) where you place groups of isolated resources. Subnets exist at the **Availability Zone** level.
  * *Public Subnet:* Has a route to the Internet Gateway (IGW).
  * *Private Subnet:* Does *not* have a direct route to the IGW. 
* **NAT Gateways:** If an EC2 instance in a private subnet needs to download a software update from the internet, it cannot use an IGW. It must route its traffic *out* through a NAT Gateway sitting in the public subnet.

> 💡 **ARCHITECT PRO-TIP: VPC Peering & Transit Gateways**
> If you have two VPCs that need to communicate, you use **VPC Peering**. However, peering is *non-transitive* (VPC A peering with B, and B peering with C, does NOT mean A can talk to C). If you have dozens or hundreds of VPCs, you use an **AWS Transit Gateway** as a central hub-and-spoke router to simplify the architecture.

---

## 🚀 3. Connectivity & Acceleration

When you need to connect your corporate data center to AWS, or speed up global traffic, you use dedicated networking solutions.

| Solution | Medium | Speed / Performance | Key Benefit |
| :--- | :--- | :--- | :--- |
| **Site-to-Site VPN** | Public Internet | **5 Gbps** | Encrypted, fast setup (minutes). Subject to internet weather. |
| **Direct Connect (DX)** | Private Fiber | **1 Gbps – 400 Gbps** | Dedicated physical fiber. Bypasses the public internet entirely. |
| **Global Accel.** | AWS Backbone | Optimized TCP/UDP | Uses **Static Anycast IPs** to route global traffic onto the AWS backbone quickly. |
| **Transfer Accel.** | Edge Locations | S3-Specific | Speeds up **S3 Uploads** from users far away by using CloudFront Edge nodes. |

### Deep Dive: Edge Acceleration
* **AWS Global Accelerator:** Ideal for non-HTTP use cases (like gaming or IoT/UDP traffic) where you need to give global users a static IP address that quickly routes them onto the high-speed AWS global fiber network, rather than bouncing around the public internet.
* **S3 Transfer Acceleration:** Ideal when a user in Australia needs to upload a massive video file to an S3 bucket in Virginia. Instead of uploading across the public internet, they upload it to an Edge Location in Sydney, and AWS routes it over their private fiber network to Virginia.