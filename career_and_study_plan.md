# Integrated Career & Study Plan: Software Development, Business Analysis & School Wellbeing

*(Prepared December 2026 — integrates your `~/src/custos` engineering baseline, your `~/src/personal/pkm/personal/Future Study.md` psychology notes, and the technical certification roadmap in `learning_plan.md`.)*

---

## 1. Your Career Sweet Spot (The 3-Pillar Intersection)

Combining **Software Development**, **Business Analysis**, and **School/Education Wellbeing** positions you in a rare, high-impact niche—especially in Australia's K–12 independent/public school networks and EdTech sector, where safeguarding, compliance, and student mental health systems are heavily under-tooled:

```mermaid
flowchart TB
    SW["Software Development & CS<br/>(.NET, React/TS, PostgreSQL, MongoDB, Azure, AI)"] --> CORE["Target Roles:<br/>• EdTech / Wellbeing Systems Developer<br/>• Education / Safeguarding Business Analyst<br/>• School Digital Wellbeing & Systems Architect<br/>• (Long-term) School Psychologist / Clinical EdTech"]
    BA["Business Analysis & Data<br/>(IIBA BABOK, Process Mapping, Power BI, Governance)"] --> CORE
    WB["Psychology & School Wellbeing<br/>(GradDipPsych, YMHFA, Student Wellbeing Framework)"] --> CORE
```

### Target Roles Along the Journey
1. **Immediate (2026–2027):** *Education Systems Business Analyst* • *Power Platform / Full-Stack Developer (Education/Gov)* • *Application Support / Solutions Analyst (Schools & Wellbeing)*
2. **Mid-Term (2027–2028, during GradDipPsych):** *EdTech Product / Business Analyst* • *Wellbeing & Safeguarding Solutions Architect* (building systems like `custos` / `SPGS WebTools`)
3. **Long-Term Optional Fork (2029+):**
   - **Tech/Leadership Fork:** *Principal EdTech / Wellbeing Solutions Architect* (stop formal uni after GradDipPsych Level 1; leverage Psychology degree + Architect certs).
   - **Clinical/Registered Fork:** *Registered / School Psychologist* or *Clinical Digital-Wellbeing Lead* (continue to 4th-year Honours/GradDipPsych Advanced + Master of Psychological Practice / 5+1).

---

## 2. How the Four Tracks Fit Together

| Pillar | Academic / Industry Credential | Purpose on Your CV |
| :--- | :--- | :--- |
| **1. Psychology & Wellbeing** | • **Youth Mental Health First Aid (YMHFA)** (MHFA Australia)<br>• **Australian Student Wellbeing Framework** literacy<br>• **APAC Level 1 Psychology** (e.g., CSU *Graduate Diploma of Psychology* or CDU *BPsychSc Graduate Entry*, March 2027) | Proves trauma-informed, evidence-based literacy in adolescent wellbeing, safeguarding boundaries, research methods, and statistics—plus keeps the PsyBA registration door open. |
| **2. Business Analysis** | • **IIBA ECBA** *(or **CCBA** if prior `custos` BA hours meet 3,750 hrs)*<br>• **Microsoft `PL-300`** *(Power BI Data Analyst Associate)* | Formalizes stakeholder elicitation, process modeling, requirements traceability, and student/school analytics in BABOK terms recognized by NSW Gov & school systems. |
| **3. CS & Software Depth** | • **Targeted CS Core** (Algorithms/DS, System Design, Distributed Systems, Security)<br>• **PostgreSQL** (`AI-3019`, RLS, indexing, `pgvector`) + **MongoDB Certified Developer Associate** | Closes formal Computer Science theory gaps alongside your existing `.NET 10`, `React/TS`, and `Dataverse` production skills without needing a second CS bachelor's. |
| **4. Cloud, Security & AI** | • **Azure:** `AZ-104` → `AZ-305` (Solutions Architect Expert)<br>• **Security:** `SC-500` (Cloud & AI Security) → optional `SC-100`<br>• **Power Platform & AI:** `AB-400` → `AB-100` + `AI-103` | Elevates your `custos` engineering into Enterprise Solutions Architect territory, with strict security & Responsible AI guardrails essential for minor/student data. |

---

## 3. Phased Timeline (Dec 2026 – 2029+)

Because university psychology coursework requires steady reading, writing, and statistics focus, **front-load quick wellbeing/BA wins before March 2027**, then **pace industry certifications at ~1 per semester / study break**.

### Phase 0: Pre-Semester Sprint (Dec 2026 – Feb 2027)
*Maximize momentum before university starts in March 2027.*

1. **School Wellbeing Quick Wins (2–3 weeks):**
   - Complete **Youth Mental Health First Aid (YMHFA)** (blended/online or in-person via MHFA Australia — equips you to recognize adolescent mental health signs and non-diagnostic crisis response).
   - Study the **Australian Student Wellbeing Framework** (5 elements: *Leadership, Inclusion, Student Voice, Partnerships, Support*) and NSW Child Safe Standards / mandatory reporting principles so your software designs and BA artifacts speak fluent school-leadership language.
2. **Business Analysis & First Cloud Anchor (6–8 weeks):**
   - **IIBA `ECBA`** (requires 21 PD hours, 50-question exam, no experience gate) — *or* audit your `custos` requirements/discovery/workflow work against the **IIBA `CCBA`** criteria (3,750 BA hours across 2+ BABOK knowledge areas + 2 references).
   - **Microsoft `AZ-104`** (*Azure Administrator Associate*) — fast-track using your existing Azure Functions/Managed Identity/Key Vault experience so your `AZ-305` prerequisite is banked before uni starts.
3. **University Enrolment Prep:**
   - Finalize CSP application for **CSU Graduate Diploma of Psychology** (or **CDU Bachelor of Psychological Science Graduate Entry**) for **March 2027** intake (as tracked in `Future Study.md`).

---

### Phase 1: Psychology Foundations + CS Core & Data (Mar 2027 – Dec 2027)
*Run part-time Psychology coursework (e.g., 2 subjects/session) alongside light, high-leverage CS & database study.*

* **Psychology Coursework (University):**
  - Introductory psychology, developmental psychology, research methods & statistics (SPSS/R/JASP), and biological/cognitive foundations.
  - *Tip:* Aim for a **GPA of 5.5+** from day one—you need competitive grades if you later opt for 4th-year Honours / Master's.
* **Computer Science & Database Qualifications (Semester Breaks / Light Weekly Slot):**
  - **Structured CS Refresh:** Work through **Data Structures & Algorithms** (trees, graphs, hashing, complexity), **Relational Database Internals** (transactions, MVCC, locking, query plans), and **System Design** (caching, queues, idempotency, event-driven architecture). Useful free/low-cost structured tracks: *OSSU CS core modules* (Algorithms, Databases, Software Architecture) or *MIT/Stanford open CS courses*.
  - **PostgreSQL & MongoDB:**
    - Build the **`custos` v2** schema (`Incident`, `Concern`, `Risk`, `Compliance`, `Task`) in **Azure Database for PostgreSQL** with **Row-Level Security (RLS)** for strict role/school isolation + **`pgvector`** (`AI-3019`).
    - Earn **MongoDB Certified Developer Associate** (~$150 USD) and practice modeling immutable wellbeing audit trails and dynamic intake forms.
  - **Cert Milestone:** **`AZ-305`** (*Azure Solutions Architect Expert*) during mid-year/summer study break.

---

### Phase 2: Applied Psychology + Security, BI & Agentic AI (2028)
*Deepen psychological science (psychopathology, assessment, ethics) while completing BA analytics, child-data security, and Power Platform/AI credentials.*

* **Psychology Coursework (University):**
  - Psychopathology, psychological assessment, social/organisational psychology, and research project/capstone units to complete the **APAC Level 1 (3-year equivalent) sequence**.
* **Industry Qualifications (1 per quarter/break):**
  - **`SC-500`** (*Cloud & AI Security Engineer Associate*): Directly reinforces safeguarding compliance—Zero Trust, Entra ID Conditional Access/PIM, Defender for Cloud, Sentinel, and PII-safe AI telemetry.
  - **`PL-300`** (*Power BI Data Analyst Associate*): Bridges **Business Analysis + Psychology stats + Schools** (building ethical, de-identified cohort wellbeing & attendance/risk dashboards for school leaders without exposing individual student PII).
  - **`AB-400`** (*Power Platform Developer Associate — Code & AI*) and **`AI-103`** (*Azure AI Apps & Agents Developer Associate*): Focus on **Responsible AI & human-in-the-loop (HITL)** design for sensitive youth/education workflows (e.g., AI drafting incident summaries or surfacing policy guidance while *never* making autonomous clinical or safeguarding decisions).

---

### Phase 3: Decision Gate & Capstone (Late 2028 – 2029+)

At the end of your Graduate Diploma of Psychology, choose your primary career vector:

* **Option A — EdTech / Wellbeing Software & Solutions Architect (Recommended if Software/BA remains your core):**
  - Treat your completed **Graduate Diploma of Psychology** as your specialist domain credential (no Honours/Master's needed).
  - Complete **`AB-100`** (*Agentic AI Business Solutions Architect Expert*) + optionally **`SC-100`** (*Cybersecurity Architect Expert*).
  - Optionally add **IIBA `CBAP`** or **IIBA-AAC** (Agile Analysis) once your BA hours qualify.
* **Option B — Registered / School Psychologist + Digital Wellbeing Specialist:**
  - Apply for **APAC Level 2 (4th-year Honours / GradDipPsych Advanced)** followed by **Level 3** (**Master of Psychological Practice** or **5+1 Internship** + National Psychology Exam) for full PsyBA registration.
  - Maintain existing Microsoft certs via free annual online renewals on Microsoft Learn while studying.

---

## 4. Unifying Portfolio Project: *"Custos Wellbeing & Safeguarding Edition"*

Instead of building throwaway toy apps, evolve your `custos` architecture (`knowledge/birds eye/rebuild.md`) into a showcase project that demonstrates **all three career pillars at once**:

1. **Business Analysis Pack (BABOK-aligned):**
   - Stakeholder map (Principal, School Counsellor/Psychologist, Teacher, Student, Parent, Governance Officer).
   - Process diagrams (BPMN/Mermaid) for non-diagnostic **Concern Intake → YMHFA-aligned Triage → Confidential Escalation → Mandatory Reporting Audit**.
   - Privacy Impact Assessment (PIA) & role-based data-access matrix (why a Year Advisor sees different fields than a School Counsellor).
2. **Wellbeing & Ethics Design:**
   - Trauma-informed, low-friction intake UI (`React + TypeScript + Fluent UI`).
   - Clear non-clinical boundaries, consent flags, and alignment to the **Australian Student Wellbeing Framework** (*Support* & *Inclusion* pillars).
3. **Technical Architecture (.NET + Azure + Polyglot Data + AI):**
   - **Backend:** ASP.NET Core / Azure Functions (`.NET 9/10`) with Entra ID JWT + strict authorization policies.
   - **Data:** **PostgreSQL** (`RLS` for multi-school/counselor isolation + `pgvector` for policy/intervention lookup) + **MongoDB** (immutable audit logs & flexible assessment/incident schemas).
   - **Reporting & AI:** **Power BI** de-identified trend reporting (`PL-300`) + **AI triage/policy helper** (`AI-103` / Copilot Studio + MCP) with PII redaction, strict OBO permissions, and mandatory human sign-off.

---

## 5. Qualification Selection Notes (TAFE & GradCert vs. GradDip)

Decision rationale for skipping VET/TAFE certificates and going directly into an APAC-accredited **Graduate Diploma of Psychology** alongside industry certifications:

* **Graduate Certificate vs. Graduate Diploma of Psychology → Choose the *Graduate Diploma* directly (assuming bachelor's eligibility):**
  * A standalone **Graduate Certificate of Psychology** (4 units) is **not** APAC-accredited as a 3-year psychology sequence and does not unlock 4th-year Honours or Psychologist registration. It is only worthwhile as a bridging feeder if you don't meet direct GradDip entry criteria.
  * An **APAC-accredited Graduate Diploma of Psychology** (e.g., CSU) counts directly toward Level 1 psychology accreditation, keeps the Honours/Master's path open, and often allows an early GradCert exit if you decide to stop after 4 units.
* **Certificate III in Legal Services (`BSB30320`) → Skip:** Geared toward entry-level law firm reception/admin. School safeguarding, mandatory reporting, and data privacy are covered far more effectively via the **Australian Student Wellbeing Framework**, NSW Child Safe Standards, and **`SC-500`** / **`BABOK`** governance practices.
* **Certificate IV in Cyber Security (`22603VIC`) / Diploma of IT (Cyber Security & Advanced Networking) → Skip *(unless pivoting to junior IT/network support)*:** Your `~/src/custos` `.NET 10` / Azure Functions / Key Vault work is already past the entry-level `Cert IV` tier. **`AZ-104` + `SC-500`** yields higher software/cloud architect CV value in less time. *(Only reconsider the Diploma of IT if you specifically want structured classroom labs for foundational TCP/IP, routing/switching, and Linux.)*
* **Diploma of Counselling (`CHC51015`) → Skip *(unless seeking frontline pastoral/support work immediately)*:** Does not count toward APAC Psychologist registration. For **software + BA + wellbeing systems**, **Youth Mental Health First Aid (YMHFA)** + **GradDipPsych** gives stronger credibility in far less time. *(Only consider it if you want a School Wellbeing/Pastoral Care Officer role while studying.)*

---

## 6. Immediate Next 4 Actions (This Month)

1. **Book / schedule YMHFA** (Youth Mental Health First Aid) for early 2027 or before term starts.
2. **Verify your BA hours** against IIBA `ECBA` vs. `CCBA` eligibility (and start logging your `custos` stakeholder/requirements hours formally).
3. **Finalise your March 2027 Psychology application** (CSU GradDipPsych / CDU BPsychSc) and check exact CSP closing dates.
4. **Start `AZ-104` prep on Microsoft Learn** so your first Azure milestone is out of the way before university semester 1 begins.
