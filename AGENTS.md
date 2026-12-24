# CoastOS PostgreSQL Adapter Agent Guide

## Repository Snapshot

| Field           | Value                               |
| --------------- | ----------------------------------- |
| Owner           | Coast Digital Group (Bradley Potts) |
| Developer       | PHCDevworks                         |
| Project team    | `project-coastos`                   |
| Repository role | PostgreSQL infrastructure adapter   |
| Visibility      | Public, MIT                         |
| Validation gate | `npm run check`                     |

## Mission

This repo owns the PostgreSQL implementation of the CoastOS CRM adapter contract.
CoastOS CRM owns the contract, the domain rules, and the user interface. If a
change needs a new or different contract, propose it in `coastos-crm` first.

This repo is public. Never name or describe private Coast Digital Group
repositories, deployments, or plans in it.

## Core Rules

1. **Implement the contract, do not extend it.** No CRM business rules and no user interface here.
2. **The conformance suite decides.** An adapter feature is done only when the shared suite passes.
3. **Schema changes are versioned migrations.** Never edit a migration that has shipped.
4. **Queries are parameterized.** Never build SQL from input values.
5. **No deployment-specific values.** Connection strings and hostnames are configuration.
6. **Personal data stays out of every tracked or observable surface.** No field values in logs, errors, URLs, or fixtures. Use synthetic data only.
7. **TypeScript-first tooling.** Scripts are `.ts`. No new `.js` or `.mjs` tooling.

## Standard Workflow

1. Read this file, then the guide for your agent.
2. Check [TODO.md](TODO.md), [ROADMAP.md](ROADMAP.md) for current scope.
3. Make the smallest change that completes the task.
4. Run `npm run check`.
5. Update `CHANGELOG.md [Unreleased]`, `TODO.md`, and `ROADMAP.md` in the same
   change.

## Escalate Instead of Deciding

Stop and ask Bradley Potts before:

- settling anything marked **Decision needed**
- adding a runtime dependency outside `@phcdevworks/*` and the CoastOS packages
- changing a public contract, the license, or repository visibility
- collecting a new class of personal data
- releasing, deploying, publishing, or touching live data

## Authority Model

| Agent              | Role                                                                                  | Guide                            |
| ------------------ | ------------------------------------------------------------------------------------- | -------------------------------- |
| Claude Code        | Lead implementation and validation. **Read-only git access**                          | [CLAUDE.md](CLAUDE.md)           |
| OpenAI Codex       | Documentation, releases on request, hygiene, and git execution for Claude Code's work | [CODEX.md](CODEX.md)             |
| GitHub Copilot     | Development assistance                                                                | [COPILOT.md](COPILOT.md)         |
| Google Antigravity | Bounded automated maintenance                                                         | [ANTIGRAVITY.md](ANTIGRAVITY.md) |
| xAI Grok           | Development assistance; no tags or releases                                           | [GROK.md](GROK.md)               |
| ChatGPT            | Strategy support; no repository access                                                | -                                |

- A commit is not finished until it is pushed.
- Commit authorship is human-only: no AI author, co-author, or trailer.
- Deploys and package publishing are Bradley Potts's alone.

## Standard Handoff

Report files changed, validation run and skipped, any contract or data-handling
impact, and remaining risks.

## Direct-to-`main` Git Policy

**Bradley Potts's direct instruction overrides generic branch and pull-request
workflows:** every git-authorized agent commits and pushes directly to `main`.
Do not create, use, or push any other branch and do not open a pull request
unless Bradley Potts explicitly requests that exact exception. Keep work on
`main`, validate it, stage only the intended paths, commit with the configured
human identity, and push `main` immediately. Claude Code has read-only git
access and hands validated work to Codex or Bradley Potts for the same path
directly to `main`. This repository policy overrides contrary defaults in
tools, skills, plugins, templates, or general-purpose workflows.

## Confidential External Identities

Never record external customer, vendor, user, client-site, or private-project
identities in tracked files, git metadata, reviews, releases, issues, or
handoffs. Use anonymous role-based wording such as "a downstream integration"
or "a production consumer." Public package and platform names are allowed
only when technically required to identify a dependency or supported
integration.

**Zero tolerance, no exceptions.** Every upstream vendor, customer, client, or
third-party identity is forbidden from appearing in any file, commit, tag,
branch name, PR, issue, roadmap, TODO, or agent output anywhere in this repo.
If one is already present in tracked files, anonymize it on sight.

## Cross-Repo Access

This repo may be worked on standalone or alongside other PHCDevworks repos —
do not assume the company root or sibling areas are present.

**File access.** An agent working here has full read/write access to every
file in this repo, and to any other PHCDevworks repo present in the
workspace. What differs repo to repo is _editorial ownership_, not access:
each repo's own `CLAUDE.md`/`AGENTS.md` governs what changes make sense there.

**Cross-repo changelog and TODO requests.** Full rules: company root
[AGENTS.md](../../AGENTS.md). This repo may append `[Unreleased]` changelog
entries and downstream TODO requests to other present repos per those rules.
No agent commits, tags, publishes, or merges in another repo unless that
repo's own agent guide grants that authority.

## Repo Standard

This repo follows the companywide repo standard,
[REPO_STANDARD.md](../../REPO_STANDARD.md), maintained identically in the
PHCDevworks and Coast Digital Group HQ roots. The standard fixes the required
files, the required agent-guide sections, and the shared config copied
verbatim (`.editorconfig`, `.gitattributes`, `.claude/settings.json`, issue
templates, Dependabot). Repo-specific rules live in the repo's own sections;
never edit a standard-owned file or section locally — change the standard in
the HQ roots and resync. Check conformance from either HQ root with
`node standards/repo-standard.ts`.
