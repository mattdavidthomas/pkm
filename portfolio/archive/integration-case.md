# Title
Synergetic Information System Integration
# Executive Summary

I designed and developed an integration layer that connects Synergetic, the school's Student Information System (SIS), with Microsoft Dataverse and other applications within the wider platform. The solution provides:
- Synchronisation of student and staff identity and profile records
- Synchronisation of staff job positions and assignments
- Change detection that avoids unnecessary updates using BDKR hashing
- Operational reporting hierarchies derived from position data
- Authenticated APIs for consuming staff, student, assignment and hierarchy information
- Synchronisation events and audit/error records in Dataverse

The integration was built to replace fragmented information handling with a governed, reusable domain model. It uses shared schemas and mapping services across Dataverse plugins, Azure Functions and application-facing APIs so that the SIS remains the source of truth without exposing source-system complexity to end-user applications.
# The Problem
Compliance and reporting applications require consistent, current information about people and organisational structure, but that information was historically spread across the SIS, Microsoft Entra ID, Dataverse and application-specific records. The main challenges were:
- Inconsistent representation of students and staff across different applications
- A reporting hierarchy that could not be reliably inferred from SIS data alone
- Staff roles that can change independently of a person's identity
- Repeated synchronisation work that could overwrite or unnecessarily update records
- Need to connect a source-system person or position to the correct Microsoft 365, Dataverse and application identity
- A requirement to expose organisational relationships to internal applications without duplicating hierarchy logic in each front end
# My Role
I owned the integration from source-system analysis through Dataverse implementation and API design, development and implementation. My responsibilities included:
- Mapping Synergetic staff, student and job-position data to Dataverse domain models
- Designing entity relationships
- Implementing change-detection and snapshot-hash services
- Developing Dataverse plugins and sync-event workflows
- Building reusable mappers, factories, queries and lookup resolvers
- Materialising and querying reporting hierarchies
- Designing and implementing authenticated Azure Functions APIs
- Defining application-facing contracts for staff, student and hierarchy data
- Documenting architecture, domain boundaries and known implementation gaps
# Solution Architecture

```mermaid

flowchart LR

    Synergetic["Synergetic SQL source views"]

    Mirror["Synergetic mirror tables in Dataverse"]

    Plugins["Dataverse change-detection plugins"]

    Pipeline["Shared sync pipeline / mappings"]

    Canonical["Core Students / Core Staff / Job Positions / Assignments"]

    Hierarchy["Reference and Operational Hierarchy Maps"]

    Functions["User and Core Integration Azure Functions"]

    Apps["My Admin, React applications and PCF controls"]

  

    Synergetic --> Mirror

    Mirror --> Plugins --> Pipeline

    Pipeline --> Canonical

    Canonical --> Hierarchy

    Canonical --> Functions

    Hierarchy --> Functions

    Functions --> Apps

```

The implementation is split across four repository areas:
1. **Dataverse plugins** detect source changes and process sync events.
2. **Shared XRM libraries** provide schemas, DTOs, mappers, factories, queries and hashing.
3. **Azure Functions** expose authenticated read/write integration APIs.
4. **Application packages** consume typed models and hierarchy metadata.
# Key Integration Domains

## Student Synchronisation
SIS student records are mirrored into a Core Student domain record. Change-detection plugins run the shared inbound synchronisation pipeline for updated source entities, while snapshot and mapper services translate source attributes into canonical fields.

The integration model is designed to preserve stable identity information, including source-system IDs and Azure/Dataverse identity links where available, rather than treating names or directory values as record keys.
## Staff Synchronisation

The staff integration maps Synergetic staff records to Core Staff Members. The domain includes:
- Person and school identifier fields
- Name and contact information
- Campus, department and staff category
- Employment start and leaving dates
- Active and status fields
- Source-of-truth and Azure object IDs
- Dataverse user and directory-resolution information

The change detection plugins use a pre-image and shared pipeline to determine whether the source record has changed. A sync-event path retrieves the source record, maps it through the staff pipeline and upserts the canonical Dataverse record.
## Job Position and Assignment Synchronisation
Synergetic job-position records are synchronised into Core Job Positions and staff-specific Core Job Assignments. Assignment identity uses the staff-job-position sequence and source-of-truth identifier before falling back to Dataverse lookup resolution.

The assignment model carries:
- Staff member lookup
- Core job-position lookup
- Staff-job-position sequence
- Active state
- Plaintext and encoded snapshot hashes
## Reporting Hierarchy
The reporting hierarchy is represented in two layers:

```mermaid

flowchart LR

    Position["Core Job Position"]

    Reference["Reference Hierarchy Map"]

    Assignment["Core Job Assignment"]

    Operational["Operational Hierarchy Map"]

    API["Hierarchy metadata API"]

  

    Position --> Reference

    Reference -->|"materialises by position/campus"| Operational

    Assignment --> Operational

    Operational --> API

```

- **Reference Hierarchy Maps** are reusable position-level rules.
- **Operational Hierarchy Maps** connect actual staff assignments.
- Rules can depend on campus.
- Materialised edges carry the link type and approval index.

The hierarchy API exposes `ReportsTo` and `DirectReports` metadata for an individual staff member. The API is consumed by internal applications instead of requiring each application to join and interpret map tables.
# Technical Design

## Change Detection and Hashing
A shared hash service generates a plaintext value by joining properties marked with `HashAttribute`, then creates an encoded hash using the project's BKDR implementation.

The generic hash detection service:
1. Generates old and new hashes.
2. Identifies properties marked for hash or key comparison.
3. Compares old and new values.
4. Returns a `DeltaComparison` containing changed properties and plaintext/encoded hashes.
5. Supports forced synchronisation through a force-plugin value.

For assignments, `JobSnapshotHashService` creates a job-specific plaintext snapshot containing key record information.

The assignment plugin checks tracked fields and compares the encoded snapshot hash with the pre-image value. If a hash has not changed, the plugin exits early and avoids an unnecessary synchronisation.

```mermaid

sequenceDiagram

    participant Source as Synergetic mirror table

    participant Plugin as Change-detection plugin

    participant Snapshot as Hash / snapshot service

    participant Event as Sync event

    participant Target as Canonical Dataverse record

  

    Source->>Plugin: Update/create event

    Plugin->>Plugin: Read target and pre-image

    Plugin->>Plugin: Check tracked fields / force-sync flag

    Plugin->>Snapshot: Build old/new snapshot

    Snapshot-->>Plugin: Plaintext and encoded hashes

    alt Hash changed

        Plugin->>Event: Create sync event

        Event->>Target: Map source and upsert canonical record

    else No relevant change

        Plugin-->>Source: Exit without sync

    end

```
## Data Sources

Power Query dataflows mirror SIS SQL views into Dataverse-style source tables. For example, the staff community dataflow:
- Queries the production SQL table
- Joins relevant views
- Selects key identity and user metadata fields
- Builds a pipe-delimited plaintext hash
- Adds an encoded character-based value

This mirrors the source records and gives the integration layer a stable, queryable change boundary.
## Sync Event Processing
The plugin architecture separates change detection from change materialisation:
- Change-detection plugins protect against recursion and compare source state.
- Sync-event records carry target, source and event identifiers.
- Sync-event plugins resolve source records and canonical lookups.
- Shared factories create or update target records.
- Hierarchy services reconcile operational reporting relationships.
- Fault paths record an error on the sync event where possible.
## API Surface
The `UserIntegrationService` exposes staff, student and job-assignment data and hierarchy metadata through authenticated Azure Functions. Its Dataverse repositories apply lookup joins and return typed models for application use.

The hierarchy read API provides:
- Active job assignments for a staff member
- `ReportsTo` hierarchy metadata
- `DirectReports` hierarchy metadata
- Map ID, link type and approval index
# Integration Challenges

## Staff Roles Versus Staff Identity
A staff member is not the same as a job assignment, and a job assignment is not the same as a job position. The solution separates identity from job position and assignment records, preventing position changes from overwriting person data. Additionally, this allows for a 1:N association between a staff member and job assignments.
## Incomplete or Ambiguous Hierarchy Data
The SIS supplies a source `ReportsTo` value, but this was not standardised across all positions of the same type. The implementation uses reference maps and campus-aware position rules to materialise assignment-level relationships instead of trusting a text value as the final hierarchy.
## Avoiding Synchronisation Loops
Plugins contain recursion-depth checks and sync-event/state boundaries. Change-detection plugins only continue when a relevant field or force-sync marker is present, and encoded hashes prevent repeated processing of unchanged snapshots.
## Maintaining Stable Contracts
Student, staff and assignment information crosses Dataverse entities, shared .NET DTOs, Azure Functions and TypeScript models. The project centralises schema/field metadata and typed contracts to reduce the risk of inconsistent mappings between layers.
# Governance and Reliability
The integration includes several operational controls:
- Sync-event records for traceability
- Error marking for handled plugin faults
- Logged plaintext and encoded hashes
- Pre-image based change detection
- Recursion protection
- Source-of-truth and fallback identity matching
- Active-state checks before hierarchy materialisation
- Shared field, entity and source-system constants
# Outcomes
The integration provides a reusable foundation for people and organisational data across the platform. It has moved reporting-hierarchy, staff and student identity work out of individual applications and into governed integration services.

The most important outcomes are:
- One canonical Dataverse representation for source-system people and positions
- Source-aware change detection that reduces unnecessary updates
- Typed APIs for application consumption
- Campus-aware, assignment-level reporting relationships
- Shared mapping and hashing logic across plugin and API layers
- A technical basis for future automation, approval routing and directory reconciliation
## Lessons Learned
- Identity and position must be modelled separately.
- Hashing is useful, but business-key and field-level delta rules are also necessary.
- Recursion protection and sync-event boundaries are essential in Dataverse automation.
- Shared schemas prevent field-name drift across plugins and functions.
- Hierarchy logic belongs in an integration domain, not in individual applications.
- Integration code requires end-to-end tests that cover source mappings, Dataverse writes and API contracts.