---
subject: Cloud Computing
module: Module 1
weightage: "12-15 Marks"
priority: Medium
assignment_refs: [Q11, Q12, Q14]
status: pending
tags: [cloud-computing, mca-sem3, module-1]
---

# 05 — VM Migration, Private Cloud Architecture & Load Balancers

> **Navigation:** Previous: [[04-Virtualization-and-Hypervisors]] | [[00-MOC-Cloud-Computing]]

---

## 1. VM Migration: Cold vs. Live Migration (Assg 1 Q11)

**VM Migration** is the process of moving a Virtual Machine (its CPU state, memory pages, storage, and network connectivity) from one physical host (or datastore/datacenter) to another for **load balancing, hardware maintenance, fault tolerance, or server consolidation**.

| Metric | Cold Migration | Live (Hot) Migration |
| :--- | :--- | :--- |
| **VM Power State** | VM is **powered off or suspended** before transfer. | VM remains **powered on and running** during transfer. |
| **Service Downtime** | **High / Noticeable** (minutes to hours depending on disk size). | **Near-zero** (typically milliseconds during final state switch). |
| **Client Impact** | Active TCP/network connections are **dropped**; users are disconnected. | Active connections and running processes **remain uninterrupted**. |
| **Use Case** | Scheduled maintenance, moving VMs across distant data centers without shared storage. | Public/private cloud **zero-downtime** host patching, dynamic load balancing (e.g., **VMware vMotion**). |

---

### Pre-Copy Live Migration Strategy (Step-by-Step)

Pre-Copy is the default live migration algorithm used by **VMware vMotion**, **KVM**, and **Xen**. It minimizes downtime by copying memory *while the VM is still running*.

```mermaid
flowchart LR
    A["1. Push Phase<br/>Copy ALL RAM pages<br/>(Source VM keeps running)"] --> B["2. Iterative Pre-Copy<br/>Re-copy only DIRTY pages<br/>modified during previous round"]
    B -->|"Dirty pages > Threshold?"| B
    B -->|"Threshold reached<br/>(or max rounds)"| C["3. Stop-and-Copy Phase<br/>Pause Source VM, copy CPU state<br/>+ final dirty pages, resume Target"]
```

1. **Push Phase (Warm-Up):** The hypervisor marks all VM memory pages as dirty and copies the **entire RAM image** from source to destination while the source VM continues executing.
2. **Iterative Pre-Copy Phase:** Because the VM is still running, applications modify memory pages—creating **dirty pages**. In successive rounds, the hypervisor tracks and re-copies *only* the newly dirtied pages until either:
   - The remaining dirty set falls below a small threshold, **or**
   - A maximum number of iterations is reached.
3. **Stop-and-Copy Phase (Downtime Window):** The source VM is briefly **paused**; the hypervisor transfers the **CPU/register state** and the **final small batch of dirty pages** to the destination, then **resumes** the VM on the target host (and issues a gratuitous ARP to redirect network traffic).

> [!important] Exam Hot Topic
> **What is the "Dirty Page Rate" Problem?**
> If a VM runs a **write-intensive workload** (e.g., in-memory database, high-throughput logging) where the **Page Dirty Rate exceeds the network transfer bandwidth**, pages are dirtied faster than they can be copied. Pre-Copy enters an endless loop of re-transmitting dirty pages, causing **high total migration time**, **network congestion**, and **long Stop-and-Copy downtime** when max iterations are hit.

### How Post-Copy Live Migration Solves High-Write Workloads

**Post-Copy Live Migration** reverses the order—transferring execution *first* and memory *after*—so every memory page is transferred **at most once**:

1. **Suspend & Minimum State Transfer:** The source VM is briefly paused; only the **minimum execution state** (CPU registers, non-pageable kernel state, I/O state) is sent to the target.
2. **Resume at Target:** The VM immediately resumes execution on the destination host.
3. **Demand Paging (Network Faults) + Active Pre-Paging:**
   - Whenever the target VM tries to access a memory page not yet transferred, it triggers a **page fault (network fault)**, fetching that specific page on demand from the source.
   - Simultaneously, the source **actively pushes (pre-pages)** remaining memory pages in the background to minimize future network faults.

| Comparison Metric | Pre-Copy Migration | Post-Copy Migration |
| :--- | :--- | :--- |
| **Downtime** | Depends on final dirty set (can spike on write-heavy apps). | **Predictably minimal** (only CPU/register state transferred). |
| **Total Migration Time** | Higher (pages transferred multiple times). | **Lower** (each page transferred at most once). |
| **Best Workload** | **Read-intensive** workloads. | **Write-intensive** workloads (high dirty page rate). |
| **Failure Risk** | Low — source retains full valid state until final cutover. | Higher — if target/network crashes mid-migration, state is split. |

> [!tip] Memory Hook / Mnemonic
> - **Pre-Copy:** *Copy RAM first, switch CPU last* (great for **Read-heavy**).
> - **Post-Copy:** *Switch CPU first, fetch RAM on demand* (great for **Write-heavy**).

---

## 2. Private Cloud Structural Layers & CML (Assg 1 Q12)

An enterprise building an in-house **Private Cloud** organizes its architecture into three structural layers:

```mermaid
flowchart TB
    CML["3. Cloud Management Layer (CML)<br/>Self-Service Portal, Orchestration, Metering, RBAC<br/>(e.g., OpenStack Horizon/Keystone, vRealize)"]
    VL["2. Virtualization Layer<br/>Type 1 Hypervisors (KVM/ESXi), SDS, SDN Overlays"]
    PL["1. Physical Layer<br/>Blade Servers, Enterprise SAN/NAS Arrays, ToR Switches"]
    CML --> VL --> PL
```

1. **Physical Layer (Infrastructure Foundation):**
   - Bare-metal compute (**blade/rack servers**), **high-speed networking** (10GbE/40GbE Top-of-Rack switches, NICs), and **enterprise storage arrays** (SAN/NAS, NVMe).
2. **Virtualization Layer (Abstraction Fabric):**
   - **Type 1 Hypervisors** (ESXi, KVM, Hyper-V), **Software-Defined Storage (SDS)**, and **Software-Defined Networking (SDN)** overlays that abstract physical hardware into elastic pools of vCPUs, vRAM, virtual disks, and virtual switches.
3. **Cloud Management Layer (CML — The Control Plane):**
   - The orchestration brain sitting above the virtualization layer that exposes cloud capabilities to end users and admins.
   - **Essential CML Responsibilities:**
     - **Self-Service Provisioning:** Web portal/API allowing users to spin up VMs/templates on demand without IT tickets.
     - **Dynamic Multi-Tenant Lifecycle Management:** Automated provisioning, scaling, snapshotting, and decommissioning of workloads.
     - **Resource Metering & Chargeback:** Tracking CPU, RAM, and storage consumption per department for internal billing/auditing.
     - **Identity, Governance & Quota Enforcement:** Role-Based Access Control (RBAC), policy compliance, and resource limits.

---

## 3. Load Balancer in Cloud Computing (Assg 1 Q14)

### Concept
A **Cloud Load Balancer** acts as a **reverse proxy** sitting in front of a pool of backend servers (VMs or containers). It accepts incoming client requests, performs periodic **health checks** on backend nodes, and distributes traffic across healthy instances—preventing single-server overload and ensuring **high availability (HA)** and **fault tolerance**.

### Reverse-Proxy Traffic Flow

```mermaid
flowchart LR
    C1["Client 1"] -->|"HTTPS Request"| LB["Cloud Load Balancer<br/>(Reverse Proxy + Health Checks)"]
    C2["Client 2"] -->|"HTTPS Request"| LB
    LB -->|"Healthy (200 OK)"| S1["Backend VM 1"]
    LB -->|"Healthy (200 OK)"| S2["Backend VM 2"]
    LB -.->|"Unhealthy (Bypassed)"| S3["Backend VM 3 (Down)"]
```

### Common Load Balancing Algorithms
- **Round Robin:** Distributes requests sequentially across backend servers in rotation (best when servers have equal capacity and stateless requests).
- **Least Connections:** Routes each new request to the backend server currently handling the fewest active connections (ideal for long-lived sessions or varying request durations).
- **IP Hash:** Hashes the client's source IP address to consistently map a user to the same backend server (**session persistence / sticky sessions**).

> [!example] Real-World Examples
> - **AWS Elastic Load Balancing (ELB):** **Application Load Balancer (ALB)** for HTTP/HTTPS Layer-7 routing; **Network Load Balancer (NLB)** for ultra-low-latency TCP/UDP Layer-4 traffic.
> - **Open-Source / Software Load Balancers:** **NGINX**, **HAProxy**, and **Envoy** (widely used in Kubernetes ingress and hybrid clouds).

---

## Self-Test Revision Checklist

- [ ] Contrast **Cold Migration** vs. **Live Migration** across power state, downtime, and client impact.
- [ ] Trace all 3 phases of **Pre-Copy Live Migration** and explain the **Dirty Page Rate** problem.
- [ ] Explain how **Post-Copy Live Migration** (minimum state + demand paging + pre-paging) handles write-intensive VMs.
- [ ] Describe the **3 structural layers of a Private Cloud** and list 4 essential responsibilities of the **CML**.
- [ ] Draw the **Load Balancer reverse-proxy flow** and explain Round Robin, Least Connections, and IP Hash with 2+ real-world examples.

---
**Related Notes:** [[01-Evolution-Traditional-vs-Cloud]] | [[02-Service-and-Deployment-Models]] | [[04-Virtualization-and-Hypervisors]]
