# 📘 DP-700: Implementing Data Engineering Solutions Using Microsoft Fabric
### Study Notes Repository

[![GitHub](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?logo=github)](https://github.com/marcogrimaldi29/dp-700-study-notes)
[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)

> [!TIP]
> **🆕 DP-700 Study Notes v2 is out.** It's a redesigned, ground-up rewrite against the current exam objectives. Read it at **[marcogrimaldi29.com/dp-700-study-notes-v2](https://marcogrimaldi29.com/dp-700-study-notes-v2/)**, with its source on **[GitHub](https://github.com/marcogrimaldi29/dp-700-study-notes-v2)**. These v1 notes stay online and are still maintained.

> - 🎯 **Goal:** Earn the Microsoft Certified: Fabric Data Engineer Associate badge
> - 📅 **Notes Version:** 2026 — refreshed October 2026 (skills measured as of Oct 19, 2026)
> - 🌐 **Published site:** [📘 DP-700 Study Notes](https://marcogrimaldi29.com/dp-700-study-notes/)
> - 🆕 **New version:** [DP-700 Study Notes v2](https://marcogrimaldi29.com/dp-700-study-notes-v2/) · [GitHub repo](https://github.com/marcogrimaldi29/dp-700-study-notes-v2)
> - ✍️ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)
> - 🔗 **Related repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/)
---

## 📋 Exam At-a-Glance

| Detail | Info |
|--------|------|
| 🏅 Certification | Microsoft Certified: Fabric Data Engineer Associate |
| 📝 Passing Score | **700 / 1000** |
| 💶 Exam Price | **~€126 EUR** *(varies by country; VAT may apply)* |
| ⏱️ Duration | **100 minutes** *(120 min seat time incl. check-in)* |
| ❓ Question Types | MCQ, multi-select, drag-and-drop, case studies |
| 🔁 Renewal | **Annual** via free online assessment on Microsoft Learn |
| 🛡️ Prerequisite | **None** *(recommended: hands-on Fabric experience)* |

---

## 📊 Official Domain Breakdown

> ⚠️ **Official ranges** from the Microsoft study guide (skills measured as of October 19, 2026)

```mermaid
pie title Exam Domain Weights of the DP-700 (official ranges)
    "Implement & Manage an Analytics Solution (30–35%)" : 33
    "Ingest & Transform Data (30–35%)" : 33
    "Monitor & Optimize an Analytics Solution (30–35%)" : 34
```

| # | Domain | Official Weight | Key Services |
|---|--------|----------------|-------------|
| 1 | Implement & Manage an Analytics Solution | **30–35%** | Workspaces, deployment pipelines, security, governance, orchestration |
| 2 | Ingest & Transform Data | **30–35%** | Lakehouses, warehouses, Dataflow Gen2, notebooks, Eventstreams, KQL |
| 3 | Monitor & Optimize an Analytics Solution | **30–35%** | Monitoring Hub, Spark optimization, query tuning, error resolution |

> 🔑 **All three domains are equally weighted** — balanced study across all areas is critical.

---

## 🗺 Certification Path

```mermaid
flowchart LR
    DP900["☁️ DP-900\nAzure Data\nFundamentals\n(Recommended)"]
    DP700["🏗️ DP-700\nImplementing Data\nEngineering Solutions\nUsing Microsoft Fabric\n(This Exam)"]
    BADGE["🏅 Fabric Data\nEngineer Associate"]

    DP900 -->|Foundation| DP700
    DP700 --> BADGE
```

---

## 🗂️ Repository Structure

```
dp-700-study-notes/
├── README.md                                    ← 📍 You are here
├── 00-fabric-prerequisites.md                   ← Microsoft Fabric fundamentals
├── 01-implement-manage-analytics-solution.md    ← Domain 1 (30–35%)
├── 02-ingest-transform-data.md                  ← Domain 2 (30–35%)
├── 03-monitor-optimize-analytics-solution.md    ← Domain 3 (30–35%)
└── 04-quick-reference-cheatsheet.md             ← Last-minute review & exam traps
```

---

## 📚 Official Learning Resources

| Resource | Link |
|----------|------|
| 📚 Microsoft's DP-700 Certification Learning Paths | [Certification Learning Paths](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/) |
| 📄 Official Exam Page | [DP-700 Exam](https://learn.microsoft.com/en-us/credentials/certifications/exams/dp-700/) |
| 📋 Skills Measured / Study Guide | [Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) |
| 🧪 Free Practice Assessment | [Practice Assessment](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/practice/assessment?assessment-type=practice&assessmentId=1704375541&practice-assessment-type=certification) |
| 🎬 Exam Readiness Videos | [Exam Readiness Zone](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/) |
| 📚 Microsoft Fabric Documentation | [Fabric Docs](https://learn.microsoft.com/en-us/fabric/) |
| 🎓 Instructor-Led Course | [DP-700T00-A (4 days)](https://learn.microsoft.com/en-us/training/courses/dp-700t00) |
| 💶 EU Exam Pricing | [Pearson VUE Microsoft](https://home.pearsonvue.com/microsoft) |

---

### ✅ Key Study Tips

- 🎯 The exam tests **"which Fabric component?"** not just **"what does it do?"** — think in trade-offs and constraints
- 🔄 Know **Dataflow Gen2 vs Notebook vs Pipeline** boundaries — the exam tests which tool fits which scenario
- 🔒 Study **security layers deeply** — workspace, item, row, column, object, and folder-level access controls
- 📊 **Streaming vs batch** decision trees appear frequently — know Eventstreams, Spark Structured Streaming, and KQL
- 🧊 Know **Lakehouse vs Warehouse** differences — Delta Lake, T-SQL, and when to use each
- ⚡ Anchor every answer to the **data engineering best practices** — incremental loads, partitioning, V-Order
- 📖 For case studies: read **business requirements and constraints first**, then eliminate answers

---

## ⚡ Quick Navigation

| File | Topics Covered |
|------|---------------|
| [📘 00 — Fabric Prerequisites](./00-fabric-prerequisites.md) | OneLake, workspaces, lakehouses, warehouses, capacities, Delta Lake |
| [⚙️ 01 — Implement & Manage](./01-implement-manage-analytics-solution.md) | Spark / OneLake / Apache Airflow settings, deployment pipelines, variable libraries, OneLake security, orchestration |
| [🔄 02 — Ingest & Transform](./02-ingest-transform-data.md) | Loading patterns, Copy job, mirroring, shortcuts, PySpark, SQL, KQL, materialized lake views, Eventstream |
| [📈 03 — Monitor & Optimize](./03-monitor-optimize-analytics-solution.md) | Monitoring hub & workspace monitoring, error resolution, V-Order / resource profiles, Spark & warehouse tuning |
| [⚡ 04 — Quick Reference Cheatsheet](./04-quick-reference-cheatsheet.md) | Key numbers, decision tables, exam traps, final checklist |

---

## 📝 Changelog

**October 2026 refresh** — aligned with the study guide effective **October 19, 2026** and current Microsoft Fabric docs:

- **Syllabus:** *Configure Dataflow Gen2 workspace settings* → **Configure Apache Airflow workspace settings** (starter vs custom pools); Eventstream/Eventhouse wording updated
- **Corrected:** V-Order is now **off by default** (`writeHeavy` resource profile); Spark vCores per SKU (1 CU = 2 vCores, 3× burst); idle Spark pools aren't billed; SQL analytics endpoint supports views/functions/procs; Eventstream destinations (no Warehouse); Fabric trigger types; audit log retention (180 days); Fabric Warehouse has no materialized views; OneLake workspace vs tenant settings; `mssparkutils` → `notebookutils`
- **Updated lists:** shortcut sources, mirroring sources and types, Git providers and items, exam languages, practice assessment link
- **Added:** resource profiles, custom live pools, variable libraries, OneLake security roles (RLS/CLS/OLS), Copy job, materialized lake views, Dataflow Gen2 performance features, Eventstream SQL operator, workspace monitoring, warehouse data clustering

---

## 📚 About the Study Notes

These notes are hosted on **GitHub Pages** and published as a searchable website on this URL:

👉 **[📘 DP-700 Study Notes](https://marcogrimaldi29.com/dp-700-study-notes/)**

The site includes full-text search, Mermaid diagram rendering, and mobile-friendly navigation for on-the-go review. The [accessibility statement](.github/ACCESSIBILITY.md) explains how the site is built and checked for accessibility, and how to report a barrier.

🆕 A redesigned **[DP-700 Study Notes v2](https://marcogrimaldi29.com/dp-700-study-notes-v2/)** is also available, with its source in its own **[GitHub repo](https://github.com/marcogrimaldi29/dp-700-study-notes-v2)**.

These notes are designed to be a structured, exam-focused summary of the most important concepts and services based on the official [Microsoft DP-700 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) and its criteria.

---

## ✍️ About the Author

Maintained by **[Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)** — Cloud Consultant, Language Trainer & Lifelong Learner.

Find more certification guides, study tips, and tech content at **[🏠 marcogrimaldi29.com](https://marcogrimaldi29.com)**

The site is continuously updated and based on my personal study notes and experiences. If you have any feedback, suggestions, or corrections, feel free to [reach out](https://marcogrimaldi29.com/contact/)!

---

## 🐞 Spotted a Mistake?

Microsoft Fabric ships changes almost weekly, so if something here is wrong or out of date, please [report an issue](https://github.com/marcogrimaldi29/dp-700-study-notes/issues). The [contributing guide](.github/CONTRIBUTING.md) explains what makes a report easy to fix and what's out of scope.

---

## 💚 Support

If these notes helped you on your DP-700 journey, there are a couple of ways to show it: ⭐ star this repo on GitHub so other candidates can find it, or 🤝 connect with me on LinkedIn.

<p>
  <a href="https://github.com/marcogrimaldi29/dp-700-study-notes"><img src="https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" /></a>
  <a href="https://www.linkedin.com/in/marco-grimaldi29/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyNSAweiIvPjwvc3ZnPg%3D%3D" alt="Connect on LinkedIn" /></a>
</p>

---

## 📈 Analytics

This site uses [Umami](https://umami.is/) for privacy-friendly analytics.

---

## ©️ Credits & Acknowledgements

The [Just the Docs](https://github.com/just-the-docs/just-the-docs) theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Model used: [Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6); October 2026 refresh: Claude Opus 5.5. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/fabric/).

> *Not affiliated with or endorsed by Microsoft.*

---
