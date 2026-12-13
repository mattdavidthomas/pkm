# Title
My Homelab: Infrastructure and Development
# Executive Summary
I operate a Docker-based homelab that provides a practical platform for application hosting, network security, observability and cloud administration. The environment uses an isolated ingress network, Cloudflare for DNS and public access, Traefik for reverse proxying and automated routing, OAuth2 proxy authentication for protected management services, and containerised monitoring and collaboration tools.

The platform demonstrates end-to-end ownership of infrastructure, from domain and DNS configuration through to application deployment, authentication, certificate management and operational monitoring. I also own and administer my own Microsoft 365 tenant, which provides hands-on experience with tenant administration, identity governance and Microsoft 365 governance practices.

Key capabilities include:
- Secure public access through a Cloudflare Tunnel without exposing a direct inbound HTTPS listener
- Centralised DNS record and domain management through a cloud DNS provider
- Containerised application hosting with Docker Compose
- Traefik reverse proxy routing for HTTPS services
- OAuth2-proxy authentication for protected dashboards and administration interfaces
- Automated certificate issuance and renewal for owned domains
- Network telemetry and availability monitoring
- Private network access through WireGuard
- Self-hosted source control and application management
- Microsoft 365 tenant ownership and administration
# The Problem
A homelab must provide a reliable way to expose and manage services while maintaining control over security, routing, certificates, DNS and operating procedures.

The main requirements were:
- Publish selected services securely without relying on public inbound firewall rules
- Maintain consistent DNS records for applications and infrastructure endpoints
- Provide HTTPS for public-facing and administrative applications
- Protect management interfaces with authentication
- Reduce operational complexity across multiple containerised services
- Monitor service availability and network activity
- Maintain a private remote-access path
- Operate a real-world identity and productivity tenant
- Document and standardise infrastructure so that services can be rebuilt and maintained
# My Role
I own and administer the environment end to end. My responsibilities include:
- Designing the container and secure ingress architecture
- Managing owned domains and DNS records through Cloudflare
- Configuring Cloudflare Tunnel routes and Cloudflare-proxied applications
- Configuring Traefik routers, services and middleware
- Integrating OAuth2 authentication for protected services
- Managing TLS certificate issuance and renewal
- Deploying and maintaining Docker Compose workloads
- Managing container, network and persistent-volume configuration
- Monitoring availability and network performance
- Administering WireGuard remote access
- Operating a self-hosted source-control service
- Administering my Microsoft 365 tenant and governance settings
# Solution Architecture
  

```mermaid

flowchart LR

    User["User"]

    CF["Cloudflare DNS and Tunnel"]

    CT["cloudflared"]

    Edge["Traefik reverse proxy"]

    Auth["OAuth2 Proxy"]

    Apps["Containerised applications"]

    Mon["Monitoring and telemetry"]

    DNS["Network DNS filtering"]

    VPN["WireGuard"]

  

    User --> CF

    CF --> CT

    CT --> Edge

    Edge --> Auth

    Auth --> Apps

    Edge --> Apps

    Apps --> Mon

    DNS --> Apps

    VPN --> Apps

```
The environment uses an isolated Docker network for proxy traffic. Traefik and hosted workloads attach to this network, allowing a single reverse proxy to route requests to multiple containerised services.

The Cloudflare Tunnel provides an outbound-only connection from the homelab to Cloudflare. Hosted services are routed through the tunnel rather than by directly exposing the host's application ports to the internet. This reduces the attack surface while preserving HTTPS access and centralised DNS management.
# Technical Design
## Public Access and DNS
Cloudflare manages the owned domain, DNS records and public access configuration. Cloudflare DNS is connected to dynamic DNS updates where required, while certificate automation uses DNS-based domain validation.

The Cloudflare Tunnel runs in an isolated container environment and routes external traffic to the internal reverse-proxy network. Public DNS records are therefore the application-facing entry point, while the homelab does not need to accept arbitrary inbound HTTP or HTTPS connections from the internet.
## Reverse Proxy and TLS
Traefik acts as the central HTTPS reverse proxy. Container metadata defines hosts, entry points, HTTPS routing and middleware for hosted applications.

Certificate automation obtains and renews domain certificates using a DNS-based validation challenge. The reverse proxy uses these certificates for HTTPS services on the owned domain.
## Authentication
OAuth2-proxy provides forward-authentication for protected management services. Traefik sends authentication requests to the proxy, and the proxy returns identity headers for accepted sessions.

OAuth2-proxy and Traefik work together to form an authentication middleware that can be applied to additional administrative services instead of implementing separate login functionality in every application.
# Applications and Operations
## Application Hosting
Docker Compose provides repeatable deployment definitions for the hosted services. Persistent application data is stored in named volumes or bind-mounted directories, depending on the requirements of each service.

The environment includes:
- Service portal and reverse-proxy dashboards
- Secure tunnel-based public ingress
- Forward-authentication services
- Container stack management
- Self-hosted Git and source control
- Service health and availability monitoring
- Network DNS filtering
- Latency and network link monitoring
- Network traffic visibility and analysis
- Private remote access
- Domain DNS record maintenance
- Automated certificate management
## Observability
Endpoint monitoring provides availability status, latency monitoring provides performance trends, and network telemetry provides traffic visibility.
# Microsoft 365 Tenant Administration
I own and administer my own Microsoft 365 tenant. This gives me a dedicated environment to develop practical skills in tenant administration and governance rather than relying solely on theoretical knowledge.

The tenant supports experience across areas such as:
- Tenant and organisational configuration
- User and group administration
- Licensing and service ownership awareness
- Identity and access governance
- Security and compliance configuration
- Administrative roles and delegated responsibility
- Microsoft 365 service configuration
- Operational troubleshooting and tenant-level administration

The tenant complements the homelab identity and access model. It demonstrates that infrastructure administration is not limited to local containers and network devices, but also includes cloud identity, governance and service administration.
# Technical and Security Controls
The platform includes several security and operational controls:
- An outbound-only tunnel for public service ingress
- No requirement to expose internal application ports directly to the internet
- Centralised DNS and domain management in Cloudflare
- HTTPS for application routes
- DNS-based certificate validation for owned domains
- OAuth2 forward-authentication for management interfaces
- Docker restart policies for hosted services
- Container capability restrictions where supported
- `no-new-privileges` controls on selected containers
- Read-only or restricted container settings where appropriate
- Persistent volumes for stateful application data
- Dedicated network isolation for proxy and application communication
- Private remote access through WireGuard
- Separate monitoring for availability, latency and network traffic
# Outcomes
The homelab now functions as a reusable infrastructure platform rather than a collection of unrelated containers.

The most important outcomes are:
- Public applications can be exposed through a Cloudflare Tunnel instead of direct inbound ports
- DNS records and domain configuration are managed through Cloudflare
- HTTPS routes are supported for owned domains and subdomains
- Shared forward-authentication protects administrative dashboards
- Docker Compose workloads are isolated within a dedicated internal network
- Availability, latency and traffic can be monitored from separate tools
- Private access is available through WireGuard
- Self-hosted source control and container administration are available
- Microsoft 365 tenant administration and governance are practiced in a real tenant
- The environment provides a practical portfolio of infrastructure ownership and operations