---
name: pocketbase-go-scaffold
description: Scaffold PocketBase as an embedded Go library (no prebuilt binary) with auto-registered Go migrations, a single shared app.config.json consumed by frontend and backend, non-destructive metadata/SMTP sync, and unified dev scripts. Framework-agnostic for any frontend.
---

# PocketBase Go Scaffold & Shared Config

Extend `github.com/pocketbase/pocketbase` directly as a Go library instead of committing or distributing a prebuilt PocketBase binary. Works with any frontend framework.

## Directory Layout

```text
project/
├── app.config.json           # Single source of truth for app metadata (frontend + backend)
├── .env.example              # API URL, optional config path, mail/SMS/payment env vars
├── .gitignore                # Ignore backend/pb_data/ and compiled Go binaries
├── backend/
│   ├── go.mod
│   ├── main.go               # Entry point, hooks, routes, metadata/SMTP sync
│   ├── internal/appconfig/   # Loader for app.config.json
│   ├── internal/api/         # Custom route & hook registrations
│   ├── migrations/           # Go migrations (imported for side effects)
│   │   └── doc.go            # Placeholder so empty package compiles
│   └── pb_public/            # Optional static assets
└── frontend/ (or src/)       # Any frontend consuming app.config.json + /api/*
```

> **Module path note:** PocketBase v0.40.6 is pinned from `github.com/pocketbase/pocketbase`. Future releases after v0.40.6 move to `ganigeorgiev.com/pocketbase/pocketbase`.

## 1. Shared `app.config.json`

Keep rebrandable app metadata in one root JSON file read by both frontend and backend:

- Identity: `name`, `shortName`, `tagline`, `description`, `version`
- Routing & URLs: `url` (public frontend URL), `apiUrl` (default backend URL when env override is unset)
- Localization: `locale` (e.g. `en-NG`), `currency` (e.g. `NGN`)
- Contact & links: `supportEmail`, `links.github`, `links.x`, `links.docs`
- Legal: `legal.companyName`, `legal.termsUrl`, `legal.privacyUrl`

In Go (`internal/appconfig/appconfig.go`), resolve the file in this order so running from either the root or `backend/` works:
1. `APP_CONFIG_PATH` environment variable (if set)
2. `../app.config.json`
3. `app.config.json`

Expose the parsed config at `GET /api/app-info` (`200 OK`) for runtime inspection.

## 2. Entry Point (`backend/main.go`)

Wire PocketBase in this order:

1. **Load `.env` optionally** (`godotenv.Load("../.env", ".env")`, ignoring missing file errors).
2. **Load shared config** via `appconfig.Load()`.
3. **Create app** via `pocketbase.New()`.
4. **Register `migratecmd`** with `Automigrate` enabled only when running via `go run`:
   ```go
   import _ "yourmodule/backend/migrations"

   isGoRun := strings.HasPrefix(os.Args[0], os.TempDir())
   migratecmd.MustRegister(app, app.RootCmd, migratecmd.Config{
       Automigrate: isGoRun,
   })
   ```
5. **Register record/security hooks** before `app.Start()` (e.g. validation hooks and privileged-field guards).
6. **Inside `app.OnServe()`**:
   - **Non-destructive metadata sync:** update `settings.Meta.AppName` only if empty or `"Acme"`, and `settings.Meta.AppURL` only if empty or `"http://127.0.0.1:8090"`. Preserve custom Admin UI values.
   - **Optional SMTP sync from env:** populate `settings.SMTP.*` only when `SMTP_HOST`, `SMTP_USER`, and `SMTP_PASS` are present; enable TLS when port is `465`.
   - Register `GET /api/app-info` and domain routes.
   - Optionally run an idempotent dev seed unless `DISABLE_SEED=true`.
   - Serve optional static files from `./pb_public`:
     ```go
     se.Router.GET("/{path...}", apis.Static(os.DirFS("./pb_public"), false))
     ```
7. **Start** with `app.Start()`.

## 3. Environment Variables

| Variable | Scope | Purpose |
| :--- | :--- | :--- |
| `APP_CONFIG_PATH` | Backend | Optional override path to `app.config.json` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | Backend | Optional SMTP configuration synced on startup |
| `SMTP_SENDER_NAME` / `SMTP_SENDER_ADDRESS` | Backend | Fallback sender overrides (defaults to `cfg.Name` / `cfg.SupportEmail`) |
| `DISABLE_SEED` | Backend | Set to `true` to skip idempotent dev seeding |
| `<FRONTEND_PREFIX>_PB_URL` | Frontend | Overrides `app.config.json` `apiUrl` |

Note: Restart the Go backend after changing `app.config.json` or `.env`.

## 4. Standard Scripts & Hygiene

Provide scripts (in `package.json`, `Makefile`, or `justfile`) for:
- `pb:dev` — `cd backend && go run . serve` (serves API on `127.0.0.1:8090`, Admin UI at `/_/`)
- `pb:tidy` — `cd backend && go mod tidy`
- `pb:migrate` — `cd backend && go run . migrate`
- `pb:build` — compile binary to `backend/<app>-server` (gitignored)
- `dev:all` — run backend and frontend concurrently with prefixed logs

Ensure `.gitignore` excludes:
- `backend/pb_data/`
- compiled backend binaries (`backend/<app>-server`)
- `.env`

## Checklist

- [ ] No prebuilt PocketBase binary is committed.
- [ ] `backend/migrations` is imported with `_` for side effects.
- [ ] `Automigrate` is gated on `go run` (`strings.HasPrefix(os.Args[0], os.TempDir())`).
- [ ] Startup sync preserves customized Admin UI `Meta.AppName` and `Meta.AppURL`.
- [ ] `GET /api/app-info` returns the parsed `app.config.json`.
- [ ] `pb_data/` and compiled binaries are gitignored.
