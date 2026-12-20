---
name: commit-convention
description: Write commit messages and pull request titles using Conventional Commits with semantic version bump rules, breaking change declarations, and a standard template. Use when committing code or writing PR titles.
---

# Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/).

The commit history is used to determine the next semantic version automatically. All commits merged into the primary development branch must follow the format below.

## Format

```text
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

- **type** — required; one of the supported types listed below.
- **scope** — optional identifier for the area affected, e.g. `core`, `ui`, `api`, `storage`, `settings`, or `ci`.
- **subject** — imperative present tense, lowercase, no trailing period, at most 72 characters.
- **body** — optional; explain why the change was made, not simply what changed.
- **footer** — optional; issue references or a `BREAKING CHANGE:` declaration.

## Types and Their Effect on the Version

| Type | Use for | Release |
| --- | --- | --- |
| `feat` | Introducing a new feature or capability | **minor** (`0.1.0 → 0.2.0`) |
| `fix` | Correcting a bug or unintended behaviour | **patch** (`0.1.0 → 0.1.1`) |
| `perf` | Improving performance or resource efficiency | **patch** |
| `revert` | Reverting a previous change | **patch** |
| `docs` | Documentation-only changes | none |
| `chore` | Maintenance, dependencies, and housekeeping | none |
| `style` | Formatting or whitespace changes without behavioural impact | none |
| `refactor` | Restructuring or improving implementation without changing behaviour | none |
| `test` | Adding or modifying tests | none |
| `build` | Build system, packaging, or toolchain changes | none |
| `ci` | Continuous integration and delivery configuration changes | none |

Any commit marked as breaking triggers a **major** version bump (`0.1.0 → 1.0.0`), regardless of its type.

## Breaking Changes

Breaking changes must be identified using either of the following methods.

**1. Add `!` after the type or scope:**

```text
feat(api)!: replace the response payload format
```

**2. Include a `BREAKING CHANGE:` footer:**

```text
refactor(storage): rename history fields

BREAKING CHANGE: existing data requires migration.
```

Both methods may also be used together.

## How Versioning Works

The release automation determines the next version using the following process:

1. **Determine the baseline:** Use the latest `vX.Y.Z` release tag. If no release tag exists, use the version declared in the project's release configuration.
2. **Inspect commits:** Scan all commits since the baseline and identify their versioning impact.
3. **Determine the highest bump:** Apply the highest version increment found across all commits (`major > minor > patch`).
4. **Skip unnecessary releases:** If no commit requires a version increment, no release is created.
5. **Publish the release:** If a version increment is required, update the build version, create a release tag (`vX.Y.Z`), and publish the release with the appropriate platform artifacts.

Multiple commits requiring the same increment are consolidated into a single release:

- Multiple `fix` commits produce one patch release.
- Multiple `feat` commits produce one minor release.
- A combination of `feat` and `fix` commits produces one minor release.
- Any breaking change produces a major release, regardless of other commits.

## Examples

```text
feat(history): restore the previous response when opening a request
fix(sidebar): keep request entries interactive after searching
perf(history): reduce unnecessary data retrieval
docs: document the release workflow
refactor(ui)!: replace the request panel with a split layout
```

## Commit Message Template

Use the following template when writing commit messages:

```text
<type>(<scope>): <subject>

<why this change is needed>

<issue reference or BREAKING CHANGE: ...>
```

## Pull Request Titles

Pull request titles should follow the same `<type>(<scope>): <subject>` convention.

This is particularly important when using squash merges, as the pull request title becomes the resulting commit message in the primary development branch.

All contributors are responsible for ensuring their commit messages accurately describe the changes and follow this convention.
