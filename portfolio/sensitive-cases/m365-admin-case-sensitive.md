# Title
Microsoft 365 and Power Platform Administration Platform
# Executive Summary

I administered and developed across the Microsoft 365 ecosystem supporting custom business applications. My work spans Microsoft Dataverse environments, Microsoft Entra ID, Azure Functions, Microsoft Graph, SharePoint, Microsoft Teams/Office connectors, Power Apps, Power Automate and the Power Platform CLI.

The platform combines application development with operational governance:
- A secure React application with Microsoft Entra authentication
- Dataverse environments for development, test, production and management
- Managed and unmanaged solution exports
- Automated table and solution-level backups
- Azure-hosted integration APIs
- Managed identity and Key Vault secret management
- Microsoft Graph access for directory and profile information
- SharePoint and Teams-connected collaboration and notification flows
- Environment-specific configuration and deployment pipelines
# The Problem
My work in this space evolved from complex interactions between information stored in different systems. The wider platform I developed depends on tenant identity, Dataverse environment boundaries, Power Platform solutions, Azure resources and Microsoft 365 services. Complexities involved in development include:
- Secret and endpoint management in application code
- Complex mappings between Entra users, Dataverse users and school staff records
- Need for least-privilege access to Dataverse and Microsoft 365 resources

Additionally, as the platform grew in size and functionality, I was limited by limited visibility into flow, plugin and API failure paths.
# My Role
I have worked across the Microsoft 365 and Power Platform estate in the following areas:
- Application authentication and Entra ID integration
- Dataverse environment and solution design
- Power Platform solution backup and export automation
- Azure Function hosting, identity and configuration
- Microsoft Graph API integration
- SharePoint and email notification integration
- Teams and Power Automate workflow integration
- Dataverse security-role and team mapping
- Release and configuration alignment across environments
- Operational documentation and maintenance planning
# Platform Architecture

```mermaid

flowchart LR

    subgraph Identity["Microsoft Entra ID"]

        Users["Users and groups"]

        AppReg["App registrations"]

        Managed["Managed identities"]

    end

  

    subgraph M365["Microsoft 365"]

        Graph["Microsoft Graph"]

        SharePoint["SharePoint"]

        Teams["Teams"]

        Mail["SMTP / email"]

    end

  

    subgraph Power["Power Platform"]

        Dev["DEV environment"]

        Test["TEST environment"]

        Prod["PROD environment"]

        Management["Management environment"]

        Solutions["Managed and unmanaged solutions"]

        Flows["Power Automate flows"]

    end

  

    subgraph Azure["Azure"]

        Functions["Azure Functions"]

        Vault["Key Vault"]

        Monitor["Azure Monitor / App Insights"]

    end

  

    subgraph Apps["Application surfaces"]

        React["My Admin React app"]

        PCF["PCF controls"]

        Canvas["Canvas apps"]

    end

  

    Users --> AppReg

    AppReg --> React

    React --> Functions

    Functions --> Prod

    Managed --> Functions

    Managed --> Vault

    Graph --> React

    SharePoint --> Prod

    Prod --> Solutions

    Dev --> Solutions

    Solutions --> Test

    Solutions --> Prod

    Flows --> Teams

    Flows --> Mail

    Functions --> Monitor

```

# Microsoft 365 and Identity

## Microsoft Entra ID

The My Admin React application initializes MSAL and uses Microsoft Entra ID for authentication. Protected application routes use the resulting identity context for authenticated API and Dataverse operations.

The wider Dataverse model maps:
- Entra users to Dataverse system users
- Entra groups to Dataverse teams
- Staff and directory records to Microsoft 365 identities
- Azure application identities to service principals and API access

Entra-backed security is complemented by Dataverse business units, team/user ownership, security roles and row/column permissions.
## Microsoft Graph
A separate API TypeScript package includes Graph-photo retrieval, allowing the front-end application to retrieve profile photos and photo availability information rather than storing duplicate image data in within the application itself.

A profile image detection plugin calculates a photo hash and writes it to the staff record alongside last-modified fields, allowing downstream applications to detect whether a profile photo representation has changed.
## Microsoft Teams and SharePoint

Power Automate and Dataverse flows integrate with Microsoft Teams and SharePoint:
- Teams messages and notifications for operational events
- SharePoint document libraries and file metadata
- SharePoint-hosted backup and export storage
- SharePoint document attachment workflows in compliance processes
# Power Platform Governance

## Environment Structure
Repository configuration and backup automation reference a distributed environment model spanning development, test, production and management environments. This separation provides boundaries for development, validation, production operations and platform monitoring.
## Solution Packaging
Power Platform solutions are split between managed and unmanaged packages. Components are separated into isolated and shared domain solutions for the following business areas and services:
- Human resources
- Finance
- Counselling
- Compliance
- Professional growth
- Approval services
- User management
- Notifications
# Backup and Recovery Automation
Custom PowerShell and PAC CLI scripting provides automated environment exports for core components, configurations and business data:
  

```mermaid

flowchart LR

    Schedule["Scheduled or manual execution"]

    PAC["Power Platform CLI authentication"]

    Env["Target Dataverse environments"]

    Tables["Filtered custom table data"]

    Solutions["Managed / unmanaged solutions"]

    Unpack["Solution unpack / schema extraction"]

    Store["Timestamped SharePoint-backed storage"]

    Notify["Success/failure email notification"]

    Cleanup["Delete backups older than 90 days"]

  

    Schedule --> PAC --> Env

    Env --> Tables --> Store

    Env --> Solutions --> Unpack --> Store

    Store --> Cleanup

    Schedule --> Notify

    Store --> Notify

```

The automation:
- Uses a named universal PAC authentication profile
- Targets DEV, PROD, management and compliance environments
- Exports selected custom Dataverse tables to CSV
- Exports managed and unmanaged solutions
- Unpacks unmanaged solutions for source/schema extraction
- Creates timestamped archives
- Stores logs and exports in a SharePoint document-library-backed folder
- Deletes backups older than 90 days
- Sends success or failure email notifications

This creates an operational backup routine for configuration and data while preserving environment-specific paths and retaining explicit human-readable logs.
# Azure Integration and Security
## Azure Functions
The platform uses two .NET Azure Functions hosts:
- **`CoreIntegrationService`**: approvals, incidents, pay claims and uploads
- **`UserIntegrationService`**: staff, student, job assignments and hierarchy metadata

Both hosts use JWT bearer authentication and validate tenant, audience, issuer, lifetime, delegated scope/application role and allowed client identity.
## Managed Identity and Key Vault

Authentication and secret handling are separated into dedicated services:
- Delegated requests use an on-behalf-of flow
- Application requests use managed identity credentials
- Secrets are retrieved from Azure Key Vault
- Dataverse clients are constructed from the resulting access token
- Development can use Azure CLI credentials
- Deployed environments use managed identity

The architecture keeps endpoint URLs, secret names and environment URIs in configuration rather than source records. This is important for Dataverse, approval-flow and Azure integration endpoints that differ between environments.
# Power Automate and Approval Governance
The platform uses Power Automate flows for approvals, notifications and record lifecycle automation. Core approval functions:
- Accept approver identities grouped by approval step
- Resolve Azure object IDs to active staff/system-user records
- Build an approval request payload
- Send the payload to a configured Power Platform flow endpoint
- Persist approval requests and responses in Dataverse
- Support reassignment and approval status updates

This design keeps approval policy connected to staff identity and Dataverse process records while allowing Power Automate to provide Microsoft Approvals integration and notifications.
# Dataverse Administration
Dataverse provides the core operational and governance model:
- Business units
- Team, user and organisation ownership
- Security roles
- Row and column permissions
- Auditing and record retention
- Custom tables and solution components
- Option sets and environment variables
- Plug-in and workflow automation
- Approval, notification and process records

Entra groups are mapped to Dataverse teams for role-based access, while staff data and Dataverse system users are linked through Azure object IDs and integration fields.
# Governance Challenges
## Cross-Layer Configuration and Solution Component Drift
Changing a Dataverse field or option set can affect:
- Shared .NET DTO mappings
- TypeScript domain models
- PCF input/output contracts
- Azure Function request and response models
- Power Automate schemas
- Canvas app bindings

Therefore, I have had to adjust my development approach to manage complex dependencies and ensure that minimal drift occurs.
## Secret and Endpoint Lifecycles
Secret names and flow endpoints are stored in Key Vault or environment configuration. Rotation, access and least-privilege access need to be documented and periodically reviewed. The use of Azure CLI credentials for local development and managed identity in deployment is a useful separation, but both paths require tested configuration.
# Outcomes
The platform I developed combines native Microsoft identity and collaboration services with custom Dataverse, Azure and application components.

The platform's key outcomes are:
- Entra-backed application identity
- Reusable Dataverse and Microsoft 365 security mappings
- Repeatable multi-environment solution exports
- Table-level data backups and solution exports
- Managed identity-based Azure integration
- Centralised handling of Microsoft Graph profile data
- Teams, SharePoint and email workflow integration
- Typed application/API contracts across React and .NET
- A governed base for approval and operational automation
# Lessons Learned
Some of the key lessons I learnt throughout the project (specifically regarding Microsoft 365 administration and Power Platform governance) include:
- Environment boundaries must be explicit and repeatable with components grouped into logically-defined solutions. For the given platform, I grouped components into Core, Automation, and User Experience solutions for each domain area.
- Managed identity and Key Vault remove the need to place secrets in application code.
- Backup scripts need logs, retention and failure notifications in order to quickly troubleshoot and patch errors.
- Microsoft Graph, SharePoint and Teams integrations should be isolated behind typed application contracts.
- Cross-layer changes require integration testing and release governance.
- Operational documentation must include environment variables, connection references and recovery procedures.