# GitHub Copilot Instructions for CoastOS PostgreSQL Adapter

Shared rules live in [AGENTS.md](../AGENTS.md). The hard limits are repeated here
because inline suggestions do not follow links.

## Hard Limits

- **Implement the contract, do not extend it.** No CRM business rules and no user interface here.
- **The conformance suite decides.** An adapter feature is done only when the shared suite passes.
- **Schema changes are versioned migrations.** Never edit a migration that has shipped.
- **Queries are parameterized.** Never build SQL from input values.
- **No deployment-specific values.** Connection strings and hostnames are configuration.
- Never put personal data in logs, URLs, errors, fixtures, or tracked files.
- Never record external customer, vendor, or client identities.
- No AI co-author trailers.

## Conventions

- Strict TypeScript, no `any`. Tooling scripts are `.ts`.
- Do not document behavior that does not exist.
- Run `npm run check` before considering work complete.
