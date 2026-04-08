# CST8917 – Serverless Applications
## Assignment 2 – Serverless Service Alternatives Report

---

## 1. Executive Summary Table
The following table provides a high-level mapping of the Azure services studied in CST8917 to their counterparts in Amazon Web Services (AWS) and Google Cloud Platform (GCP).

| Azure Service | AWS Equivalent | GCP Equivalent |
| :--- | :--- | :--- |
| **Azure Functions** | AWS Lambda | Cloud Functions |
| **Durable Functions** | AWS Step Functions | Cloud Workflows |
| **Azure Logic Apps** | AWS Step Functions / AppFlow | Application Integration |
| **Azure Service Bus** | Amazon SQS (Queues) / SNS (Topics) | Pub/Sub |
| **Azure Event Grid** | AWS EventBridge | Eventarc |
| **Azure Event Hubs** | Amazon Kinesis Data Streams | Cloud Pub/Sub (High Throughput) |

---

## 2. Detailed Service Comparisons

### 2.1 Compute: Azure Functions
**Overview:** A Function-as-a-Service (FaaS) platform that allows users to run event-triggered code without managing infrastructure.

| Feature | Azure Functions | AWS Lambda | GCP Cloud Functions |
| :--- | :--- | :--- | :--- |
| **Triggers/Bindings** | Declarative Input/Output bindings. | Event source mappings (S3, DynamoDB). | HTTP, Pub/Sub, Cloud Storage. |
| **Integration** | Tight integration with Azure AD & DevOps. | Deepest integration with 200+ AWS services. | Native for Firebase & BigQuery. |
| **Pricing** | Consumption-based ($0.20/1M exec). | Request count + Duration (GB-seconds). | Tiered based on CPU/RAM/Network. |

**Narrative Analysis:** Azure Functions is unique for its **Bindings**, which significantly reduce boilerplate code. AWS Lambda is the most mature, supporting the widest array of languages and triggers. GCP Cloud Functions is preferred for its simplicity and fast deployment times.

---

### 2.2 Orchestration: Durable Functions
**Overview:** An extension of Functions that enables stateful workflows and long-running operations via code.

| Feature | Azure Durable Functions | AWS Step Functions | GCP Cloud Workflows |
| :--- | :--- | :--- | :--- |
| **Management** | **Code-centric** (Python/JS/C#). | **JSON/YAML-centric** (Visual). | **YAML/JSON-centric**. |
| **Patterns** | Fan-out/Fan-in, Chaining, Monitors. | Standard & Express Workflows. | HTTP-native API chaining. |
| **Monitoring** | Durable Functions Monitor/App Insights. | Visual execution path debugging. | Built-in execution logs. |

**Narrative Analysis:** Azure allows developers to maintain state using **actual code**, which is powerful for complex logic. AWS Step Functions provides a **Visual Designer**, making it easier for non-developers to understand the business flow.

---

### 2.3 Workflow Automation: Azure Logic Apps
**Overview:** A low-code platform for building automated business workflows using a visual designer.

| Feature | Azure Logic Apps | AWS AppFlow / Step Functions | GCP Application Integration |
| :--- | :--- | :--- | :--- |
| **Design Surface** | Drag-and-drop web designer. | Flow designer / Visual Workflow. | Visual Integration Canvas. |
| **Connectors** | 400+ (O365, SAP, Salesforce). | Limited SaaS connectors. | Focused on enterprise SaaS & GCP. |
| **Pricing** | Pay-per-action/connector. | Per flow run / per record. | Subscription or usage-based. |

**Narrative Analysis:** Logic Apps leads the market in SaaS connectivity (especially Microsoft 365). AWS focuses more on compute-to-compute orchestration, whereas GCP's solution is designed for enterprise data integration.

---

### 2.4 Messaging & Eventing

#### **Azure Service Bus (Enterprise Messaging)**
* **AWS:** **Amazon SQS** (Pull) and **Amazon SNS** (Push). 
* **GCP:** **Pub/Sub**.
* **Analysis:** Azure Service Bus is an all-in-one broker supporting advanced features like sessions and dead-lettering. AWS requires combining two services (SQS/SNS) to achieve similar patterns. GCP Pub/Sub is globally scaled by default.

#### **Azure Event Grid (Eventing)**
* **AWS:** **AWS EventBridge**.
* **GCP:** **Eventarc**.
* **Analysis:** These services act as the "reactive" glue. EventBridge is notable for its **Schema Registry**, while Event Grid is optimized for near-instant routing within the Azure fabric.

#### **Azure Event Hubs (Big Data Ingestion)**
* **AWS:** **Amazon Kinesis**.
* **GCP:** **Cloud Pub/Sub**.
* **Analysis:** Designed for high-throughput data streaming. Event Hubs is Kafka-compatible, whereas Kinesis offers deeper "sharding" capabilities for manual performance tuning.

---

## 3. Monitoring & Observability
All three providers offer integrated tools for logging and tracing serverless components:

* **Azure:** **Application Insights** (Best for distributed tracing and KQL queries).
* **AWS:** **CloudWatch & X-Ray** (Standard logging and request visualization).
* **GCP:** **Cloud Monitoring & Logging** (Native integration with Google's operations suite).

---

## 4. Strengths & Weaknesses

### **Microsoft Azure**
* **Strengths:** Best-in-class developer tools (VS Code), powerful Bindings, enterprise SaaS connectivity.
* **Weaknesses:** Cold starts can be inconsistent; complex networking for private access.

### **Amazon Web Services (AWS)**
* **Strengths:** Industry standard; massive scalability; most granular security controls (IAM).
* **Weaknesses:** Fragmented messaging services (SQS vs SNS); complex pricing models.

### **Google Cloud Platform (GCP)**
* **Strengths:** Very simple setup; global scale without regional configuration; superior data analytics integration.
* **Weaknesses:** Smaller ecosystem of third-party triggers compared to AWS.

---

## 5. Conclusion
Each cloud provider offers a robust serverless stack. For a CDO professional, **Azure** offers a superior "code-first" experience for enterprise integrations. **AWS** remains the powerhouse for massive, customized architectures, while **GCP** is the go-to for speed and data-centric applications.
