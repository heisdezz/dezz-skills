---
name: feature-doc-and-status-workflow
description: Lightweight repository workflow for documenting completed features individually, tracking In Progress / Done / Pending status in one place, and committing feature-sized Conventional Commits. Framework-agnostic.
---

# Feature Documentation & Status Workflow

Keep project documentation accurate and low-friction without heavy process overhead.

## Directory Layout

```text
docs/
├── README.md                  # High-level docs index
├── getting-started.md         # Prerequisites, env, install, dev scripts
├── architecture.md            # Directory layout, stack table, key integrations
├── configuration.md           # Shared config fields and env vars
├── features/
│   ├── README.md              # Index table of all completed features + template
│   └── <feature-slug>.md      # One doc per completed feature
└── implementation/
    ├── README.md              # Status definitions & update workflow
    └── status.md              # Single-source-of-truth tracker
```

## Status Definitions

| Status | Meaning |
| :--- | :--- |
| **In Progress** | Actively being built right now; not yet verified. |
| **Done** | Implemented, verified, and documented with a feature doc in `docs/features/`. |
| **Pending** | Planned and not yet started (split into MVP vs Later if helpful). |

## Per-Feature Workflow

1. **Start:** move the item from **Pending** to **In Progress** in `docs/implementation/status.md`.
2. **Verify:** run type checks, builds, and targeted smoke tests for the feature's edge cases.
3. **Document:** create `docs/features/<feature-slug>.md` using the template below.
4. **Index:** add a row to the table in `docs/features/README.md`.
5. **Track:** move the item to **Done** in `docs/implementation/status.md`, link to its feature doc, and update **Last updated**.
6. **Commit:** stage the completed feature (code + docs) and commit using [Conventional Commits](https://www.conventionalcommits.org/):
   - Format: `<type>(<scope>): <subject>` (e.g. `feat(auth): add email and phone sign-up`)
   - Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `perf`, `test`, `build`, `ci`
   - Use `!` or a `BREAKING CHANGE:` footer for breaking changes.
   - Keep commits feature-sized — never batch unrelated features into one commit.

## Feature Doc Template

```markdown
# <Feature Name>

- **Status:** Done
- **Completed:** YYYY-MM-DD
- **Scope:** Frontend / Backend / Both

## Overview

Brief description of what the feature does and why it exists.

## Key files

- `path/to/file` — what it does

## Behavior & contracts

Endpoints, collections, routes, UI flows, or configuration introduced.

## Verification

How to verify the feature works (commands, manual checks, edge cases).

## Limitations & follow-ups

Known gaps or next steps not included in this iteration.
```
