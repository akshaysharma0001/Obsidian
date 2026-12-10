---
subject: Cloud Computing
module: Exam-Prep
weightage: "45 Marks"
priority: High
assignment_refs: ["Assg 1", "Assg 2"]
status: pending
tags: [cloud-computing, mca-sem3, exam-prep, cheat-sheet]
---
---
subject: Cloud Computing
module: Exam-Prep
weightage: "45 Marks"
priority: High
assignment_refs: ["Assg 1", "Assg 2"]
status: pending
tags: [cloud-computing, mca-sem3, exam-prep, cheat-sheet]
---

# Last-Minute Rapid Revision Cheat Sheet

> **Navigation:** [[00-MOC-Cloud-Computing|← Master MOC Dashboard]]
> **High-Yield Chapters:** [[02-Security-Reference-Model-and-Boundaries]] | [[03-Cloud-Threats-and-Abuse]] | [[04-Cloud-Attacks-and-Vendors]] | [[06-Biz-Clouds-Industry-Domains]] | [[03-Adoption-Challenges-and-SLA-Math]] | [[04-Virtualization-and-Hypervisors]]

---

## 1. Exam Weightage Split (45 Marks Total)

| Module | Weightage | Share | Core Focus Areas |
| :--- | :--- | :--- | :--- |
| **Module 2** | **30–33 Marks** | **~70%** | Cloud Security (SRM, Boundaries, 6 CSA Threats, 5 Attacks, Vendors) + Business & Enablers (Multi-Cloud, 6 Biz Clouds, BI/Big Data, SCM/CRM, Future Trends) |
| **Module 1** | **12–15 Marks** | **~30%** | Traditional vs. Cloud, NIST 5-3-4, IaaS/PaaS/SaaS, SLA Math, Virtualization, Type 1/2 Hypervisors, Migration, Load Balancing |

---

## 2. Key Definitions (Verbatim-Ready)

- **NIST 5-3-4 Model:** Cloud computing enables ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources:
  - **5 Essential Characteristics:** On-demand self-service, Broad network access, Resource pooling (multi-tenancy), Rapid elasticity, Measured service.
  - **3 Service Models:** IaaS, PaaS, SaaS.
  - **4 Deployment Models:** Public, Private, Hybrid, Community.
- **Buyya et al.:** A Cloud is a type of parallel and distributed system consisting of a collection of interconnected and virtualized computers that are dynamically provisioned and presented as one or more unified computing resources based on **Service Level Agreements (SLAs)** established through negotiation between the service provider and consumers.
- **SLA (Service Level Agreement):** A legally binding contract between a Cloud Service Provider (CSP) and customer specifying measurable QoS targets (availability %, latency, RPO/RTO), monitoring methods, and financial penalties/service credits for breaches.
- **ITaaS (IT as a Service):** An operational model where IT delivers compute, storage, networking, and applications to internal or external users as a standardized, self-service, metered utility (OpEx) rather than fixed upfront hardware (CapEx).
- **Hypervisor (VMM):** A software or firmware virtualization layer that abstracts physical hardware (CPU, RAM, I/O) and creates, schedules, and isolates multiple Virtual Machines (VMs) on a single physical host.

---

## 3. SLA Downtime Formulas & Nines Table

- **Annual Hours:** $365 \times 24 = \mathbf{8,760\text{ hrs/yr}}$ ($525,600\text{ mins/yr} = 31,536,000\text{ secs/yr}$)
- **Formula:** $\text{Allowable Downtime} = (1 - \text{Availability}) \times 8,760\text{ hrs}$

| Availability ("Nines") | Downtime % | Annual Hours | Exact Annual Downtime (H : M : S) |
| :--- | :--- | :--- | :--- |
| **99.9%** ("Three Nines") | $0.1\%$ ($0.001$) | $8.76\text{ hrs}$ | **8h 45m 36s** |
| **99.95%** ("Three-and-a-half") | $0.05\%$ ($0.0005$) | $4.38\text{ hrs}$ | **4h 22m 48s** |
| **99.99%** ("Four Nines") | $0.01\%$ ($0.0001$) | $0.876\text{ hrs}$ | **52m 33.6s** |
| **99.999%** ("Five Nines") | $0.001\%$ ($0.00001$) | $0.0876\text{ hrs}$ | **5m 15.36s** |

> *Quick Tip:* $0.1\% = 0.001$, so $0.001 \times 8760 = 8.76\text{ h}$; $0.76 \times 60 = 45.6\text{ m}$; $0.6 \times 60 = 36\text{ s}$. Every extra "nine" divides downtime by $10$.

---

## 4. All Mnemonics & Memory Hooks

| Topic | Mnemonic / Hook | Expansion |
| :--- | :--- | :--- |
| **6 CSA Threats** | **I-M-S-D-A-U** (*"I Must Secure Data Against Unknowns"*) | **I**nsecure Interfaces & APIs, **M**alicious Insiders, **S**hared Technology Issues, **D**ata Loss/Leakage, **A**ccount/Service Hijacking, **U**nknown Risk Profile |
| **5 Cloud Attacks** | **H-M-I-S-D** | **H**ost Hopping, **M**alicious Insider & Privilege Abuse, **I**dentity Theft (Rogue Clouds), **S**ervice Engine Attack (VM-to-Management Escape), **D**DoS / **E**DoS |
| **5 SRM Components** | **I-N-I-D-M** (*"I Need Instant Data Monitoring"*) | **I**AM, **N**etwork Security, **I**nfrastructure Security, **D**ata Security, **M**onitoring & Incident Response |
| **6 Biz Clouds** | **R-B-L-S-T-E** (*"Real Businesses Love Smart Tech Everywhere"*) | **R**etail, **B**anking, **L**ife Sciences, **S**ocial Networking, **T**elecom, **E**ducation |
| **5 CRM Tools** | **I-G-F-O-S** | **I**nbound = **HubSpot** (*In the Hub*); **G**eneral = **Salesforce**; **F**ully Integrated = **Freshsales**; **O**perational = **NetSuite**; **S**ales = **Pipedrive** |
| **Popek–Goldberg (3 Criteria)** | **E-R-E** (+ **D-A-I** modules) | **E**quivalence, **R**esource Control, **E**fficiency *(VMM modules: **D**ispatcher, **A**llocator, **I**nterpreter)* |
| **6 Rs of Migration** | **6 Rs** | **Re**host (Lift & Shift), **Re**platform, **Re**factor, **Re**purchase, **Re**tire, **Re**tain |

---

## 5. Compact Comparison Tables

### A. Traditional IT vs. Cloud Computing
| Dimension | Traditional On-Premises | Cloud Computing |
| :--- | :--- | :--- |
| **Cost Model** | **CapEx** (high upfront hardware/licenses) | **OpEx** (pay-as-you-go utility billing) |
| **Scalability** | Manual procurement (weeks/months) | **Rapid elasticity** (auto-scale in seconds) |
| **Maintenance** | Customer manages hardware, cooling, OS | CSP manages physical/platform layers |
| **Availability** | Single-site failure risk; costly DR | Multi-AZ redundancy, automated backups |

### B. IaaS vs. PaaS vs. SaaS
| Model | User Controls | CSP Controls | Target User | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **IaaS** | OS, Middleware, Runtime, Data, Apps | Virtualization, Servers, Storage, Net | SysAdmins / Architects | AWS EC2, Azure VMs, GCE |
| **PaaS** | Applications & Data | Runtime, Middleware, OS, Hardware | Developers | Google App Engine, Heroku, Elastic Beanstalk |
| **SaaS** | User Data & Access Config | Everything (App → Hardware) | End Users | Gmail, Salesforce, Microsoft 365 |

### C. Cloud Deployment Models
| Model | Ownership & Tenancy | Key Advantage | Ideal Use Case |
| :--- | :--- | :--- | :--- |
| **Public** | Third-party CSP; multi-tenant | Lowest CapEx, massive elasticity | Startups, web apps, burst workloads |
| **Private** | Single org (on-prem or hosted) | Maximum control, privacy, compliance | Banking, defense, regulated data |
| **Hybrid** | Private + Public linked via VPN/API | Cloud bursting + sensitive data on-prem | E-commerce peak sales, phased migration |
| **Community** | Shared by orgs with common compliance | Shared cost + industry-specific compliance | Healthcare consortiums, universities |

### D. Type 1 vs. Type 2 Hypervisors
| Dimension | Type 1 (Bare-Metal / Native) | Type 2 (Hosted) |
| :--- | :--- | :--- |
| **Runs On** | Directly on physical hardware (ISA) | Top of Host OS (via Host ABI) |
| **Performance** | High (no host OS overhead) | Lower (host OS scheduling/I/O overhead) |
| **Use Case** | Enterprise data centers, public clouds | Dev/test, desktop virtualization |
| **Examples** | VMware ESXi, Microsoft Hyper-V, KVM, Xen | VirtualBox, VMware Workstation |

### E. Full vs. Para vs. Hardware-Assisted Virtualization
| Technique | Guest OS Modified? | How Ring 0 Traps Work | Examples |
| :--- | :--- | :--- | :--- |
| **Full Virtualization** | **No** (unmodified) | Binary translation of 17 sensitive x86 instructions | Early VMware ESX |
| **Paravirtualization** | **Yes** (hypercalls) | Guest OS replaces sensitive ops with **hypercalls** | Xen (PV mode), VirtIO |
| **HW-Assisted** | **No** (unmodified) | CPU adds **VMX Root / Non-Root** modes (VM Exit/Entry) | Intel VT-x, AMD-V (KVM, ESXi) |

### F. Pre-Copy vs. Post-Copy VM Migration
| Metric | Pre-Copy Migration | Post-Copy Migration |
| :--- | :--- | :--- |
| **Mechanism** | Copy RAM iteratively first; switch CPU last | Switch CPU first; fetch RAM on demand (page faults) |
| **Downtime** | Depends on dirty-page rate | **Predictably minimal** (registers only) |
| **Best Workload** | **Read-intensive** workloads | **Write-intensive** workloads |
| **Failure Risk** | Low (source keeps full state until cutover) | Higher (state split mid-migration) |

### G. Cloud Security Vendors (Public vs. Private)
| Cloud Type | Vendors & Key Security Products |
| :--- | :--- |
| **Public Cloud** | **AWS:** IAM, **AWS WAF**, **AWS Shield** (DDoS), GuardDuty, Security Hub<br>**Azure:** **Microsoft Entra ID**, **Defender for Cloud**, Azure Firewall<br>**GCP:** **Cloud Armor** (WAF/DDoS), **Security Command Center (SCC)**, Cloud IAM |
| **Private Cloud** | **VMware NSX** (micro-segmentation), **Fortinet FortiGate VM**, **Palo Alto VM-Series**, **Check Point CloudGuard**, **Trend Micro**, **Cisco** |

---

## 6. Compact Architecture Diagrams

### Security Reference Model (SRM — Lecture 8, Slide 8)
```mermaid
flowchart TB
    U["Users and Devices<br/>(Students · Faculty · Administrators)"] --> IAM["Identity and Access Security<br/>(Authentication · Authorization · MFA · IAM)"]
    subgraph Core["Core Cloud Security Domains"]
        direction LR
        Net["Network Security<br/>(Firewalls, TLS, Segmentation)"]
        App["Application Security<br/>(Secure Coding, API Protection)"]
        Inf["Infrastructure Security<br/>(VMs, Hypervisors, Servers)"]
        Dat["Data Security<br/>(Encryption, Backups, Access Control)"]
    end
    IAM --> Core --> Mon["Monitoring, Governance and Compliance<br/>(Logging · Threat Detection · Auditing · Incident Response)"]
```

### Type 1 vs. Type 2 Hypervisor
```mermaid
flowchart LR
    subgraph T1["Type 1 (Bare-Metal)"]
        direction TB
        V1["Guest VMs"] --> H1["Hypervisor (ESXi/KVM)"] --> HW1["Physical Hardware"]
    end
    subgraph T2["Type 2 (Hosted)"]
        direction TB
        V2["Guest VMs"] --> H2["Hypervisor (VirtualBox)"] --> OS2["Host OS"] --> HW2["Physical Hardware"]
    end
```

### Multi-Cloud Ecosystem (DoubleHorn / Lecture 9)
```mermaid
flowchart TB
    CSPs["CSPs (Vendor 1 · Vendor 2 · Vendor 3)"] --> CMP["Multi-Cloud Management Platform<br/>(Dashboard · Services · Reporting · Design · Marketplace · Billing)"]
    Users["End Users (Employees · Partners · Customers)"] --> CMP
```

---

## 7. Quick Links to Chapter Notes
- **Module 1:** [[01-Evolution-Traditional-vs-Cloud]] | [[02-Service-and-Deployment-Models]] | [[03-Adoption-Challenges-and-SLA-Math]] | [[04-Virtualization-and-Hypervisors]] | [[05-VM-Migration-PrivateCloud-LoadBalancer]]
- **Module 2 (Security):** [[01-Traditional-vs-Cloud-Security]] | [[02-Security-Reference-Model-and-Boundaries]] | [[03-Cloud-Threats-and-Abuse]] | [[04-Cloud-Attacks-and-Vendors]]
- **Module 2 (Business):** [[05-Multi-Cloud-Management]] | [[06-Biz-Clouds-Industry-Domains]] | [[07-Cloud-Enablers-BI-and-BigData]] | [[08-Cloud-SCM-and-CRM]] | [[09-Future-Trends-in-Cloud]]