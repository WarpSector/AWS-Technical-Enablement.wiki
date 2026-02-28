# 🚀 Domain 3: Migration, AI/ML, & End-User Computing

> **The final phase of Cloud Architecture is transformation.** Once an enterprise migrates its raw data to the cloud, it can leverage Artificial Intelligence and Machine Learning to turn that data into predictive insights, while empowering a globally distributed workforce with virtual desktops.

---

## 📦 1. AWS Migration & Data Transfer

Moving enterprise workloads to the cloud requires specific tools based on the medium (online vs. offline) and the scale (Gigabytes vs. Petabytes).

| Service | Focus | Best Use Case |
| :--- | :--- | :--- |
| **Migration Hub** | Management | Central dashboard for tracking all migration tools. |
| **DMS** | Databases | Zero-downtime database moves (Source DB stays live). |
| **SMS / MGN** | Servers | Migrates on-prem servers and VMs to EC2 instances. |
| **DataSync** | Online | Syncing on-prem storage to S3/EFS over the web. |
| **Snowball Edge** | Physical | Moving 80TB+ using a tamper-proof shipping briefcase. |
| **Snowmobile** | Physical | Moving 100PB (Exabyte scale) via a literal semi-truck. |

---

## 🧠 2. The AI & Machine Learning Ecosystem

AWS structures its AI/ML offerings into three distinct tiers, ranging from fully customized infrastructure for data scientists down to plug-and-play APIs for standard developers. 

```mermaid
graph LR
    subgraph Tier 1: AI Services
        T1[Pre-Trained APIs <br> Lex, Polly, Rekognition]
    end
    
    subgraph Tier 2: ML Services
        T2[Managed Model Building <br> Amazon SageMaker]
    end
    
    subgraph Tier 3: ML Frameworks
        T3[Raw Infrastructure <br> PyTorch, TensorFlow on EC2]
    end

    T3 --->|Abstracts complexity| T2
    T2 --->|Packages into products| T1
```

### 🤖 The Tier 1 AI Service Catalog (Master List)



| Domain | Service Name | Core Function & "Exam Logic" |
| :--- | :--- | :--- |
| **Language** | **Amazon Comprehend** | NLP: Finds sentiment, entities, and PII in text. |
| **Language** | **Amazon Polly** | Text-to-Speech: Creates lifelike audio voices. |
| **Language** | **Amazon Transcribe** | Speech-to-Text: Converts audio files to text. |
| **Language** | **Amazon Translate** | Translation: Converts text between languages real-time. |
| **Vision** | **Amazon Rekognition** | Image/Video: Identifies faces, objects, and unsafe content. |
| **Vision** | **Amazon Textract** | OCR: Extracts data from tables/forms (not just raw text). |
| **Conversational** | **Amazon Lex** | Chatbots: The engine behind Alexa for your apps. |
| **Conversational** | **Amazon Personalize** | Recommendations: Like "Customers who bought this..." |
| **Search** | **Amazon Kendra** | Intelligent Search: NLP search across enterprise data. |
| **Ops & Code** | **Amazon DevOps Guru** | AIOps: Finds "weird" behavior/anomalies in system logs. |

---

## 🌌 3. Generative AI & Deep Learning

Deep Learning (DL) is a subset of ML that uses simulated artificial neural networks. Generative AI is a type of deep learning powered by **Foundation Models (FMs)** or Large Language Models (LLMs) trained on vast datasets.

* **Amazon Bedrock:** A fully managed, serverless GenAI service. It provides a single API to access multiple industry-leading Foundation Models (from Anthropic, Meta, Amazon, etc.) so you can build GenAI apps without managing infrastructure.
* **Amazon Q:** An interactive, conversational AI-assistant tailored for enterprise businesses. It securely integrates with a company's internal repositories to answer questions, write code, and summarize data.
* **Amazon SageMaker Jumpstart:** An ML hub offering pre-built algorithms and Foundation Models that you can deploy with one click into your own secure SageMaker environment.

---

## 💻 4. Customer Enablement & End-User Computing (EUC)

AWS provides managed infrastructure for end-users, ensuring that corporate data remains secure in the cloud rather than sitting locally on a vulnerable laptop.

| Service | Primary Function | Ideal For... |
| :--- | :--- | :--- |
| **WorkSpaces** | Full Virtual Desktop (DaaS) | Full-time employees needing a persistent Windows/Linux "Cloud PC." |
| **AppStream 2.0** | Application Streaming | Students/contractors needing specific "heavy" apps streamed to a browser. |
| **WorkLink** | Mobile Web Access | Accessing internal company wikis securely on a mobile phone (No VPN needed). |
| **WorkDocs** | Document Collaboration | Teams co-authoring, versioning, and sharing secure files centrally. |
| **IoT Core** | Device Management | Connecting and scaling "smart" hardware (sensors, factory machines) to AWS. |

> 💡 **ARCHITECT PRO-TIP: WorkSpaces vs. AppStream**
> If the user needs to log into a complete desktop environment that remembers their wallpaper and saved files tomorrow, use **WorkSpaces**. If the user just needs to open a heavy 3D modeling application in their web browser for a two-hour session and then close it, use **AppStream 2.0**.