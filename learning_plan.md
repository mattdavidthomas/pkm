# Personalized Learning Plan: From Pro-Code Power Platform Builder to Cloud, Security & Agentic AI Architect

*(Tailored December 2026 based on a read-only assessment of `~/src/custos` — covering current Microsoft Learn, MongoDB, and PostgreSQL paths. Note: "MonoDB" is addressed as **MongoDB**.)*

---

## 1. Baseline Assessment (What `~/src/custos` Shows You Already Know)

Based on your `SPGS WebTools` / `custos` codebase, you are **not a beginner**—you are already operating at a **mid-to-senior pro-code Power Platform & Full-Stack .NET/TypeScript engineer** level:

* **Pro-Code Power Platform & Dataverse (Strong):** 26+ C# Dataverse plug-ins (`XrmHelpers`, pre-images, `ExecuteMultipleRequest`, Business Process Flows, custom sync pipelines), multiple TypeScript/React **PCF controls** (`markdown-hint`, `profile-card`, `scorm-wrapper`, `wrapped-concern`, `wrapped-incident`), Canvas/PowerFx apps, and Dataverse CLI/PowerShell automation.
* **Azure & Modern .NET Backend (Solid Intermediate):** Isolated-worker **.NET 10 Azure Functions v4** (`CoreIntegrationService`, `UserIntegrationService`) using `Azure.Identity` (`ManagedIdentityCredential` / `AzureCliCredential`), `Azure.Security.KeyVault.Secrets`, OpenTelemetry + Azure Monitor/App Insights, OpenAPI/Swagger, and Azurite local storage emulation.
* **Modern Frontend Architecture (Solid):** `pnpm` + `Turborepo` monorepo with React 18, TypeScript 5.9, Vite, Fluent UI, and cleanly separated shared packages (`api`, `domain`, `fluent`, `ui`, `utils`).
* **Architectural Thinking (Emerging Architect):** Clear separation of concerns in `documentation/review/` and a clean-sheet rebuild blueprint (`knowledge/birds eye/architecture.md` & `rebuild.md`) targeting ASP.NET Core, **PostgreSQL**, Entra ID, Azure App Service, **Bicep**, and Application Insights.

### Key Gaps to Close for Architect & Senior AI/Security Roles
1. **Formalize Cloud & IaC Breadth:** Move from manual `.sh`/`.ps1` publish scripts and App Service/Functions code into **Bicep/Terraform**, Hub-Spoke VNet/Private Link networking, and multi-region HA/DR (`AZ-104` → `AZ-305`).
2. **Production Security Hardening:** Your `PLUGIN_REVIEW.md` and `UserIntegrationService/Program.cs` (e.g., commented-out `JwtBearer` auth, PII in traces, mutable plugin state) point to high-value growth in **Zero Trust**, active JWT/OBO validation, Defender for Cloud, Microsoft Sentinel, and **AI/LLM security** (`SC-500` → `SC-100`).
3. **Polyglot Databases Beyond Dataverse:** Your rebuild notes target **PostgreSQL**, and you also want **MongoDB**. Building production fluency in relational optimization, Row-Level Security (RLS), `pgvector`, document modeling, and Atlas Vector Search will round out your data architecture credentials.
4. **AI & Agentic Engineering:** No Copilot Studio, Microsoft Foundry, MCP, or multi-agent orchestration is present in `custos` yet—this is your highest-leverage net-new skill block (`AI-103`, `AB-400`, `AB-100`).
5. **Automated Testing & CI/CD:** Moving from commented-out plugin execution tests and solution file drift (`plugins.slnx`) to automated unit/integration tests and GitHub Actions/Azure DevOps ALM pipelines.

---

> [!IMPORTANT]
> **Critical 2026 Microsoft Learn Update (Skip Legacy & `-900` Exams)**
> - **Skip all `-900` fundamentals exams** (`AZ-900`, `PL-900`, `SC-900`) and skip `AB-410` (functional/no-code Power Platform)—your codebase is well past that tier.
> - **Do not study retired exam codes:**
>   - `PL-600` (retired June 30, 2026) → Succeeded by **`AB-100`** (*Agentic AI Business Solutions Architect Expert*)
>   - `PL-400` (retired Oct 30, 2026) → Replaced by **`AB-400`** (*Extending Power Platform Solutions with Code and AI*)
>   - `AI-102` (retired June 30, 2026) → Replaced by **`AI-103`** (*Azure AI Apps and Agents Developer Associate*)
>   - `AZ-500` (retired Aug 31, 2026) → Replaced by **`SC-500`** (*Cloud and AI Security Engineer Associate*)

---

## 2. Accelerated 6–8 Month Roadmap (Tailored to Your Baseline)

Because you already write C#/.NET 10, TypeScript/React, Dataverse plug-ins, and Azure Functions, you can compress fundamentals and move straight to **Associate → Expert** tracks:

```mermaid
flowchart LR
    P1["Months 1–2: Fast-Track Azure & Security<br/>(AZ-104 + SC-500)"] --> P2["Months 3–4: Azure Architect & Polyglot Data<br/>(AZ-305 + PostgreSQL + MongoDB)"]
    P2 --> P3["Months 5–6: Agentic AI & Power Platform<br/>(AB-400 + AI-103)"]
    P3 --> P4["Months 7–8: Expert Architect Capstones<br/>(AB-100 + Choose SC-100 or AI-500)"]
```

---

### Phase 1: Azure Infrastructure & Cloud/AI Security Hardening (Months 1–2)

**Why first:** You already know `Azure.Identity`, Key Vault, and Functions; formalizing Azure networking, compute, and Zero Trust controls immediately closes the biggest infrastructure/security gaps seen in `custos`.

* **Target Certifications:**
  1. **`AZ-104`** — *Microsoft Certified: Azure Administrator Associate* (focus mainly on VNet peering/NSGs/Private Endpoints, Azure Load Balancer/App Gateway, Containers/AKS, Storage redundancy, and Backup—skim basics you already use).
  2. **`SC-500`** — *Microsoft Certified: Cloud and AI Security Engineer Associate* (*Implementing End-to-End Security Controls for Cloud and AI Workloads*).
* **Hands-On Skills to Build (Using `custos` Patterns):**
  * Enable and enforce `JwtBearer` Entra ID authentication + role/scope policies in an isolated .NET Azure Function (closing the commented-out auth gap in `UserIntegrationService`).
  * Deploy **Bicep** templates (matching your `architecture.md` goal) for Private Endpoints, Key Vault secretless access via Managed Identity, and Microsoft Defender for Cloud + Microsoft Sentinel log analytics.
  * Practice **OWASP Top 10 for LLMs & Agentic Apps** and PII-safe OpenTelemetry logging (redacting sensitive Dataverse/user fields before shipping to Application Insights).

---

### Phase 2: Azure Solutions Architect & Polyglot Data (Months 3–4)

**Why now:** Pairs your `AZ-104` prerequisite with `AZ-305` while building the **PostgreSQL** and **MongoDB** skills needed for your `custos` rebuild (`knowledge/birds eye/rebuild.md`) and AI RAG/agent memory layers.

* **Target Certifications:**
  1. **`AZ-305`** → Earns **Microsoft Certified: Azure Solutions Architect Expert** (focus on Well-Architected Framework, Landing Zones, RTO/RPO, relational vs. NoSQL selection, and integration patterns).
  2. **MongoDB Certified Developer Associate** (~$150 USD via MongoDB University — free training).
  3. **PostgreSQL Milestone:** Microsoft Learn **`AI-3019`** (*Build AI Apps with Azure Database for PostgreSQL*) + optional **EDB PostgreSQL Associate** credential.
* **Hands-On Skills to Build:**
  * **PostgreSQL (for your `custos` v2 domain model):** Translate Dataverse tables (`Incident`, `Concern`, `Person`, `Task`, `Risk`, `Audit` from `rebuild.md`) into normalized PostgreSQL schemas on **Azure Database for PostgreSQL Flexible Server**. Implement **Row-Level Security (RLS)** for multi-school/tenant isolation, B-tree/GIN indexes, `EXPLAIN ANALYZE` query tuning, and **`pgvector` + HNSW/DiskANN** indexing for policy/compliance document search.
  * **MongoDB:** Master document modeling (embedding vs. referencing), Aggregation Framework, compound/TTL indexes, ACID transactions, and **MongoDB Atlas Vector Search** (or **Azure Cosmos DB for MongoDB vCore**).
* **CV-Ready Project (Phase 2):**
  * **Zero-Trust `custos` v2 Core API (Bicep + .NET 9/10 + PostgreSQL + MongoDB):** Build a multi-tenant Incidents & Compliance API where structured case/risk tables + policy embeddings live in **PostgreSQL (`pgvector` + RLS)**, while immutable audit trails, dynamic form payloads, and workflow snapshots live in **MongoDB**, deployed via Bicep behind Private Link.

---

### Phase 3: Pro-Code Power Platform & Agentic AI Engineering (Months 5–6)

**Why now:** `AB-400` will feel like a natural formalization of your C# plugins + PCF + Azure Functions experience, letting you focus your energy on **Copilot Studio**, **Microsoft Foundry**, and **agentic patterns (`AI-103`)**.

* **Target Certifications:**
  1. **`AB-400`** — *Microsoft Certified: Power Platform Developer Associate* (*Extending Microsoft Power Platform Solutions with Code and AI*).
  2. **`AI-103`** — *Microsoft Certified: Azure AI Apps and Agents Developer Associate* (*Developing AI Apps and Agents on Azure*).
* **Hands-On Skills to Build:**
  * **Power Platform Engineering (`AB-400`):** Formalize automated unit/plugin-context testing (e.g., FakeXrmEasy) and GitHub Actions/Azure DevOps ALM pipelines for Dataverse solutions, PCF controls, and custom connectors.
  * **Agentic Development (`AI-103`):**
    * Build agents in **Microsoft Foundry** (Python or C# `.NET` / Microsoft Agent Framework / Semantic Kernel) with structured tool calling, hybrid RAG, and automated evaluation/tracing.
    * Build a **Model Context Protocol (MCP)** server wrapping your PostgreSQL (`pgvector`) + MongoDB + Dataverse APIs so **Copilot Studio** and custom agents share governed tools.
    * Enforce **On-Behalf-Of (OBO)** Entra ID user context so an agent querying safety incidents or compliance policies respects the user's exact Dataverse/PostgreSQL permissions.
* **CV-Ready Project (Phase 3):**
  * **Agentic Compliance & Incident Triage Copilot:** Connect a **Copilot Studio** agent (and/or React Fluent UI chat panel in your `myadmin` monorepo) via **MCP / custom connector** to an **Azure AI Foundry** orchestrator that drafts incident risk summaries, searches school compliance policies in **PostgreSQL (`pgvector`)**, and logs every tool invocation and human-in-the-loop approval in **MongoDB**.

---

### Phase 4: Expert Architect Capstones (Months 7–8)

**Goal:** Stack Microsoft's highest architectural badges on top of your proven production codebase.

1. **Primary Capstone — `AB-100`:**
   * **Microsoft Certified: Agentic AI Business Solutions Architect Expert** (uses `AB-400` as your qualifying Associate prerequisite).
   * Bridges Power Platform, Copilot Studio, Microsoft Foundry, Dataverse governance/CoE, integration trade-offs, and enterprise ROI.
2. **Choose Your Secondary Expert Capstone:**
   * **Path A — `SC-100` (Cybersecurity Architect Expert):** Uses your `SC-500` prerequisite. Best if you want **Enterprise / Security-First Solutions Architect** roles (especially relevant in education, safeguarding, and regulated sectors like your `custos` domain).
   * **Path B — `AI-500` (Multi-Agent AI Solutions Expert):** Uses your `AI-103` prerequisite. Best if you want **Principal AI / Agentic Systems Architect** roles.

---

## 3. CV Positioning Upgrade (Before vs. After)

Once you pair your real `custos` engineering experience with these certifications, your CV moves from *"Power Platform / .NET Developer"* to **Solutions Architect**:

* **Headline:**
  `Solutions Architect — Azure (AZ-305) • Agentic AI & Power Platform (AB-100) • Cloud & AI Security (SC-500) • .NET / React / PostgreSQL / MongoDB`
* **Key Proof Points to Highlight:**
  * *"Architected and delivered layered Power Platform and Azure solutions (26+ Dataverse C# plug-ins, React/TypeScript PCF controls, Turborepo monorepo, and .NET 10 isolated Azure Functions with OpenTelemetry and Managed Identity)."*
  * *"Designed Zero-Trust cloud and AI architectures using Bicep IaC, Entra ID JWT/OBO authorization, Private Link networking, Defender for Cloud, and Microsoft Sentinel."*
  * *"Built agentic AI workflows in Microsoft Foundry and Copilot Studio using Model Context Protocol (MCP), backed by PostgreSQL (`pgvector`, Row-Level Security) for semantic policy retrieval and MongoDB for durable agent state and audit trails."*

---

## 4. Prioritized Checklist

| Priority | Exam / Milestone | Estimated Effort | Why It Fits You |
| :---: | :--- | :--- | :--- |
| 1 | **`AZ-104`** (Azure Admin Assoc.) | 3–4 weeks | Fast-track using existing Azure knowledge; unlocks `AZ-305` |
| 2 | **`SC-500`** (Cloud & AI Security Assoc.) | 4–5 weeks | Directly addresses auth/logging/Zero Trust gaps + AI security |
| 3 | **`AZ-305`** (Azure Solutions Architect Expert) | 4–5 weeks | Core Architect badge; aligns with your `rebuild.md` + Bicep goals |
| 4 | **MongoDB Dev Assoc. + PostgreSQL (`AI-3019`)** | 4–5 weeks | Fills your polyglot SQL + NoSQL + vector DB gap |
| 5 | **`AB-400`** (Power Platform Dev Assoc.) | 3–4 weeks | Validates your existing C#/PCF/Dataverse work + Code/AI extensions |
| 6 | **`AI-103`** (Azure AI Apps & Agents Dev Assoc.) | 4–5 weeks | Core Agentic AI, Foundry, RAG & MCP engineering |
| 7 | **`AB-100`** (Agentic AI Business Sol. Architect Expert) | 4 weeks | Modern Power Platform + Agentic Solution Architect capstone |
| 8 | **`SC-100`** *or* **`AI-500`** *(Optional Capstone)* | 4 weeks | Differentiator for Security Architect or Multi-Agent AI Architect |
