# Master's of Software Engineering & AI

Welcome to the main repository for my **Master's of Software Engineering and Artificial Intelligence (Advanced)** at **Torrens University**.

This space is my central hub for everything I’m learning and building throughout the degree: a mix of study notes, applied research, experiments, and full-stack + AI projects. My goal is to document concepts in a practical way and turn theory into real, working solutions.

Inside, you’ll find structured notes, case studies, ML/AI experiments, prototypes, and projects that reflect my interests across software engineering, artificial intelligence, cloud, and product development.

Whether you’re a student, developer, or just curious about this journey, I hope this repo gives you valuable insight — and maybe even inspires you to explore, fork, or contribute

👉 Official course page: [Master's of SWE AI Torrens Website](https://www.torrens.edu.au/courses/technology/master-of-software-engineering-artificial-intelligence-advanced)

![CodeRabbit Pull Request Reviews](https://img.shields.io/coderabbit/prs/github/lfariabr/masters-swe-ai)
![GitHub Repo Size](https://img.shields.io/github/repo-size/lfariabr/masters-swe-ai)
![GitHub Language Count](https://img.shields.io/github/languages/count/lfariabr/masters-swe-ai)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## 📑 Table of Contents
- [Progress](#progress-tracking-and-goals)
- [Projects](#projects)
- [Tech Stack](#tech-stack--tools)
- [Version Control](#version-control)
- [License & Reuse](#license--reuse)

---

### My Approach
- **Learning by Doing**: Practical implementation of theoretical concepts
- **Documentation First**: Maintaining clear, structured notes and documentation
- **Real-world focus**: Marketable skills and practical solutions
- **Continuous Improvement**: Daily updates and refinements to projects and notes

---

### Tech Stack & Tools
**Languages:** Python, TypeScript, JavaScript  
**Frontend:** React, Next.js, Streamlit  
**Backend:** Node.js, Express, FastAPI, GraphQL  
**AI/ML:** scikit-learn, PyTorch, transformers, BERTopic  
**Databases:** MongoDB, PostgreSQL, Supabase, Redis  
**Cloud & DevOps:** Azure, AWS, Docker, Docker Compose, NGINX, GitHub Actions

---

### Progress Tracking And Goals

#### Academic Journey
Term | Subject | Status | Lecturer | Directory | Credit Points
|-----------|---------------------|----------------|----------------|----------------|----------------|
| 2025-T1 | Software Development Management (***Core***) | ✅ | Dr. Muhammad Atif | [SDM404](./2025-T1/T1-SDM/) | 10
| 2025-T1 | Software Engineering Principles (***Core***) | ✅ | Dr. Ranju Mandal | [SEP401](./2025-T1/T1-SEP/) | 10
| 2025-T2 | Human Centered Design (***Core***) | ✅ | Dr. Omid Haass | [HCD402](./2025-T2/T2-HCD/) | 10
| 2025-T2 | Mathematical Foundations of AI (***Core***) | ✅ | Dr. James Vakilian | [MFA501](./2025-T2/T2-MFA/) | 10
| 2025-T2 | Research Methodologies (***Core***) | ✅ | Dr. Bushra Naeem | [REM502](./2025-T2/T2-REM/) | 10
| 2025-T2 | Secure By Design (***Core***) | ✅ | Dr. Tanvir Rahman | [SBD402](./2025-T2/T2-SBD/) | 10
| 2026-T1 | Cloud Computing Fundamentals (***Elective***) | ✅ | Dr. Divya Leekha | [CCF501](./2026-T1/CCF/) | 10
| 2026-T1 | Intelligent Systems (***Core***) | ✅ | Dr. Nandini Sidnal | [ISY503](./2026-T1/ISY/) | 10
| 2026-T2 | Big Data and Analytics (***Elective***) | ✅ | Dr. Chen Zhan | [BDA601](./2026-T2/BDA/) | 10
| 2026-T2 | Deep Learning (***Core***) | ✅ | Dr. Tayab Din Memon | [DLE602](./2026-T2/DLE/) | 10
| 2026-T2 | Machine Learning (***Core***) | ✅ | Dr. Kamran Shaukat | [MLN601](./2026-T2/MLN/) | 10
| 2026-T3 | Information Technology - Work Integrated Learning (***Core***) | ✅ | Dr. Bushra Naem / Dr. Sheng Shen | [ITW601](./2026-T3/ITW/) | 20
| 2027-T1 | Advanced Technology - Work Integrated Learning (***Core***) | 🕐 | TBD | TBD | 30

#### Goals
- [🔥] Complete course materials for all subjects
- [🔥] Implement 1 project per subject
- [🔥] Document key learnings and insights

---

### Projects
Take a deep dive into how I'm approaching projects and the progress I'm making.

> Tip: ✅ = Done, 🔥 = WIP, 🕐 = Not started, 🔌 = Discontinued

| Project | Description | Status | Repository | URL |
|---------|---------------------|----------------|----------------|----------------|
| **node-mssql (open source)** | Two merged fixes to the SQL Server client for Node.js, found in placement work: context on connection pool timeouts, and safe handling of missing pools in transactions and prepared statements. | ✅ | [PR #1952](https://github.com/tediousjs/node-mssql/pull/1952) / [PR #1954](https://github.com/tediousjs/node-mssql/pull/1954) | - |
| **Student360** | ITW601 placement at a school: a repeatable data pipeline with written rules, then a read-only staff screen built on it (Next.js BFF, SQL Server, mock-first with fictional data). | 🔥 | Private (employer) | - |
| **Sommelier API** | Two-lens ML service for wine quality scoring and lot screening, with leakage-audited data, assessment-to-artifact provenance, parity tests, FastAPI, and Streamlit. | ✅ | [Repo](https://github.com/lfariabr/sommelier-api) | [App](https://sommelier-api.streamlit.app/) / [API](https://sommelier-api-yd1m.onrender.com/docs) / [Article 1](https://dev.to/lfariaus/i-gave-the-same-6497-wines-to-two-models-and-asked-them-different-questions-4hdn) / [Article 2](https://dev.to/lfariaus/i-compared-22-ways-to-classify-wine-the-winner-was-not-the-model-in-production-5d5l) |
| **Review Pulse** | Multi-domain Amazon product review sentiment classifier. Trained on 8,000 labelled reviews across Books, DVDs, Electronics, and Kitchen & Housewares. | ✅ | [Repo](https://github.com/lfariabr/review-pulse/) | [App](https://review-pulse.streamlit.app/) |
| **Apache Superset Cloud Deployment** | Azure IaaS deployment of Apache Superset with Docker Compose, PostgreSQL 15, Redis 7, NSG firewall rules, RBAC, and AWS EC2 portability notes. | ✅ | [Repo](./2026-T1/CCF/assignments/Assessment3/ApacheSuperset/) | [Article](https://luisfaria.dev/articles/deploying-apache-superset-on-azure-from-scratch-my-ccf501-assessment-3) |
| **STC Datalab** | SQL Server database project for a school with SSIS packages, SSRS reports, and data validation. | ✅ | [Repo](https://github.com/lfariabr/stc-datalab) | [Article](https://dev.to/lfariaus/learning-sql-server-the-hard-way-16-days-of-real-world-database-work-5hla) |
| **Intelligent Rate Limiter** | Human-centered governance middleware for Agentic AI. Carbon real-time grid awareness, explanations + audit logs. Node.js, TypeScript, GraphQL, Redis. | ✅ | [Repo](https://github.com/lfariabr/intelligent-rate-limiter) | [Article](https://dev.to/lfariaus/building-irl-from-a-50k-aws-horror-story-to-human-centered-ai-governance-1jdg) |
| **Research Proposal** | Empirical analysis of NPS correlation with revenue in healthcare clinics using Python, Pandas, Numpy, Jupyter, and SciPy. | ✅ | [Repo](https://github.com/lfariabr/research-proposal-nps) | [Article](https://dev.to/lfariaus/does-nps-really-predict-revenue-in-healthcare-clinics-i-spent-12-weeks-finding-out-4nmj) |
| **CuraNexus Analytics** | Secure-by-Design framework for web data retrieval apps. ISMS implementation, DREAD threat modeling, ISO 27001/OWASP compliance. | ✅ | N/A | [Article](https://dev.to/lfariaus/curanexus-analytics-security-in-architecture-not-afterthought-13j) |
| **EigenAI** | Interactive Streamlit app that teaches MFA501 math concepts like determinants, eigenvalues, and gradients step-by-step. | ✅ | [Repo](https://github.com/lfariabr/eigenAi) | [App](https://eigen-ai.streamlit.app/) / [Article](https://dev.to/lfariaus/building-eigenai-teaching-math-foundations-of-ai-through-interactive-code-3ni5) |
| **Wedstack** | Wedding invitation web application with Next.js, TypeScript, Node.js, GraphQL and Stripe — with real-time content, gift handling, presence confirmation and a memory lane. | ✅ | [Repo](https://github.com/lfariabr/wedstack) | [Article](https://luisfaria.dev/projects/from-groomzilla-to-full-stack-engineer-building-wedstack) |
| **ClinicTrendsAI** | Streamlit App to analyze survey records and generate insights using Machine Learning, NLP and Data Visualization. | ✅ | [Repo](https://github.com/lfariabr/clinic-trends-ai) | [App](https://sep-torrens-dr-ranju-group-1.streamlit.app/) / [Article](https://luisfaria.dev/projects/clinictrends-ai-transforming-customer-feedback-into-intelligent-insights) | 
| **TTrack** | PyQt5 desktop app to help academic staff track course progress by comparing a student’s transcript X course curriculum using matching algorithms. | ✅ | [Repo](https://github.com/lfariabr/ttrack) | [YT Demo](https://www.youtube.com/watch?v=J9bxv1EJ8yU&t) |
| **Commonwealth Bank Forage** | Virtual challenge covering backend (.NET, MongoDB) and frontend (React, Redux, TypeScript) work, unit testing with xUnit | ✅ | [Repo](https://github.com/lfariabr/commbank-cba-challenge) | [Article](https://dev.to/lfariaus/how-i-tackled-the-commonwealths-bank-software-engineering-challenge-3ebk) |
| **AWS Solutions Architect** | Virtual challenge covering acting as a Solutions Architect for a client | ✅ | [Repo](./2025-T1/T1-Extra/aws/) | [Article](https://dev.to/lfariaus/scaling-fastier-my-aws-solutions-architect-journey-with-forage-challenge-30j8) |

---

### Contributing
While this is primarily a personal repository, I welcome discussions and feedback. Feel free to open an issue if you have suggestions or questions.

*Status: ![GitHub last commit](https://img.shields.io/github/last-commit/lfariabr/masters-swe-ai?style=flat-square)*

#### Version control
| Version | Modules      | Timeline | Status |
|---------|---------------------|---|---|
| 1.0.0   | 2025-T1 Launch SDM+SEP subjects         | 06-2025 | ✅ |
| 1.2.0   | 2025-T1 Complete (SDM+SEP)              | 08-2025 | ✅ |
| 2.0.0   | 2025-T2 Launch (HCD+MFA+REM+SBD)        | 09-2025 | ✅ |
| 2.4.0   | 2025-T2 Complete (HCD+MFA+REM+SBD)      | 12-2025 | ✅ |
| 3.0.0   | 2026-T1 Launch (ISY503+CCF501)          | 02-2026 | ✅ |
| 3.2.0   | 2026-T1 Complete (ISY503+CCF501)        | 05-2026 | ✅ |
| 4.0.0   | 2026-T2 Launch (MLN601+DLE602+BDA601)   | 06-2026 | ✅ |
| 4.1.0   | MLN601 Complete                         | 08-2026 | ✅ |
| 4.2.0   | 2026-T2 Complete (MLN601+DLE602+BDA601) | 08-2026 | ✅ |
| 5.0.0   | 2026-T3 Launch (ITW601)                 | 09-2026 | ✅ |
| 5.2.0   | 2026-T3 Complete (ITW601)               | 12-2026 | ✅ |
| 6.0.0   | 2027-T1 Launch (ATW606)                 | 01-2027 | 🕐 |
| 6.2.0   | 2027-T1 Complete (ATW606)               | 04-2027 | 🕐 |
| 7.0.0   | Masters Degree Completed                | 06-2027 | 🕐 |

---

### License & Reuse

**My original content** in this repository - study notes, one-pagers, syntheses, written assignment work, and the small utility scripts I wrote - is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE). You are free to share and adapt it, even commercially, as long as you give appropriate credit.

**Not covered by this license (third-party / institutional IP):**
- **Torrens University materials** - subject outlines, assessment briefs, and planners (PDFs named with subject codes, typically under `*/raw/` and inside `*/assignments/Assessment*/`). These remain the property of Torrens University.
- **Reference material** - textbook chapters and papers (`*/modules/module_*/ref_*.pdf`), owned by their respective publishers/authors.
- **Lecture transcripts** - `*.srt` files and lecture `*transcript*` / `.txt` files.

**Datasets** keep their original terms and require the following citations:
- **Bike Sharing Dataset** - Fanaee-T, H., & Gama, J. (2013). *Progress in Artificial Intelligence.* DOI: [10.1007/s13748-013-0040-3](https://doi.org/10.1007/s13748-013-0040-3)
- **COVID-19 time series** - Johns Hopkins University CSSE, via Humdata.org (2020).

**Academic integrity:** assignment submissions are published here as portfolio evidence and reference only. Please do not copy or resubmit them for academic credit.

---

**⭐ If you find this helpful, consider giving it a star!**
