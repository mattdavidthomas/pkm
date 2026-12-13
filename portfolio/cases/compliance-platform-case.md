# Title

School Safety and Compliance Platform

# Executive Summary

I designed and developed a custom school safety and compliance platform to replace fragmented manual processes and centralise records across sensitive operational areas. The system supported structured reporting, investigations, follow-up actions, risk and hazard management, policy review, regulatory tasks and role-based reporting.

The platform was built to improve accountability, information visibility and process consistency. It combined a governed application experience with workflow automation, audit trails, notifications and integrated record management.

# The Problem

The organisation had several disconnected processes for recording and managing safety, wellbeing, risk and compliance information. Key challenges included:

- Information being held across individual accounts and fragmented document locations
- Inconsistent reporting and investigation processes
- Limited visibility of outstanding actions and review deadlines
- Manual follow-up and reassignment
- Repeated information entry across separate systems
- Incomplete reporting and audit history

# My Role

I owned the platform from initial process analysis through design, implementation, testing and ongoing support. My responsibilities included:

- Consulting stakeholders and documenting operational requirements
- Mapping business workflows and approval stages
- Designing the domain model and security model
- Developing application interfaces and reporting experiences
- Configuring automated workflows and notifications
- Designing auditing, review and responsibility processes
- Supporting implementation and resolving operational issues

# Solution Architecture

The solution used separate layers for presentation, shared business contracts, integration services, automation and data storage. This separation supported maintainability and allowed application workflows to share consistent domain and identity information.

```mermaid
flowchart LR
    Users["Staff and administrative users"]
    Identity["Identity and role services"]
    App["Application and reporting experiences"]
    Contracts["Shared business contracts"]
    APIs["Integration services"]
    Domain["Core operational domain"]
    Data["Central records and audit history"]
    SIS["Student and staff source systems"]
    Workflow["Workflow, review and task automation"]
    Notify["Email and collaboration notifications"]
    Reports["Dashboards and reporting"]

    Users --> App
    Identity --> App
    Identity --> Domain
    App --> Contracts
    Contracts --> APIs
    SIS --> APIs
    APIs --> Domain
    Domain --> Data
    Domain --> Workflow
    Workflow --> Data
    Workflow --> Notify
    Data --> Reports
    Reports --> Users
```

The platform included:

- A centralised operational database
- Role-based application experiences
- Structured reporting and review workflows
- Integration APIs
- Automated notifications and task creation
- Dashboards and reporting data
- Shared business and integration components

# Key Features

## Reporting and Case Management

- Structured digital reporting for safety and wellbeing matters
- Investigation and follow-up tracking
- Role and team assignment
- Status, outcome and audit history
- Controlled access to sensitive records

## Risk and Compliance

- Risk and hazard registers
- Corrective actions and review cycles
- Policy ownership and scheduled review
- Compliance task tracking
- Responsible role assignment and escalation

## Workflow and Notifications

- Process-specific approval stages
- Automated reminders and reassignment
- Email and collaboration notifications
- Configurable review schedules
- Complete responsibility and approval history

# Security and Access

The platform applied layered access controls based on organisational roles and responsibility. Sensitive records were protected through ownership, role and record-level permissions. Identity-based access was aligned with the organisation's existing directory services.

Key security principles included:

- Least-privilege access
- Separation of administrative and general-user roles
- Record and field-level access controls
- Audit-enabled business records
- Controlled approval and ownership changes
- Configurable review and retention processes

# Technical Challenges

## Complex and Differing Workflows

Different types of records required different approval, review and closure processes. I separated business-domain modelling from workflow configuration so that lifecycle changes could be implemented without repeatedly restructuring application data.

## Reporting Hierarchies

Some staff and approval relationships could not be represented adequately by the organisation's source reporting hierarchy. I developed a governed model that separated person identity, job positions and actual assignments, allowing reporting relationships and approval steps to reflect organisational needs.

## Time-Based Processing

Review and reporting processes required due dates, recurrence and historical state tracking. The solution used configurable review schedules and automated task generation to support consistent follow-up.

## Cross-System Information

Student and staff information was integrated from multiple authoritative sources. I implemented shared domain contracts and change-aware synchronisation to reduce duplicate entry and protect consistent identity and relationship records.

# Outcomes

The platform replaced fragmented paper, email and document processes with a centralised system for sensitive operational records. It provided clearer responsibility, stronger process visibility and more consistent reporting.

Key outcomes included:

- Centralised and secure record management
- Standardised reporting and investigation workflows
- Improved visibility of actions and review dates
- Reduced duplicate handling of information
- Traceable approvals and audit history
- Reusable integration and application components

# Lessons Learned

- Business domains should be modelled independently from workflow implementation.
- Unit and integration testing should begin early in a complex platform.
- User and technical documentation is easier to maintain when written alongside development.
- Shared contracts reduce duplication and improve maintainability across applications and integrations.
- Permission, lifecycle and audit requirements should influence the data model from the beginning.
