# 🚧 Domain 1: Fundamentals of AI, ML, and DL
*(Active Build Pipeline: Preparing for AWS AIF-C01)*

> **The modern AI landscape is a set of nested Russian dolls.** To understand Generative AI, you must first understand the Deep Learning neural networks that power it, the Machine Learning statistics that train it, and the overarching Artificial Intelligence goals that define it.

---

## 🧠 1. The AI Taxonomy (The Relationship Hierarchy)



| Technology | Definition & Scope | Key Characteristics |
| :--- | :--- | :--- |
| **Artificial Intelligence (AI)** | The broadest field focused on machines mimicking human intelligence. | Uses logic, rule-based systems, and algorithms for perception and reasoning. |
| **Machine Learning (ML)** | A subset of AI that learns patterns from data to build models automatically. | Relies on statistical models and inference rather than explicit instructions. |
| **Deep Learning (DL)** | A subset of ML using multi-layered neural networks to mimic the human brain. | Excels at analyzing complex, unstructured data like images and natural speech. |
| **Generative AI (GenAI)** | A subset of DL powered by massive pre-trained Foundation Models (FMs). | Focuses on **creating new content** (text, audio, images) rather than just recognizing it. |

### 🗺️ Architectural Topology: The Taxonomy
```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    A["**Artificial Intelligence (AI)** <br> The overarching science of mimicking human logic."]
    B["**Machine Learning (ML)** <br> Searching for patterns in historical data to make predictions."]
    C["**Deep Learning (DL)** <br> Multi-layered neural networks handling unstructured data."]
    D["**Generative AI** <br> Foundation Models (FMs) creating entirely new content."]

    A --> B
    B --> C
    C --> D
```

---

## ⚖️ 2. The Great Distinctions: AI vs. ML vs. DL

Understanding when to use which technology is a core competency for cloud architects. You do not need a deep learning neural network to predict customer churn; a simple machine learning model will do.

### AI vs. Machine Learning
* **AI** is the end goal (completing a complex human task efficiently). It often uses prebuilt APIs.
* **ML** is the method to get there. It requires you to select datasets, choose statistical models, and iteratively refine them based on hundreds of data points.

### Machine Learning vs. Deep Learning (The Feature Extraction Shift)
The most critical difference between ML and DL is how they handle "features" (the data points used to make a decision).

| Feature | Machine Learning (ML) | Deep Learning (DL) |
| :--- | :--- | :--- |
| **Data Suitability** | Best for **structured data** (e.g., CSV files of customer data). | Ideal for **unstructured data** (e.g., raw audio, photos, text). |
| **Feature Extraction** | **Manual:** Humans must select and extract key features from raw data. | **Automatic:** Neural networks identify and extract features without human intervention. |
| **Infrastructure** | Low to moderate; can run on a single server. | High; requires scalable cloud clusters and expensive GPUs. |
| **Interpretation** | Easier to interpret (e.g., viewing a decision tree). | Harder to interpret; often described as a "black box." |

---

## 🏗️ 3. Specialized Deep Learning Architectures



[Image of Artificial Neural Network architecture]


Deep Learning relies on artificial neural networks. Different types of data require different types of network architectures.

| Model (Type) | The Analogy | Best Input Data | Primary Exam Use Case |
| :--- | :--- | :--- | :--- |
| **CNN** (Convolutional) | **The Visual Designer:** Scans data like a grid to find edges and shapes. | Images, Video | **Computer Vision:** An autonomous car seeing a stop sign, or Amazon Rekognition finding a face. |
| **RNN** (Recurrent) | **The Scriptwriter:** Processes data in a specific sequence using a "memory" of context. | Text, Audio, Time-Series | **NLP:** Understanding language or predicting stock prices. *(Note: The ancestor to modern Transformers).* |
| **GAN** (Generative Adversarial) | **Student vs. Teacher:** Pits a "Generator" (faker) against a "Discriminator" (checker). | Random Noise | **Synthetic Data:** Creating realistic fake data, deepfakes, or early-stage image generation. |