# System Architecture

## Purpose

The platform provides one administration interface for two separately configured Instagram business workspaces: Mahland and PetLove.

The application is organized into four main layers:

1. **Administration interface** — the operator signs in, selects a workspace, and configures campaigns.
2. **Application and persistence layer** — the panel handles workspace-specific configuration and stores application data in PostgreSQL through Prisma.
3. **Integration layer** — the application connects to external services using protected integration configuration.
4. **Automation layer** — n8n coordinates the configured automation steps and communicates with the external Instagram integration.

## High-level component map

```mermaid
flowchart TB
    OP[Operator] --> UI[Next.js / React Admin Panel]
    UI --> API[Application API]
    API --> ORM[Prisma]
    ORM --> DB[(PostgreSQL)]
    API --> INT[Integration Configuration]
    INT --> BOX[BoxAPI]
    API --> N8N[n8n Workflows]
    N8N --> BOX
    BOX --> META[Instagram / Meta Platform]
```

This is a conceptual architecture diagram, not a network or deployment diagram. It intentionally omits internal hostnames, endpoint paths, credentials, webhook URLs, and infrastructure-specific details.

## Workspace isolation

Mahland and PetLove are represented as separate workspaces. Campaign configuration and the operational context are associated with the selected workspace. This separation is important because the businesses have different Instagram accounts, content, keywords, and message templates.

The workspace selector is the operator's entry point to the appropriate business context. The application should always validate workspace ownership and scope on the server; hiding another workspace in the UI alone is not a security boundary.

## Campaign configuration

A campaign can include:

- Instagram post or reel reference.
- Trigger keyword.
- Direct-message content.
- Optional follow-related step.
- Message shown during the follow-related step.
- Lifecycle state such as draft, active, or paused.

The panel is intended to keep routine campaign configuration separate from the underlying workflow implementation.

## Integration boundaries

### BoxAPI

BoxAPI is used as the external integration service for Instagram-related operations. Credentials must be stored in protected server-side configuration and must never be exposed to browser code, screenshots, or public workflow exports.

### n8n

n8n is the workflow orchestration layer. It coordinates automation steps and integrations. Production workflow exports should be reviewed and sanitized before being shared publicly.

### PostgreSQL and Prisma

PostgreSQL stores application data. Prisma is used as the application's database access layer.

## Deployment model

The implemented environment uses a Linux VPS deployment with a Node.js application, PostgreSQL, Docker-managed services, and a reverse proxy. Environment-specific configuration is kept outside the public repository.

## Design considerations

- Keep business workspaces logically separated.
- Keep credentials and integration secrets server-side.
- Validate and normalize campaign input.
- Handle third-party API failures and rate limits.
- Avoid assuming that a successful local workflow guarantees availability under every Instagram account or API permission configuration.
- Keep documentation separate from production configuration.

## Screenshot reference

The main repository README contains the six ordered product screenshots. Add only sanitized images that do not reveal private URLs, account identifiers, tokens, or customer data.
