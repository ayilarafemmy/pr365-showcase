# PR365: multi-tenant property rental platform

**One platform, three portals: tenants, landlords and administrators, each with their own experience, on a single secure, multi-tenant backend.**

[**Visit pr365.io →**](https://pr365.io) &nbsp;·&nbsp; [Portfolio](https://femiayilara.com/portfolio/) &nbsp;·&nbsp; [About me](https://femiayilara.com/about/)

> This is a showcase repository. The product source code is private. This page explains what PR365 is, how it is built and the decisions behind it.

---

## At a glance

| | |
|---|---|
| **What** | A multi-tenant property rental platform |
| **My role** | Lead architect and developer (designed, built and deployed it end to end) |
| **Status** | Live at [pr365.io](https://pr365.io) |
| **Stack** | ASP.NET Core 8 · PostgreSQL · React · Nginx · Linux · GitHub CI/CD |

## The problem

Renting runs on scattered spreadsheets, emails and phone calls. Tenants, landlords and administrators all need the same information, but each needs to see and do different things with it, and no one should see data that isn't theirs.

## The solution

PR365 gives each group its own portal on one shared platform:

- **Tenant portal:** a single place for a tenant's rental, without chasing emails.
- **Landlord portal:** landlords manage their properties and tenants in one view.
- **Admin portal:** administrators run the platform, its users and its organisations.

Every organisation on the platform is a separate tenant, so its data stays isolated while everyone benefits from the same product and updates.

## Architecture

```mermaid
flowchart LR
    subgraph Users
        T[Tenants]
        L[Landlords]
        A[Administrators]
    end

    subgraph Frontends["React portals"]
        TP[Tenant portal]
        LP[Landlord portal]
        AP[Admin portal]
    end

    subgraph Server["Linux cloud server"]
        NX[Nginx<br/>TLS and routing]
        API[ASP.NET Core 8 API<br/>runs as a system service]
        DB[(PostgreSQL<br/>production)]
        DBT[(PostgreSQL<br/>test)]
    end

    T --> TP
    L --> LP
    A --> AP
    TP & LP & AP -->|HTTPS| NX --> API
    API --> DB
    API -.-> DBT

    GH[GitHub repository] -->|CI/CD pipeline| Server
```

**How it fits together**

- **One API, three front ends.** The three React portals share a single ASP.NET Core API. Business rules live in one place, and each portal only exposes what its users need.
- **Multi-tenant by design.** Every request is resolved to an organisation, so one deployment serves many landlords and agencies with their data kept apart.
- **Separate production and test databases.** Changes are proven against test data before they reach real users.
- **Automated deployment.** Every change goes through a GitHub CI/CD pipeline to the server, so releases are repeatable rather than manual.
- **Nginx in front.** Nginx handles HTTPS and routes traffic to the right portal and to the API, which runs as a managed system service that restarts automatically.

## Key decisions

| Decision | Why |
|---|---|
| ASP.NET Core 8 for the API | Fast, strongly typed and long-term supported, a good fit for business rules and security |
| PostgreSQL | Reliable, open source and strong for relational data like properties, tenancies and organisations |
| Separate portals over one large app | Each audience gets a focused experience, and each portal can change without risking the others |
| Self-managed Linux server over a managed cloud platform | Full control and predictable running costs, shared with other services on the same server |
| Automated pipeline from day one | Small, frequent, safe releases, even as a solo builder |

## What this project shows

- **End-to-end ownership:** architecture, backend, three front ends, database, infrastructure and deployment, by one person.
- **Multi-tenant SaaS design:** data isolation, role-based portals and a shared core.
- **Production operations:** HTTPS, service management, separate environments and CI/CD on a self-managed server.

## Screenshots

<!-- Add screenshots to a /screenshots folder and uncomment these lines.
![Tenant portal](screenshots/tenant-portal.png)
![Landlord portal](screenshots/landlord-portal.png)
![Admin portal](screenshots/admin-portal.png)
-->

*Screenshots coming soon. In the meantime, the live product is at [pr365.io](https://pr365.io).*

---

**Femi Ayilara** · Principal Technical Architect · [femiayilara.com](https://femiayilara.com) · [LinkedIn](https://www.linkedin.com/in/ayilarafemmy)

<sub>Views are my own. Source code for PR365 is private. Happy to walk through it on a call.</sub>
