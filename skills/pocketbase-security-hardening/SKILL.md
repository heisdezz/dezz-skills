---
name: pocketbase-security-hardening
description: Harden PocketBase Go backends against REST privilege escalation, weak validation, silent write failures, unsafe file exposure, and null JSON slices. Framework-agnostic patterns for securing owner-writable collections and custom admin endpoints.
---

# PocketBase Security Hardening

Whenever a PocketBase collection grants owner-level write rules (e.g. `id = @request.auth.id` on `users` or `seller = @request.auth.id` on `listings`), **clients can PATCH any field in that collection via REST** unless blocked by server-side hooks.

## 1. Protect Privileged Fields via `*Request` Hooks

Use `OnRecordCreateRequest` and `OnRecordUpdateRequest` to lock down entitlements, trust flags, moderation state, and server-computed analytics:

- **On create (non-admin):** force safe defaults (`role = "user"`, `plan = "free"`, `verificationTier = 0`, `suspended = false`, `views = 0`, `badges = []string{}`).
- **On update (non-admin):** restore every privileged field from `e.Record.Original()`.
- **Internal handlers keep working:** Go code calling `app.Save()` or `app.SaveNoValidate()` bypasses `*Request` hooks automatically.

```go
func isAdminRequest(e *core.RecordRequestEvent) bool {
	if e.HasSuperuserAuth() {
		return true
	}
	return e.Auth != nil && e.Auth.GetString("role") == "admin"
}

var privilegedUserFields = []string{
	"role", "plan", "planStatus", "planPeriodEnd",
	"boostCredits", "verificationTier", "verificationExpiresAt",
	"suspended", "suspendedReason",
}

func RegisterSecurityHooks(app core.App) {
	app.OnRecordCreateRequest("users").BindFunc(func(e *core.RecordRequestEvent) error {
		if !isAdminRequest(e) {
			e.Record.Set("role", "user")
			e.Record.Set("plan", "free")
			e.Record.Set("planStatus", "active")
			e.Record.Set("planPeriodEnd", "")
			e.Record.Set("boostCredits", 0)
			e.Record.Set("verificationTier", 0)
			e.Record.Set("verificationExpiresAt", "")
			e.Record.Set("suspended", false)
			e.Record.Set("suspendedReason", "")
		}
		return e.Next()
	})

	app.OnRecordUpdateRequest("users").BindFunc(func(e *core.RecordRequestEvent) error {
		if !isAdminRequest(e) {
			orig := e.Record.Original()
			for _, field := range privilegedUserFields {
				e.Record.Set(field, orig.Get(field))
			}
		}
		return e.Next()
	})
}
```

Apply the same pattern to domain collections (`badges`, `featured`, `isBoosted`, `boostExpiresAt`, `sponsoredLabel`, `paymentLinkDisabled`, `paymentLinkDisabledReason`, `views`, `uniqueViews`, `outboundClicks`, `flaggedReason`, `autoCheckNotes`).

## 2. Admin / Superuser Route Guard Middleware

Bind one reusable middleware to your admin route group supporting both app-level admins and PocketBase superusers:

```go
func requireAdmin() *hook.Handler[*core.RequestEvent] {
	return &hook.Handler[*core.RequestEvent]{
		Id: "appRequireAdmin",
		Func: func(e *core.RequestEvent) error {
			if e.Auth == nil {
				return e.UnauthorizedError("Sign in required.", nil)
			}
			if e.HasSuperuserAuth() || e.Auth.GetString("role") == "admin" {
				return e.Next()
			}
			return e.ForbiddenError("Admin access required.", nil)
		},
	}
}

group := se.Router.Group("/api/app/admin")
group.Bind(requireAdmin())
```

Always return `401` when unauthenticated and `403` when authenticated without admin privileges.

## 3. Strict Validation, Self-Guards & State Hygiene

Enforce these rules on every mutating admin or domain endpoint:

1. **Validate every enum and numeric bound:** reject unknown statuses/decisions/roles/plans and negative counters (`boostCredits < 0`) with `400 Bad Request`.
2. **Require reasons for adverse actions:** reject missing `note` when rejecting verification/applications, or missing `reason` when disabling a link.
3. **Prevent self-lockout:** reject admin self-demotion and self-suspension (`targetID == e.Auth.Id`).
4. **Clear stale fields on inverse transitions:**
   - Unsuspending a user clears `suspendedReason`.
   - Re-enabling a link clears `paymentLinkDisabledReason`.
   - Revoking the last badge clears `badgesVerifiedAt`.
   - Granting a paid plan sets `planPeriodEnd` (e.g. default +30 days) and `planStatus = "active"`.
5. **Never ignore `app.Save()` errors:** return structured JSON errors (`{ error: "..." }`) with appropriate status codes (`400`, `401`, `403`, `404`, `409`, `500`).
6. **Parameterize all queries:** always use `dbx.Params` (`{:key}`) instead of string-concatenating user input into filter expressions.
7. **Always initialize slices:** use `make([]map[string]any, 0, len(records))` so empty API lists serialize as `[]` rather than JSON `null`.

## 4. Protected File Streaming (e.g. KYC Documents)

Never rely on client obscurity for sensitive uploaded files.

- Lock down the collection's REST rules (`nil` or owner/admin-only).
- Stream the file through a dedicated authenticated admin route:
  - Verify `requireAdmin()`.
  - Set `Cache-Control: no-store`.
  - Set `X-Content-Type-Options: nosniff`.
  - Write an audit log entry (`kyc.viewed`) on every access.

## 5. Same-Origin Redirect Guard

Whenever an auth flow accepts a `?redirect=` target, allow only relative same-origin paths starting with a single `/` (reject `//evil.com`, absolute URLs, and login paths to prevent open redirects and loops).

## Verification Checklist

- [ ] Unauthenticated requests to admin endpoints return `401`; non-admin users return `403`.
- [ ] Locked internal collections (e.g. audit logs) return `403` on direct REST access.
- [ ] Regular user `PATCH /api/collections/users/records/{self}` cannot modify `role`, `plan`, `boostCredits`, `verificationTier`, or `suspended`.
- [ ] Owner `PATCH` on domain records cannot modify `featured`, `badges`, `views`, or `paymentLinkDisabled`.
- [ ] Admin cannot demote or suspend their own account.
- [ ] Invalid enums and negative counters return `400`.
- [ ] Empty list endpoints return `items: []` (not `null`).
- [ ] Sensitive file downloads emit `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, and an audit record.
