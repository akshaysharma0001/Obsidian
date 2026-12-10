---
subject: Cloud Computing
module: Module 2
weightage: "30-33 Marks"
priority: High
assignment_refs: [Assg-2-Q6]
status: pending
tags: [cloud-computing, mca-sem3, module-2, security]
---
---
subject: Cloud Computing
module: Module 2
weightage: "30-33 Marks"
priority: High
assignment_refs: [Assg-2-Q6]
status: pending
tags: [cloud-computing, mca-sem3, module-2, security]
---

# 04 — Cloud Attacks & Security Vendors (Public & Private)

> **Navigation:** [[03-Cloud-Threats-and-Abuse|← Cloud Threats & Abuse]] | [[00-MOC-Cloud-Computing|Module Overview]]
> **Related:** [[01-Traditional-vs-Cloud-Security]] | [[02-Security-Reference-Model-and-Boundaries]]

---

## 1. Internal vs. External Attackers in Cloud Computing

Cloud environments face threats from two distinct categories of adversaries (Lecture 8, Slides 17–18):

| Dimension | External Attackers | Internal Attackers (Insiders) |
| :--- | :--- | :--- |
| **Origin** | **Not employed** by the CSP, customer, or third-party supporting organization (internet). | **Employed** by the CSP, customer, or supporting third-party provider. |
| **Access Level** | Has **no authorized access** to cloud services, customer data, or infrastructure. | May have **existing authorized access** depending on their organizational role. |
| **Common Techniques** | Exploits technical, operational, process, and **social engineering** vulnerabilities (API exploits, DDoS/EDoS, phishing, VM Escape). | Uses **existing privileges** to gain further access or assist third parties against CIA of cloud information. |
| **Detection Difficulty** | Moderate (often triggers WAF, IDS/IPS, or failed-login alerts). | High (activity blends in with normal administrative workflows). |

### 1.1 Internal vs. External Security Requirements *(Lecture 8, Slide 19)*

To defend against both internal and external attackers, cloud systems enforce distinct security requirements across the boundary:

| Internal Security Requirements | External Security Requirements |
| :--- | :--- |
| **Maintain identity of active users** across internal systems. | External connections must incorporate **adequate security controls**. |
| **Hide internal Domain Name Systems (DNS)** from external exposure. | All external connections must incorporate a **firewall**. |
| **Use secure gateways** to allow internal users to connect to external networks. | Use **external authentication databases**, such as **RADIUS**. |
| **Prohibit dial-up modems** on computers connected to the internal network (prevents bypassing perimeter controls). | Any user access originating outside the protected network must be **identified and authenticated at the gateway**. |
| **Monitor e-mail messages** flowing through information systems for internal policy compliance. | Employ **content filtering** to permit or deny services to specific external hosts. |
| — | **Accredit external connections** prior to use. |

---

## 2. Five Distinct Cloud Computing Attacks *(Assg 2 Q6)*

Below are **five major cloud attacks**—combining the four core Lecture 8 attacks (Slides 12–16) with **DDoS / EDoS (Economic Denial of Sustainability)**—structured for 10-mark exam answers.

```mermaid
flowchart LR
    A1["1. Host Hopping<br/>(Cross-Tenant via Weak Isolation)"] --> Target["Compromised Tenant Data &<br/>Cloud Infrastructure"]
    A2["2. Malicious Insider<br/>(Privilege Abuse)"] --> Target
    A3["3. Identity Theft<br/>(Rogue Clouds & Unlimited Accounts)"] --> Target
    A4["4. Service Engine Attack<br/>(VM-to-Management Layer Escape)"] --> Target
    A5["5. DDoS / EDoS<br/>(Resource & Billing Exhaustion)"] --> Target
```

---

### Attack 1: Host Hopping Attacks *(Lecture 8, Slide 13)*
- **Definition:** A cross-tenant attack that exploits **resource sharing**—one of the most defining characteristics of cloud computing—allowing an attacker to "hop" from their own virtual host onto neighboring customers' hosts.
- **Mechanism:**
  - In **public clouds** and the **PaaS** model, multiple clients share the same physical machine, memory, storage, and network reputation.
  - If the cloud provider fails to enforce strict isolation between shared resources, a malicious hacker rents a slice on the shared host and exploits weak tenant separation to pivot laterally into another customer's host/VM.
- **Real-World Example:** An attacker provisions a PaaS application container on a shared public cloud node, exploits a shared kernel/filesystem misconfiguration, and reads environment variables (database passwords, API keys) belonging to a co-located FinTech tenant on the same physical server.
- **Preventive Measures:**
  - Enforce **strict hypervisor and OS-level tenant isolation** (cgroups, namespaces, SELinux/AppArmor).
  - Deploy **dedicated physical hosts** for sensitive or regulated workloads.
  - Use **micro-segmentation** and network isolation (VPCs/VLANs) to block lateral host-to-host communication.

---

### Attack 2: Malicious Insider & Abuse of Privileges *(Lecture 8, Slide 14)*
- **Definition:** An attack where trusted personnel with elevated privileges—such as **cloud system administrators** or **information security managers**—abuse their authorized access to steal, leak, or sell confidential customer data.
- **Mechanism:**
  - Hosting sensitive data from multiple clients on the same physical infrastructure entices privileged insiders to misuse their access.
  - The risk is severely amplified when a provider lacks strict role definitions or fails to enforce the **"need-to-know" principle**, allowing admins to inspect unencrypted tenant storage or memory dumps directly.
- **Real-World Example:** A rogue cloud operations engineer with root access to production storage clusters copies unencrypted healthcare records from a tenant's database snapshot and sells them on a dark-web marketplace.
- **Preventive Measures:**
  - Strictly enforce the **Principle of Least Privilege**, **"Need-to-Know"**, and **Separation of Duties (SoD)**.
  - Encrypt sensitive data using **Customer-Managed Keys (CMEK)** so cloud admins cannot read plaintext data.
  - Enable **immutable audit logging** and real-time **User and Entity Behavior Analytics (UEBA)** to flag unusual admin access.

---

### Attack 3: Identity Theft Attacks *(Lecture 8, Slide 15)*
- **Definition:** Attacks in which cybercriminals exploit lax cloud account creation or impersonate legitimate cloud providers (**rogue clouds**) to harvest personal credentials, sensitive data, and financial identities.
- **Mechanism:**
  - **Unrestricted Account Abuse:** Hackers easily register cloud accounts by simply paying for usage without strict resource or identity restrictions, then use those accounts to host phishing/credential-harvesting infrastructure and sell stolen data.
  - **Rogue Cloud Enticement:** Criminals set up fraudulent "rogue clouds" offering attractive services (such as free email or file hosting). Once victims upload confidential data, the rogue operator harvests their identities for financial fraud.
- **Real-World Example:** Cybercriminals launch a fake "free cloud email & storage" SaaS platform; users sign up using corporate or personal credentials, and the attackers capture those credentials to commit banking fraud and corporate account takeovers.
- **Preventive Measures:**
  - Cloud providers must enforce **strict KYC/identity verification** and **usage quotas** on new accounts.
  - Organizations must prohibit employees from using unvetted third-party/rogue cloud services (**Shadow IT policies** + CASB).
  - Enforce **MFA** and **FIDO2/WebAuthn hardware keys** to protect user identities even if passwords leak.

---

### Attack 4: Service Engine Attacks *(Lecture 8, Slide 16)*
- **Definition:** An attack targeting the cloud provider's **Service Engine**—the highly customized management platform sitting above the physical hardware layer that controls and orchestrates customer VMs in an **IaaS** model.
- **Mechanism:**
  - Hackers subscribe to an IaaS provider and rent a normal Virtual Machine controlled by the service engine.
  - They then use that rented VM to **attack the service engine from the inside**, escaping the isolation boundary that separates tenants.
  - Because the service engine manages multiple subscribers, compromising it exposes sensitive business data across *all* VMs controlled by that engine.
- **Real-World Example:** A malicious tenant exploits an unpatched vulnerability in the cloud management plane (e.g., an OpenStack/hypervisor control-plane API flaw) from inside a rented IaaS VM, gaining administrative control over the orchestration engine and accessing neighboring tenants' VM snapshots.
- **Preventive Measures:**
  - Harden the **service engine / management plane** and isolate management networks from tenant data networks.
  - Maintain **rapid security patching** of hypervisors and orchestration APIs.
  - Conduct regular **penetration testing** and **runtime intrusion detection** on the management layer.

---

### Attack 5: DDoS and EDoS (Economic Denial of Sustainability) Attacks
- **Definition:**
  - **DDoS (Distributed Denial-of-Service):** Flooding a cloud service with massive illegitimate traffic from distributed botnets to exhaust bandwidth or compute capacity, making it unavailable to legitimate users.
  - **EDoS (Economic Denial of Sustainability):** A cloud-specific variant where attackers trigger **auto-scaling** through sustained fake requests, driving up the victim's pay-as-you-go cloud bill until the service becomes financially unsustainable.
- **Mechanism:** Attackers use botnets or hijacked cloud VMs to send high-frequency HTTP/SYN/UDP floods or expensive database queries to a cloud-hosted application, forcing elastic load balancers to continuously spin up costly new instances.
- **Real-World Example:** An e-commerce site hosted on auto-scaling cloud VMs is targeted by a low-and-slow HTTP flood that mimics legitimate shoppers; auto-scaling spins up 100+ extra instances over a weekend, exhausting the company's monthly cloud budget.
- **Preventive Measures:**
  - Deploy **Cloud DDoS protection & WAF** (e.g., AWS Shield, Cloudflare, GCP Cloud Armor) with rate limiting and bot mitigation.
  - Configure **auto-scaling upper caps (max instance limits)** and **billing anomaly alerts** to prevent runaway EDoS costs.
  - Use **Content Delivery Networks (CDNs)** and anycast routing to absorb volumetric traffic at the edge.

> [!important] Exam Hot Topic
> In **Assg 2 Q6**, you must discuss **any five attacks** with **suitable examples and preventive measures**. Using the 4 Lecture 8 attacks (**Host Hopping, Malicious Insider, Identity Theft, Service Engine**) + **DDoS/EDoS** guarantees 100% alignment with both the lecture slides and textbook depth!

---

## 3. Vendors Offering Cloud Security *(Lecture 8, Slides 30–32)*

Organizations secure their workloads using native tools from **Public Cloud Vendors** or specialized virtual appliances/platforms from **Private Cloud Security Vendors**.

### A. Public Cloud Security Vendors

| Vendor | Key Security Services | Primary Security Role & Purpose |
| :--- | :--- | :--- |
| **Amazon Web Services (AWS)** | **AWS IAM**, **AWS WAF**, **AWS Shield**, **AWS Security Hub** *(+ Amazon GuardDuty)* | Granular access control (IAM), web application filtering (WAF), DDoS defense (Shield), centralized security posture & threat detection (Security Hub / GuardDuty). |
| **Microsoft Azure** | **Microsoft Defender for Cloud**, **Microsoft Entra ID**, **Azure Firewall** | Cloud Security Posture Management (CSPM), identity & conditional access protection (Entra ID), threat detection, and cloud-native network firewalling. |
| **Google Cloud Platform (GCP)** | **Security Command Center (SCC)**, **Cloud Armor**, **Google Cloud IAM** | Risk and vulnerability visibility (SCC), web application & DDoS defense (Cloud Armor), and fine-grained identity/access control (IAM). |

### B. Private Cloud Security Vendors

| Vendor | Example Product / Technology | Main Security Role |
| :--- | :--- | :--- |
| **VMware** | **VMware NSX** | Network virtualization, micro-segmentation, and distributed firewall controls inside private clouds. |
| **Fortinet** | **FortiGate VM**, **FortiCNAPP** | Virtual next-generation firewalls, threat protection, and unified cloud security visibility. |
| **Palo Alto Networks** | **VM-Series Firewalls** | Deep network traffic inspection, East-West micro-segmentation, and advanced threat prevention. |
| **Cisco** | **Cisco Security Solutions** (e.g., Secure Firewall Virtual / Umbrella) | Network protection, zero-trust access control, and threat detection. |
| **Check Point** | **CloudGuard** & Security Gateways | Automated network security and cloud workload protection across hybrid/private clouds. |
| **Trend Micro** | **Trend Vision One** & Workload Security | Server/VM workload protection, vulnerability shielding, and XDR threat detection. |

> [!warning] Common Trap
> Do not mix up **Public Cloud** native services (AWS Shield, Azure Entra ID, GCP Cloud Armor) with **Private Cloud** virtualized security products (VMware NSX, FortiGate VM, Palo Alto VM-Series) when answering vendor questions.

---

## Self-Test Revision Checklist
- [ ] Can I contrast **Internal vs. External Attackers** and recall the **Internal vs. External Security Requirements** (hide internal DNS, secure gateways, RADIUS, firewall, content filtering)?
- [ ] Can I explain all **5 Cloud Attacks** (Host Hopping, Malicious Insider, Identity Theft, Service Engine, DDoS/EDoS) with **Definition, Mechanism, Real-World Example, and Preventive Measures**? *(Assg 2 Q6)*
- [ ] Can I name at least 3 security services each for **AWS**, **Microsoft Azure**, and **Google Cloud**?
- [ ] Can I list 4+ **Private Cloud** security vendors (VMware NSX, Fortinet FortiGate VM, Palo Alto VM-Series, Check Point CloudGuard, Trend Micro, Cisco) and their main roles?