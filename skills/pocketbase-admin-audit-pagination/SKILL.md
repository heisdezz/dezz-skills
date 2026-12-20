---
name: pocketbase-admin-audit-pagination
description: Build immutable admin audit logs, standardized paginated/filterable API contracts, N+1-free batch record loading, and SQLite-safe composite indexes in PocketBase Go backends. Framework-agnostic backend pattern.
---

# PocketBase Admin Audit Logs & Pagination

Patterns for operational/admin APIs that stay fast, traceable, and consistent as data grows.

## 1. Immutable Audit Log Collection

Create `admin_audit_logs` with **all REST rules set to `nil`** (inaccessible via direct PocketBase REST API; exposed only through a guarded `/admin/audit` endpoint).

| Field | Type | Notes |
| :--- | :--- | :--- |
| `actor` | Relation (`users`) | Leave empty when acted on by a `_superusers` account |
| `actorEmail` | Text | Snapshot preserved if actor is deleted |
| `action` | Text | Dotted verb, e.g. `verification.approved`, `listing.removed`, `user.suspended`, `kyc.viewed` |
| `targetType` | Text | Domain entity (`verification`, `listing`, `badge`, `report`, `user`, `link`, `plan`) |
| `targetId` | Text | Target record ID |
| `summary` | Text | Short human-readable description |
| `reason` | Text | Optional moderator note or reason |
| `before` | JSON | Previous relevant state snapshot |
| `after` | JSON | Updated relevant state snapshot |
| `created` | Autodate | Indexed for descending log view |

Log **every** mutating admin action and **sensitive reads** (such as viewing KYC documents). Record both `before` and `after` snapshots so diffs can be inspected later.

```go
func logAdminAction(app core.App, e *core.RequestEvent, entry auditEntry) {
	col, err := app.FindCollectionByNameOrId("admin_audit_logs")
	if err != nil {
		app.Logger().Warn("admin_audit_logs collection missing", "error", err)
		return
	}
	rec := core.NewRecord(col)
	if e.Auth != nil {
		if !e.HasSuperuserAuth() {
			rec.Set("actor", e.Auth.Id)
		}
		rec.Set("actorEmail", e.Auth.Email())
	}
	rec.Set("action", entry.Action)
	rec.Set("targetType", entry.TargetType)
	rec.Set("targetId", entry.TargetID)
	rec.Set("summary", entry.Summary)
	rec.Set("reason", entry.Reason)
	if entry.Before != nil {
		rec.Set("before", entry.Before)
	}
	if entry.After != nil {
		rec.Set("after", entry.After)
	}
	if err := app.Save(rec); err != nil {
		app.Logger().Warn("failed to write admin audit log", "action", entry.Action, "error", err)
	}
}
```

Also track `reviewedBy` / `resolvedBy` (Relation → `users`) and `reviewedAt` / `resolvedAt` on queue collections themselves.

## 2. Standard Pagination, Filter & Sort Contract

Use the same query parameters and response envelope across every list endpoint:

**Query params:**
- `page` — default `1`, minimum `1`
- `perPage` — default `20`, capped at `100`
- `q` — trimmed search string (always parameterized via `dbx.Params`)
- `sort` — validated against a **per-endpoint whitelist** (prefix `-` for descending)
- Endpoint-specific facet filters (`status`, `tier`, `plan`, `kind`, `severity`, `targetType`, etc.)

**Response envelope:**
```json
{
  "items": [],
  "page": 1,
  "perPage": 20,
  "totalItems": 0,
  "totalPages": 0
}
```

Always coerce `nil` item slices to `[]map[string]any{}` so empty results serialize as `[]` (never `null`).

## 3. N+1-Free Batch Loading (SQLite-Safe)

Never call `app.FindRecordById` inside a loop over paginated results. Collect unique foreign IDs and batch-load them in chunks of **100** to stay safely under SQLite parameter limits:

```go
func loadRecordsMap(app core.App, collection string, ids []string) map[string]*core.Record {
	res := make(map[string]*core.Record)
	seen := make(map[string]struct{}, len(ids))
	unique := make([]string, 0, len(ids))
	for _, id := range ids {
		if id == "" {
			continue
		}
		if _, ok := seen[id]; ok {
			continue
		}
		seen[id] = struct{}{}
		unique = append(unique, id)
	}
	for i := 0; i < len(unique); i += 100 {
		end := min(i+100, len(unique))
		chunk := unique[i:end]
		parts := make([]string, len(chunk))
		params := dbx.Params{}
		for j, id := range chunk {
			key := "id" + strconv.Itoa(j)
			parts[j] = "id = {:" + key + "}"
			params[key] = id
		}
		records, err := app.FindRecordsByFilter(collection, strings.Join(parts, " || "), "", len(chunk), 0, params)
		if err != nil {
			continue
		}
		for _, r := range records {
			res[r.Id] = r
		}
	}
	return res
}
```

## 4. Safe JSON Array Field Helpers

PocketBase stores JSON array fields (like `badges`, `skills`, `tags`) as serialized strings when read via `GetString`. Parse defensively and return `[]string{}` on empty/invalid input so API consumers always receive arrays rather than raw JSON strings or `null`.

## 5. Composite Index Checklist

Add indexes aligned with queue sorting, ledger filters, and analytics lookups:
- `admin_audit_logs`: `(action)`, `(targetType, targetId)`, `(actor)`, `(created)`
- `reports`: `(status, severity, created)`
- Queue collections (verification/badges): `(status, created)`
- Catalog/listings: `(status, featured, created)`
- Ledgers/billing: `(kind, status, created)`
- Click/event logs: `(listing, created)`, `(domain, created)`

## Checklist

- [ ] `admin_audit_logs` has all REST rules set to `nil`.
- [ ] Every mutation and sensitive document read writes an audit entry with `actorEmail` snapshot.
- [ ] List endpoints whitelist `sort`, cap `perPage` at `100`, parameterize `q`, and return `items: []`.
- [ ] Related records are batch-loaded via `loadRecordsMap` in chunks of 100.
- [ ] JSON array fields are parsed into proper JSON arrays in API responses.
