---
subject: Cloud Computing
module: Module 1
weightage: "12-15 Marks"
priority: Medium
assignment_refs: [Q3, Q4, Q5]
status: pending
tags: [cloud-computing, mca-sem3, module-1]
---
---
subject: Cloud Computing
module: Module 1
weightage: "12-15 Marks"
priority: Medium
assignment_refs: [Q3, Q4, Q5]
status: pending
tags: [cloud-computing, mca-sem3, module-1]
---

# 02 — Cloud Service Models & Deployment Models

> **Navigation:** Previous: [[01-Evolution-Traditional-vs-Cloud]] | [[00-MOC-Cloud-Computing]] | Next: [[03-Adoption-Challenges-and-SLA-Math]]

---

## 1. Cloud Service Models: IaaS vs. PaaS vs. SaaS (Assg 1 Q3)

Cloud computing delivers IT capabilities across three primary service layers, plus specialized extensions collectively termed **XaaS (Anything as a Service)** (e.g., DBaaS, STaaS, DaaS, CaaS, MaaS). As you move from IaaS → PaaS → SaaS, **abstraction increases** and **consumer management overhead decreases**, at the cost of fine-grained infrastructure control.

### Detailed Comparison

| Dimension | IaaS (Infrastructure as a Service) | PaaS (Platform as a Service) | SaaS (Software as a Service) |
| :--- | :--- | :--- | :--- |
| **Abstraction Level** | **Low** — exposes raw virtualized compute, storage, and networking primitives. | **Medium** — abstracts OS, middleware, and runtime; exposes deployment/API platform. | **High** — abstracts the entire hardware and software stack; exposes a ready-to-use app. |
| **Target User Base** | Cloud Architects, System Administrators, Network & DevOps Engineers. | Software Developers, Application Architects, Data/BI Engineers. | End Users, Business Professionals, Knowledge Workers. |
| **Vendor-Managed Stack** | Physical Data Center, Networking, Storage, Servers, Virtualization (Hypervisor). | Everything in IaaS **+ Operating System, Middleware, Runtimes, Container Orchestration**. | Everything in PaaS **+ Application Code, App Updates, Data Storage Infrastructure**. |
| **Consumer-Managed Stack** | **OS, Middleware, Runtimes, Applications, Data**, and Guest Security/Patching. | **Application Code & Business Logic, App Configuration, and Data**. | **User Access/Permissions, App Settings, and User-Entered Data**. |
| **Commercial Examples** | **AWS EC2 & S3**, **Google Compute Engine (GCE)**, Microsoft Azure VMs, Rackspace. | **Google App Engine (GAE)**, **Heroku**, **AWS Elastic Beanstalk**, Red Hat OpenShift, Azure App Service. | **Salesforce CRM**, **Google Workspace (Docs/Gmail)**, **Microsoft 365**, Zoom. |

### Visual Responsibility Stack

```mermaid
flowchart LR
    subgraph OnPrem["On-Premises (You Manage All)"]
        direction TB
        O1["Data & Access"] --> O2["Applications"] --> O3["Runtime & Middleware"] --> O4["Operating System"] --> O5["Virtualization & Hardware"]
    end
    subgraph IaaS["IaaS (e.g., AWS EC2)"]
        direction TB
        I1["Consumer:<br/>Data, Apps, Runtime,<br/>Middleware, OS"] --> I2["Vendor:<br/>Virtualization, Servers,<br/>Storage, Network"]
    end
    subgraph PaaS["PaaS (e.g., Google App Engine)"]
        direction TB
        P1["Consumer:<br/>Data & Applications"] --> P2["Vendor:<br/>Runtime, Middleware, OS,<br/>Virtualization, Hardware"]
    end
    subgraph SaaS["SaaS (e.g., Salesforce)"]
        direction TB
        S1["Consumer:<br/>User Access & Data Config"] --> S2["Vendor:<br/>Applications, Runtime, OS,<br/>Virtualization, Hardware"]
    end
```

> [!tip] Memory Hook / Mnemonic
> Think of **Pizza as a Service**:
> - **On-Premises:** Make dough, bake at home, set the table.
> - **IaaS:** Buy frozen pizza + oven rental (you bake and serve).
> - **PaaS:** Order pizza delivery (vendor bakes; you just set the table & serve).
> - **SaaS:** Dine out at a restaurant (everything is handled for you).

> [!warning] Common Trap
> In `assignment soln.pdf` Q3, PaaS and SaaS details were left incomplete. In exams, always explicitly state **both** what the **vendor manages** and what the **consumer manages** (the Shared Responsibility boundary) for all three models.

---

## 2. Cloud Deployment Models (Assg 1 Q4)

The terms *Public, Private, Hybrid,* and *Community* describe **who owns, governs, and accesses** the cloud—not necessarily its physical location (a private cloud can be hosted on-premises or at a co-location facility).

| Criteria | Public Cloud | Private Cloud | Hybrid Cloud | Community Cloud |
| :--- | :--- | :--- | :--- | :--- |
| **Governance Control** | **Low** — provider controls physical hardware, patching schedules, and underlying policies. | **Maximum** — single organization retains full control over governance, compliance, and SLAs. | **Split / Tiered** — strict governance on private core; shared governance on public workloads. | **Shared / Federated** — governed jointly by member organizations or a dedicated third party. |
| **Multi-Tenancy** | **True Multi-Tenancy** — compute, storage, and network are shared across unrelated customers. | **Single-Tenant** — dedicated exclusively to one organization. | **Mixed** — single-tenant for sensitive core; multi-tenant for burst/public tier. | **Restricted Multi-Tenancy** — shared only among organizations with common compliance/mission. |
| **Security Posture** | Provider secures the cloud; tenant secures data/IAM; exposed to multi-tenant & public internet risks. | Highest isolation and physical security; easily meets strict audit/regulatory mandates. | High security if sensitive data stays private and cross-cloud links use encrypted VPN/Direct Connect. | Tailored to industry-specific regulations (e.g., HIPAA, FedRAMP, banking standards). |
| **Cost Structure** | **Zero CapEx, Pure OpEx** (pay-as-you-go); lowest economies-of-scale unit cost. | **High CapEx** (hardware, facilities) + internal IT staffing OpEx; inflexible pricing. | **Balanced** — CapEx/base OpEx for private baseline + variable OpEx only during bursts. | **Shared CapEx/OpEx** split across participating member organizations. |
| **Network Latency** | **Variable / Higher** — traverses the public Internet (subject to routing hops and congestion). | **Low & Predictable** — operates over high-speed internal LAN/intranet. | **Dual** — low LAN latency internally; WAN/tunnel latency between private and public tiers. | **Moderate** — depends on dedicated WAN/MPLS links connecting member sites. |

### Key Concepts: VPC & Cloud Bursting
- **Virtual Private Cloud (VPC):** A logically isolated virtual network carved out inside a **Public Cloud** (e.g., Amazon VPC). It gives an enterprise its own private IP range, subnets, route tables, and security groups over shared public infrastructure.
- **Cloud Bursting:** An application runs in a **Private Cloud** under normal load and automatically **bursts into a Public Cloud** when demand spikes beyond private capacity—avoiding the cost of buying idle hardware for rare peaks.

---

## 3. Case Study: HIPAA Healthcare Hybrid Cloud Architecture (Assg 1 Q5)

> [!important] Exam Hot Topic
> Scenario-based deployment questions (like Q5 and Mid-Term papers) carry high marks. Always structure your answer as: **(1) Requirements Analysis → (2) Recommended Model → (3) Architectural Design → (4) Justification.**

### Scenario
A healthcare enterprise manages sensitive **Electronic Health Records (EHR)** under strict **HIPAA** compliance, while its patient portal experiences unpredictable **5x traffic spikes** during seasonal flu outbreaks.

### 1. Technical Requirements Analysis
- **Regulatory Compliance & Data Sovereignty:** EHRs contain Protected Health Information (PHI) requiring strict access auditing, encryption, and physical/logical isolation under HIPAA.
- **Extreme Elasticity:** Seasonal 5x traffic surges on the patient-facing web tier make static on-premises provisioning financially wasteful (idle capacity for most of the year) and operationally risky (crashes during outbreaks).

### 2. Recommended Deployment Model: **Hybrid Cloud**

### 3. Architectural Design

```mermaid
flowchart LR
    Patients["Patients & Browsers"] -->|"HTTPS / TLS"| LB["Public Cloud Load Balancer"]
    subgraph PublicCloud["Public Cloud (Elasticity Tier)"]
        LB --> ASG["Auto Scaling Group<br/>(Stateless Patient Portal)"]
    end
    ASG <-->|"Encrypted Tunnel<br/>(IPsec VPN / AWS Direct Connect)"| API["Internal API Gateway"]
    subgraph PrivateCloud["Private Cloud / On-Premises (HIPAA Core)"]
        API --> EHR["Encrypted EHR Database<br/>(PHI & Audit Logs)"]
    end
```

- **Private Cloud Core:** Hosts the **EHR Database**, PHI storage, and HIPAA audit logging inside an isolated, single-tenant on-premises environment.
- **Public Cloud Edge (Cloud Bursting):** Hosts the **stateless patient web portal** inside an **Auto Scaling Group** behind a Load Balancer to absorb 5x flu-season traffic spikes automatically.
- **Secure Interconnection:** Connects the Public Cloud portal to the Private Cloud EHR database via an **encrypted IPsec VPN** or **dedicated private link** (e.g., AWS Direct Connect / Azure ExpressRoute) with strict firewall rules and least-privilege IAM.

### 4. Justification
- **Compliance:** Sensitive PHI never resides permanently on multi-tenant public storage, simplifying HIPAA audits.
- **Cost & Elasticity:** The enterprise avoids purchasing 5x peak server capacity upfront (CapEx) and pays OpEx only for the temporary burst instances during flu season.

---

## 4. Private Cloud Vendor Categories & Platform Case Studies (Lectures 5 & 6)

### 4.1 Private Cloud Vendor Categories *(Lecture 5)*
1. **Services-Led Technology Vendors:** Large vendors with extensive customer bases, partner ecosystems, and sophisticated in-house hardware/software stacks whose consulting teams help companies lacking internal cloud expertise address security, governance, and cost.
2. **Systems Integrators:** Specialists with deep knowledge of data center creation, security, and service orientation who partner with technology providers to design, integrate, and implement private/hybrid clouds end-to-end.
3. **Technology Enablers:** Vendors offering SOA, service management, security, testing, storage, virtualization, and network management tools revamped for cloud environments *(sometimes cynically called **"cloud washing"**)*.

- **Major Private Cloud Platforms (Lecture 5):** Microsoft Private Cloud, VMware vCloud Suite Private Cloud, **OpenStack Private Cloud**, Platform9 OpenStack Private Cloud, Apache CloudStack Private Cloud.

### 4.2 Private Cloud Case Study: **OpenStack**
- An open-source cloud operating system that controls large pools of compute, storage, and networking resources throughout a data center.
- **Core Components:** **Nova** (Compute/VM lifecycle), **Swift** (Object Storage), **Cinder** (Block Storage), **Neutron** (Software-Defined Networking), **Keystone** (Identity/Auth), **Horizon** (Web Dashboard), **Glance** (VM Image Service).

### 4.3 Public Cloud Case Study: **Amazon Web Services (AWS)**
- Market-leading public cloud offering over 200 services on a pay-as-you-go OpEx model across global Regions and Availability Zones (AZs).
- **Core Building Blocks:**
  - **EC2 (Elastic Compute Cloud):** Resizable virtual servers (IaaS).
  - **S3 (Simple Storage Service):** Highly durable object storage.
  - **RDS (Relational Database Service):** Managed SQL databases (PaaS/DBaaS).
  - **VPC (Virtual Private Cloud):** Isolated virtual networking.
  - **IAM (Identity and Access Management):** Granular user, role, and permission control.

---

## Self-Test Revision Checklist

- [ ] Differentiate IaaS, PaaS, and SaaS across abstraction level, target users, vendor/consumer stack, and 2 commercial examples each.
- [ ] Contrast Public, Private, Hybrid, and Community Clouds across governance, multi-tenancy, security, cost, and latency.
- [ ] Draw and justify the **HIPAA Healthcare Hybrid Cloud** architecture for 5x flu-season traffic spikes.
- [ ] Define **VPC** and **Cloud Bursting** with a concrete use case.
- [ ] List the **3 Private Cloud Vendor Categories** (Services-led, Systems integrators, Technology enablers / "cloud washing") and name 4 core OpenStack & 4 core AWS services.

---
**Related Notes:** [[01-Evolution-Traditional-vs-Cloud]] | [[03-Adoption-Challenges-and-SLA-Math]] | [[05-VM-Migration-PrivateCloud-LoadBalancer]]