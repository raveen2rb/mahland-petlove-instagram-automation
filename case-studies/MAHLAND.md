# Case Study — Mahland

## Business context

Mahland is a women's clothing outlet that uses Instagram to present products and interact with potential customers.

## Challenge

Responding to repeated keyword-based comments manually can create operational overhead. The business needs a repeatable way to trigger a prepared Instagram message from selected post interactions.

## Implemented solution

A dedicated Mahland workspace was configured in the Instagram automation panel. The operator can prepare campaigns for selected posts or reels, define a trigger keyword, configure the response message, and enable an optional follow-related step where supported by the connected integration.

## Operator workflow

1. Sign in to the administration panel.
2. Select the Mahland workspace.
3. Open campaign management.
4. Create or edit a campaign.
5. Configure the Instagram content reference, keyword, and message.
6. Review the settings and activate or pause the campaign as needed.

## Technical implementation

- Dedicated workspace configuration.
- Campaign management through the web panel.
- External Instagram integration through BoxAPI.
- n8n workflow orchestration.
- Database-backed application configuration.

## Evidence

The main README contains the ordered screenshots of the login screen, workspace selection, dashboard, campaign list, campaign creation screen, and n8n workflow.

## Scope and claims

The campaign flow was tested by the developer. This case study does not claim a specific increase in sales, conversion rate, response time, or revenue because no independently verified business metrics are being published.
