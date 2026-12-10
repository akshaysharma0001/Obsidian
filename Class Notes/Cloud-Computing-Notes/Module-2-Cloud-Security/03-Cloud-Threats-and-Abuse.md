---
subject: Cloud Computing
module: Module 2
weightage: "30-33 Marks"
priority: High
assignment_refs: [Assg-2-Q4, Assg-2-Q5]
status: pending
tags: [cloud-computing, mca-sem3, module-2, security]
---

# 03 — Cloud Threats, Abuse & CSA Major Threat Vectors

> **Navigation:** [[02-Security-Reference-Model-and-Boundaries|← Security Reference Model & Boundaries]] | [[00-MOC-Cloud-Computing|Module Overview]] | Next: [[04-Cloud-Attacks-and-Vendors|Cloud Attacks & Security Vendors →]]
> **Related:** [[01-Traditional-vs-Cloud-Security]]

---

## 1. Abuse and Nefarious Use of Cloud Computing *(Assg 2 Q4)*

**Definition:** **Abuse and Nefarious Use of Cloud Computing** refers to cybercriminals exploiting the relative anonymity, weak registration checks, and elastic compute/network power of cloud platforms (especially **IaaS** and **PaaS**) to launch malicious operations rather than legitimate business workloads.

### Root Causes (Lecture 8, Slide 11)
- **Weak Registration & Identity Verification:** Cloud providers historically allowed anyone with a valid (or stolen) credit card and an email address to spin up powerful virtual machines within minutes.
- **Weak Fraud Detection Capabilities:** Insufficient automated screening of newly provisioned accounts enables attackers to abuse free trials or stolen payment methods before detection.
- **On-Demand Elasticity:** Attackers gain instant access to massive CPU/GPU clusters and high-bandwidth fiber links at negligible cost.

### Attacks & Malicious Activities Resulting from Cloud Misuse
1. **Botnets & Command-and-Control (C&C) Hosting:** Attackers rent cloud VMs to host resilient C&C servers that direct thousands of infected zombie devices, disguising malicious traffic behind reputable cloud IP ranges.
2. **DDoS Launchpads:** Compromised or fraudulently registered IaaS instances are used to generate high-volume Distributed Denial-of-Service floods against external targets.
3. **Brute-Force & Password Cracking:** Criminals spin up GPU-accelerated cloud instances to crack hashed password dumps (e.g., MD5/SHA-1/bcrypt) orders of magnitude faster than on consumer hardware.
4. **Cryptojacking (Illicit Cryptomining):** Attackers hijack or fraudulently provision cloud compute capacity to mine cryptocurrency, sticking the legitimate account owner or provider with massive compute bills.
5. **Spam, Phishing & Malware Distribution:** Cloud email relays and object storage buckets are abused to host phishing pages, distribute ransomware payloads, and bypass IP-reputation blacklists.
6. **Platform-Specific Misuse Attacks (Lecture 8, Slide 12):** Host Hopping Attacks, Malicious Insider & Abuse of Privileges, Identity Theft Attacks, and Service Engine Attacks *(covered in detail in [[04-Cloud-Attacks-and-Vendors]])*.

> [!example] Real-World Example (Abuse & Nefarious Use)
> In multiple documented incidents, attackers compromised exposed AWS/Azure API keys from public GitHub repositories and spun up hundreds of high-GPU `p3` instances within minutes to run **cryptomining** operations—racking up \$50,000+ in cloud bills before the victim noticed.

### Remediation for Abuse & Nefarious Use
- Enforce **strict customer registration** (KYC, phone/SMS verification, credit card fraud scoring).
- Implement **comprehensive introspection of customer network traffic** and behavioral anomaly detection (e.g., sudden GPU spikes or outbound port-scanning).
- Monitor **public blacklists** for provider IP ranges and enforce strict **quota limits** on newly created accounts.

---

## 2. The 6 Major Security Threats in Cloud Computing (CSA) *(Assg 2 Q5)*

The **Cloud Security Alliance (CSA)** identifies six foundational threats to cloud computing. Below is the complete breakdown (Definition, Mechanism, Impact, and Mitigation) for each.

---

### Threat 1: Insecure Interfaces and APIs
- **Definition:** Cloud providers expose software User Interfaces (UIs) and **Application Programming Interfaces (APIs)** over the internet so customers can provision, manage, orchestrate, and monitor cloud resources. Because these interfaces are publicly reachable, any flaw in them compromises the entire cloud environment.
- **Mechanism:**
  - **Weak Authentication & Access Control:** Poor identity checks, hard-coded API keys, or **Broken Object-Level Authorization (BOLA)** allow attackers to bypass tenant checks and access unauthorized objects.
  - **Unencrypted Data Transmission:** Sending tokens, credentials, or sensitive payloads without strong transport encryption (**TLS**) exposes traffic to interception and Man-in-the-Middle (MitM) attacks.
  - **Insufficient Input Validation & Rate Limiting:** Unsanitized API inputs enable **injection attacks** (SQLi, Command Injection), while missing rate limits enable **DoS** and **credential stuffing**.
- **Impact:** Unauthorized data exfiltration, full account takeover, deletion or manipulation of cloud infrastructure, and service disruption.
- **Mitigation:**
  - Enforce strict **IAM with Multi-Factor Authentication (MFA)** and **Principle of Least Privilege** for all service accounts.
  - Rotate API keys regularly and avoid hard-coding secrets in source code.
  - Route all traffic through **secured API gateways** with strict input validation, schema enforcement, TLS 1.2/1.3, and rate limiting.

---

### Threat 2: Malicious Insiders
- **Definition:** A threat originating from an authorized individual—such as a cloud provider system administrator, security manager, contractor, or disgruntled employee—who intentionally misuses their legitimate, high-privilege access to steal, corrupt, or leak data.
- **Mechanism:**
  - Multi-tenancy concentrates sensitive data from hundreds of organizations onto shared physical infrastructure.
  - High-privilege insiders (e.g., hypervisor admins, database admins) bypass external perimeter controls because they already operate inside the trust boundary.
  - Lack of **strict separation of duties** or failure to enforce the **"need-to-know" principle** allows a single insider to access raw customer storage or memory unmonitored.
- **Impact:** Theft of intellectual property, sale of confidential customer data to competitors, sabotage of production systems, and severe regulatory fines/reputational damage.
- **Mitigation:**
  - Enforce **Separation of Duties (SoD)** and **Least Privilege** (no single admin should have unrestricted access to both encryption keys and encrypted data).
  - Implement **Customer-Managed Encryption Keys (CMEK)** so even the cloud provider cannot decrypt customer data.
  - Conduct thorough background checks, require **just-in-time (JIT) privileged access**, and maintain **immutable audit logging** of all administrative actions.

---

### Threat 3: Shared Technology Issues
- **Definition:** Security vulnerabilities arising from **multi-tenancy**, where IaaS and PaaS vendors economically share underlying physical hardware—**CPUs, GPUs, memory caches, storage, and hypervisors**—across multiple competing customers. Many hardware components were not originally engineered for strict cryptographic isolation between tenants.
- **Mechanism:**
  - **Hypervisor Vulnerabilities (VM Escape):** A flaw in the virtualization layer allows an attacker to break out of their isolated guest VM and gain control over the host hypervisor or neighboring tenants' VMs.
  - **Side-Channel Attacks:** Malicious co-resident tenants exploit CPU hardware flaws (such as **Spectre** or **Meltdown**) to read sensitive data from shared L1/L2/L3 CPU caches or memory.
  - **Storage and Network Leakage:** Misconfigured virtual networks or improper sanitization (zeroing) of reclaimed disk blocks exposes one customer's residual data to another.
- **Impact:** Cross-tenant data breaches, silent extraction of cryptographic keys, and compromise of the entire physical host.
- **Mitigation:**
  - Implement **defense-in-depth** and strict **virtual network segmentation** (VPCs, micro-segmentation).
  - Use **dedicated physical hosts** (single-tenant bare metal) for high-compliance or sensitive workloads.
  - Verify that the CSP maintains **aggressive firmware, CPU microcode, and hypervisor patching schedules**, plus cryptographic erasure of reclaimed storage.

---

### Threat 4: Data Loss or Leakage
- **Definition:** **Data Leakage** is the unauthorized transfer of classified information from a computer or data center to the outside world (e.g., accidentally exposing a private cloud storage bucket to the public internet). **Data Loss** occurs when data is permanently destroyed, corrupted, or rendered unreadable without a valid backup. *(Lecture 8, Slides 27–29)*
- **Mechanism:**
  - **Accidental Exposure:** Misconfigured storage permissions (e.g., public S3 buckets), accidentally emailing sensitive files, or publishing credentials online.
  - **Weak Authentication & Exploiting Vulnerabilities:** Attackers exploit weak passwords, phishing, or unpatched software to exfiltrate databases.
  - **Physical & Subtle Means:** Theft of company laptops/drives, mental observation, physical removal of backup tapes/disks, or **data hiding (steganography)**.
  - **Key Loss / Accidental Deletion:** Deleting data without backups or losing encryption keys permanently locks out the owner.
- **Impact:** Irreversible loss of business records, violation of GDPR/HIPAA/PCI-DSS compliance, heavy legal penalties, and loss of customer trust.
- **Mitigation (Lecture 8, Slide 29):**
  - Implement **strong API access control** and Data Loss Prevention (DLP) policies.
  - **Encrypt and protect the integrity of data** both at rest and in transit.
  - Analyze data protection at **both design time and run time**.
  - Implement **strong key generation, storage, management, and destruction practices** alongside automated, geographically redundant backups.

---

### Threat 5: Account or Service Hijacking
- **Definition:** A process in which an attacker steals or hijacks an individual's or organization's cloud account credentials, session tokens, or service access to take over cloud resources and conduct unauthorized activities. *(Lecture 8, Slides 25–26)*
- **Mechanism:**
  - **Phishing & Social Engineering:** Tricking cloud admins into entering credentials on spoofed login portals.
  - **Credential Reuse & Token Theft:** Exploiting reused passwords across sites, intercepting unencrypted session cookies, or stealing leaked API/OAuth tokens.
  - Once inside, attackers eavesdrop on transactions, manipulate data, redirect clients to malicious sites, or use the hijacked account as a base for further attacks.
- **Impact:** Complete loss of control over cloud workloads, unauthorized resource provisioning (e.g., cryptomining), data theft, and reputational destruction.
- **Mitigation (Lecture 8, Slide 26):**
  - **Prohibit sharing of account credentials** between users and services.
  - Leverage **strong Two-Factor / Multi-Factor Authentication (2FA/MFA)** everywhere possible.
  - Employ **proactive monitoring** (anomaly detection, impossible-travel alerts) to detect unauthorized activity.
  - Understand **cloud provider security policies and SLAs** regarding incident response.

---

### Threat 6: Unknown Risk Profile
- **Definition:** When organizations migrate to the cloud, they trade direct control over hardware and network infrastructure for convenience and scalability. This abstraction often leaves security teams blind to the CSP's internal security posture, resulting in an unquantified or **"unknown" risk profile**.
- **Mechanism:**
  - **Lack of Operational Visibility:** Customers rarely have insight into how the provider configures physical firewalls, monitors internal east-west traffic, patches underlying servers, or vets data-center employees.
  - **Ambiguous Logging and Telemetry:** Without access to low-level network and host logs, organizations struggle to detect ongoing intrusions, perform forensic investigations, or prove regulatory compliance.
  - **Confusion Over the Shared Responsibility Model:** Organizations mistakenly assume the CSP secures *everything*, leaving guest OSes, databases, and IAM configurations unpatched and exposed.
- **Impact:** Undetected long-term breaches (high dwell time), failed compliance audits, and unmitigated vulnerabilities caused by false assumptions of security.
- **Mitigation:**
  - Audit third-party compliance certifications (such as **SOC 2 Type II** or **ISO 27001**).
  - Negotiate clear **incident-notification clauses in SLAs**.
  - Ingest all available cloud audit logs into an **internal SIEM** for continuous monitoring.
  - Explicitly map out security duties under the **Shared Responsibility Model**.

---

### Quick-Revision Summary Table: The 6 CSA Threats

| # | Threat | Core Root Cause | Primary Mitigation |
| :--- | :--- | :--- | :--- |
| 1 | **Insecure Interfaces & APIs** | Weak auth/BOLA, no TLS, missing rate limits | MFA, API Gateway, TLS, key rotation, input validation |
| 2 | **Malicious Insiders** | Excessive admin privileges in multi-tenant hosts | Least privilege, Separation of Duties, CMEK, audit logs |
| 3 | **Shared Technology Issues** | Shared CPU/cache/hypervisor without strict isolation | Dedicated hosts, hypervisor patching, micro-segmentation |
| 4 | **Data Loss or Leakage** | Misconfigured buckets, weak passwords, key loss | Encryption (rest/transit), strong KMS, DLP, backups |
| 5 | **Account or Service Hijacking** | Phishing, credential sharing, stolen tokens | MFA/2FA, no credential sharing, proactive monitoring |
| 6 | **Unknown Risk Profile** | Lack of CSP operational visibility & log access | SOC 2/ISO 27001 audits, SIEM ingestion, clear SLAs |

> [!tip] Memory Hook / Mnemonic
> Remember the 6 CSA Threats as **I-M-S-D-A-U** (**"I Must Secure Data Against Unknowns"**):
> 1. **I**nsecure Interfaces & APIs
> 2. **M**alicious Insiders
> 3. **S**hared Technology Issues
> 4. **D**ata Loss or Leakage
> 5. **A**ccount or Service Hijacking
> 6. **U**nknown Risk Profile

---

## Self-Test Revision Checklist
- [ ] Can I explain why weak registration and fraud detection make **Abuse and Nefarious Use** a top cloud threat, and list 4+ resulting attacks (botnets, DDoS, password cracking, cryptomining)? *(Assg 2 Q4)*
- [ ] Can I write a structured **Definition → Mechanism → Impact → Mitigation** answer for all **6 CSA Major Threats**? *(Assg 2 Q5)*
- [ ] Can I explain **BOLA (Broken Object-Level Authorization)** under Insecure APIs and **Spectre/Meltdown + VM Escape** under Shared Technology Issues?
- [ ] Can I list the 4 remediation steps from Lecture 8 for both **Service Hijacking** and **Data Leakage**?
