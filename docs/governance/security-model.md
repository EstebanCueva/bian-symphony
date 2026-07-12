# Security Model

## Principles

- Do not commit secrets, tokens, credentials, or unapproved environment variables.
- Prefer least privilege for GitHub and infrastructure integrations.
- Treat generated content as untrusted until reviewed.
- Require human approval before architectural or contract changes are merged.

## Agent constraints

Agents must stop and report a blocker when required permissions, secrets, or protected resources are unavailable. Agents must not invent credentials or bypass access controls.

## Future implementation areas

Future tasks must define authentication, authorization, audit logging, secret management, workspace isolation, and supply-chain controls before implementation.
