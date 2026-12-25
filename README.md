# Mike Gorodetskyy

**Principal Systems Architect, Enterprise ERP & Applied AI Engineer** | **[Indi Vision](https://indi.vision)**

Designing and shipping production enterprise platforms, statutory ERP localization suites, real-time AI voice/knowledge systems, and zero-trust DevSecOps infrastructure across Europe, including Ukraine.

**Website:** [indi.vision](https://indi.vision) | **Business Inquiries:** [sales@indi.vision](mailto:sales@indi.vision) | **Offices:** Kyiv (Ukraine) | Cambridge (UK) | Plovdiv (Bulgaria)

---

## Core Technical Stack

| Layer | Technologies & Tooling |
| :--- | :--- |
| **Languages** | Python 3.12+, PHP 8.5/8.6, TypeScript, AL (Dynamics 365 Business Central), SQL, PowerShell, Bash |
| **Web & Backend** | Laravel 13/14, FastAPI, Inertia.js v3, React 19, Tailwind CSS v4, Filament v5, Livewire v4, Cloudflare Workers / Pages |
| **Data & ERP** | MariaDB 12, PostgreSQL, SQLite (WAL/FTS5), Microsoft Dynamics 365 Business Central v29, XML/XSD, OOXML, OData, MCP |
| **AI, Voice & Automation** | Multi-agent LLM orchestration, real-time Voice AI / cloud PBX bridges, RAG knowledge pipelines, structured outputs, Playwright, Computer Vision |
| **Security, SRE & QA** | Linux (`systemd`), OWASP/SSRF/IDOR/XSS hardening, HMAC-SHA256, `age` + `rclone` encrypted DR, PHPUnit 12, pytest, AppSourceCop, multi-viewport visual QA |

---

## Selected Systems & Architecture Portfolio (Anonymized)

*All client, internal, and commercial project names are intentionally omitted for confidentiality.*

### 1. Multi-Contour Enterprise Web Platform & Static-Compiled Publishing Engine
- **Stack:** PHP 8.5/8.6, Laravel 13/14, MariaDB 12, Inertia.js v3, React 19, TypeScript, Tailwind CSS v4, Filament v5, Livewire v4, PHPUnit 12, Playwright.
- **Architecture:** Strict 3-contour separation (public static edge, authenticated internal admin console, isolated client portal) enforcing backend-owns-truth domain services, typed DTO-to-TypeScript contracts, and zero runtime Node/Vite footprint on production servers.
- **Hard Problems Solved:** Built deterministic static HTML compilers (`0 ms` TTFB public output, atomic releases, bilingual i18n, structured JSON-LD / `llms.txt`, 301 redirect matrices), crawl-safe faceted B2B catalogs, DOM-aware media sanitizers, and strict CSRF/CSP/SSRF/file-upload hardening across multiple production web systems.

### 2. Modular ERP Localization Suite, Tax Engine & Automated Legacy Cutover
- **Stack:** Microsoft Dynamics 365 Business Central (v29, AL), AppSourceCop, XML/XSD, OOXML (`.docx`), OData, Native MCP Server, PowerShell, Python.
- **Architecture:** Modular 7-app AL extension architecture using interface-driven multi-country localization providers (zero-shift core across multiple European statutory regimes, AppSource-compliant object ranges, GDPR/EUII telemetry hygiene).
- **Hard Problems Solved:** Implemented idempotent first-event VAT accounting, dual-book fixed assets, currency control, zero-egress offline statutory entity/IBAN checksum validation, 33-schema XML/XSD regulatory export parity (including SAF-T v2.0), programmatic OOXML layout generation (40+ forms without desktop COM), deterministic legacy-ERP migration reconciliation (`Account 00 = 0.00`), Native MCP CFO query endpoints, and rollback-safe automated E2E test harnesses (`T0 == T1`).

### 3. Real-Time AI Voice SDR, Cloud Telephony Bridge & Omnichannel Gateway
- **Stack:** Python, FastAPI, `asyncio`, WebSockets, Cloud PBX / IP-Telephony Bridges, SQLite / PostgreSQL, LLM Tool Calling, `pytest`.
- **Architecture:** Event-driven real-time voice and messaging orchestration connecting cloud telephony bridges, low-latency conversational LLM state machines, and CRM/ticketing backends.
- **Hard Problems Solved:** Engineered deterministic turn/state orchestration, strict worker kill-switches and dry-run isolation guards, HMAC webhook validation, transactional call/lead ledgers, idempotent multi-channel delivery adapters, and a 900+ automated regression test gate.

### 4. Document-Grounded AI Knowledge Portals & Automated Executive Publishing
- **Stack:** Python, FastAPI, React / TypeScript, `python-pptx`, `python-docx`, `openpyxl`, Playwright, OOXML, Structured LLM Outputs.
- **Architecture:** RBAC-gated RAG/knowledge ingestion portals and bridge APIs paired with programmatic executive publishing pipelines (`.pptx`, `.docx`, `.xlsx`, `.pdf`) and multi-channel B2B editorial automation.
- **Hard Problems Solved:** Automated OOXML chart/slide integrity validation, deterministic headless-browser visual geometry checks (`1440px` desktop + `390px` mobile, zero overflow/clipping), and automated compliance/terminology firewalls.

### 5. Automated B2B Procurement Intelligence, Supplier CRM & Offline KYB/Compliance Engine
- **Stack:** Python, FastAPI, SQLite, Async HTTP, Playwright, Structured Risk Scoring.
- **Architecture:** Scheduled multi-source European/UK B2B procurement harvesters, structured supplier CRM workflows, and audit-grade KYB/AML/sanctions due-diligence pipelines operating under strict data-residency boundaries.
- **Hard Problems Solved:** Hardened outbound fetchers with DNS-pinned SSRF protection, eliminated IDOR flaws in smart-filter query engines, implemented offline statutory identifier/registry checks, and automated evidence-pack generation for compliance reviews.

### 6. Autonomous AI DevSecOps, Linux SRE Sentinels & Multi-Repo Release Governance
- **Stack:** Ubuntu Linux (`systemd`), Python, PowerShell / Bash, Git, `age`, `rclone`, HMAC-SHA256, Multi-Agent Control Planes.
- **Architecture:** Self-hosted Linux monitoring and governance stack combining autonomous pre-release security/code reviewers, 24/7 service and network availability sentinels, and automated incident-triage daemons.
- **Hard Problems Solved:** Built redirect-safe HMAC webhook pipelines (header stripping on cross-origin redirects, constant-time signature checks), atomic `0600` credential management (`age`-encrypted vaults, zero plaintext secrets in Git/logs), deadlock-free encrypted off-site DR backup streams (`rclone | age`), multi-account Git credential isolation across 35+ repositories, and deterministic 4-gate pre-release audit protocols.

### 7. Edge Web Applications, Financial Telemetry & Applied ML Automation
- **Stack:** Cloudflare Workers / Pages, TypeScript, Python, Computer Vision / ML Inference, SQLite, Bot/Webhook APIs.
- **Architecture:** Serverless edge web applications and interactive EdTech platforms, real-time computer-vision detection prototypes, automated cash-flow telemetry with anomaly alerting, and large-scale media deduplication / scheduled web-monitoring daemons.

---

## Engineering Standards & Production Invariants

- **Deterministic Release Gates:** Every production change is gated by static analysis, automated unit/integration tests, real-browser desktop (`1440px`) + mobile (`390px`) DOM geometry verification, and adversarial security review.
- **Zero-Trust Security by Default:** DNS-pinned SSRF guards, strict RBAC/IDOR checks, atomic `0600` secret handling, `age`-encrypted vaults, and zero plaintext credentials in repositories, logs, or CI artifacts.
- **Isolation & Rollback Safety:** Worktree/branch isolation for every change, dry-run/kill-switch guards on external side effects, non-destructive schema and Git operations, and zero unverified touches on live production services.
- **Architecture Over Glue Code:** Explicit contour boundaries, typed backend-to-frontend contracts, idempotent financial/state transitions, and minimal runtime dependencies on production hosts.

---

## Indi Vision - Company & Engineering Team Achievements

*The achievements below represent the collective delivery and engineering practice of the **Indi Vision** team.*

- **34 Verified Enterprise Deployments** across manufacturing, distribution, finance, healthcare, public/NGO, and professional services.
- **Microsoft Dynamics 365 Business Central Localization & MigrationFactory:** Modular 7-app statutory localization suite (IFRS + local statutory accounting, tax compliance, SAF-T / e-invoicing readiness, dual-book fixed assets) paired with automated ERP cutover pipelines and deterministic opening-balance reconciliation (`Account 00 = 0.00`).
- **AI Cloud 365 & Custom Enterprise Platforms:** Production AI workflows, Copilot deployments, executive analytics, and custom B2B platforms built on Microsoft 365, Dynamics 365, Azure, and Google Cloud with 100% client IP ownership and predictable total cost of ownership.
- **Indi Talos (Autonomous AI Governance & Security):** Indi Vision's autonomous 24/7 AI security and release-governance contour enforcing multi-layer access isolation, OWASP hardening, and deterministic pre-release verification gates.
- **KYB, Sanctions & Automated Compliance:** Structured corporate due-diligence workflows, offline statutory identifier verification, and audit-ready regulatory reporting for European and UK B2B operations.

---

## Verified Credentials & Certifications (29 Total: 5 Flagship + 24 Practice)

### Flagship Partner & Practice Credentials (5)
1. **Microsoft Partner** - Cloud, Business Central & Dynamics 365 *(Microsoft, Active)*
2. **Google Partner** - Google Workspace, Cloud & Gemini AI *(Google, Active)*
3. **Microsoft Business Applications Practice** - Business Central & Dynamics 365 *(Microsoft, Active)*
4. **EBRD Authorized** - SMB Digital Transformation *(EBRD, Active)*
5. **Zero-Trust Cloud Security & GDPR Governance** *(UK / EU GDPR & ISO, Active)*

### AI, Copilot & Google Gemini Certifications (14)
6. **Google Gemini Certification: Enterprise AI Workflows** *(Google, 2026-2029)* - [Verify](https://edu.exceedlms.com/student/award/mZL8yUTE3ThTnHHBnSooDY4a)
7. **Autonomous AI Agents with Microsoft Copilot Studio** *(Microsoft, 2025)* - [Verify](https://learn.microsoft.com/api/achievements/share/en-us/MikeGorodeyskyy-2649/ZBMRN5H2?sharingId=7DEC15795D8C3874)
8. **Microsoft Security Copilot: AI Cyber Defense Operations** *(Microsoft, 2025)* - [Verify](https://learn.microsoft.com/api/achievements/share/en-us/MikeGorodeyskyy-2649/K6JEKL3B?sharingId=7DEC15795D8C3874)
9. **Conversation Design & Effective Copilot Engineering** *(Microsoft, 2025)* - [Verify](https://learn.microsoft.com/api/achievements/share/en-us/MikeGorodeyskyy-2649/8ZFUL7BW?sharingId=7DEC15795D8C3874)
10. **Microsoft Copilot Studio Platform Administration** *(Microsoft, 2025)* - [Verify](https://learn.microsoft.com/api/achievements/share/en-us/MikeGorodeyskyy-2649/N2HBD46F?sharingId=7DEC15795D8C3874)
11. **Machine Learning Concepts & Predictive Enterprise Modeling** *(Microsoft, 2026)*
12. **Enterprise Copilot Architecture & Multi-Channel Publishing** *(Microsoft, 2025)*
13. **Fundamentals of Generative AI & Large Language Models** *(Microsoft, 2025)*
14. **Generative AI Enterprise Productivity Systems** *(Microsoft & LinkedIn, 2025)* - [Verify](https://www.linkedin.com/learning/certificates/788120d3a3e7bd114f26cdf4d1e7ee5d8225ab98fd4240cadf87c2da05cf03df/)
15. **Microsoft Copilot for Excel: AI-Driven Financial & Data Analysis** *(Microsoft, 2025)* - [Verify](https://www.linkedin.com/learning/certificates/6eb1fcace3c7d3ce71d7ef79cc135f4b59ad6d39836dad9c6ea7f7c84f7eb46a/)
16. **Microsoft 365 Copilot: Automated Executive Communications** *(Microsoft, 2025)* - [Verify](https://www.linkedin.com/learning/certificates/5c3d9a64020f2010b3d29c2411f5649df2e0d50b3e15fce2c08b89916baae3c7/)
17. **Prompt Engineering for Enterprise Generative AI** *(LinkedIn Learning, 2024)* - [Verify](https://www.linkedin.com/learning/certificates/25f6b66ff493a0b8ce3692f94c368781b51ad7732cb8732010c82fe1d8e33f27/)
18. **AI Business Productivity & Executive Workday Transformation** *(LinkedIn Learning, 2024)* - [Verify](https://www.linkedin.com/learning/certificates/2ced54c7951d1d8b4feb23b1b560f71bfe4a4abded02862f0fd3c4c4bf59fb71/)
19. **Generative AI Content Systems, IP Compliance & Ethics** *(LinkedIn Learning, 2024)* - [Verify](https://www.linkedin.com/learning/certificates/8246da17d5a064affc162c554c63271e4e617bea6053d051f76bffa06a60c040/)

### Cloud, Data Science & Cybersecurity (6)
20. **Microsoft Azure Fundamentals: Cloud Concepts & Service Models** *(Microsoft, 2023)*
21. **Microsoft Azure Core Architectural Components** *(Microsoft, 2023)*
22. **Microsoft 365 Enterprise Administration & Tenant Migration** *(Microsoft Practice, 2024)*
23. **Microsoft Cloud Cybersecurity & Hardened Migration** *(Microsoft Practice, 2024)*
24. **UK Applied Data Science & AI (4-Level Skills Bootcamp)** *(HyperionDev / CoGrammar UK, 2024-2025)*
25. **Microsoft Power BI & AI-Augmented Executive Analytics** *(Microsoft Power BI Practice, 2025)*

### Compliance, Financial Crime, RegTech & Executive Governance (4)
26. **International Sanctions, OFAC & LLM Export Controls Compliance** *(ACSS - Certified Sanctions Specialists, 2024)*
27. **Financial Crime Risk Assessment, AML & Fraud Prevention** *(AMLP Forum, London UK, 2024)*
28. **UK RegTech & Enterprise Scale-Up Acceleration** *(Barclays Eagle Labs & LawtechUK, 2024)*
29. **Information Systems, Operational Excellence & Executive Value Governance** *(INSEAD / SDA Bocconi, 2020)*

---

## Connect

- **Web:** [https://indi.vision](https://indi.vision)
- **Email:** [sales@indi.vision](mailto:sales@indi.vision) | [info@indi.vision](mailto:info@indi.vision)
- **Offices:** Kyiv (Ukraine) | Cambridge (UK) | Plovdiv (Bulgaria)
