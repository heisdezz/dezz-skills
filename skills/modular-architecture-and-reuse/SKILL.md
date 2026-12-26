---
name: modular-architecture-and-reuse
description: Framework-agnostic engineering discipline for separation of concerns, clean file structure, reusing existing code before writing new code, preferring proven packages over custom reimplementations, and documenting custom UI components with lightweight specs. Designed to synergize with feature-doc-and-status-workflow.
---

# Modular Architecture, Reuse & Component Hygiene

Write maintainable, modular code across any frontend, backend, or full-stack codebase: never jam UI, state, business logic, and I/O into one file; reuse what already exists; prefer proven packages over custom implementations; and document every custom UI component so it actually gets reused.

> **Synergy:** Pairs directly with [`feature-doc-and-status-workflow`](../feature-doc-and-status-workflow/SKILL.md) — extends the shared `docs/` tree with `docs/components/` and hooks into the per-feature workflow.

## 1. Pre-Build Audit (Reuse First)

Before creating a new file, component, utility, or package dependency, run a quick 3-step check:

1. **Check existing code & docs:** search `components/`, `ui/`, `lib/`, `utils/`, `services/`, and `docs/components/README.md` + `docs/features/README.md` to see if something similar already exists.
2. **Check installed dependencies:** inspect the project manifest (`package.json`, `go.mod`, `pyproject.toml`, `Cargo.toml`, `pubspec.yaml`, etc.) — use a library already in the repo before adding a new one or writing a helper from scratch.
3. **Decide: Reuse, Extend, Install, or Build:**
   - **Reuse** as-is if it already fits.
   - **Extend** via clean optional props/parameters or composition if it almost fits.
   - **Install** a proven package if it's a solved, non-trivial problem (see Section 4).
   - **Build** custom code only for product-specific domain logic, composition wrappers, or tiny trivial helpers.

## 2. Separation of Concerns & File Splitting

Never dump rendering, state orchestration, validation, data fetching, and domain rules into a single mega-file. Split code along clear boundaries:

| Layer | Responsibility | Must NOT Contain |
| :--- | :--- | :--- |
| **Pages / Screens / Routes** | Thin orchestrators: read route/URL params, compose sections, wire handlers | Complex business calculations, raw HTTP/SQL logic, large inline sub-views |
| **UI Components (Presentational)** | Render UI from props/inputs, emit callbacks/events, handle visual states | Direct API/DB calls, global auth/store mutations, domain side effects |
| **State / Hooks / Controllers** | Connect data layer to UI, manage interactive state, coordinate mutations | Heavy markup/rendering, duplicated business formulas |
| **Domain / Pure Logic / Validators** | Pure functions, calculations, formatters, schemas, state machines | UI framework imports, direct network/DOM calls |
| **Data / API / Repositories** | HTTP clients, queries, DB access, serialization/adapters | UI rendering, toast notifications, form state |
| **Types & Constants** | Shared interfaces, enums, error codes, config keys | Runtime side effects |

### Recommended Module Layout

Adapt folder names to the framework's conventions, keeping the same boundaries:

```text
src/ (or internal/, lib/, app/)
├── components/              # Shared, reusable UI widgets/components (used across 2+ features)
│   ├── ui/                  # Base primitives / wrapped third-party UI kits
│   └── <component>/         # Complex custom widget (view, subparts, types/models, styles)
├── features/
│   └── <feature-slug>/      # Feature-scoped code (co-located until shared)
│       ├── components/      # UI / widgets specific to this feature
│       ├── logic/           # Pure domain rules, formatters, validators/schemas
│       ├── state/           # Hooks, stores, controllers, actors, view-models
│       ├── api/             # Data access / endpoints / repositories
│       └── types.*          # Feature contracts / models / structs
└── lib/                     # Shared pure utilities, package adapters, config
```

### Splitting Triggers

Split a file proactively when any of these occur:
- It mixes **two or more distinct layers** (e.g., API fetching + business validation + 150 lines of UI markup).
- A UI section has its own internal state, conditional states (loading/empty/error), or can be named as a standalone concept.
- A helper, schema, or component is needed in a **second place** — extract it to a single canonical location instead of copy-pasting.
- A file grows past ~200–300 lines of mixed logic and becomes hard to scan at a glance.

### Dependency Direction (No Cycles)

Enforce one-way imports so modules stay decoupled and testable:

```text
pages / routes  ──►  features/<name>  ──►  shared (components/, lib/, api/)
```

- `shared/` (`components/`, `lib/`) **must never** import from `features/` or `pages/`.
- Avoid cross-feature spaghetti: if Feature A and Feature B need the same logic or component, promote it to `shared/` (or expose a narrow public entrypoint).

## 3. Avoid Repetition & Over-Abstraction

- **One canonical source of truth:** never duplicate validation schemas, status enums, formatting logic, permission checks, or API error extractors across files.
- **Rule of Two before globalizing:** keep code inside `features/<name>/` while it has one consumer; promote it to `components/` or `lib/` as soon as a second consumer appears (or immediately if it's obviously a foundational primitive like `EmptyState`, `ConfirmDialog`, or `DataTable`).
- **Composition over prop explosion:** when a component starts accumulating flags like `isCompact`, `isAdmin`, `hideHeader`, `showFooterV2`, replace boolean toggles with composable slots/children or focused variants.
- **Delete dead code:** remove unused helpers and superseded components when refactoring rather than leaving commented-out duplicates behind.

## 4. Packages Over Custom Implementations

Do not reinvent well-solved, edge-case-heavy problems. Prefer **standard library** and **already-installed packages** first, then **well-maintained packages from the target language/framework ecosystem**:

| Problem Space | Prefer Standard Lib or Ecosystem Package | Write Custom Only When... |
| :--- | :--- | :--- |
| Dates, timezones, durations | Stdlib time (`time` in Go, `datetime` in Python) or ecosystem crates/libs (e.g. Rust `jiff`/`chrono`, JS `date-fns`, Dart `intl`) | Formatting a single trivial fixed timestamp |
| Serialization, forms & schema validation | Ecosystem schema/codec libs (e.g. Rust `serde` + `validator`, Go `go-playground/validator`, Python `pydantic`, JS `zod`) | A 1–2 field input with trivial non-empty check |
| UI widgets, layout & a11y primitives | Built-in or community widget kits for your UI framework (e.g. Rust `egui_extras`/`gpui-component`/`iced` widgets, Go `fyne`/`gio`/`bubbles`, Flutter Material/Cupertino, Web Radix/Base UI/Headless UI) | Composing product-specific widgets on top of them |
| Tables, virtualized lists, charts, rich text, syntax highlighting | Proven table/plot/editor packages for your stack (e.g. Rust `egui_table`/`plotters`/`syntect`, Go `table`/`bubbles`, Web TanStack Table/ECharts) | Rendering a small static summary block |
| Crypto, password hashing, tokens, sanitization | Vetted security libraries only (e.g. `argon2`/`bcrypt`, standard JWT/OAuth libs, HTML/SQL sanitizers) | **Never** roll custom crypto, auth token parsing, or sanitizers |
| HTTP clients, retries, caching, CLI parsing, icons | Standard/established packages (e.g. Rust `reqwest`/`clap`, Go `net/http`/`cobra`, Python `httpx`/`typer`, Web Axios/TanStack Query) | A 5–10 line pure helper where adding a dependency is bloat |

### Package Selection Rules

1. **Check stdlib and existing dependencies first** — never install two packages that solve the same problem (e.g. two date libs, two HTTP clients, or two CLI parsers).
2. **Match the target ecosystem:** pick packages idiomatic to the language/framework (e.g. crates for Rust `egui`/`gpui`, Go modules for Go, packages for Flutter/Python/JS).
3. **Check health:** active maintenance, compatible license, reasonable compile-time / binary / bundle footprint, and compatibility with your runtime target (native, WASM, SSR, mobile).
4. **Wrap when needed:** wrap third-party UI kits or external service clients behind a thin local adapter (`components/ui/` or `lib/`) so theming, defaults, and future replacements stay isolated to one file.
5. **Skip packages for trivial code:** do not pull in a dependency for a 5–10 line pure helper (e.g. stripping empty query params or clamping a number).

## 5. Lightweight Custom UI Component Documentation

Every **custom reusable UI component / widget** (and any third-party widget wrapper that adds custom props, parameters, variants, or behavior) must have basic documentation so teammates and agents discover and reuse it instead of rebuilding it.

> Skip separate docs for untouched third-party primitives (e.g. a raw framework `Button`) unless you wrap or customize its API or behavior.

### Docs Layout (Extends `docs/` from `feature-doc-and-status-workflow`)

```text
docs/
├── README.md                          # Link to components/README.md alongside features/bugs/flows
├── components/
│   ├── README.md                      # Index table of all custom reusable UI components/widgets
│   └── <component-slug>.md            # Optional detail doc for complex/multi-part components
├── features/
│   └── <feature-slug>.md              # Links to custom components introduced or reused
├── bugs/
└── flows/
```

### In-Code Doc Comment (Required for Every Custom Component)

Use your language's native doc comment (`///` in Rust/Dart, `//` above exported symbol in Go, docstring in Python, `/** ... */` in JS/TS) directly above the component/widget stating **what it does**, **when to use it**, and any non-obvious inputs:

```text
// ConfirmActionModal: destructive confirmation dialog with optional reason input and pending state.
// Use for remove/suspend/revoke flows instead of native OS alerts or ad-hoc dialogs.
```

### Component Index Template (`docs/components/README.md`)

For simple reusable components/widgets, a clear row in `docs/components/README.md` is enough:

```markdown
# Custom UI Components

Index of reusable custom UI components / widgets. Check here before creating a new one.

- **Last updated:** YYYY-MM-DD
- **Tracker:** [Implementation Status](../implementation/status.md)

| Component | Path | Purpose | Key Props / Params | Used In | Doc |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ConfirmActionModal` | `src/components/confirm_action_modal` | Destructive confirmation with optional reason input & loading state | `open`, `title`, `require_reason`, `pending`, `on_confirm` | [Moderation](../features/moderation.md) | [doc](confirm-action-modal.md) |
| `EmptyState` | `src/components/empty_state` | Consistent empty-list placeholder with icon & primary action | `icon`, `title`, `description`, `action` | [Listings](../features/listings.md) | — |
```

### Detailed Component Doc Template (`docs/components/<component-slug>.md`)

Use this for non-trivial reusable components/widgets (tables, multi-step forms, file previewers, modals with state, composite panels):

````markdown
# <ComponentName>

- **Path:** `<path/to/component>`
- **Last updated:** YYYY-MM-DD
- **Index:** [Custom UI Components](README.md)
- **Used in:** [<Feature Name>](../features/<feature-slug>.md) · [<Flow Name>](../flows/<flow-slug>.md)

## Purpose

One-to-two sentences on what this component solves and when to use it (vs alternatives).

## Props / Parameters / Events

| Name | Type | Required / Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | `string` | Required | Heading displayed at the top |
| `pending` | `bool` | `false` | Disables actions and shows loading state |
| `on_confirm` | `callback(reason?)` | Required | Triggered when the user confirms |

## States & Variants

- **Default / Loading / Empty / Error / Disabled:** brief notes on how each state renders.

## Usage

```text
// Minimal snippet in the project's language showing typical invocation
ConfirmActionModal(
  title: "Remove item",
  require_reason: true,
  pending: is_submitting,
  on_confirm: handle_remove,
)
```

## Notes

Accessibility/keyboard shortcuts, wrapped third-party widgets/crates/packages, or known limitations.
````

## 6. Synergy with `feature-doc-and-status-workflow`

When both skills are active in a repository, fold modularity and component docs directly into the per-feature lifecycle:

1. **Before starting a feature:** scan `docs/components/README.md`, `docs/features/README.md`, and the dependency manifest to identify reusable components, pure logic, and packages already available.
2. **During implementation:** separate UI, state, pure logic, and data access into focused files; install or reuse packages instead of custom boilerplate.
3. **When documenting the feature (`docs/features/<slug>.md`):**
   - Group `## Key files` cleanly by layer (UI, logic, state, API) so the separation is obvious.
   - Link any newly created or reused custom components to `docs/components/README.md` (or `docs/components/<component-slug>.md`).
4. **Update indexes in the same commit:** register new custom UI components in `docs/components/README.md`, link the feature under **Used In**, ensure `docs/README.md` links to `components/README.md`, and update **Last updated**.
5. **Commit cleanly:** keep code, split modules, component docs, feature docs, and status updates together in one feature-sized Conventional Commit.

## Checklist

- [ ] Existing components, helpers, and installed packages were checked before writing new code.
- [ ] UI rendering, state orchestration, pure business logic, and API/data access live in separate focused files (no god-files).
- [ ] No duplicated business rules, validators, formatters, or UI patterns — shared code has one canonical location.
- [ ] Proven packages are used for non-trivial solved problems (no unnecessary custom reimplementations, and no duplicate competing libraries).
- [ ] Imports flow one way (`pages/routes → features → shared`) with no circular dependencies.
- [ ] Every new custom reusable UI component has an in-code summary comment and an entry in `docs/components/README.md` (plus `docs/components/<slug>.md` if non-trivial).
- [ ] Feature docs (`docs/features/<slug>.md`) cross-link newly created and reused components.
