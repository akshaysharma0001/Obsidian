---
subject: Cloud Computing
module: Module 2
weightage: "30-33 Marks"
priority: High
assignment_refs: [Assg-2-Q1, Assg-2-Q2]
status: pending
tags: [cloud-computing, mca-sem3, module-2, security]
---

# 01 — Traditional IT vs. Cloud Security & Core Security Challenges

> **Navigation:** [[00-MOC-Cloud-Computing|← Back to Module Overview]] | Next: [[02-Security-Reference-Model-and-Boundaries|Security Reference Model & Boundaries →]]
> **Related:** [[03-Cloud-Threats-and-Abuse]] | [[04-Cloud-Attacks-and-Vendors]]

---

## 1. Security Concerns in Traditional IT Infrastructure *(Assg 2 Q1)*

**Definition:** In a **traditional (on-premises) IT architecture**, an organization owns, hosts, and manages its physical data centers, servers, network perimeter, and endpoint devices. Security is built around a **castle-and-moat (perimeter-based) model**, where everything inside the corporate firewall is largely trusted and external traffic is filtered at the boundary.

### Major Security Concerns in Traditional IT (Lecture 8)
- **Endpoint & Local Application Exploitation:** PCs inside the organization are vulnerable to compromise through attack vectors exploiting local applications such as web browsers, PDF readers, or document viewers.
- **Credential Compromise & Lateral Movement:** Once an attacker compromises a single internal PC or user credential, they can move laterally across the flat internal network. *For example, a compromise to an entire enterprise email database often begins with a single compromised employee PC.*
- **Shared Authentication Tokens:** Using shared or static authentication tokens across internal systems creates **brittle defenses**—if one token leaks, multiple systems fall simultaneously.
- **Data-in-Motion & Data Disposal Risks:** Organizations must safeguard data as it moves across departments and ensure proper sanitization/deletion when data is no longer needed; otherwise, residual data on decommissioned drives or tapes leaks sensitive information outside.
- **Trusted Insider Threats:** All organizations remain vulnerable to malicious or negligent **trusted insiders** (employees, contractors, sysadmins) who already possess legitimate access behind the firewall.
- **Unified Data Systems & Access Sprawl:** As more users access more diverse datasets through more internal applications, it becomes increasingly difficult to enforce least privilege, limit access appropriately, and detect misuse.

> [!important] Exam Hot Topic
> **Q1 Key Distinction:** Threat vectors are **not new** to the cloud, but their **dynamics change**. The fundamental difference between Traditional IT and Cloud Security is **where the infrastructure is hosted**, **who manages it**, and **how security responsibilities are divided** (Shared Responsibility Model), plus the absence of a single universal cloud security standard.

---

## 2. How Cloud Security Differs from Traditional IT *(Assg 2 Q1)*

In cloud computing, security is achieved through **third-party controls, SLAs, and external assurance** rather than direct physical ownership. Because there is **no common cloud computing security standard**, each vendor implements proprietary technologies and differing security models. Adopting organizations must perform **provider risk assessments, due diligence, and assurance audits** to ensure vendor controls align with internal security policies.

```mermaid
flowchart LR
    subgraph Trad["Traditional IT (Castle & Moat)"]
        T1["Physical Perimeter Firewall"] --> T2["Trusted Internal LAN"]
        T2 --> T3["Owned Hardware & Endpoints"]
    end
    subgraph Cloud["Cloud Computing (Perimeterless & Shared)"]
        C1["Identity & APIs as New Perimeter"] --> C2["Multi-Tenant Shared Infrastructure"]
        C2 --> C3["Shared Responsibility (Provider + Customer)"]
    end
```

### Comparison Table: Traditional IT Security vs. Cloud Security

| Dimension | Traditional IT Security | Cloud Computing Security |
| :--- | :--- | :--- |
| **Security Perimeter** | Fixed physical boundary (corporate firewalls, VPNs, locked server rooms). | **Perimeterless**; identity, IAM policies, and internet-facing APIs form the new boundary. |
| **Infrastructure Ownership** | Organization owns and physically controls all servers, storage, and switches. | Cloud Service Provider (CSP) owns underlying hardware; customer rents virtualized resources. |
| **Responsibility Model** | 100% of security (physical to application) rests with the internal IT team. | **Shared Responsibility Model**—divided between CSP and customer based on IaaS/PaaS/SaaS. |
| **Tenancy & Isolation** | Single-tenant (dedicated hardware for one organization). | **Multi-tenant**; logical isolation (hypervisors, VPCs, IAM) separates competing customers. |
| **Standards & Governance** | Mature internal IT governance and uniform on-prem security policies. | **No single universal cloud standard**; relies on vendor-specific controls, SLAs, ISO 27001, SOC 2. |
| **Visibility & Logging** | Full low-level visibility (packet captures, physical disk logs, switch ports). | Limited to provider-exposed telemetry (CloudTrail, VPC Flow Logs); no physical host access. |
| **Scalability of Controls** | Static hardware appliances; slow to scale during traffic spikes. | Elastic, software-defined security (auto-scaling WAFs, Cloud-Native Security Groups). |

> [!tip] Memory Hook / Mnemonic
> Remember **P-O-R-T-S** for Traditional vs. Cloud differences:
> - **P**erimeter (Fixed Firewall vs. Identity/API)
> - **O**wnership (In-house Hardware vs. CSP-hosted)
> - **R**esponsibility (100% Internal vs. Shared Model)
> - **T**enancy (Single-tenant vs. Multi-tenant)
> - **S**tandards (Uniform Internal vs. Proprietary CSP + Assurance)

---

## 3. Cloud Security Challenges: Application, Server, and Network Security *(Assg 2 Q2)*

Moving workloads to the cloud introduces specialized technical challenges across three core layers: **Application**, **Server**, and **Network**.

### A. Application Security Challenges
Cloud applications are internet-facing, API-driven, and frequently built for multi-tenancy, expanding the attack surface beyond traditional monolithic apps.
- **Multi-Tenant Code & Data Isolation Bugs:** A single authorization flaw in shared SaaS/PaaS application logic can allow Tenant A to view or modify Tenant B's records (cross-tenant data leakage).
- **Insecure APIs & Web Interfaces:** Cloud apps rely heavily on REST/GraphQL APIs and management consoles. Vulnerabilities like **OWASP Top 10** (SQL Injection, XSS, Broken Object-Level Authorization / BOLA) expose backend data directly over the internet.
- **CI/CD Pipeline & Supply Chain Risks:** Rapid DevOps deployments can inadvertently push hard-coded secrets (API keys, database credentials) into public repositories or deploy unverified third-party container/library dependencies.
- **Shadow SaaS & Unvetted Integrations:** Employees adopting unauthorized SaaS tools or OAuth third-party app integrations bypass corporate security reviews.

> [!example] Real-World Example (Application Security)
> In 2019, a misconfigured Web Application Firewall (WAF) and overly permissive IAM role in a cloud-hosted Capital One web application allowed an attacker to exploit Server-Side Request Forgery (SSRF), query the AWS metadata service, and exfiltrate over 100 million customer records.

### B. Server Security Challenges
In the cloud, physical servers are abstracted into Virtual Machines (VMs), containers, and serverless functions managed via a hypervisor.
- **Hypervisor Vulnerabilities & VM Escape:** Because multiple VMs share one physical host, a flaw in the hypervisor (e.g., Xen, KVM, ESXi) can allow an attacker to break out of a guest VM (**VM Escape**) and compromise the host or neighboring tenant VMs.
- **VM Sprawl & Zombie Instances:** Rapid, self-service provisioning leads to **VM sprawl**—hundreds of forgotten, unmonitored virtual servers running outdated OS images without security patches.
- **Patch Management & Configuration Drift:** Unlike static on-prem servers, ephemeral cloud VMs and auto-scaling groups require automated golden-image patching; manual patching leads to configuration drift and unpatched CVEs.
- **Shared Hardware Side-Channel Attacks:** Co-resident VMs sharing physical CPU caches and memory buses are exposed to hardware side-channel exploits (e.g., **Spectre**, **Meltdown**) that extract cryptographic keys or sensitive memory.

> [!example] Real-World Example (Server Security)
> **Meltdown and Spectre (2018)** demonstrated that malicious tenants on shared public cloud servers (AWS, Azure, GCP) could exploit speculative execution in shared Intel/AMD CPUs to read memory belonging to other tenants' VMs on the same physical host.

### C. Network Security Challenges
Cloud networks replace physical cables, switches, and perimeter firewalls with **Software-Defined Networking (SDN)** and virtualized overlays.
- **Loss of Traditional Network Perimeter:** In the cloud, there is no single "front door." Remote users, microservices, and SaaS APIs connect from anywhere, rendering traditional perimeter-only firewalls ineffective.
- **East-West Traffic Blindness:** Traditional security inspects **North-South traffic** (internet ↔ data center). In cloud/microservices architectures, most traffic is **East-West** (VM-to-VM or pod-to-pod inside the virtual network), which often bypasses perimeter firewalls unless micro-segmentation is enforced.
- **Virtual Network Misconfigurations (SDN):** Overly permissive Security Groups (e.g., `0.0.0.0/0` open on SSH port 22 or RDP port 3389), misconfigured VPC peering, or exposed cloud storage buckets instantly expose internal servers to the public internet.
- **Multi-Tenant Network Sniffing & DDoS Amplification:** Weak virtual LAN (VLAN/VXLAN) isolation can allow ARP spoofing or traffic sniffing between co-located tenants, while high-bandwidth cloud links can be abused for large-scale DDoS attacks.

> [!warning] Common Trap
> Do **not** confuse **Network Security** with **Server Security** in Q2 answers:
> - **Server Security** = Hypervisor, VM sprawl, OS patching, CPU/cache isolation, host hardening.
> - **Network Security** = SDN/VPC misconfigurations, East-West vs. North-South traffic, Security Groups, DDoS, TLS encryption.

---

## Self-Test Revision Checklist
- [ ] Can I explain 4–5 security concerns in Traditional IT (endpoints, shared tokens, insider threats, data disposal) and contrast them with Cloud Security using a comparison table? *(Assg 2 Q1)*
- [ ] Can I explain why the lack of a universal cloud security standard places due-diligence responsibility on the adopting organization?
- [ ] Can I separately detail **Application Security** (multi-tenant bugs, OWASP/APIs, CI/CD secrets), **Server Security** (hypervisor/VM escape, VM sprawl, patching, side-channel), and **Network Security** (perimeterless, East-West traffic, SDN/Security Group misconfig) challenges? *(Assg 2 Q2)*
- [ ] Can I cite at least one concrete real-world example for Application, Server, and Network security challenges?
