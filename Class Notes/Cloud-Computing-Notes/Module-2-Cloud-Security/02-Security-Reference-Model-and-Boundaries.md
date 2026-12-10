---
subject: Cloud Computing
module: Module 2
weightage: "30-33 Marks"
priority: High
assignment_refs: [Assg-2-Q3]
status: pending
tags: [cloud-computing, mca-sem3, module-2, security]
---

# 02 — Security Reference Model & Service Boundaries

> **Navigation:** [[01-Traditional-vs-Cloud-Security|← Traditional vs. Cloud Security]] | [[00-MOC-Cloud-Computing|Module Overview]] | Next: [[03-Cloud-Threats-and-Abuse|Cloud Threats & Abuse →]]
> **Related:** [[04-Cloud-Attacks-and-Vendors]]

---

## 1. The CIA Triad in Cloud Computing

Before examining the Security Reference Model, every cloud security control is designed to uphold the **CIA Triad** (Lecture 8, Slide 7):
- **Confidentiality:** Ensuring that only authorized users, processes, or systems can access sensitive cloud data (achieved via encryption, IAM, and access control lists).
- **Integrity:** Ensuring that cloud data remains accurate, complete, and unaltered by unauthorized parties during storage, processing, or transit (achieved via hashing, digital signatures, and TLS).
- **Availability:** Ensuring that cloud systems, applications, and data remain accessible and operational whenever authorized users need them (achieved via redundancy, auto-scaling, backups, and DDoS protection).

---

## 2. Cloud Security Reference Model (SRM) *(Assg 2 Q3)*

**Definition:** A **Security Reference Model (SRM)** in Cloud Computing is a structured architectural framework that identifies the security components, responsibilities, policies, and technical controls required to protect cloud infrastructure, applications, networks, and data—ensuring **Confidentiality, Integrity, and Availability (CIA)**.

### Layered Architecture of the Security Reference Model

```mermaid
flowchart TB
    Gov["Governance, Compliance & SLA Layer (Policies, Audits, Shared Responsibility)"]
    IAM["1. Identity & Access Management (MFA, RBAC, Least Privilege)"]
    AppData["4. Data Security (Encryption, Key Management, Classification, Backups)"]
    Net["2. Network Security (Firewalls, Security Groups, VPN, TLS, DDoS Defense)"]
    Infra["3. Infrastructure Security (Hypervisor, VMs, OS Hardening, Patching)"]
    Mon["5. Monitoring & Incident Response (SIEM, Audit Logs, Alerts, IR Plans)"]

    Gov --> IAM
    IAM --> AppData
    AppData --> Net
    Net --> Infra
    Infra --> Mon
```

### The 5 Major Components of the Security Reference Model (Lecture 8, Slides 9–10)

1. **Identity and Access Management (IAM)**
   - **Purpose:** Controls *who* can access cloud resources and *what actions* they are permitted to perform.
   - **Key Controls/Examples:** Strong passwords, **Multi-Factor Authentication (MFA)**, **Role-Based Access Control (RBAC)**, Attribute-Based Access Control (ABAC), Single Sign-On (SSO), and the **Principle of Least Privilege**.

2. **Network Security**
   - **Purpose:** Protects data-in-transit and communication pathways between users, applications, servers, and virtualized cloud networks.
   - **Key Controls/Examples:** Virtual Firewalls, **Security Groups** & Network ACLs, **Network Segmentation (VPCs/Subnets)**, VPNs, **TLS (Transport Layer Security)** encryption, and **DDoS (Distributed Denial-of-Service)** protection.

3. **Infrastructure Security**
   - **Purpose:** Protects the underlying physical data centers, compute nodes, virtualization layers, hypervisors, virtual machines, and host operating systems.
   - **Key Controls/Examples:** Automated **security patching**, OS and hypervisor **system hardening**, **workload isolation** (preventing cross-tenant VM escape), and continuous **vulnerability scanning**.

4. **Data Security**
   - **Purpose:** Protects sensitive information throughout its entire lifecycle: **storage (at rest), transmission (in transit), processing (in use), and disposal (sanitization)**.
   - **Key Controls/Examples:** AES-256 **encryption**, centralized **Key Management Systems (KMS)**, **data classification** (public, internal, confidential), granular access restrictions, and automated **backup and disaster recovery**.

5. **Monitoring and Incident Response**
   - **Purpose:** Continuously detects suspicious behavior, supports forensic investigation, and enables rapid containment and recovery from security incidents.
   - **Key Controls/Examples:** Immutable **audit logs** (e.g., AWS CloudTrail), real-time security **alerts**, **SIEM (Security Information and Event Management)** monitoring, and documented **Incident Response (IR) plans**.

> [!tip] Memory Hook / Mnemonic
> Remember the 5 SRM Components as **I-N-I-D-M** (**"I Need Instant Data Monitoring"**):
> 1. **I**AM
> 2. **N**etwork Security
> 3. **I**nfrastructure Security
> 4. **D**ata Security
> 5. **M**onitoring & Incident Response

---

## 3. Security Service Boundaries (IaaS, PaaS, SaaS)

**Core Principle (Lecture 8, Slides 20–21):**
Each cloud service delivery model creates a **Security Service Boundary**—the exact dividing line where the **Cloud Service Provider's (CSP)** security responsibilities end and the **Customer's** responsibilities begin.
- Any security mechanism **below the boundary** must be built into the platform and maintained by the **CSP**.
- Any security mechanism **above the boundary** must be configured and maintained by the **Customer**.
- **Stack Rule:** *As a user ascends the cloud stack from IaaS → PaaS → SaaS, integrated functionality and provider-managed security **increase**, while direct customer control **decreases**. Therefore, verifying security terms in the **Service Level Agreement (SLA)** becomes increasingly critical at higher layers.*

```mermaid
flowchart TB
    subgraph IaaS["IaaS (e.g., AWS EC2)"]
        I_C["Customer Manages: Data, Apps, Runtime, Middleware, Guest OS, Virtual Firewall"]
        I_P["Provider Manages: Virtualization/Hypervisor, Physical Servers, Storage, Physical Network"]
        I_C --- I_P
    end
    subgraph PaaS["PaaS (e.g., Google App Engine)"]
        P_C["Customer Manages: Data, Application Code, App-level IAM"]
        P_P["Provider Manages: Runtime, Middleware, OS, Virtualization, Physical Hardware"]
        P_C --- P_P
    end
    subgraph SaaS["SaaS (e.g., Salesforce, Gmail)"]
        S_C["Customer Manages: Data Classification, User Access/IAM, Endpoint Devices"]
        S_P["Provider Manages: Application, Data Storage, Runtime, OS, Virtualization, Hardware"]
        S_C --- S_P
    end
```

### Detailed Security Issues & Boundaries by Service Model (Lecture 8, Slides 22–24)

#### 1. Infrastructure as a Service (IaaS)
- **Boundary:** Provider secures physical hardware, network, and the **virtualization manager (hypervisor)**. Customer secures everything from the **Guest OS** upward (OS patches, firewalls, runtime, applications, data).
- **Security Characteristics & Issues:**
  - Offers the **least integrated security** out of the box, giving developers the **highest control** over security configurations.
  - Security depends heavily on there being **no vulnerability in the virtualization manager (hypervisor)** (e.g., VM Escape risks).
  - Prone to varying degrees of risk depending on the **deployment model** (Public IaaS vs. Private IaaS vs. Hybrid IaaS).

#### 2. Platform as a Service (PaaS)
- **Boundary:** The vendor's security boundary extends up to include the **host OS, software framework, and middleware layer**. The customer is responsible for securing their **custom application code** and **data**.
- **Security Characteristics & Issues:**
  - Security **below the application level** (such as host and network intrusion prevention) remains in the **provider's scope**.
  - The provider must offer strong assurances that **data remains inaccessible between co-hosted applications** (multi-tenant application isolation).
  - Customers must still guard against application-layer flaws (e.g., SQL injection, insecure APIs) in the code they deploy on the platform.

#### 3. Software as a Service (SaaS)
- **Boundary:** Offers the **most integrated functionality and highest provider-managed security**. The provider manages the entire application stack; the customer manages **user access (IAM), data governance, and client endpoints**.
- **Key Security Elements in SaaS Development & Deployment (Lecture 8, Slide 22):**
  1. **Data Security:** Encryption of customer data at rest and in transit.
  2. **Network Security:** Secure TLS connections and protection against network interception.
  3. **Data Locality:** Knowing *where* (which country/jurisdiction) data is physically stored for compliance (e.g., GDPR).
  4. **Data Integrity:** Preventing unauthorized modification or corruption of tenant data.
  5. **Data Segregation:** Ensuring strict logical separation between multiple organizations sharing the same SaaS database.
  6. **Data Access:** Granular RBAC and policy enforcement governing who can view/export records.
  7. **Authentication and Authorization:** Strong SSO, MFA, and session management to prevent account takeover.

> [!important] Exam Hot Topic
> In a 10-mark question on **Security Reference Model (Q3)**, always include:
> 1. **Definition** + **CIA Triad**
> 2. **Layered Diagram** showing the 5 components
> 3. **All 5 SRM Components** with examples
> 4. **Security Service Boundaries** across IaaS, PaaS, and SaaS (with the Shared Responsibility table/diagram)

> [!warning] Common Trap
> **Shared Responsibility ≠ Provider Secures Everything.** Even in **SaaS**, the customer is *never* 100% exempt from security—the customer always owns **Data Classification, User Provisioning/Deprovisioning (IAM), and Endpoint Security**.

---

## Self-Test Revision Checklist
- [ ] Can I define the **Security Reference Model (SRM)** and list the **CIA Triad** goals? *(Assg 2 Q3)*
- [ ] Can I draw the layered SRM diagram and explain all **5 Major Components** (IAM, Network, Infrastructure, Data, Monitoring & IR) with 2–3 concrete examples each?
- [ ] Can I explain the **Security Service Boundary** rule as you move from IaaS → PaaS → SaaS?
- [ ] Can I list the **7 key SaaS security elements** from Lecture 8 (Data security, Network security, Data locality, Data integrity, Data segregation, Data access, Authentication & authorization)?
