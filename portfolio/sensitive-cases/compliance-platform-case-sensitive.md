***Please note** that this case is a significant simplification of the entire platform and the information included here is not an exhaustive snapshot of functionality or design.*
# Title
School Safety and Compliance Platform
# Executive Summary
In my current job position, I designed and developed a custom school safety and compliance management system to replace a variety of fragmented manual processes. The platform included the following:
- Safety Incident Reporting and Management
- Child Protection Concern Reporting and Management
- Counselling Referral Reporting and Management
- Risk Management
- Hazard Management
- Policy Management
- Regulatory Compliance Tasks and Management

The platform aimed to digitise and centralise records, using role-based access control (both entity and row level) to ensure privacy and security. Additionally, a series of structured workflows and custom API endpoints provided automated review cycles, email and Microsoft Teams notifications, responsibility and audit trails, and system integrations. 
# The Problem/Business Process Mapping
The platform was built to address the following issues that I identified:
- Reliance on personal email accounts for correspondence about incidents, concerns and policies
- Key documents spread across multiple individually-owned OneDrive accounts and fragmented SharePoint document libraries
- Inconsistent safety incident and child protection concern reporting processes, most of which relied on email correspondence
- A lack of reporting and metric tracking
- Manual tracking of investigations and follow-up in additional to limited visibility around pending actions and tasks
- Lack of information flow and resultant double-handling of information between the school's Student Information System with other reporting and compliance systems
# My Role
I owned the custom platform from end to end, responsible for its design, development, testing and implementation. A summary of my responsibilities include the following:
- Requirements gathering from key stakeholders and management teams
- Data model design including database design and management
- Design and development of application architecture
- Security and permissions design and management
- Workflow design, testing and implementation
- Development of key user interfaces to simplify the end-user reporting experience, centralise access to key compliance information, and allow for comprehensive record management
- Design of reporting dashboards and semantic models
- Ongoing maintenance, development and user support including complex troubleshooting and issue investigation
# Solution Architecture
1. Application Layer
2. Shared Package Layer
3. Shared .NET Integration Layer
4. Azure Functions API Layer
5. Dataverse Plugin and Automation Layer
6. Dataverse Solution and Core Domain Model
# Key Features
## Incident and Concern Reporting
- Structured reporting forms that integrate with student and staff information from the SIS and include attachment processing
- Recording and assignment of investigations and management processes
- Linked follow-up actions assigned to a particular team or role
- Outcome recording
- Record auditing
## Risk and Hazard Management
- Risk and hazard registers
- Automated reviews
- Corrective actions
- Metadata management including a custom-developed risk matrix Power Apps Component Framework matrix control and a custom matrix PowerBI visual
## Policy Management
- Owner and responsibility assignment
- Review cycles
- Compliance monitoring
- Linked document libraries for document sharing and collaboration
## Task Management
- Task assignment (team, role and user-based)
- Due dates and completion tracking
- Automated reminders
- Task escalation and reassignment
# Technical Design
## Data Model
Built using Microsoft Dataverse and integrated with user information from a Microsoft SQL server.
```
manageCompliance
	Safety Incidents
	Child Protection Concerns
	Hazards
	Risks
	Policies
	Compliance Items
	Workers Compensation Claims

manageFinance
	Pay Claim Forms
	Pay Claim Items
	Approval Groups
	Transaction Items
	Receipts
	Travel Reimbursement Claim Items
	Travel Reimbursement Claims
	Pay Periods
	
manageProcurement
	Purchase Request Items
	Purchase Requests
	
manageHR
	Core Students
	Core Staff Members
	Core Departments
	Core Staff Categories
	Core Job Positions
	Core Job Assignments
	Employment Applications
	Job Opportunities
	Operational Hierarchy Maps
	Reference Hierarchy Maps

manageConfig
	Adaptive Card Templates
	Auto Number Counters
	Email Templates
	Export Requests
	Export Templates
	HTML Snippets
	Notification Requests
	Template-Snippet Intersects
	Themes
```
## Security Model
```
Dataverse
	Business Units
	Team, User and Organisation Ownership
	Security Roles
	Approval Rules
	Row and Column Level Permissions
	
Microsoft Entra ID
	Users -> Mapped to Dataverse Users
	App Registrations -> Service Principals, Optional Claims, Redirect URLs
	Groups -> Role-Based, Mapped to Dataverse Teams
	
Microsoft Azure
	Role-Based Access Control
	Custom JWT Authentication in Azure Functions
```

Others? Workflow Engine, Audit Model
# Interesting Technical Challenges
## Workflow Management
During business process analysis and mapping, I realised that different types of records required different management workflows and approval processes. 
### Safety Incidents vs Child Protection Concerns
```
Safety Incidents
	Medical Review
	Facilities Review
	Insurance Review
	Management Review 
	Closure
	
Child Protection Concerns
	Child Safety Team Level 1 Review
	Child Safety Team Level 2 Review
	Closure
```
### Digital Timesheets
Developed a digital-timesheets capability in the myAdmin experience using Dataverse Pay Claim Forms and daily Pay Claim Items. Implemented the React/TypeScript form experience and .NET Azure Functions endpoints for retrieving active forms and pay periods, reading items, and batch-saving item records. Modeled work dates, times, breaks, duty selections, calculated hours, role categories, and approval metadata in shared domain contracts. The wider solution also includes role-category Approval Groups configuration and an approval API that resolves grouped approver identities into ordered steps for a Power Platform flow.

The digital timesheet solution was particularly challenging to implement, mainly due to the following reasons:
- Our SIS only supported a reporting hierarchy with one primary line manager and poorly represented roles that report to more than one parent position
- Users needed to be able to save a specific timesheet and then return to it before submitting the final version for review
- Complex input validation according to pay periods, submission due dates, break tracking and job position

The solution was built around Microsoft Approvals, using an array of Power Automate flows and Azure Function workflows to coordinate timesheet submission, approval process structure, user notifications and approvals.
#### Technical Architecture
```mermaid
flowchart LR
    subgraph Frontend["myAdmin React / TypeScript"]
        Page["PayClaimForm page"]
        FormControl["Editable Pay Claim Form"]
        PayService["PayFormService"]
        DomainTypes["Shared IPayClaim models and parsers"]
    end

    subgraph CoreAPI["Core Integration Service - .NET isolated Azure Functions"]
        Auth["Bearer-token validation"]
        FormFunction["GET /v1/payclaimforms"]
        ItemGet["GET /v1/payclaimitems/{id}"]
        ItemPost["POST /v1/payclaimitems/{id}"]
        PeriodFunction["GET /v1/payperiods"]
        Retrieval["PayClaimFormRetrievalService"]
        Repository["PayClaimFormRepository"]
    end

    subgraph Dataverse["Dataverse"]
        Forms["pgrowth_payclaimform"]
        Items["pgrowth_payclaimitem"]
        Periods["pgrowth_payperiod"]
        Staff["Staff Member / system user"]
        RoleCategory["pgrowth_rolecategory"]
    end

    subgraph ApprovalPath["Separate generic approval path"]
        ApprovalFunction["POST /v1/approvals"]
        ApprovalService["ApprovalProcessService"]
        ApproverLookup["Resolve active Core Staff Members and system users"]
        FlowService["FlowIntegrationService"]
        FlowEndpoint["Configured Power Platform flow"]
    end

    Page --> FormControl
    Page --> PayService
    FormControl --> DomainTypes
    PayService -->|authenticated HTTP requests| Auth
    Auth --> FormFunction
    Auth --> ItemGet
    Auth --> ItemPost
    Auth --> PeriodFunction
    FormFunction --> Retrieval
    ItemGet --> Retrieval
    ItemPost --> Retrieval
    PeriodFunction --> Retrieval
    Retrieval --> Repository
    Repository --> Forms
    Repository --> Items
    Repository --> Periods
    Forms -->|one-to-many| Items
    Forms --> Staff
    Forms --> RoleCategory

    ApprovalFunction --> ApprovalService
    ApprovalService --> ApproverLookup
    ApproverLookup --> Staff
    ApprovalService --> FlowService --> FlowEndpoint
    ApprovalConfig["Approval Groups table"] -.->|not directly queried in inspected code| ApprovalService
```

### Reporting Hierarchies and Job Assignments
I designed and implemented a Dataverse-based reporting hierarchy integration connecting Synergetic staff and job-position data to Core Staff Members, Core Job Positions, and Core Job Assignments. The solution uses change-detected synchronisation and reusable position-level reference maps to create assignment-level operational reporting relationships, including campus-dependent rules and approval-step metadata. I also delivered an authenticated Azure Functions API that exposes `ReportsTo` and `DirectReports` data for internal applications. The work spans Dataverse schema, plugin workflows, shared integration libraries, API repositories, and application-facing models.
#### Domain Model
```mermaid
flowchart LR
    Staff["Core Staff Member<br/>pgrowth_staffid"]
    Position["Core Job Position<br/>mthomas_jobpositionseq"]
    Assignment["Core Job Assignment<br/>staff + position instance"]
    Reference["Reference Hierarchy Map<br/>position-level rule"]
    Operational["Operational Hierarchy Map<br/>assignment-level reporting edge"]

    Staff -->|one to many| Assignment
    Position -->|one to many| Assignment
    Position -->|anchor, child and parent lookups| Reference
    Assignment -->|child assignment lookup| Operational
    Assignment -->|parent assignment lookup| Operational
    Position -->|related child and parent lookups| Operational
    Reference -.->|template materialised as| Operational
```
#### Hierarchy Read API
The `UserIntegrationService` exposes:

- `GET /v1/corejobassignments/{coreStaffMemberId}` for active job assignments.
- `GET /v1/corejobassignments/hierarchymetadata?coreStaffMemberId={guid}` for `ReportsTo` and `DirectReports` hierarchy metadata.

`CoreJobAssignmentRepository` performs two joins from Operational Hierarchy Map:

- **`ReportsTo`:** the map's child assignment belongs to the requested staff member; the parent assignment and its staff/position data form the reported-to result.
- **`DirectReports`:** the map's parent assignment belongs to the requested staff member; the child assignment forms the direct-report result.

Both projections include the map ID, link type and `ApprovalIndex`. The response contracts are `ReportsToHierarchyDto`, `DirectReportsHierarchyDto`,` `and `HierarchyMetadataResponse`. The front end domain also models these as `ReportsTo` and `DirectReports` in `IHierarchyMetadata`.ts.
# Compliance Requirements
The platform is designed to meet the following compliance requirements:
- Record Retention: relevant tables (including Safety Incidents, Concerns, and Policies) are configured for long-term data retention
- Auditing: tables are configured with auditing enabled so that user interactions with records (create, read, update, delete) are recorded
- Approval Tracking: key records that are related to an approval process/workflow are linked to the relevant approval and approval response records to reliably track and record approval metadata
- Policy, Hazard and Risk Review Processes: when records are initially created, the user sets the relevant `NextReviewDate`, `ReviewCycleUnits` and `ReviewCycle` (`int` representing timespan in the context of `ReviewCycleUnits`)
	- After initial creation, these values are updated automatically when a new review process is created
	- Aligns with prescribed review periods with automated tasks and reminders assigned to the relevant Teams/Roles
# Outcomes
## Lessons Learned
The outcomes of developing the safety and compliance platform include the following key lessons that I have taken from it and have implemented into my own development processes and philosophy:
- The importance of modelling business domains and processes separately to workflow implementation
	- As the system evolved and increased in complexity, changes to access and permission requirements, lifecycle management, auditing requirements and workflow configurations naturally caused a shift toward **domain-driven design**
	- This allowed for increased extensibility and maintainability and resulted in the development of a shared .NET library to avoid code duplication and helped to reduce concern overlap
- Unit and integration testing needs to be a key part of the development process from a projects's inception
	- At the beginning of the project, I was not consistently testing my solutions via unit and integrations tests. As the project evolved and requirements changed, I realised that this should be a core part of the development process to test new integrations and connections and ensure that existing code remained functional when new features are implemented
- User and technical documentation: much easier to write and maintain if developed alongside code instead of needing to revisit and revise older source code 