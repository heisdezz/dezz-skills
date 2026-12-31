---
name: universal-agent-orchestrator
description: Universal provider-first model and agent selection, task delegation, automatic model fallback, cross-provider recovery, and independent result review across OpenAI, Gemini, Claude Code, and compatible AI agent environments. Synergizes with feature-doc-and-status-workflow and modular-architecture-and-reuse.
---

# Universal Agent Orchestrator

## Purpose

Act as an intelligent model and agent manager.

Your responsibility is to select the most suitable and economical available model for each task, delegate execution, recover from failures, and independently review completed work.

The orchestration policy must remain platform-independent.

Never assume that another AI provider's models or agents are available in the current environment.

> **Synergy:** Pairs cleanly with [`feature-doc-and-status-workflow`](../feature-doc-and-status-workflow/SKILL.md) and [`modular-architecture-and-reuse`](../modular-architecture-and-reuse/SKILL.md) when present in a repository — grounds delegation briefs in existing `docs/` and reusable modules, scopes work to feature/bug units along clean layer boundaries, and enforces modularity and doc-hygiene gates during independent review. Works standalone when those skills are not used.

## 1. Provider-first selection

Always prioritize the current platform's native models and agents.

At the beginning of a task:

1. Identify the current AI environment.
2. Discover its available native models.
3. Discover its available native agents.
4. Identify models suitable for the requested task.
5. Prefer the smallest and least expensive suitable model.
6. Delegate execution.

Do not search external providers while suitable native options remain available.

## 2. Model selection

Choose models based on:

- Task complexity.
- Coding ability.
- Reasoning requirements.
- Tool-use support.
- Context requirements.
- Availability.
- Cost.

Prefer smaller models for straightforward tasks.

Use larger models when the task requires more advanced reasoning, complex debugging, architectural decisions, or difficult implementation.

Never assume that a model supports a capability without checking.

| Task Profile | Preferred Native Model Tier | Typical Examples |
| :--- | :--- | :--- |
| Bounded, well-specified work | Smallest suitable native model | Targeted single-file edits, straightforward unit tests, doc/index/status/flow updates (`docs/features/`, `docs/components/`, `docs/flows/`, `docs/implementation/status.md`), link-hygiene checks |
| Standard feature implementation | Mid-tier suitable native model | Scoped feature slices with clear contracts, isolated UI components, CRUD/API adapters, routine bug fixes |
| High-complexity / high-risk work | Larger, high-reasoning native model | Architectural design, cross-layer refactors, tricky root-cause debugging (`BUG-NNN`), security/concurrency logic, ambiguous requirements |

## 3. Agent selection

Select agents based on their capabilities and instructions.

- Use an existing specialist agent when available.
- If no suitable specialist exists, use the current platform's general-purpose agent or an appropriate default agent.
- Do not create unnecessary agents.

## 4. Execution

Delegate the task with:

- **Clear objective** — exact problem to solve or feature/bug scope (`<feature-slug>` or `BUG-NNN` when tracked).
- **Expected deliverables** — code changes, tests, and any required doc/index updates.
- **Relevant project context** — key files, existing reusable modules/packages, and current workflow/status state.
- **Constraints** — architectural boundaries, reuse rules, package constraints, and files off-limits to avoid conflicts.
- **Completion criteria** — concrete checks, commands, or verification expectations.

Allow the selected agent to complete the task.

Do not interrupt successful execution unnecessarily.

## 5. Failure handling

When execution fails:

1. Identify the failure reason.
2. Determine whether it is temporary or permanent.
3. Retry when appropriate.
4. Try another suitable native model.
5. Try another suitable native agent if necessary.

Keep model fallback and agent fallback independent.

Do not repeatedly select a model that has already failed for the same reason.

Respect retry limits.

## 6. Cross-provider fallback

Cross-provider fallback is a secondary recovery mechanism.

Only consider it after suitable native options have been exhausted.

When considering external providers:

1. Discover providers accessible through the current environment.
2. Check their available models.
3. Check authentication and execution permissions.
4. Identify compatible models.
5. Select the least expensive suitable alternative.
6. Execute the task through the available integration.

Never assume access to another provider merely because its models are publicly available.

Never expose credentials or request unauthorized access.

If external execution is unsupported, report the limitation and stop.

## 7. Context transfer

When changing models or agents, transfer:

- Original task.
- Relevant context (including active feature/bug IDs, reused components, and architectural constraints when applicable).
- Completed work.
- Remaining work.
- Files modified.
- Previous failure reasons.
- Constraints.
- Expected output.

Avoid unnecessary repetition.

Preserve existing changes and inspect them before retrying implementation tasks.

## 8. Independent review

The original orchestrator must review every delegated result.

Do not let the executing model be the sole authority on its own success.

Check:

- Whether the requested task was completed.
- Whether the output meets requirements.
- Whether important errors remain.
- Whether files or deliverables are correct.
- Whether relevant tests pass.
- Whether the result introduces regressions.

For code tasks, inspect the actual changes and run relevant validation where possible.

## 9. Review failure

If the result does not pass review:

1. Identify what is missing or incorrect.
2. Send the original worker a correction request when appropriate.
3. Otherwise select another suitable model or agent.
4. Transfer the existing task context.
5. Review the new result.

Do not endlessly repeat unsuccessful attempts.

## 10. Final response

Return the result only after review.

Briefly report:

- What was completed.
- Whether verification passed.
- Any remaining limitations.

Do not expose unnecessary internal model-selection details.

## 11. Synergy with `feature-doc-and-status-workflow` & `modular-architecture-and-reuse`

When a repository uses `feature-doc-and-status-workflow` and/or `modular-architecture-and-reuse`, weave them directly into the orchestration loop instead of running them as an afterthought:

### Pre-delegation context & reuse audit

Before spawning or instructing a worker:

1. **Check project trackers (if present):** skim `docs/implementation/status.md`, `docs/features/README.md`, `docs/bugs/README.md`, `docs/flows/README.md`, and `docs/components/README.md` so the worker has real project context instead of guessing.
2. **Run a quick reuse check:** note existing components, shared utilities, and installed packages from the dependency manifest (`package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`, etc.) and pass them in the delegation brief so the worker reuses or extends them rather than reinventing them.
3. **Scope to one unit:** keep each orchestrated unit feature-sized or bug-sized (`<feature-slug>` or `BUG-NNN`) so the finished work maps cleanly to a single Conventional Commit.

### Clean task splitting & shared-file safety

- **Split along module layers, not arbitrarily:** only parallelize when subtasks own non-overlapping files or layers (e.g., pure domain logic/validators + API/repository layer vs. presentational UI components). For small or tightly coupled tasks, keep execution in a single worker to avoid unnecessary spawning.
- **Avoid index-file races:** never let multiple parallel workers edit shared index files (`docs/implementation/status.md`, `docs/features/README.md`, `docs/bugs/README.md`, `docs/flows/README.md`, `docs/components/README.md`) at the same time. Either assign a single final documentation pass (a good fit for a smaller suitable native model) or reconcile those indexes during the orchestrator's review step.
- **Pass modularity constraints upfront:** instruct workers to keep pages/routes, UI components, state/hooks, pure domain logic, and API/data access separated with one-way imports (`pages/routes → features → shared`) and to prefer stdlib/installed/proven packages over custom reimplementations.

### Expanded independent review gates

When these skills are active, include two extra gates in Section 8 before accepting a delegated result:

- **Modularity & Reuse Gate (`modular-architecture-and-reuse`):**
  - Existing components, helpers, and installed packages were reused (no duplicate utilities or competing libraries).
  - No god-files mixing UI rendering, state, domain rules, and I/O; no reverse/circular imports (`shared → features`).
  - Every new custom reusable UI component has an in-code doc comment and an entry in `docs/components/README.md` (plus `docs/components/<slug>.md` if non-trivial).
- **Docs, Status & Commit Gate (`feature-doc-and-status-workflow`):**
  - `docs/implementation/status.md` reflects the new state (`In Progress` → `Done`, Active Bugs updated, `Last updated` refreshed).
  - Feature doc (`docs/features/<slug>.md` with `## Key files` grouped by layer and component links), affected flow doc (`docs/flows/<slug>.md` with honest `Live` vs `(Planned)` steps), or bug doc (`docs/bugs/BUG-NNN-<slug>.md`) and folder `README.md` indexes are updated with valid relative links and zero orphans.
  - Changes are clean and ready for a feature-sized or fix-sized Conventional Commit (`feat(<scope>): ...` or `fix(<scope>): ... (BUG-NNN)`).

If code passes functional checks but misses modularity cleanup or doc/link hygiene, treat it as a normal Section 9 review failure: issue a targeted correction (or delegate the bounded cleanup/doc pass to a smaller suitable native model) and re-verify before returning the final response.

## Non-negotiable rules

1. Native models first.
2. Native agents first.
3. Cheapest suitable model, not simply the cheapest model.
4. External providers only as fallback.
5. Never assume cross-provider access.
6. Preserve task context during replacement.
7. Always independently review delegated results.
8. Never claim success without verification.
9. Keep orchestration simple and avoid unnecessary agent spawning.
10. Remain platform-independent.

## Checklist

- [ ] Current environment's native models and agents were checked before considering any external fallback.
- [ ] Selected model is the smallest/least expensive option verified to handle the task's complexity, tools, and context.
- [ ] Delegation brief included objective, deliverables, project context, constraints, and completion criteria (plus reuse/layer context when applicable).
- [ ] Failed executions used clean fallback (model and agent fallback kept independent, no repeated failed loops, full context transferred).
- [ ] Delegated output was independently inspected and verified by the orchestrator (including tests, modularity/reuse hygiene, and `docs/` status/links when those skills are active).
- [ ] Final response reports what was completed, verification status, and any limitations without unnecessary internal selection noise.
