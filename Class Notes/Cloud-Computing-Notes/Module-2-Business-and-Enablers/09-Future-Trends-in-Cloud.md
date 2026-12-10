---
subject: Cloud Computing
module: Module 2
weightage: "30-33 Marks"
priority: High
assignment_refs: ["Q14"]
status: pending
tags: [cloud-computing, mca-sem3, module-2, business]
---

# Future Trends, Migration Paths & Selection Criteria in Cloud

> **Module II — Business and Enablers** | Syllabus Topic: *Future Directions in Cloud Computing, Migration Paths, Selection Criteria, Current Research Issues*
> **Navigation:** Previous: [[08-Cloud-SCM-and-CRM]] | [[00-MOC-Cloud-Computing]]

---

## 1. Future Technology Trends in Cloud Computing (Q14)

Cloud computing is evolving beyond basic virtual machines into intelligent, distributed, cloud-native, and zero-trust architectures across **four core pillars**:

```mermaid
flowchart TB
    FC["Future of Cloud Computing"] --> SM["1. Cloud Service Models"]
    FC --> DM["2. Cloud Deployment Models"]
    FC --> CA["3. Cloud Applications"]
    FC --> CS["4. Cloud Security"]

    SM --> SM1["Serverless / FaaS, XaaS, AIaaS"]
    DM --> DM1["Edge/Fog, Multi-Cloud, Hybrid, Distributed Cloud"]
    CA --> CA1["Cloud-Native, Microservices, Containers/K8s, Service Mesh"]
    CS --> CS1["Zero Trust, SASE, Confidential Computing, AI Threat Detection"]
```

### 1.1 Cloud Service Models
- **Serverless Computing & FaaS (Function-as-a-Service):** Developers deploy event-driven functions (e.g., AWS Lambda, Azure Functions) without managing servers; billing is strictly per millisecond of execution.
- **XaaS (Everything-as-a-Service):** Expansion of cloud delivery to specialized domains—Storage-as-a-Service, Database-as-a-Service (DBaaS), Security-as-a-Service (SECaaS), and IoT-as-a-Service.
- **AIaaS & MLaaS (AI / Machine Learning as a Service):** Pre-trained foundation models, LLM APIs, and managed GPU/TPU training pipelines (e.g., Vertex AI, Amazon Bedrock) democratizing AI without massive hardware CapEx.

### 1.2 Cloud Deployment Models
- **Edge and Fog Computing:** Processing IoT and real-time data near the data source (at the network edge) to achieve ultra-low latency and reduce backhaul bandwidth, while syncing summaries to central clouds.
- **Multi-Cloud & Hybrid Cloud:** Seamless workload portability across multiple public CSPs and on-premises private clouds to avoid vendor lock-in and meet data sovereignty laws.
- **Distributed Cloud:** Public cloud services physically distributed to different geographic locations (on-prem, colocation, telco edge) while still governed by a single CSP control plane (e.g., AWS Outposts, Azure Arc).

### 1.3 Cloud Applications
- **Cloud-Native Architecture:** Applications designed specifically for elastic, resilient cloud environments rather than lifted-and-shifted legacy monoliths.
- **Microservices:** Breaking monolithic apps into small, loosely coupled, independently deployable services communicating via lightweight APIs.
- **Containers & Kubernetes (K8s):** Lightweight OS-level virtualization (Docker) orchestrated at scale by Kubernetes for automated scheduling, self-healing, and rolling updates.
- **Service Mesh:** Dedicated infrastructure layer (e.g., Istio, Linkerd) managing service-to-service communication, observability, load balancing, and mutual TLS (mTLS).

### 1.4 Cloud Security
- **Zero Trust Architecture (ZTA):** *"Never trust, always verify"*—eliminates implicit network trust; every user, device, and microservice must continuously authenticate and authorize.
- **SASE (Secure Access Service Edge):** Converges cloud-delivered networking (SD-WAN) and security (Firewall-as-a-Service, CASB, ZTNA) at the edge for distributed workforces.
- **Confidential Computing:** Protects **data in use** by executing workloads inside hardware-based Trusted Execution Environments (TEEs / secure enclaves) so even the cloud provider cannot inspect memory.
- **AI-Driven Threat Detection:** Using ML/SOAR to detect anomalous API calls, lateral movement, and zero-day attacks in real time.

> [!important] Exam Hot Topic
> **Q14 (Assignment 2)** asks for future trends across **all 4 pillars** (Service Models, Deployment Models, Applications, Security). Structure your answer with those exact 4 headings and give 2–3 specific technologies under each.

---

## 2. Migration Paths for Cloud (Syllabus Extra)

Organizations migrating legacy workloads to the cloud follow **Gartner's / AWS's 6 Rs** migration strategies:

| Migration Strategy ("6 Rs") | Description | Best Use Case |
| :--- | :--- | :--- |
| **1. Rehost** (*Lift & Shift*) | Move applications as-is to cloud VMs with minimal or no code changes. | Fast data-center exit or legacy apps with tight deadlines. |
| **2. Replatform** (*Lift, Tinker & Shift*) | Make minor cloud optimizations (e.g., moving to managed DBaaS) without changing core architecture. | Reducing database/OS maintenance overhead quickly. |
| **3. Refactor / Re-architect** | Redesign the app into **cloud-native microservices** or serverless functions. | Mission-critical apps needing high elasticity and agility. |
| **4. Repurchase** (*Drop & Shop*) | Replace an existing on-prem system with a **SaaS** product (e.g., moving from custom CRM to Salesforce). | Commodity business functions (CRM, HR, Email). |
| **5. Retire** | Decommission obsolete or redundant applications discovered during portfolio assessment. | Saving licensing and maintenance costs immediately. |
| **6. Retain** (*Revisit*) | Keep workloads on-premises for now due to strict compliance, latency, or recent hardware investment. | Legacy mainframes or regulated data not ready for cloud. |

### Phased Cloud Migration Process
1. **Assess:** Discover inventory, dependencies, TCO, and security/compliance readiness.
2. **Plan & Prioritize:** Select the right "R" strategy per application and design landing zones.
3. **Migrate & Validate:** Execute pilot migrations, replicate data, and run functional/performance tests.
4. **Optimize:** Right-size instances, automate scaling, and implement FinOps cost governance.

> [!tip] Memory Hook / Mnemonic
> **6 Rs of Cloud Migration:** **Re**host, **Re**platform, **Re**factor, **Re**purchase, **Re**tire, **Re**tain.

---

## 3. Selection Criteria for Cloud Deployment (Syllabus Extra)

When choosing between **Public, Private, Hybrid, or Multi-Cloud** deployment models, architects evaluate six key criteria:

1. **Workload Sensitivity & Security:** Highly confidential IP or classified data favors **Private/Hybrid Cloud**; public-facing web apps fit **Public Cloud**.
2. **Regulatory Compliance & Data Sovereignty:** Laws (GDPR, HIPAA, RBI localization) dictating where data physically resides.
3. **Cost & Total Cost of Ownership (TCO):** Predictable, steady-state workloads may be cheaper on reserved/private infrastructure; spiky, unpredictable workloads benefit from public cloud OpEx.
4. **Latency & Performance:** Real-time industrial/IoT or trading apps require **Edge** or local region proximity.
5. **Scalability & Elasticity:** Seasonal or viral workloads require the near-infinite elasticity of **Public Cloud**.
6. **Vendor Lock-In & Portability:** Criticality of avoiding single-CSP dependency drives **Multi-Cloud** and container/Kubernetes adoption.

---

## 4. Current Issues Leading to Future Research Directions (Syllabus Extra)

| Current Issue / Gap | Future Research Direction |
| :--- | :--- |
| **Interoperability & Portability** | Standardized open APIs, cross-cloud orchestration, and vendor-neutral container/service meshes. |
| **Energy Efficiency & Carbon Footprint** | **Green Cloud Computing**—AI-driven thermal management, renewable-powered data centers, and carbon-aware workload scheduling. |
| **Edge-Cloud Orchestration** | Seamless offloading, state synchronization, and federated learning across thousands of heterogeneous edge nodes and central clouds. |
| **Quantum Threats to Encryption** | **Post-Quantum Cryptography (PQC)** and quantum-safe key distribution for long-lived cloud data. |
| **AI Workload Scheduling & Cost** | Specialized heterogeneous hardware scheduling (GPUs/TPUs/NPUs) and energy-efficient model serving. |

> [!warning] Common Trap
> Don't stop at Q14's 4 pillars if a syllabus-wide exam question asks about **Migration Paths** or **Selection Criteria**. Always be ready to pair the **4 Future Pillars** with the **6 Rs of Migration** and **Deployment Selection Criteria**.

---

## 5. Self-Test Revision Checklist

- [ ] Can I explain future trends across all **4 Pillars** (Service Models, Deployment Models, Cloud Applications, Cloud Security)?
- [ ] Can I define and distinguish **Serverless/FaaS**, **Edge/Fog Computing**, **Service Mesh**, **Zero Trust**, and **Confidential Computing**?
- [ ] Can I list and explain all **6 Rs of Cloud Migration** (Rehost, Replatform, Refactor, Repurchase, Retire, Retain)?
- [ ] Can I list **6 Selection Criteria** for choosing a cloud deployment model?
- [ ] Can I identify **4–5 current cloud issues** driving future research (Green Cloud, Interoperability, Edge-Cloud, Quantum-safe security)?

---
**Related Notes:** [[05-Multi-Cloud-Management]] | [[06-Biz-Clouds-Industry-Domains]] | [[07-Cloud-Enablers-BI-and-BigData]] | [[08-Cloud-SCM-and-CRM]] | [[00-MOC-Cloud-Computing]]
