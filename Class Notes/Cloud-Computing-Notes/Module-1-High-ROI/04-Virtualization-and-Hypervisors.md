---
subject: Cloud Computing
module: Module 1
weightage: "12-15 Marks"
priority: Medium
assignment_refs: [Q9, Q10, Q13]
status: pending
tags: [cloud-computing, mca-sem3, module-1]
---
---
subject: Cloud Computing
module: Module 1
weightage: "12-15 Marks"
priority: Medium
assignment_refs: [Q9, Q10, Q13]
status: pending
tags: [cloud-computing, mca-sem3, module-1]
---

# 04 — Virtualization, Hypervisors & x86 Ring Architecture

> **Navigation:** Previous: [[03-Adoption-Challenges-and-SLA-Math]] | [[00-MOC-Cloud-Computing]] | Next: [[05-VM-Migration-PrivateCloud-LoadBalancer]]

---

## 1. Virtualization Fundamentals & Reference Model (Lecture 3)

**Virtualization** is the abstraction of physical computing resources (CPU, memory, storage, network) into isolated, software-defined virtual environments. A **Hypervisor** (or **Virtual Machine Manager — VMM**) is the software/firmware layer that creates, schedules, and isolates Virtual Machines (VMs) on top of physical hardware.

### Virtualization Reference Model (3 Major Components)
1. **Guest:** System components (virtual images, applications, users) that interact with the virtualization layer rather than directly with the host.
2. **Virtualization Layer:** Software/hardware emulation layer responsible for recreating the same or a different execution environment for the guest.
3. **Host:** Original underlying environment (physical hardware, storage, networking, and sometimes host OS) where the virtualization layer runs.

### Four Core Characteristics of Virtualized Environments *(Lecture 3, Slide 10)*
- **Sharing:** Partitioning **one** physical resource into **multiple** isolated virtual resources.
- **Aggregation:** Combining **multiple** physical resources into **one** larger logical virtual resource (e.g., storage pooling).
- **Emulation:** Presenting a virtual environment that mimics a **different** hardware/software architecture than the underlying physical host.
- **Isolation:** Strictly separating virtual workloads so failures or untrusted apps in one VM cannot affect others.

### Machine Reference Interfaces: ISA vs. ABI
- **ISA (Instruction Set Architecture):** The boundary between hardware and privileged system software (registers, CPU instructions, memory, interrupts). **System VMs** expose a virtualized **ISA**.
- **ABI (Application Binary Interface):** The boundary between the OS and user-space applications/libraries (system calls, calling conventions, binary formats). **Type 2 hypervisors** interact with the host OS via the **ABI** (and **Process VMs** like JVM expose an ABI).

---

## 2. Type 1 vs. Type 2 Hypervisors (Assg 1 Q9)

### Architectural Stacks (ISA & ABI Interfaces)

```mermaid
flowchart LR
    subgraph T1["Type 1: Bare-Metal / Native Hypervisor"]
        direction TB
        T1VM["VM 1 (Guest OS + Apps)  |  VM 2 (Guest OS + Apps)"]
        T1ISA1["--- Virtual ISA Interface ---"]
        T1VMM["Type 1 Hypervisor / VMM (e.g., ESXi, Hyper-V, KVM)"]
        T1ISA2["--- Physical ISA Interface ---"]
        T1HW["Physical Hardware (CPU, RAM, NIC, Disk)"]
        T1VM --> T1ISA1 --> T1VMM --> T1ISA2 --> T1HW
    end

    subgraph T2["Type 2: Hosted Hypervisor"]
        direction TB
        T2VM["VM 1 (Guest OS + Apps)  |  VM 2 (Guest OS + Apps)"]
        T2ISA1["--- Virtual ISA Interface ---"]
        T2VMM["Type 2 Hypervisor App (e.g., VirtualBox, Workstation)"]
        T2ABI["--- Host ABI (System Calls) ---"]
        T2OS["Host Operating System (Windows / macOS / Linux)"]
        T2ISA2["--- Physical ISA Interface ---"]
        T2HW["Physical Hardware (CPU, RAM, NIC, Disk)"]
        T2VM --> T2ISA1 --> T2VMM --> T2ABI --> T2OS --> T2ISA2 --> T2HW
    end
```

### Detailed Comparison Table

| Dimension | Type 1 (Bare-Metal / Native) | Type 2 (Hosted) |
| :--- | :--- | :--- |
| **Execution Layer** | Runs **directly on physical hardware** (replaces the host OS). | Runs as a **user-space application on top of a Host OS**. |
| **Performance Overhead** | **Minimal (near-native)** — direct hardware scheduling and memory access without an extra OS layer. | **Higher** — every VM I/O and CPU request must pass through the Host OS kernel/scheduler. |
| **Device Driver Stacks** | Hypervisor includes its own **lean, hardened device drivers** (or uses a privileged service VM/Dom0). | Relies on the **Host OS's full device driver stack** (wider hardware compatibility, higher latency). |
| **Security Vulnerability Surface** | **Small attack surface** — minimal codebase, no general-purpose host OS services, strong VM isolation. | **Larger attack surface** — a vulnerability in the Host OS (browsers, background apps, drivers) compromises all VMs. |
| **Enterprise Use Cases** | Production data centers, public/private clouds, server consolidation, high-availability clusters. | Developer testing, cross-OS sandboxing, desktop labs, classroom/personal use. |
| **Real-World Examples** | **VMware ESXi**, **Microsoft Hyper-V**, **Linux KVM**, Citrix XenServer. | **Oracle VirtualBox**, **VMware Workstation / Fusion**, Parallels Desktop. |

> [!warning] Common Trap
> In `assignment soln.pdf` Q9, only rough ASCII boxes were drawn without the comparison table or ISA/ABI labels. In exams, always label **ISA** and **ABI** on the stack diagram and compare **overhead, driver stacks, attack surface, and use cases**.

---

## 3. Hypervisor Reference Architecture & Popek–Goldberg Criteria

### Popek & Goldberg Virtualization Criteria (1974)
For a VMM to efficiently virtualize a hardware architecture, three properties must hold:
1. **Equivalence:** A program running under the VMM must behave identically to running directly on bare hardware (except for timing/resource availability).
2. **Resource Control (Safety):** The VMM must retain complete control over all virtualized physical resources; no guest can directly seize hardware.
3. **Efficiency:** A statistically dominant subset of guest instructions must execute **directly on the physical CPU** without VMM intervention/interpretation.

### Hypervisor Reference Architecture (3 Core Modules)

```mermaid
flowchart LR
    VM["Virtual Machine Instance"] -->|"Instructions (ISA)"| Disp["Dispatcher<br/>(Entry Point & Router)"]
    Disp -->|"Resource-Changing<br/>Instructions"| Alloc["Allocator<br/>(Decides & Assigns Resources)"]
    Disp -->|"Privileged / Sensitive<br/>Instructions (Trap)"| Interp["Interpreter Routines<br/>(Emulates Privileged Ops)"]
    Alloc --> HW["VMM Hardware Control"]
    Interp --> HW
```

- **Dispatcher:** Entry point of the VMM; intercepts instructions issued by the VM and routes them to either the Allocator or Interpreter.
- **Allocator:** Decides which physical system resources (CPU slices, RAM pages, I/O) are allocated to each VM whenever a VM attempts to alter its resource state.
- **Interpreter:** Contains routines executed when a VM triggers a **trap** by issuing a privileged instruction, safely emulating the expected hardware behavior.

---

## 4. Hardware Virtualization Techniques & x86 Ring Architecture (Assg 1 Q10)

> [!important] Exam Hot Topic
> **Ring 0 Privilege Compression** and how **Intel VT-x / AMD-V** solves it is one of the highest-ROI technical questions in Module 1.

### The x86 Protection Ring Problem
Classic x86 CPUs enforce privilege levels using four concentric rings: **Ring 0** (highest privilege — OS kernel), **Ring 1 & Ring 2** (device drivers), and **Ring 3** (lowest privilege — user applications).

- **The "Ring 0 Privilege Compression" Problem:** On bare metal, the OS kernel expects to run in **Ring 0**. When virtualized, the **Hypervisor (VMM)** must occupy **Ring 0** to maintain Resource Control. The Guest OS is forced down ("compressed") into **Ring 1** (or Ring 3).
- **Why Privilege Traps Occur:** In classic x86, **17 sensitive instructions** (e.g., `SGDT`, `SIDT`, `POPF`) read or modify privileged CPU state *without* generating a hardware trap when executed outside Ring 0—they fail silently or leak host state, violating Popek–Goldberg's Equivalence and Resource Control criteria!

### Three Virtualization Models Compared

| Feature | Full Virtualization (Binary Translation) | Para-Virtualization (Hypercalls) | Hardware-Assisted Virtualization |
| :--- | :--- | :--- | :--- |
| **Guest OS Modification** | **Unmodified** Guest OS. | **Modified** Guest OS kernel required. | **Unmodified** Guest OS. |
| **Mechanism** | Hypervisor runs in Ring 0; Guest OS runs in Ring 1. VMM uses **Dynamic Binary Translation** to scan and rewrite sensitive instructions at runtime into safe traps. | Guest OS kernel is recompiled to replace non-virtualizable instructions with explicit **Hypercalls** (direct API calls to the VMM, analogous to syscalls). | CPU silicon adds a new privilege dimension (**Intel VT-x / AMD-V**) so Guest OS runs natively in **Ring 0 (Non-Root)** without traps or translation. |
| **Performance** | Moderate overhead due to runtime binary translation & shadow page tables. | High performance (near-native I/O & CPU), but cannot run closed-source OSs (e.g., unmodified Windows). | **Near-native performance** with full OS compatibility + hardware page tables (EPT/RVI). |
| **Examples** | Early VMware Workstation / ESX (pre-VT-x). | **Xen** (PV mode), VirtIO paravirtual drivers. | **KVM**, modern **VMware ESXi**, **Hyper-V** (with Intel VT-x / AMD-V). |

### How Intel VT-x / AMD-V Resolves Ring 0 Privilege Compression
Intel VT-x (and AMD-V) introduces **VMX (Virtual Machine Extensions)**, splitting CPU execution into two orthogonal modes:
1. **VMX Root Mode:** Reserved for the **Hypervisor (VMM)**, which has full hardware control across Rings 0–3.
2. **VMX Non-Root Mode:** Reserved for **Guest VMs**, which also get their own full **Rings 0–3**!
   - The Guest OS runs natively in **Non-Root Ring 0**—eliminating Ring 0 Privilege Compression and binary translation.
   - When the guest executes a truly sensitive instruction, hardware automatically triggers a **VM Exit** to Root Mode (VMM), and returns via **VM Entry**.

> [!tip] Memory Hook / Mnemonic
> **Before VT-x:** Only 1 set of Rings 0–3 → VMM steals Ring 0 → Guest OS squished into Ring 1 (**Privilege Compression**).
> **With VT-x:** Two worlds (**Root** vs. **Non-Root**), each with its own Rings 0–3 → Guest OS keeps its own Ring 0!

---

## 5. Server, Storage, Network & Other Virtualization Types (Assg 1 Q13 & Lecture 3)

### 5.1 Core Infrastructure Virtualization (Assg 1 Q13)

| Type | What It Decouples | How It Works | Concrete Example |
| :--- | :--- | :--- | :--- |
| **Server Virtualization** | Decouples **OS & applications** from physical **CPU, RAM, and motherboard**. | Hypervisor abstracts physical cores and DIMMs into logical **vCPUs** and **vRAM**, running multiple isolated VMs on one physical host. | Running 10 Linux & Windows VMs on a single Dell PowerEdge server via **VMware ESXi**. |
| **Storage Virtualization** | Decouples **logical storage volumes** from **physical disks/arrays**. | Software-Defined Storage (SDS) pools scattered HDDs, SSDs, and SANs into a single unified logical namespace/pool with thin provisioning. | **SANs**, **VMware vSAN**, **Ceph**, or AWS **EBS** presenting a single logical disk across distributed drives. |
| **Network Virtualization** | Decouples **network topology & policies** from **physical switches, cables, and NICs**. | **Software-Defined Networking (SDN)** creates virtual switches, routers, **VLANs** (external), **NAT** (internal), and **overlay tunnels (VXLAN)** in software over shared physical links. | **VMware NSX**, **OpenStack Neutron**, or **AWS VPC** isolating tenant subnets on shared data center switches. |

### 5.2 Other Virtualization Levels & Types *(Lecture 3 Short Notes)*
- **OS-Level Virtualization (Containers):** No hypervisor; a single OS kernel provides multiple isolated user-space instances sharing the same host kernel *(e.g., Solaris Containers, BSD Jails, Linux VServer, Docker)*.
- **Programming Language-Level Virtualization:** A virtual machine executes compiled **bytecode** for portability across platforms *(e.g., Java Virtual Machine — JVM, .NET CLR)*.
- **Application-Level Virtualization:** Allows apps to run without native installation by encapsulating private copies of registry files, libraries, and partial file systems to avoid conflicts.
- **Desktop Virtualization:** Abstracts a personal computer's desktop environment via a client/server model so the same desktop is accessible from anywhere *(VDI / DaaS)*.
- **Application Server Virtualization:** Abstracts a cluster of application servers into a single logical application server using **load balancing** for high availability and better QoS.

> [!example] Real-World Example
> In a modern data center, a single physical host runs **Server Virtualization** (KVM) for 20 tenant VMs, **Network Virtualization** (Open vSwitch / VXLAN) to give each tenant an isolated virtual LAN, and **Storage Virtualization** (Ceph) to let any VM mount its virtual disk regardless of which physical rack holds the drives.

---

## Self-Test Revision Checklist

- [ ] Name the **3 Virtualization Reference Model components** (Guest, Virtualization Layer, Host) and **4 Characteristics** (Sharing, Aggregation, Emulation, Isolation).
- [ ] Draw Type 1 vs. Type 2 Hypervisor stacks with **ISA** and **ABI** labels and compare them across 5 metrics.
- [ ] Explain the **3 Popek–Goldberg criteria** and the **3 modules** of the Hypervisor Reference Architecture.
- [ ] Explain **Ring 0 Privilege Compression** and contrast Full, Para-, and Hardware-Assisted Virtualization (**Intel VT-x / AMD-V**).
- [ ] Summarize Server, Storage, Network, OS-level, Language-level (JVM), Application-level, Desktop, and Application Server virtualization.

---
**Related Notes:** [[03-Adoption-Challenges-and-SLA-Math]] | [[05-VM-Migration-PrivateCloud-LoadBalancer]]