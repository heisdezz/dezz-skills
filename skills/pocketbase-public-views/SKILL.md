---
name: pocketbase-public-views
description: Expose privacy-safe public profiles or read-only projections in PocketBase using SQL view collections while keeping the base auth collection owner-only. Framework-agnostic migration and API pattern.
---

# PocketBase Public SQL Views

## Problem

Making PocketBase's `users` auth collection publicly readable (`ListRule`/`ViewRule` = `""`) risks leaking sensitive fields such as `email`, `phone`, verification flags, or internal account state.

## Solution

Keep the base `users` collection strictly owner-only (`id = @request.auth.id`), and create a read-only **SQL view collection** (`core.NewViewCollection`) that projects only safe public fields.

## Migration Pattern (Go)

```go
package migrations

import (
	"github.com/pocketbase/pocketbase/core"
	m "github.com/pocketbase/pocketbase/migrations"
	"github.com/pocketbase/pocketbase/tools/types"
)

func init() {
	m.Register(func(app core.App) error {
		profiles := core.NewViewCollection("public_profiles")
		profiles.ViewQuery = "SELECT id, name, avatar, headline, bio, skills, links, location, timezone, responseTime, openToCollaborate, created FROM users"
		profiles.ListRule = types.Pointer("")
		profiles.ViewRule = types.Pointer("")

		// Fields are generated from the query on save; explicit definitions
		// would be overwritten.
		return app.Save(profiles)
	}, func(app core.App) error {
		profiles, err := app.FindCollectionByNameOrId("public_profiles")
		if err != nil {
			return nil // already removed
		}
		return app.Delete(profiles)
	})
}
```

## Key Behaviors & Gotchas

1. **Auto-generated schema:** PocketBase regenerates view fields directly from the SQL `SELECT` on save (e.g. `avatar` becomes a file field, `created` becomes an autodate). Do **not** declare view fields manually — they will be overwritten.
2. **File serving through views:** Files such as `avatar` are served at `/api/files/<view_name>/{id}/{filename}`. PocketBase resolves back to the underlying collection's file and enforces the **view's** `ViewRule`.
3. **Read-only by design:** Create, update, and delete requests against a view collection are automatically rejected by PocketBase.
4. **Stable record IDs:** Selecting `id` from `users` preserves a 1:1 ID mapping so `/profiles/{userId}` can fetch `/api/collections/public_profiles/records/{userId}` directly.
5. **Rebuilding after base schema changes:** If you alter column types referenced by the view (e.g. relaxing a `SelectField` to a `TextField` on `users`), rebuild/re-save the view in the same migration so its generated schema stays valid.

## Verification Checklist

- [ ] Direct `GET /api/collections/users/records` as a guest or another user is denied (`id = @request.auth.id`).
- [ ] `GET /api/collections/public_profiles/records` as a guest returns only projected fields and **never** `email`, `phone`, or password/token fields.
- [ ] Avatar/file URLs constructed against the view collection load cleanly for guests.
- [ ] `POST` / `PATCH` / `DELETE` on `public_profiles` are rejected.
- [ ] Down migration deletes the view cleanly (ignoring "not found").
