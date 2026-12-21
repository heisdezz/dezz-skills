---
name: feature-doc-and-status-workflow
description: Lightweight repository workflow for documenting features individually, tracking bug reports with fix status, maintaining living end-to-end app flows from onboarding to final state, cross-linking all docs, tracking status in one place, and committing feature/fix-sized Conventional Commits. Framework-agnostic.
---

# Feature, Bug & App Flow Documentation Workflow

Keep project documentation accurate, connected, and low-friction without heavy process overhead.

## Directory Layout

```text
docs/
├── README.md                          # High-level docs index (links to every section)
├── getting-started.md                 # Prerequisites, env, install, dev scripts
├── architecture.md                    # Directory layout, stack table, key integrations
├── configuration.md                   # Shared config fields and env vars
├── features/
│   ├── README.md                      # Index table of all features + template
│   └── <feature-slug>.md              # One doc per completed feature
├── bugs/
│   ├── README.md                      # Index table of all bug reports + template
│   └── BUG-NNN-<slug>.md              # One doc per bug report (with fix status)
├── flows/
│   ├── README.md                      # Master onboarding-to-final-state map + index
│   └── <flow-slug>.md                 # One doc per user/system journey
└── implementation/
    ├── README.md                      # Status definitions & update workflow
    └── status.md                      # Single-source-of-truth tracker
```

## Cross-Linking Map

No orphan docs: every artifact links back to the tracker and across to the items it touches.

| From | Links to |
| :--- | :--- |
| `docs/README.md` | `features/README.md`, `bugs/README.md`, `flows/README.md`, `implementation/status.md` |
| `docs/implementation/status.md` | Each feature (`../features/<slug>.md`), open/recent bugs (`../bugs/BUG-NNN-<slug>.md`, `../bugs/README.md`), and flows (`../flows/<slug>.md`, `../flows/README.md`) |
| `docs/features/<slug>.md` | Implementing flow(s) (`../flows/<slug>.md`), related bugs (`../bugs/BUG-NNN-<slug>.md`), and `../implementation/status.md` |
| `docs/bugs/BUG-NNN-<slug>.md` | Affected feature(s) (`../features/<slug>.md`), affected flow step (`../flows/<slug>.md#<step>`), `README.md`, and `../implementation/status.md` |
| `docs/flows/README.md` & `<flow-slug>.md` | Previous/next flow, implementing feature(s) (`../features/<slug>.md`), and known bugs affecting each step (`../bugs/BUG-NNN-<slug>.md`) |

## Status Definitions

### Features (`docs/implementation/status.md` & `docs/features/`)

| Status | Meaning |
| :--- | :--- |
| **In Progress** | Actively being built right now; not yet verified. |
| **Done** | Implemented, verified, documented in `docs/features/`, and wired into `docs/flows/`. |
| **Pending** | Planned and not yet started (split into MVP vs Later if helpful). |

### Bugs (`docs/bugs/`)

| Status | Meaning |
| :--- | :--- |
| **Open** | Reproduced or confirmed; not yet being fixed. |
| **In Progress** | Root cause identified or fix actively underway. |
| **Fixed** | Fix implemented, verified, regression-checked, and commit recorded. |
| **Won't Fix** | Intentionally deferred, duplicate, or out of scope (include reason). |

Severity levels: `Critical`, `High`, `Medium`, `Low`.

### App Flows (`docs/flows/`)

| Status | Meaning |
| :--- | :--- |
| **Planned** | Stage or journey mapped out, not yet implemented. |
| **Partial** | Some steps are live; remaining steps are marked `(Planned)` inline. |
| **Live** | Every step in the journey is implemented and verified end to end. |

## Workflows

### Per-Feature Workflow

1. **Start:** move the item from **Pending** to **In Progress** in `docs/implementation/status.md`.
2. **Verify:** run type checks, builds, and targeted smoke tests for the feature's edge cases.
3. **Document:** create `docs/features/<feature-slug>.md` using the feature template below.
4. **Update flow:** add or update the affected stage in `docs/flows/<flow-slug>.md` and `docs/flows/README.md` (linking the new feature doc). Keep steps clearly marked `Live` vs `(Planned)`.
5. **Index:** add a row to the table in `docs/features/README.md`.
6. **Track:** move the item to **Done** in `docs/implementation/status.md`, link its feature doc and flow doc, and update **Last updated**.
7. **Commit:** stage the completed feature (code + feature doc + flow update + status) and commit using [Conventional Commits](https://www.conventionalcommits.org/):
   - Format: `<type>(<scope>): <subject>` (e.g. `feat(auth): add email and phone sign-up`)
   - Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `perf`, `test`, `build`, `ci`
   - Use `!` or a `BREAKING CHANGE:` footer for breaking changes.
   - Keep commits feature-sized — never batch unrelated features into one commit.

### Bug Report & Fix Workflow

1. **Assign ID:** pick the next sequential ID (`BUG-001`, `BUG-002`, ...) from `docs/bugs/README.md`.
2. **Report:** create `docs/bugs/BUG-NNN-<slug>.md` with status **Open**, severity, reproduction steps, expected vs actual behavior, and links to the affected feature(s) and flow step(s).
3. **Index & track:** add the row to `docs/bugs/README.md`, list open bugs under the **Active Bugs** section of `docs/implementation/status.md`, and cross-link the bug from the affected feature doc (`## Related bugs`) and flow step (if it breaks a journey).
4. **Fix:** update the bug's status to **In Progress** when work starts. Implement the smallest clean fix and verify both the original reproduction and adjacent edge cases.
5. **Close:** update status to **Fixed** (or **Won't Fix** with reason), fill in **Root cause**, **Fix summary**, **Verification**, and **Fixed in** commit/PR ref. Update `docs/bugs/README.md`, remove from Active Bugs (or update status) in `docs/implementation/status.md`, and update the link status in affected feature/flow docs (including **Last updated**).
6. **Commit:** stage the fix + updated bug/status/cross-linked docs as `fix(<scope>): <subject> (BUG-NNN)` (or `docs(bugs): ...` when only filing a report).

### App Flow Maintenance Workflow

Build the end-to-end map **alongside** the app rather than after launch:

1. **Seed early:** when starting a project, create `docs/flows/README.md` with the skeleton path from **entry / onboarding** → **core loop** → **final / terminal state** (e.g., completion, cancellation, account deletion, offboarding).
2. **Update per feature:** whenever a feature ships or changes navigation/state transitions, update its `docs/flows/<flow-slug>.md` and update the flow's status (`Planned` → `Partial` → `Live`) in `docs/flows/README.md`.
3. **Reflect reality:** describe actual routes, guards, redirects, empty/error states, and exit states. Mark unbuilt steps `(Planned)` so readers always know what is live today.
4. **Note friction:** when a bug breaks or blocks a step, link `BUG-NNN` directly on that step; update the reference once fixed.

## Templates

### Feature Doc Template (`docs/features/<feature-slug>.md`)

```markdown
# <Feature Name>

- **Status:** Done
- **Completed:** YYYY-MM-DD
- **Scope:** Frontend / Backend / Both
- **Tracker:** [Implementation Status](../implementation/status.md)
- **Flows:** [<Flow Name>](../flows/<flow-slug>.md)

## Overview

Brief description of what the feature does and why it exists.

## Key files

- `path/to/file` — what it does

## Behavior & contracts

Endpoints, collections, routes, UI states, or configuration introduced.

## Verification

How to verify the feature works (commands, manual checks, edge cases).

## Related bugs

- None yet. (Link as `- [BUG-NNN](../bugs/BUG-NNN-<slug>.md) — <short title> (<Status>)`)

## Limitations & follow-ups

Known gaps or next steps not included in this iteration.
```

### Bug Report Template (`docs/bugs/BUG-NNN-<slug>.md`)

```markdown
# BUG-NNN: <Short Descriptive Title>

- **Status:** Open | In Progress | Fixed | Won't Fix
- **Severity:** Critical | High | Medium | Low
- **Reported:** YYYY-MM-DD
- **Fixed:** YYYY-MM-DD (or `—`)
- **Fixed in:** `<commit-hash-or-pr>` (or `—`)
- **Tracker:** [Bugs Index](README.md) · [Implementation Status](../implementation/status.md)
- **Affected features:** [<Feature Name>](../features/<feature-slug>.md)
- **Affected flows:** [<Flow Name> — <Step>](../flows/<flow-slug>.md#<step-anchor>)

## Summary

One-to-two sentence description of the problem and user impact.

## Reproduction steps

1. Start from...
2. Perform...
3. Observe...

## Expected vs actual behavior

- **Expected:** ...
- **Actual:** ...

## Root cause

Brief technical explanation once diagnosed.

## Fix summary

What changed and key files touched (`path/to/file`).

## Verification

How the fix was verified (tests, commands, manual checks, regression cases).

## Notes

Workarounds, follow-ups, or reason if marked **Won't Fix**.
```

### Bugs Index Template (`docs/bugs/README.md`)

```markdown
# Bug Reports

- **Last updated:** YYYY-MM-DD
- **Tracker:** [Implementation Status](../implementation/status.md)

| ID | Title | Severity | Status | Affected Feature | Affected Flow | Reported | Fixed |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [BUG-001](BUG-001-<slug>.md) | <short title> | High | Open | [<feature>](../features/<slug>.md) | [<flow>](../flows/<slug>.md) | YYYY-MM-DD | — |
```

### Master App Flow Template (`docs/flows/README.md`)

````markdown
# App Flows (Onboarding → Final State)

Living map of how users and system actors move through the app from first entry to terminal states. Updated incrementally as each feature ships.

- **Last updated:** YYYY-MM-DD
- **Tracker:** [Implementation Status](../implementation/status.md)

## End-to-End Map

```text
[Entry / First Visit]
   └─► [Onboarding] ──► [Activation / Setup]
                             └─► [Core Loop] ──► [Outcome / Completion]
                                      │
                                      └─► [Exit / Final State: cancel, archive, delete]
```

## Flow Index

| # | Flow | Actor | Status | Key Features | Known Bugs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [Onboarding](onboarding.md) | New User | Partial | [Auth](../features/auth.md) | — |
| 2 | [Core Workflow](core-workflow.md) | User | Planned | — | — |
| 3 | [Completion & Exit](completion-and-exit.md) | User | Planned | — | — |

## State Legend

- **Planned** — mapped, not yet built.
- **Partial** — mix of live and `(Planned)` steps.
- **Live** — implemented and verified end to end.
````

### Individual Flow Template (`docs/flows/<flow-slug>.md`)

```markdown
# <Flow Name>

- **Status:** Planned | Partial | Live
- **Actor:** New User / Authenticated User / Admin / System
- **Last updated:** YYYY-MM-DD
- **Previous flow:** [<Prev>](<prev-slug>.md) (or `Entry point`)
- **Next flow:** [<Next>](<next-slug>.md) (or `Final state`)
- **Master map:** [App Flows](README.md) · [Implementation Status](../implementation/status.md)

## Preconditions

What must be true before entering this flow (auth state, role, feature flag, seed data).

## Steps

### Step 1: <Step Name> *(Live | Planned)*

- **Route / Trigger:** `/path` or event
- **Action:** What the user or system does
- **Next / Branch:** Where success, validation failure, and error states go
- **Feature:** [<Feature Name>](../features/<feature-slug>.md)
- **Known bugs:** None (or `[BUG-NNN](../bugs/BUG-NNN-<slug>.md) — <status>`)

## Exit & Terminal States

Where this flow ends (next flow, saved draft, completion, cancellation, error recovery).

## Edge Cases & Recovery

Empty states, interrupted sessions, expired tokens, permission denials, retries.
```

### Status Tracker Additions (`docs/implementation/status.md`)

Keep `status.md` as the single dashboard linking all three directories:

```markdown
# Implementation Status

- **Last updated:** YYYY-MM-DD
- **Indexes:** [Features](../features/README.md) · [Bugs](../bugs/README.md) · [App Flows](../flows/README.md)

## Features

| Feature | Status | Doc | Flow | Notes |
| :--- | :--- | :--- | :--- | :--- |
| <Feature> | Done | [doc](../features/<slug>.md) | [flow](../flows/<slug>.md) | — |

## Active Bugs

| ID | Summary | Severity | Status | Feature | Flow |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [BUG-001](../bugs/BUG-001-<slug>.md) | <short title> | High | Open | [<feature>](../features/<slug>.md) | [<flow>](../flows/<slug>.md) |

## App Flows

| Flow | Status | Doc |
| :--- | :--- | :--- |
| Onboarding | Partial | [onboarding.md](../flows/onboarding.md) |
```

## Link Hygiene Checklist

- [ ] Every feature doc links to its flow(s), tracker, and any related bugs.
- [ ] Every bug report has a unique `BUG-NNN` ID, accurate fix status, and links to affected feature(s) and flow step(s).
- [ ] Every flow step marks `Live` vs `(Planned)` honestly and links its implementing feature doc(s).
- [ ] `docs/README.md`, `docs/implementation/status.md`, and the three folder `README.md` indexes use valid relative links with zero orphan files.
- [ ] **Last updated** dates match the latest change whenever a feature ships, a bug changes status, or a flow is updated.
