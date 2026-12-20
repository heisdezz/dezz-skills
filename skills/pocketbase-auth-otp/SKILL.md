---
name: pocketbase-auth-otp
description: Route PocketBase auth emails (verification, password reset) to custom frontend routes and implement rate-limited, bcrypt-hashed phone OTP verification with a pluggable SMS sender and gated dev-mode code output. Framework-agnostic backend pattern.
---

# PocketBase Auth Emails & Phone OTP

## 1. Redirect Built-in Auth Emails to Your App

By default PocketBase's verification and reset templates link to PocketBase's own UI. Override them via a Go migration to point at your frontend routes:

```go
users, err := app.FindCollectionByNameOrId("users")
if err != nil {
    return err
}

users.VerificationTemplate = core.EmailTemplate{
    Subject: "Verify your {APP_NAME} email",
    Body:    `<p>Click to verify: <a href="{APP_URL}/verify-email?token={TOKEN}">Verify</a></p>`,
}

users.ResetPasswordTemplate = core.EmailTemplate{
    Subject: "Reset your {APP_NAME} password",
    Body:    `<p>Click to reset: <a href="{APP_URL}/reset-password?token={TOKEN}">Reset password</a></p>`,
}

return app.Save(users)
```

Ensure `settings.Meta.AppURL` is synced to your frontend base URL (see `pocketbase-go-scaffold`).

## 2. Custom Phone OTP Schema

Extend `users` with:
- `phone` (Text)
- `phoneVerified` (Bool)

Create a locked `phone_otps` collection storing:
- `phone` (Text, normalized E.164-like digits)
- `codeHash` (Text, bcrypt hash — never store plaintext codes)
- `user` (Relation → `users`, optional)
- `expiresAt` (Date)
- `attempts` (Number)
- `verifiedAt` / `usedAt` (Date, optional)
- `created` / `updated` (Autodate — required for sorting and rate limiting)

Keep `phone_otps` inaccessible via public REST rules; expose only custom endpoints.

## 3. Pluggable SMS Sender & Gated Dev Mode

Define a minimal `Sender` interface:
- When `SMS_PROVIDER` is unset or `"console"`, use a console logger sender that prints `SMS (dev console)`.
- Gate `devCode` strictly behind dev mode:

```go
func otpDevMode() bool {
    if value := os.Getenv("OTP_DEV_MODE"); value != "" {
        return value == "true"
    }
    provider := os.Getenv("SMS_PROVIDER")
    return provider == "" || provider == "console"
}
```

When `OTP_DEV_MODE=false` or a real SMS provider is active, omit `devCode` completely from API responses.

## 4. API Contracts & Limits

### `POST /api/<app>/phone/request-otp`
- **Request:** `{ phone }`
- **Normalization & validation:** normalize formatting and enforce `^\+?[0-9]{7,15}$`.
- **Rate limits (query `phone_otps` sorted by `-created`):**
  - **Resend cooldown:** `60s` → return `429 Too Many Requests`.
  - **Hourly cap:** `5` per hour per phone → return `429 Too Many Requests`.
- **Code generation:** 6 digits using `crypto/rand`, TTL `10 minutes`, hashed with `bcrypt.GenerateFromPassword`.
- **Response:** `{ otpId, phone (masked), expiresIn, resendWait, devCode? }`.

### `POST /api/<app>/phone/verify-otp`
- **Request:** `{ otpId, code }`
- **Checks:** reject missing, expired, already-used, or max-attempts-exceeded (`5` attempts) codes with `400`.
- **On success:** mark code used; if the caller is authenticated, save the normalized `phone` to the user record and set `phoneVerified = true`.
- **Response:** `{ verified, phone, phoneVerified }`.

## 5. Production Follow-Ups

Document and track these before launch:
- Enforce unique verified phone numbers across accounts if required by your domain.
- Schedule a cron job to prune expired `phone_otps` records.
- Wire a real SMS provider (e.g. Termii, Twilio) and mailer/SMTP, and verify `OTP_DEV_MODE=false`.

## Verification Checklist

- [ ] Requesting an OTP returns `otpId` and masked `phone`; `devCode` is omitted when `OTP_DEV_MODE=false`.
- [ ] Immediate resend returns `429`.
- [ ] Correct code verifies once; reusing it returns `400`.
- [ ] Exceeding 5 wrong attempts locks the OTP.
- [ ] Verification and reset emails link to `{APP_URL}/verify-email?token=...` and `{APP_URL}/reset-password?token=...`.
