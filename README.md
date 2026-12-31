# dezz-skills

A collection of reusable [Agent Skills](https://agentskills.io/) for PocketBase, React, full-stack architecture, marketplace patterns, and repository workflows. Every skill lives in `skills/<name>/SKILL.md` so it can be installed directly into Claude Code, OpenCode, Codex, Cursor, Antigravity, or any tool that reads standard `SKILL.md` folders.

## Install

### Using the Skills CLI (recommended)

Install all skills:

```bash
npx skills add heisdezz/dezz-skills
```

Install a single skill:

```bash
npx skills add heisdezz/dezz-skills --skill pocketbase-react
```

Install globally (available across all projects):

```bash
npx skills add heisdezz/dezz-skills -g
```

List available skills without installing:

```bash
npx skills add heisdezz/dezz-skills --list
```

### Manual copy (any agent)

Clone or download this repo and copy any folder under `skills/` into your agent's skills directory:

| Tool | Project path | Global path |
| :--- | :--- | :--- |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` |
| Codex / generic Agents | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `.cursor/skills/` | `~/.cursor/skills/` |

Example:

```bash
git clone --depth 1 https://github.com/heisdezz/dezz-skills.git /tmp/dezz-skills
mkdir -p .claude/skills
cp -r /tmp/dezz-skills/skills/pocketbase-react .claude/skills/
```

## Available skills

### Framework-specific (React)

| Skill | Description |
| :--- | :--- |
| [`react-tanstack-setup`](./skills/react-tanstack-setup/SKILL.md) | Backend-agnostic React / TanStack Start setup: per-request `QueryClient`, Axios client factory & error formatting, Zustand hydration-safe auth mirror, protected routes with safe redirects, React Hook Form + Zod, shadcn/ui + ReUI, authenticated `Blob` file previews, server-paginated TanStack Tables with URL state, and `tsgo`. |
| [`react-api-integration`](./skills/react-api-integration/SKILL.md) | Simple SSR-safe Axios client, probe-first `extract_message` helper for backend response/error envelopes, per-domain TanStack Query folders, URL `searchParams` (not `useState`) for GET params, and living `docs/api/` docs covering endpoints, relations, and request flows. |
| [`pocketbase-react`](./skills/pocketbase-react/SKILL.md) | Integrating PocketBase with React / TanStack Start: SSR-safe clients, dual SDK/Axios access, TanStack Query, Zustand auth mirroring, protected routes, dual admin/superuser login, React Hook Form + Zod, file previews, and server-paginated TanStack Tables. |

### Framework-agnostic

| Skill | Description |
| :--- | :--- |
| [`pocketbase-go-scaffold`](./skills/pocketbase-go-scaffold/SKILL.md) | Extending PocketBase as a Go library (no prebuilt binary) with automigrations, shared `app.config.json`, non-destructive metadata/SMTP sync, and dev scripts. |
| [`pocketbase-security-hardening`](./skills/pocketbase-security-hardening/SKILL.md) | Field-level write protection via `*Request` hooks, admin/superuser RBAC, strict validation, protected file streaming, and safe JSON/SQL handling. |
| [`pocketbase-public-views`](./skills/pocketbase-public-views/SKILL.md) | Exposing privacy-safe read-only profiles and public data via PocketBase SQL view collections while keeping base auth collections owner-only. |
| [`pocketbase-auth-otp`](./skills/pocketbase-auth-otp/SKILL.md) | Routing PocketBase auth emails to frontend routes and implementing rate-limited, bcrypt-hashed phone OTP verification with a console dev fallback. |
| [`pocketbase-admin-audit-pagination`](./skills/pocketbase-admin-audit-pagination/SKILL.md) | Immutable audit logging, standardized pagination/filter/sort contracts, N+1-free batch record loading, and composite SQLite indexes. |
| [`marketplace-trust-and-moderation`](./skills/marketplace-trust-and-moderation/SKILL.md) | Two-level verification tiers/badges, listing lifecycle & automated checks, off-platform payment interstitials, messaging guardrails, plans/boosts/forfeiture, moderation UX, and policy pages. |
| [`feature-doc-and-status-workflow`](./skills/feature-doc-and-status-workflow/SKILL.md) | Lightweight per-feature docs, bug reports with fix status (`docs/bugs/`), living onboarding-to-final-state app flows (`docs/flows/`), cross-linked status tracking, and Conventional Commits. |
| [`modular-architecture-and-reuse`](./skills/modular-architecture-and-reuse/SKILL.md) | Framework-agnostic separation of concerns, clean file splitting, reuse-first audits, preferring proven packages over custom code, and lightweight custom UI component docs (`docs/components/`) that plug into `feature-doc-and-status-workflow`. |
| [`universal-agent-orchestrator`](./skills/universal-agent-orchestrator/SKILL.md) | Platform-independent provider-first model and agent selection, scoped task delegation, automatic native & cross-provider fallback, context transfer, and independent result review with synergy hooks for `feature-doc-and-status-workflow` and `modular-architecture-and-reuse`. |
| [`commit-convention`](./skills/commit-convention/SKILL.md) | Conventional Commits format, semantic version bump rules, breaking change syntax, and PR title conventions. (Original [`commit.md`](./commit.md) is kept at the repo root.) |

## Contributing

To add a skill:

1. Create `skills/<kebab-case-name>/SKILL.md` with YAML frontmatter containing `name` (matching the folder name) and `description`.
2. Keep each skill focused and self-contained without repo-specific paths.
3. Add it to the table above and commit using Conventional Commits.
