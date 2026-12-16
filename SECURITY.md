# Security and Disclosure

This repository is a public portfolio and documentation project. It is not the production application repository and must not contain secrets or private business data.

## Never publish

- API keys, access tokens, refresh tokens, OAuth client secrets, or session cookies.
- Database credentials, encryption keys, passwords, or private environment files.
- Production webhook URLs or private server addresses.
- Customer names, Instagram handles, message contents, phone numbers, or other personal information.
- Raw logs or workflow exports containing sensitive values.

## Before adding screenshots

Review every screenshot at full resolution. Blur or crop:

- Browser address bars if they expose private domains or internal paths.
- Account IDs, email addresses, usernames, and personal data.
- API keys, tokens, QR codes, session identifiers, and credential fields.
- Any customer conversation or private business information.

## Before publishing n8n exports

If workflow JSON is ever added, inspect every node, credential reference, expression, sticky note, URL, and sample payload. Replace sensitive values with clearly fictional placeholders. Do not assume that removing the credentials section is sufficient.

## Reporting a vulnerability

Do not post secrets or exploitable production details in a public issue. Contact the repository owner privately through the GitHub profile.
