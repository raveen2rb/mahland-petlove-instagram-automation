# Campaign Automation Flow

## Overview

The automation is designed around a keyword-triggered interaction on a configured Instagram post or reel. The administration panel stores the campaign configuration, while n8n coordinates the execution path through the connected integration.

## Typical interaction

```mermaid
flowchart TD
    A[Instagram comment received] --> B{Matches configured keyword?}
    B -- No --> Z[No campaign action]
    B -- Yes --> C[Resolve matching campaign and workspace]
    C --> D[Send configured private reply or message]
    D --> E{Follow-check enabled?}
    E -- No --> H[Send campaign response]
    E -- Yes --> F[Guide user through follow step]
    F --> G{Follow condition satisfied?}
    G -- No --> F
    G -- Yes --> H
    H --> I[End]
```

This is a simplified logical representation. Exact node behavior, event subscriptions, retry rules, and provider-specific request details depend on the deployed workflow version and integration capabilities.

## Campaign lifecycle

1. **Draft** — campaign details can be prepared and reviewed.
2. **Active** — campaign is enabled for the configured interaction.
3. **Paused** — campaign is retained but should not process new interactions.

## Important operational constraints

- Instagram automation depends on the connected account type, permissions, app configuration, and current Meta platform rules.
- Private replies and follow-related checks may have provider-specific restrictions.
- Rate limits, duplicate events, delayed webhooks, and temporary API errors must be considered in production.
- A workflow should be tested with the actual connected business account before being enabled for customers.
- Sensitive payloads and personal data should not be written to public logs or repository examples.

## Idempotency and reliability

A production-grade implementation should identify incoming events and avoid processing the same comment repeatedly. Retries should be bounded and should distinguish transient failures from permanent validation or permission errors.

## What is intentionally not published

This repository does not include live webhook URLs, access tokens, API keys, raw customer payloads, or unredacted production workflow exports.
