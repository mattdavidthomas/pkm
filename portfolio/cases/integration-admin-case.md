# Title

Student and Staff Information Integration

# Executive Summary

I designed and developed an integration capability that connects the organisation's student and staff information system with Microsoft-based business applications. The solution provides governed synchronisation of people, organisational positions and assignments across operational systems.

The integration addresses:

- Identity and profile consistency
- Staff position and assignment changes
- Change-aware data processing
- Reporting and approval relationships
- Authenticated application access to organisational information
- Traceability and recovery of synchronisation events

# The Problem

Different applications required consistent information about students, staff and organisational structure, while source-system information was not always structured for direct use. Key challenges included:

- Different representations of the same person across systems
- Changes to roles occurring independently of personal identity
- Reporting relationships that were inconsistent or incomplete
- Unnecessary updates caused by repeated synchronisation
- Need to protect source-system complexity from application consumers
- Difficulty maintaining consistent organisational data across workflows

# My Role

I owned the integration from source-system analysis through implementation and application consumption. My responsibilities included:

- Mapping source information to governed business records
- Designing identity, position and assignment relationships
- Implementing change-aware synchronisation
- Developing reusable integration components
- Building authenticated API interfaces
- Connecting organisational hierarchy data to applications
- Documenting operational boundaries and known gaps

# Solution Architecture

The solution used a layered architecture:

```mermaid
flowchart LR
    Source["Authoritative source systems"]
    Boundary["Source integration boundary"]
    Detect["Change detection and mapping"]
    Shared["Shared domain schemas"]
    Canonical["Canonical people, position and assignment records"]
    Hierarchy["Organisational hierarchy"]
    Events["Synchronisation events and audit records"]
    APIs["Authenticated integration APIs"]
    Apps["Applications and reporting experiences"]

    Source --> Boundary
    Boundary --> Detect
    Detect --> Shared
    Shared --> Canonical
    Canonical --> Hierarchy
    Detect --> Events
    Canonical --> APIs
    Hierarchy --> APIs
    Events --> APIs
    APIs --> Apps
```

- A source-system integration boundary
- Reusable domain models and schemas
- Change-detection and mapping components
- Canonical operational records
- Authenticated integration APIs
- Application-facing data contracts

This separation allowed source-system fields to change without forcing each application to understand source-system structure.

# Key Integration Domains

## Student Information

Student records were synchronised into canonical operational records that supported stable identity matching and application-specific information. The integration focused on preserving authoritative identifiers rather than using names or changeable directory values as keys.

## Staff Information

Staff profiles were synchronised independently from roles and positions. This prevented position changes from overwriting personal identity data and supported consistent staff, directory and application relationships.

## Positions and Assignments

Positions and staff assignments were modelled separately because a person can hold multiple assignments and roles. The integration preserved source context while creating canonical records for operational and reporting use.

## Organisational Hierarchies

Reporting relationships were derived from governed position and assignment rules rather than interpreted directly in every consuming application. This supported campus, role and approval-step relationships while exposing a consistent hierarchy for internal applications.

# Change Detection

Synchronisation used field-aware change detection to avoid unnecessary updates. The process compared relevant source state, identified meaningful differences and continued to canonical records only when a change required processing.

The integration also included:

- Pre-change and post-change state comparison
- Controlled forced synchronisation
- Recursion protection
- Synchronisation event records
- Fault and error traceability
- Stable fallback matching for source identities

# Integration Challenges

## Identity Versus Position

Identity, position and assignment represent different business concepts. Separating these concepts prevented unrelated changes from overwriting personal records and made organisational relationships more maintainable.

## Incomplete Source Hierarchy Data

Source-system reporting values were not always sufficiently standardised for direct use. I implemented reusable position rules and organisational context to create consistent assignment-level relationships.

## Repeat and Loop Prevention

Dataverse automation can trigger additional processing if events are not carefully controlled. Recursion boundaries, field filtering and synchronisation state checks were used to prevent loops and repeated updates.

## Stable Contracts

Information crossed source systems, integration services and application models. Shared schemas and typed contracts reduced inconsistency and made change impact easier to assess.

# Reliability and Governance

Operational controls included:

- Traceable synchronisation events
- Error records and logs
- Change-aware processing
- Source-of-truth identifiers
- Active-state checks
- Controlled mapping and lookup resolution
- Shared field and domain metadata

# Outcomes

The integration created a reusable foundation for people and organisational data across the platform.

Key outcomes included:

- Canonical student and staff representations
- Consistent position and assignment records
- Reduced duplicate and unnecessary processing
- Governed reporting relationships
- Typed APIs for application consumption
- A foundation for approval routing and directory reconciliation

# Lessons Learned

- Person identity, position and assignment should be modelled separately.
- Source data should be transformed into stable domain concepts rather than exposed directly.
- Field-level change detection is useful, but business identity and data quality rules remain essential.
- Synchronisation automation requires explicit recursion and loop controls.
- Shared contracts reduce drift between integration and application layers.
- Integration testing should cover source mappings, target writes and API responses.
