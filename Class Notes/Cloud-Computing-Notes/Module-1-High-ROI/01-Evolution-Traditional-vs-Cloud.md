---
subject: Cloud Computing
module: Module 1
weightage: "12-15 Marks"
priority: Medium
assignment_refs: [Q1, Q2, Q8]
status: pending
tags: [cloud-computing, mca-sem3, module-1]
---

# 01 — Evolution of Cloud Computing & Traditional vs. Cloud

> **Navigation:** [[00-MOC-Cloud-Computing]] | Next: [[02-Service-and-Deployment-Models]]

---

## 1. Historical Evolution of Cloud Computing (Assg 1 Q1)

Cloud computing did not emerge overnight; it is the convergence of four major distributed computing paradigms over five decades, culminating in elastic, on-demand infrastructure.

```mermaid
flowchart LR
    A["1950s–60s: Mainframe Computing<br/>(Centralized Compute & Time-Sharing)"] --> B["1980s: Cluster Computing<br/>(Commodity Nodes over LAN)"]
    B --> C["1990s: Grid Computing<br/>(Distributed Cross-Domain Pooling)"]
    C --> D["Late 1990s: Utility Computing<br/>(Metered Pay-As-You-Go Billing)"]
    D --> E["2000s–Present: Cloud Computing<br/>(Virtualization + APIs + Elasticity)"]
```

1. **Mainframe Computing (1950s–1960s):**
   - Large, fault-tolerant centralized systems (e.g., UNIVAC I, IBM System/360) accessed via "dumb" terminals.
   - **Contribution to Cloud:** Introduced **multi-user time-sharing** and centralized resource management—the conceptual foundation of **multi-tenancy**.
2. **Cluster Computing (1980s):**
   - Connected low-cost commodity servers over a high-bandwidth **Local Area Network (LAN)** using frameworks like PVM, MPI, and Condor to operate as a single unified system.
   - **Contribution to Cloud:** Demonstrated that **horizontal scaling (scale-out)** with cheap commodity hardware could outperform expensive supercomputers.
3. **Grid Computing (Early 1990s):**
   - Extended clustering across **geographically dispersed, heterogeneous administrative domains** over the Internet (e.g., Globus Toolkit, SETI@home).
   - **Contribution to Cloud:** Established **cross-domain resource pooling**, distributed job scheduling, and federated resource sharing.
4. **Utility Computing (Late 1990s):**
   - Packaged computing power, storage, and bandwidth as a **metered, pay-per-use service** analogous to electricity, water, or natural gas.
   - **Contribution to Cloud:** Provided the **commercial billing engine** (OpEx pay-as-you-go model).
5. **Cloud Computing (2000s–Present):**
   - Combines **Grid-style resource pooling** and **Utility-style metered billing** with **hardware virtualization** and **web-accessible APIs** (e.g., AWS EC2/S3 in 2005–2006, Google App Engine in 2008, Microsoft Azure in 2010).

> [!important] Exam Hot Topic
> **What was the key paradigm shift that enabled Cloud Elasticity?**
> The convergence of **Hardware Virtualization** (decoupling OS/software from physical hardware) with **Programmable APIs / Infrastructure as Code (IaC)** and **On-Demand Self-Service**. Unlike Grid or Utility setups that required manual provisioning or batch queues, virtualization + APIs allow automation tools to spin up or tear down virtual instances in seconds as demand fluctuates.

> [!tip] Memory Hook / Mnemonic
> Remember the evolution chain as **M-C-G-U-C**:
> **M**ainframe (Time-sharing) → **C**luster (LAN commodity) → **G**rid (WAN federation) → **U**tility (Metered billing) → **C**loud (Virtualization + Elasticity).

---

## 2. Standard Definitions of Cloud Computing

### NIST Definition (National Institute of Standards and Technology)
> *"Cloud computing is a model for enabling ubiquitous, convenient, on-demand network access to a shared pool of configurable computing resources (e.g., networks, servers, storage, applications, and services) that can be rapidly provisioned and released with minimal management effort or service provider interaction."*

The NIST model is structured around **5 Essential Characteristics**, **3 Service Models**, and **4 Deployment Models**:

| NIST Pillar | Components |
| :--- | :--- |
| **5 Essential Characteristics** | 1. **On-Demand Self-Service** (provision without human interaction)<br>2. **Broad Network Access** (thin/thick clients over standard networks)<br>3. **Resource Pooling** (multi-tenant dynamic assignment)<br>4. **Rapid Elasticity** (scale out/in automatically, appears unlimited)<br>5. **Measured Service** (metering & pay-per-use transparency) |
| **3 Service Models** | **IaaS** (Infrastructure), **PaaS** (Platform), **SaaS** (Software) |
| **4 Deployment Models** | **Public**, **Private**, **Hybrid**, **Community** |

### Buyya et al. Definition
> *"A cloud is a type of parallel and distributed system consisting of a collection of interconnected and virtualized computers that are dynamically provisioned and presented as one or more unified computing resources based on service-level agreements (SLAs) established through negotiation between the service provider and consumers."*

> [!warning] Common Trap
> Do not confuse **Virtualization** with **Cloud Computing**. Virtualization is the *underlying technology* (emulating virtual hardware on one physical host), whereas Cloud Computing is the *delivery methodology* (pooling, automating, and metering virtualized resources for on-demand self-service over a network).

---

## 3. Traditional On-Premises Data Centers vs. Cloud Computing (Assg 1 Q2)

| Metric | Traditional On-Premises Data Center | Cloud Computing |
| :--- | :--- | :--- |
| **CapEx vs. OpEx** | **High CapEx** (upfront purchase of servers, racks, cooling, licenses); low variable OpEx. | **Low/Zero CapEx**; converts IT spending into **predictable OpEx** (pay-as-you-go subscription). |
| **Elasticity** | **Inelastic**; capacity upgrades require slow hardware procurement and installation cycles; risks over- or under-provisioning. | **Highly Elastic**; programmatic auto-scaling (scale-out and scale-in) within seconds to match real-time demand. |
| **Provisioning Time** | **Weeks to months** (vendor procurement, shipping, racking, cabling, OS/network configuration). | **Seconds to minutes** via web console, CLI, or IaC scripts (Terraform/CloudFormation). |
| **Hardware Utilization** | **Low (typically 10–20%)** because servers are statically over-provisioned for peak loads and sit idle otherwise. | **High (typically 60–80%+)** through virtualization, workload consolidation, and multi-tenant resource pooling. |
| **Maintenance Overhead** | **High**; internal IT staff must manage facility power, HVAC cooling, hardware failures, and OS/firmware patching. | **Low / Shared**; physical hardware, power, cooling, and facility security are fully managed by the cloud provider. |

> [!example] Real-World Example
> An e-commerce startup preparing for a 3-day festival sale on **Traditional IT** would have to buy 50 extra servers upfront (High CapEx) that sit at 15% utilization for the remaining 362 days. On **AWS EC2**, they use Auto Scaling to run 50 instances only during the 3-day spike and scale back to 5 instances afterward, paying only for the hours consumed.

---

## 4. Utility Computing vs. Grid Computing (Assg 1 Q8)

Although both Grid and Utility computing preceded the cloud, they solve different problems: one is **architectural**, the other is **economic**.

| Dimension | Grid Computing | Utility Computing |
| :--- | :--- | :--- |
| **Primary Focus** | **Technical / Architectural:** Solving massive computational batch problems using distributed resources. | **Business / Economic:** Packaging IT resources as a metered, billable service. |
| **Resource Ownership** | Geographically dispersed, heterogeneous machines across **multiple administrative domains** (universities, labs). | Centralized or provider-owned data center infrastructure offered commercially to customers. |
| **Workload Pattern** | Non-interactive, long-running **batch jobs** managed via job-scheduling queues. | On-demand, continuous **interactive or enterprise workloads** (web apps, storage, APIs). |
| **Billing Model** | Often collaborative/non-commercial or quota-based sharing among partner institutions. | Strict **pay-as-you-go** metering (per CPU-hour, GB-month, or network I/O). |

### How Both Laid the Groundwork for Modern Cloud
- **Grid Computing's Legacy:** Contributed **resource pooling**, **distributed job scheduling**, and **clustering** across commodity hardware, proving that heterogeneous nodes can act as a unified compute fabric.
- **Utility Computing's Legacy:** Established the **commercial metering and billing engine**, converting raw server, storage, and bandwidth consumption into measurable, billable units.

---

## Self-Test Revision Checklist

- [ ] Trace the 5-stage evolution from Mainframe to Cloud and identify the specific contribution of each stage.
- [ ] Explain why **Hardware Virtualization + Programmable APIs** was the key paradigm shift enabling elasticity.
- [ ] Compare Traditional On-Premises vs. Cloud Computing across all 5 metrics (CapEx/OpEx, Elasticity, Provisioning Time, Utilization, Maintenance).
- [ ] List all 5 NIST Essential Characteristics, 3 Service Models, and 4 Deployment Models from memory.
- [ ] Contrast Grid Computing and Utility Computing and explain how each contributed to modern cloud architecture and billing.

---
**Related Notes:** [[02-Service-and-Deployment-Models]] | [[03-Adoption-Challenges-and-SLA-Math]] | [[04-Virtualization-and-Hypervisors]]
