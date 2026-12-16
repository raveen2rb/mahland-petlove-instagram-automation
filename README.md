# Mahland & PetLove — Instagram Automation Platform

<p align="center">
  <strong>A multi-workspace Instagram automation system with a dedicated management panel and n8n-powered workflows.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Portfolio%20Case%20Study-6C63FF" alt="Portfolio case study" />
  <img src="https://img.shields.io/badge/Platform-Instagram-E4405F" alt="Instagram" />
  <img src="https://img.shields.io/badge/Automation-n8n- orange" alt="n8n" />
  <img src="https://img.shields.io/badge/Integration-BoxAPI-2563EB" alt="BoxAPI" />
</p>

## Overview

This repository documents the design and implementation of an Instagram automation platform built for two separate business workspaces: **Mahland** and **PetLove**.

The platform combines a web-based administration panel with API integrations and n8n workflows. It is designed to help each business manage its own comment-triggered Instagram campaigns from a central interface while keeping workspace data and campaign behavior separate.

> **Project type:** Implemented portfolio project  
> **Focus:** Instagram automation · Multi-workspace management · API integration · Workflow orchestration  
> **Primary interface:** Persian (RTL) administration panel

---

## Product walkthrough

The screenshots below follow the exact order of the application walkthrough. Replace each clearly marked placeholder with the corresponding image in the `screenshots/` directory.

### 1. Panel login

<!-- IMAGE SLOT 01: Add screenshots/01-login-panel.png here. Keep the screenshot wide and crop browser chrome if appropriate. -->

> **Screenshot 01 — Login panel**  
> _Image placeholder: `screenshots/01-login-panel.png`_

The panel uses an authentication screen to provide controlled access to the administration area.

### 2. Workspace selection

<!-- IMAGE SLOT 02: Add screenshots/02-workspace-selection.png here. -->

> **Screenshot 02 — Workspace selection**  
> _Image placeholder: `screenshots/02-workspace-selection.png`_

After entering the panel, the operator can choose between the two configured workspaces:

- **Mahland** — a women's clothing outlet.
- **PetLove** — a pet-products business focused on ceramic water dispensers.

Each workspace has its own campaign context, helping prevent one business's campaigns from interfering with the other's.

### 3. Main dashboard

<!-- IMAGE SLOT 03: Add screenshots/03-main-dashboard.png here. -->

> **Screenshot 03 — Main dashboard**  
> _Image placeholder: `screenshots/03-main-dashboard.png`_

The dashboard is the central entry point for managing the selected workspace and accessing its automation features.

### 4. Campaign management

<!-- IMAGE SLOT 04: Add screenshots/04-campaign-management.png here. -->

> **Screenshot 04 — Campaign management**  
> _Image placeholder: `screenshots/04-campaign-management.png`_

Campaign management brings the workspace's automation campaigns into one place. The panel supports campaign lifecycle states such as draft, active, and paused, allowing an operator to manage campaigns without editing workflow logic for every routine change.

### 5. Campaign creation

<!-- IMAGE SLOT 05: Add screenshots/05-create-campaign.png here. -->

> **Screenshot 05 — Create campaign**  
> _Image placeholder: `screenshots/05-create-campaign.png`_

The campaign setup flow is designed around the information needed for a comment-triggered Instagram interaction, including:

- Instagram post or reel URL.
- Trigger keyword.
- Direct-message content.
- Optional follow-check gate.
- Message or prompt shown when the user has not yet followed the account.
- Campaign status.

The exact available fields depend on the configured campaign options.

### 6. n8n workflows

<!-- IMAGE SLOT 06: Add screenshots/06-n8n-workflow.png here. -->

> **Screenshot 06 — n8n workflow**  
> _Image placeholder: `screenshots/06-n8n-workflow.png`_

n8n orchestrates the automation workflow behind the panel. The web application manages campaign configuration, while workflow execution and external service interactions are handled through the automation layer and connected APIs.

---

## How the automation works

At a high level, a campaign follows this sequence:

1. An Instagram user comments on a configured post or reel.
2. The automation checks whether the comment matches the campaign's trigger keyword.
3. The system sends the configured private reply or direct-message interaction, subject to Instagram and integration limitations.
4. If the follow-check option is enabled, the flow guides the user through the follow-verification step.
5. The appropriate campaign message is sent according to the configured logic.
6. Campaign activity is handled within the relevant business workspace.

For platform-specific limits and eligibility rules, refer to the official Instagram/Meta documentation and the connected API provider's documentation. Actual behavior depends on account permissions, API capabilities, and current platform policies.

## Key capabilities

- **Two independent workspaces:** Mahland and PetLove are managed separately.
- **Campaign management UI:** Create and manage campaigns through a dedicated panel.
- **Comment keyword triggers:** Configure a keyword that starts the campaign interaction.
- **Automated Instagram messaging:** Send configured private replies or direct messages through the connected integration.
- **Optional follow-check flow:** Add a follow-related gate to a campaign where supported by the connected API.
- **Workflow orchestration:** Use n8n to coordinate automation steps.
- **API integration:** Connect the panel and workflows to the external Instagram automation service through BoxAPI.
- **Campaign lifecycle controls:** Support draft, active, and paused states.

## Technology stack

| Layer | Technology |
|---|---|
| Web application | Next.js |
| UI library | React |
| Database ORM | Prisma |
| Database | PostgreSQL |
| Workflow automation | n8n |
| Instagram integration | BoxAPI |
| Runtime / deployment | Node.js, Docker, Linux VPS, reverse proxy |

## Architecture

```mermaid
flowchart TD
    A[Operator] --> B[Admin Panel]
    B --> C[(PostgreSQL)]
    B --> D[Application API]
    D --> E[BoxAPI Integration]
    D --> F[n8n Workflows]
    F --> E
    E --> G[Instagram / Meta APIs]
    G --> H[Instagram User]
```

The diagram is a high-level conceptual view. Exact request paths, credentials, webhook URLs, and deployment details are intentionally excluded from this public portfolio.

More detail: [Architecture](docs/ARCHITECTURE.md) · [Automation flow](docs/AUTOMATION-FLOW.md)

---

## Business workspaces

### Mahland

A dedicated workspace for a women's clothing outlet. Its campaign setup supports keyword-based interactions on selected Instagram posts and configured messaging.

[Read the Mahland case study](case-studies/MAHLAND.md)

### PetLove

A separate workspace for a pet-products business. Its campaigns are managed independently from Mahland, with their own configuration and automation context.

[Read the PetLove case study](case-studies/PETLOVE.md)

---

## Engineering considerations

- Workspace separation is treated as a core application concern, not merely a visual filter.
- Sensitive integration configuration is not part of the public repository.
- Campaign configuration is managed separately from workflow implementation.
- The system is designed to make routine campaign updates possible from the panel.
- External API behavior is subject to provider capabilities, account permissions, rate limits, and platform policy changes.

## Security and privacy

This repository is a portfolio and documentation project. It does **not** contain production credentials or private customer data.

Never commit:

- BoxAPI keys, Meta access tokens, OAuth secrets, or session cookies.
- Database URLs, encryption keys, passwords, or private environment files.
- Customer usernames, direct-message contents, phone numbers, or other personal data.
- Live webhook URLs or unredacted production workflow exports.

See [SECURITY.md](SECURITY.md) before adding files.

## Project status and evidence

The panel and the two workspace campaign flows were implemented and tested by the developer. Screenshots in this repository are intended to document the actual application interface. No public performance, revenue, or customer-conversion metrics are claimed here.

## About this project

This project demonstrates the ability to combine a business-facing web application, database-backed configuration, third-party API integration, and workflow automation into one operational system.

**Areas demonstrated:** Full-stack application development · API integration · Workflow automation · Multi-workspace system design · Technical documentation

---

## نسخه فارسی

### معرفی پروژه

این پروژه یک سامانه اتوماسیون اینستاگرام برای دو فضای کاری مستقل، یعنی **ماهلند** و **پت‌لاو** است. سامانه از یک پنل مدیریتی اختصاصی، پایگاه داده، اتصال API و گردش‌کارهای n8n تشکیل شده است.

هدف این بوده که تنظیم و مدیریت کمپین‌های تعاملی اینستاگرام از طریق پنل انجام شود و منطق اجرای اتوماسیون در لایه گردش‌کارها قرار بگیرد.

### قابلیت‌های اصلی

- مدیریت مستقل دو فضای کاری ماهلند و پت‌لاو
- ساخت و مدیریت کمپین‌های مبتنی بر کلمه کلیدی کامنت
- تنظیم متن پیام دایرکت
- امکان فعال‌سازی مرحله بررسی فالو، در صورت پشتیبانی اتصال
- مدیریت وضعیت کمپین‌ها
- اتصال پنل به BoxAPI و n8n
- نگهداری تنظیمات هر فضای کاری به‌صورت مجزا

این مخزن برای نمایش نمونه‌کار و مستندسازی است. اطلاعات محرمانه، توکن‌ها، کلیدهای API و داده‌های خصوصی در آن قرار نمی‌گیرند.

---

## Repository structure

```text
.
├── README.md
├── SECURITY.md
├── docs/
│   ├── ARCHITECTURE.md
│   └── AUTOMATION-FLOW.md
├── case-studies/
│   ├── MAHLAND.md
│   └── PETLOVE.md
└── screenshots/
    └── README.md
```

## Contact

For project discussions, freelance opportunities, or collaboration, please contact the repository owner through the GitHub profile.
