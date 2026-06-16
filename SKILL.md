---
name: sdd
description: >-
  End-to-end spec-driven development (SDD) across a multi-project system — a frontend plus
  one or more backends. Use whenever the user points at project folders and asks to build,
  add, implement, or change a feature, even when it's a big-picture goal rather than a precise
  task. It writes or reuses OpenSpec specs (a root spec for the cross-project flow plus
  per-project detail specs), implements to match the spec and existing conventions, derives
  Playwright E2E tests from the spec scenarios, auto-detects and starts every required server,
  runs the tests, and self-heals failures until they pass, then writes a Markdown report and
  usage manual. Trigger on requests like "이 기능 스펙 기반으로 구현하고 테스트까지", "프론트랑 백엔드
  연동해서 만들어줘", "implement this feature with tests", "openspec로 스펙 짜고 구현해줘", or anything
  combining implementation with verification across connected projects. Prefer it over ad-hoc
  coding whenever cross-project correctness matters.
---

# Spec-Driven Implement & Verify

This skill takes a feature request and drives it all the way to **verified working software**:
specification → implementation → automated tests → self-healing fix loop → report. It is built
for the common real-world shape of a frontend talking to one or more backends, where a change
in one place must stay consistent with the others.

The core idea is that **the spec is the contract**. Code is written to satisfy the spec, tests
are derived from the spec, and "done" means the spec's scenarios actually pass against running
servers. Working this way is what lets you accept a big, loosely-worded goal from the user and
still produce something correct and consistent with the existing system — the spec is where the
goal gets pinned down precisely before any code is touched.

## Operating principles

Read these once; they govern every phase.

- **Reuse before you author.** If a project already has OpenSpec specs, READMEs, or established
  conventions, those are the source of truth. Don't rewrite specs that already exist — extend
  them. Re-deriving everything from scratch each run is wasteful and drifts from reality.
- **Respect what's there.** Match the existing language, framework, folder layout, naming, error
  handling, and architectural boundaries of each project. New code should look like it was
  written by the team that owns the repo. Never violate basic software fundamentals (clear
  layering, input validation, no secrets in code, no breaking existing public contracts).
- **Pin down the goal in the spec, not in code.** When the user speaks in broad strokes,
  resolve the ambiguity by writing it into the spec's requirements and GIVEN/WHEN/THEN scenarios
  first, then confirm anything genuinely uncertain before implementing.
- **Verify against reality.** A feature isn't done because the code looks right — it's done when
  the Playwright scenarios pass against actually-running frontend and backend servers.
- **Stay bounded and honest.** The fix loop is capped. If something can't be made to pass, report
  exactly what fails and why rather than faking a green result or silently weakening a test.

## Workflow overview

```
1. Map the system        → understand projects, their relationships, and existing specs
2. Specify (OpenSpec)     → reuse/extend specs; create a change proposal for the feature
3. Implement             → apply the change, task by task, matching conventions
4. Author tests          → derive Playwright E2E tests from the spec scenarios
5. Bring up servers       → detect required servers; start any that aren't running
6. Run & self-heal       → run tests, diagnose failures, fix, repeat until green (bounded)
7. Report & manual        → produce the Markdown report + usage manual; archive the spec
```

Run the phases in order. Each phase below says what to do; the deeper "how" lives in the
reference files under `references/` — read the relevant one when you reach that phase rather
than loading everything up front.

---

## Phase 1 — Map the system

Before anything else, build a clear picture of what you're working with.

Identify every project in scope and how they relate: which is the frontend, which are backends,
what each backend is responsible for, and how they talk to each other (REST, GraphQL, gRPC,
message queue, shared DB). Look for the obvious signals — `package.json`, `pom.xml`,
`build.gradle`, `requirements.txt`, `go.mod`, `Dockerfile`, `docker-compose.yml`, `.env.example`,
and especially each project's `README`.

Then check for existing OpenSpec setup in each project and at any shared root: an `openspec/`
directory with `specs/`, `project.md`, and `AGENTS.md`. Existing specs tell you the current
agreed behavior of the system and must be honored.

Produce a short internal map (projects, roles, how they connect, what specs already exist, how
each server is started). You'll reuse this in every later phase. If the user gave a broad goal,
this is also where you figure out which projects the feature actually touches.

If something essential is genuinely unresolvable from the repos (e.g., which of two backends owns
a new endpoint, or an auth scheme that isn't documented anywhere), ask the user one focused round
of questions before proceeding — but exhaust the repo evidence first.

---

## Phase 2 — Specify with OpenSpec

OpenSpec is the spec framework this skill uses. Full conventions, commands, and the
root-vs-per-project layout are in **`references/openspec-guide.md`** — read it now if you are not
already fluent in OpenSpec.

The short version:

- **Reuse first.** If `openspec/` already exists in a project, work within it. If specs for the
  capability you're touching already exist under `openspec/specs/`, extend them via a change
  delta rather than rewriting.
- **Hierarchy.** For a multi-project system, keep a **root OpenSpec** that captures the overall
  cross-project flow (how a feature travels frontend → backend(s)) and **per-project specs** that
  capture the detailed behavior each project owns. Root for the big picture, per-project for the
  contract each repo must uphold. If no openspec exists yet, initialize the minimum needed —
  don't over-scaffold projects the feature doesn't touch.
- **Create a change for the requested feature.** Under `openspec/changes/<change-name>/` produce
  `proposal.md` (intent, scope, affected projects), `design.md` (cross-project technical
  decisions — endpoints, contracts, data shapes), `tasks.md` (atomic, ordered, checkable steps,
  grouped by project), and spec deltas under `specs/<capability>/spec.md` using
  `## ADDED / ## MODIFIED / ## REMOVED Requirements` with `Requirement:` headers and
  `Scenario:` blocks in **GIVEN / WHEN / THEN** form.
- **The scenarios are your test plan.** Write them concretely enough that each one maps to a
  Playwright check later. This is the single most important output of this phase.
- **Validate** the change (e.g. `openspec validate <change-name>`) so structural problems are
  caught before coding.

Briefly confirm the proposal with the user when the feature was described vaguely or has notable
design choices; otherwise proceed.

---

## Phase 3 — Implement

Work through `tasks.md` in order, implementing each task to satisfy the spec deltas and the
existing conventions you mapped in Phase 1. Treat the spec as inviolable: implement the behavior
the scenarios describe, no more and no less.

Keep the cross-project contract coherent — if the frontend now expects a field, the backend that
owns it must provide it, and the shape must match what `design.md` specified. Check off tasks in
`tasks.md` as you complete them so progress is auditable.

Don't introduce new frameworks or patterns the projects don't already use unless the spec
explicitly calls for it. When you must make a small judgment call not covered by the spec, choose
the option most consistent with the surrounding code and note it.

---

## Phase 4 — Author Playwright tests

Derive end-to-end tests directly from the spec scenarios written in Phase 2 — each GIVEN/WHEN/THEN
becomes a Playwright test that exercises the real frontend against the real backend(s). Details
(config, fixtures, selectors, waiting on server readiness, data setup/teardown) are in
**`references/playwright-testing.md`**.

Key points: prefer reusing the project's existing Playwright setup if one exists; otherwise add a
minimal, self-contained config. Tests should assert the spec's observable outcomes (what the user
sees / what the API returns), not implementation internals, so they stay meaningful as the code
evolves. Name tests after the scenarios so a failure points straight back to the spec it violates.

---

## Phase 5 — Bring up the required servers

E2E tests are meaningless without running servers. Before running tests, ensure **every** server
the feature needs (frontend + each involved backend, plus dependencies like a DB) is up and
healthy. Full detection/startup/health-check guidance is in
**`references/server-orchestration.md`**.

The procedure: determine the required servers from the system map, check whether each is already
running (port / health-endpoint probe), and for any that aren't, find how to start it (README,
`package.json` scripts, `docker-compose.yml`, Makefile, spec) and start it — then **wait** until
it actually answers before proceeding. Track which servers the skill started so they can be
reported (and optionally shut down) afterward. Never assume a server is ready just because the
start command returned; poll until healthy.

---

## Phase 6 — Run tests and self-heal

Run the Playwright suite. Then loop:

1. If everything passes, go to Phase 7.
2. If there are failures, read them carefully — Playwright output, plus server logs and browser
   console/network where relevant. Diagnose the **root cause**: is it the implementation, a
   cross-project contract mismatch, server/config, test data, or a genuinely wrong test?
3. Fix the actual cause. Usually that means correcting the implementation so it matches the spec.
   Only change a test if the test itself misread the spec — never weaken a test just to get green,
   and never change the spec to match buggy code without flagging it to the user.
4. Re-run. Repeat.

Cap the loop (around 5 iterations). If you're still failing after that, stop and report precisely
what fails, your diagnosis, and what you tried — a clear honest failure is far more useful than a
fake pass. Keep a running log of each iteration (failure → diagnosis → fix) for the report.

---

## Phase 7 — Report and manual

Once the suite is green (or you've hit the bound), produce the deliverable as Markdown using the
structure in **`references/report-template.md`**. It has two parts:

- **Implementation & verification report** — what was requested, which projects/specs changed,
  the spec scenarios and their pass/fail status, the servers used, and the self-heal history
  (what broke and how it was fixed).
- **Usage manual** — how to run the feature: prerequisites, how to start each server, how to run
  the tests, and how to exercise the new feature, written so a teammate can follow it cold.

Save the report into the workspace (and, if the user has a connected folder, there). Then archive
the OpenSpec change so the deltas merge into the main specs and the system's source of truth stays
current (e.g. `openspec archive <change-name>`) — unless the user wants to review first.

Finally, present the report file to the user and give a two-or-three sentence summary of the
outcome (what was built, that tests pass, where the report is). Don't re-narrate every phase.

---

## Reference files

- `references/openspec-guide.md` — OpenSpec commands, directory structure, delta/scenario format,
  and the root-vs-per-project hierarchy strategy.
- `references/server-orchestration.md` — detecting required servers, starting them from project
  metadata, and health-check/readiness polling.
- `references/playwright-testing.md` — turning spec scenarios into Playwright E2E tests, config,
  and running against live servers.
- `references/report-template.md` — the exact structure for the final report + usage manual.
