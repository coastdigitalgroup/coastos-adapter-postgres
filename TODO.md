# CoastOS PostgreSQL Adapter Todo

Open work only. Completed items are removed and recorded in
[CHANGELOG.md](CHANGELOG.md) and [ROADMAP.md](ROADMAP.md).

## Deferred

- **P1 Implement the core ports.** Needs a validated CRM core and the
  conformance suite. Choose the server, query, and authentication approach
  first and record it in `ROADMAP.md`. Acceptance: the conformance suite passes
  against a PostgreSQL container.
- **P2 Prepare for npm.** Needs the npm scope decision. Set the package name,
  remove `private`, and add the build, `exports`, and `files`. Acceptance:
  `npm pack --dry-run` contains only the intended files.
