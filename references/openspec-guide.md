# OpenSpec Guide

OpenSpec is a lightweight, filesystem-based Spec-Driven Development framework (`@fission-ai/openspec`).
Specs live in the repo as Markdown next to the code, so they version with Git and act as living
documentation. This skill uses OpenSpec as the contract layer between a feature request and the code.

## Install / availability

OpenSpec is a Node CLI (Node >= 20 recommended):

```
npm install -g @fission-ai/openspec@latest
openspec --version
```

If the CLI isn't installed and can't be installed in the environment, you can still follow the
OpenSpec **file conventions** by hand — the directory layout and Markdown formats below are the
real contract; the CLI mainly scaffolds and validates them. Prefer the CLI when available because
`openspec validate` and `openspec archive` save manual work.

## Directory structure

```
<project_root>/
└── openspec/
    ├── AGENTS.md          # instructions telling an AI agent how to use these specs
    ├── project.md         # global context: tech stack (with versions), architecture rules, conventions
    ├── specs/             # SOURCE OF TRUTH — current agreed behavior, organized by capability
    │   ├── auth-login/
    │   │   └── spec.md
    │   └── payment/
    │       └── spec.md
    └── changes/           # in-flight change proposals (a "branch" of intent)
        └── add-oauth-login/
            ├── proposal.md   # why + scope + impact (a mini PRD)
            ├── design.md     # technical decisions (optional but recommended for cross-project work)
            ├── tasks.md      # ordered, atomic, checkable implementation steps
            └── specs/        # spec DELTAS for this change (ADDED / MODIFIED / REMOVED)
                └── auth-login/
                    └── spec.md
```

- `specs/` = what the system does **today**. Never edit directly during a change.
- `changes/<name>/specs/` = the **delta** you propose. Merged into `specs/` only at archive time.
- `project.md` is where you record tech-stack versions and architecture rules so implementation
  doesn't hallucinate incompatible APIs.

## Commands & lifecycle

| Phase | Command (CLI) | Output | Purpose |
|-------|---------------|--------|---------|
| Init | `openspec init` (or `--tools claude`) | `openspec/` scaffold | Set up the framework in a repo |
| Propose | `/openspec:proposal <desc>` or author files by hand | proposal.md, tasks.md, design.md, spec deltas | Clarify intent, plan, decompose |
| Validate | `openspec validate <change-name>` | pass/fail + errors | Catch malformed specs before coding |
| Apply | `/openspec:apply <change-name>` or implement from tasks.md | source code | Write code to satisfy the spec |
| Archive | `openspec archive <change-name> [--yes]` | merged `specs/` | Fold deltas into source of truth, clean up |

The slash commands (`/openspec:proposal`, etc.) exist when OpenSpec was init'd for Claude Code.
You can always do the equivalent by writing the files directly in the structure above and running
the plain `openspec validate` / `openspec archive` CLI commands.

## Spec delta & scenario format

Deltas use section headers and per-requirement scenarios. Scenarios are Gherkin-style and double
as the test plan.

```markdown
## ADDED Requirements

### Requirement: Two-Factor Authentication
Users MUST provide a second factor when 2FA is enabled on their account.

#### Scenario: OTP challenge after correct password
- **GIVEN** a user with 2FA enabled
- **WHEN** they submit a correct username and password
- **THEN** the system returns an OTP challenge instead of an access token

## MODIFIED Requirements

### Requirement: Login response
(Include the FULL revised requirement text, not just the diff.)

## REMOVED Requirements

### Requirement: Legacy SMS login
```

Rules that `openspec validate` enforces: every `Requirement:` needs at least one `Scenario:`;
use normative terms (MUST/SHALL/SHOULD); `MODIFIED` requirements must contain the complete new text.

## Root vs per-project hierarchy (multi-project systems)

This skill targets frontend + multiple backends. Use a **two-level** spec hierarchy:

- **Root OpenSpec** (at the shared parent dir, or a designated coordination repo) holds the
  **cross-project flow**: how a feature moves frontend → backend(s), which project owns which
  responsibility, and the contracts (endpoints, payload shapes) that connect them. Capability
  names here describe end-to-end journeys (e.g. `checkout-flow`).
- **Per-project OpenSpec** (inside each repo's `openspec/`) holds the **detailed behavior that
  repo owns** — the frontend's UI/validation rules, each backend's endpoint logic and data rules.

A single feature usually produces: one change in the root spec (the flow + contracts) and one
change per affected project (the local detail). Keep the contract definitions identical across
levels — the API shape in the root `design.md` must match what the backend per-project spec
promises and what the frontend per-project spec consumes. That consistency is exactly what the
Playwright E2E tests later verify.

### Decision guide

- Existing `openspec/` in the projects → reuse and extend; mirror their existing capability naming.
- No openspec anywhere, multi-repo → create a root openspec for the flow + per-project specs only
  for the repos this feature touches. Don't scaffold untouched projects.
- Single repo (monorepo with front+back together) → one `openspec/` is fine; separate capabilities
  by area instead of by repo.

Always prefer the lightest structure that still captures the cross-project contract clearly.

## Common pitfalls

- Agent ignores specs / writes code directly → re-read `openspec/AGENTS.md`; run `openspec update`.
- `openspec: command not found` → not on PATH; check `npm list -g --depth=0`, or fall back to
  hand-authoring the files in the structure above.
- Validation fails → a Requirement is missing a Scenario or a header is malformed; run
  `openspec validate <change>` to see the exact line.
- Archiving blocked in a restricted/plan mode → run `openspec archive <change>` directly in a shell.
