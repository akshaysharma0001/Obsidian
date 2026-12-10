---
subject: Cloud Computing
module: MOC
weightage: "45 Marks"
priority: High
assignment_refs: ["Assg 1", "Assg 2"]
status: pending
tags: [cloud-computing, mca-sem3, moc, dashboard]
---

# 00 — Cloud Computing Master Dashboard (MOC)

> **Course:** MCA Semester 3 — Cloud Computing | **Total Exam Weightage:** 45 Marks
> **Quick Jump:** [[Last-Minute-Cheat-Sheet|⚡ Last-Minute Cheat Sheet]]

---

## 1. Exam Strategy & Weightage

Focus your study time proportionally to the exam blueprint:

| Module | Exam Weightage | Share | Priority | Strategy |
| :--- | :--- | :--- | :--- | :--- |
| **Module 2: Cloud Security** | ~16–18 Marks | **~38%** | **High** | Master SRM (5 layers), IaaS/PaaS/SaaS boundaries, 6 CSA Threats, 5 Attacks, and Public vs. Private security vendors. |
| **Module 2: Business & Enablers** | ~14–15 Marks | **~32%** | **High** | Master Multi-Cloud management, 6 Biz Clouds, Cloud BI/Big Data, Cloud SCM & 5 CRM tools, and Future Trends (6 Rs). |
| **Module 1: High-ROI Core** | ~12–15 Marks | **~30%** | **Medium–High** | Nail NIST 5-3-4, SLA 99.9%/99.99% math, Type 1 vs. Type 2 hypervisors, Popek–Goldberg, Pre/Post-copy migration. |

> [!important] High-ROI Rule
> **Module 2 accounts for ~70% (30–33 marks)** of the exam. Always secure Module 2 first, then lock in Module 1's guaranteed numericals (SLA math) and architecture diagrams (Hypervisors, SRM).

---

## 2. Live Progress Tracker (DataviewJS)

```dataviewjs
const folder = dv.current().file.folder;
const source = folder ? `"${folder}"` : "";
const pages = dv.pages(source)
    .where(p => p.file.name !== dv.current().file.name);

const total = pages.length;
const mastered = pages.where(p => p.status === "mastered").length;
const revising = pages.where(p => p.status === "revising").length;
const pending = total - mastered - revising;

const pct = total > 0 ? Math.round((mastered / total) * 100) : 0;
const filled = Math.round(pct / 10);
const bar = "█".repeat(filled) + "░".repeat(10 - filled);

dv.paragraph(`**Overall Mastery:** \`[${bar}] ${pct}%\` — **${mastered}/${total}** Mastered | **${revising}** Revising | **${pending}** Pending`);

const priorityRank = { "High": 1, "Medium": 2, "Low": 3 };

const sorted = pages.sort(p => {
    const mod = p.module ?? "ZZZ";
    const prio = priorityRank[p.priority] ?? 9;
    return `${mod}-${prio}-${p.file.name}`;
});

dv.table(
    ["Note", "Module", "Priority", "Assignment Refs", "Status"],
    sorted.map(p => [
        p.file.link,
        p.module ?? "—",
        p.priority ?? "—",
        Array.isArray(p.assignment_refs) ? p.assignment_refs.join(", ") : (p.assignment_refs ?? "—"),
        p.status ?? "pending"
    ])
);
```

<!-- Fallback standard Dataview query (uncomment if DataviewJS is disabled):
```dataview
TABLE module AS "Module", priority AS "Priority", assignment_refs AS "Assignments", status AS "Status"
FROM #cloud-computing
WHERE file.name != "00-MOC-Cloud-Computing"
SORT module ASC, priority ASC, file.name ASC
```
-->

---

## 3. Recommended High-ROI Study Order Checklist

### Phase 1: Module 2 — Cloud Security *(Highest ROI: ~38%)*
- [ ] [[01-Traditional-vs-Cloud-Security]] — Perimeter vs. identity-centric security, multi-tenancy risks
- [ ] [[02-Security-Reference-Model-and-Boundaries]] — 5 SRM layers (`I-N-I-D-M`) & IaaS/PaaS/SaaS shared responsibility
- [ ] [[03-Cloud-Threats-and-Abuse]] — Abuse/Nefarious Use & 6 CSA Threats (`I-M-S-D-A-U`)
- [ ] [[04-Cloud-Attacks-and-Vendors]] — 5 Cloud Attacks & Public vs. Private security vendors

### Phase 2: Module 2 — Business & Enablers *(High ROI: ~32%)*
- [ ] [[05-Multi-Cloud-Management]] — Multi-cloud architecture, CMP, portability & vendor lock-in
- [ ] [[06-Biz-Clouds-Industry-Domains]] — 6 Biz Clouds (`R-B-L-S-T-E`) & banking security controls
- [ ] [[07-Cloud-Enablers-BI-and-BigData]] — Cloud BI, Big Data (5 Vs), Hadoop/Spark on cloud
- [ ] [[08-Cloud-SCM-and-CRM]] — Cloud SCM significance & 5 CRM types/vendors
- [ ] [[09-Future-Trends-in-Cloud]] — Edge/Fog, Serverless, AI/ML Cloud & 6 Rs of Migration

### Phase 3: Module 1 — High-ROI Core *(~30%)*
- [ ] [[01-Evolution-Traditional-vs-Cloud]] — NIST 5-3-4 model, Buyya et al. definition, CapEx vs. OpEx
- [ ] [[02-Service-and-Deployment-Models]] — IaaS/PaaS/SaaS & Public/Private/Hybrid/Community
- [ ] [[03-Adoption-Challenges-and-SLA-Math]] — SLA 99.9% (`8h 45m 36s`) & 99.99% (`52m 33.6s`) derivations
- [ ] [[04-Virtualization-and-Hypervisors]] — Type 1 vs. Type 2, Popek–Goldberg, Intel VT-x / AMD-V
- [ ] [[05-VM-Migration-PrivateCloud-LoadBalancer]] — Pre-Copy vs. Post-Copy migration, Private Cloud CML, Load Balancing

### Phase 4: Exam-Prep & Rapid Revision
- [ ] [[Assignment-2-Complete-Answers]] — Complete exam-ready answers for Assignment 2 (Q1–Q14, Module 2)
- [ ] [[Assignment-1-Complete-Answers]] — Complete exam-ready answers for Assignment 1 (Q1–Q14, Module 1)
- [ ] [[Last-Minute-Cheat-Sheet]] — All formulas, mnemonics, comparison tables & Mermaid diagrams
