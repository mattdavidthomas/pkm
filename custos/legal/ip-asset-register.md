## SCHEDULE 1 — INTELLECTUAL PROPERTY REGISTER

### 1. Purpose and Construction
This Schedule identifies and categorises the intellectual property assets associated with the **SPGS WebTools** platform and related repositories as at the date of this Variation/Deed, distinguishing between:
* **School Intellectual Property** (assigned to and owned outright by St Paul's Grammar School);
* **Excluded / Background Intellectual Property** (retained by Matthew Thomas free of any claim, assignment, or revocable licence by the School); and
* **Third-Party Intellectual Property** (governed by applicable open-source or vendor licences).

---

### 2. Intellectual Property Register

| Item | Asset / Module Name | Repository Path / Scope | Classification | Owner | Permitted Use & Encumbrances |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1** | **Dataverse Standard Solution & Schemas** | `dataverse/standard/*` (including `foundation`, `userManagement`, `manageCompliance`, `approvalService`, `documentManagement`, `manageFinance`, `manageHR`, `manageProcurement`, `notificationService`, `processManagement`, `globalAutomation`, `globalSecurity`) | **School IP** | St Paul's Grammar School | Owned exclusively by the School. Contains School operational data models and Confidential Information. Matthew Thomas retains no rights to export, copy, or reuse these schemas. |
| **1.2** | **Dataverse Plug-ins & Process Automation** | `plugins/*` and Power Platform Flows deployed in the School's tenant | **School IP** | St Paul's Grammar School | Owned exclusively by the School for internal operational and administrative use. |
| **1.3** | **School Azure Functions & Integration APIs** | `functions/CoreIntegrationService`, `functions/UserIntegrationService`, and School-specific service orchestration/mappers | **School IP** | St Paul's Grammar School | Owned exclusively by the School. |
| **1.4** | **School-Specific .NET Domain Mappers & Constants** | School-specific entity constants, DTOs, Synergetic sync logic, and business rules within `XrmHelpers` | **School IP** | St Paul's Grammar School | Owned exclusively by the School. |
| **2.1** | **TypeScript / React Web Monorepo** | `apps/myadmin`, `apps/demos/react-controls-demo`, and associated build/workspace configurations | **Excluded / Background IP** | Matthew Thomas | Formally declined/rejected by the School and developed outside contracted administrative duties. Retained exclusively by Matthew Thomas, subject to stripping all School branding, tenant identifiers, and School Confidential Information prior to external use. |
| **2.2** | **Power Apps PCF Controls** | `pcf/forms/safety-incident-form` and custom TypeScript/React form controls | **Excluded / Background IP** | Matthew Thomas | Formally declined/rejected by the School. Retained exclusively by Matthew Thomas, subject to removing School-specific field mappings and Confidential Information. |
| **2.3** | **Shared TypeScript / UI Packages** | `libraries/*` (`@spgswebtools-apps/ui`, `@spgswebtools-apps/api`, `@spgswebtools-apps/fluent`, `@spgswebtools-apps/utils`, and generic validation/domain helpers) | **Excluded / Background IP** | Matthew Thomas | Formally declined/rejected by the School. Retained exclusively by Matthew Thomas, subject to renaming package namespaces (`@spgswebtools-apps/*`) and removing School-specific enums/constants. |
| **2.4** | **Generic .NET Infrastructure & Utility Helpers** | Domain-agnostic utilities within `FunctionHelpers` and `XrmHelpers` (including generic JWT/Auth wrappers, Key Vault secret resolution helpers, generic query builders, and BDKR change-detection hashing utilities) | **Shared / Background IP** | Matthew Thomas | Matthew Thomas grants the School a **worldwide, perpetual, irrevocable, non-exclusive, royalty-free licence** to use, reproduce, modify, and maintain these utilities solely to operate and maintain Items 1.1–1.4. Matthew Thomas retains full ownership and commercial rights over the underlying generic code. |
| **3.1** | **Open-Source & Third-Party Dependencies** | Third-party npm packages, NuGet libraries, Fluent UI, React, and Microsoft .NET/Power Platform SDKs referenced in manifest files | **Third-Party IP** | Respective Third-Party Licensors | Subject to each package's respective open-source or commercial licence terms (e.g., MIT, Apache 2.0). |

---

### 3. General Skills, Clean-Room Developments, and Handover Obligations

1. **General Skills & Know-How:** Nothing in this Schedule or the Employment Contract restricts Matthew Thomas from using general programming skills, architectural concepts, design patterns, or industry knowledge acquired during employment for commercial or non-commercial purposes.
2. **Independent Future Works:** Any software, frameworks, or applications developed independently by Matthew Thomas after the termination of employment without copying School IP (Items 1.1–1.4) or using School Confidential Information are owned solely by Matthew Thomas and are not subject to any licence, approval, or revocation right of the School.
3. **Purge & De-identification:** On or before the final day of employment, Matthew Thomas must transfer administrative control of all School repositories and cloud environments to the School and permanently erase all copies of School IP (Items 1.1–1.4) and School Confidential Information from personal devices and accounts.