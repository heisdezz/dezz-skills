---
name: marketplace-trust-and-moderation
description: Domain-agnostic blueprint for trust & safety, two-level verification, listing lifecycle enforcement, off-platform payment interstitials, messaging guardrails, plan entitlements/boosts, moderation queues, and policy pages in two-sided marketplaces.
---

# Marketplace Trust, Lifecycle & Moderation

Reusable product and architecture patterns for peer-to-peer / B2D marketplaces — independent of frontend or backend framework.

## 1. Two-Level Trust Model

Separate **who the seller is** from **what was checked on the listing**:

- **Account verification tiers:**
  - `Tier 0` (Basic): verified email + verified phone OTP.
  - `Tier 1` (Verified Developer / Individual): reviewed work link / identity proof.
  - `Tier 2` (Verified Business): reviewed business details + registration number.
- **Listing check badges:** independent per-listing verifications (e.g. `ownership`, `build`, `demo`). Store `badges`, `badgesVerifiedAt`, and support both **grant** and **revoke** (with reason + seller notification).
- **Reputation signals:** display response time, active listings count, verification tier, and member-since date publicly without leaking private contact info.

## 2. Listing Lifecycle & Automated Submission Checks

Enforce an explicit state machine:

```text
draft → in_review → active → paused | sold | expired | removed
```

Run automated checks on submission:
- Prohibited keywords → flag and route to `in_review`.
- Duplicate title check → flag for review.
- External payment links → require **HTTPS** and reject known **URL shorteners** (e.g. `bit.ly`).
- **Manual review gate:** require `in_review` (and Ownership Check before going live) for exclusive/full-transfer or contact-only sales.
- **Renewal & expiry:** stamp `expiresAt` by plan window (e.g. 60 days Free, 90 days Pro/Studio) and allow free renewal within active listing caps.

## 3. Off-Platform Payment Safety

When a marketplace does **not** process buyer–seller payments:

1. **Keep platform fees strictly separate** from buyer–seller transactions (no buyer payment details stored).
2. **Unskippable outbound interstitial:** before redirecting to a seller's checkout link, show the destination domain, seller verification tier, and an off-platform payment warning.
3. **Outbound tracking endpoint:** log `{ listing, buyer, timestamp, destinationDomain }` and reject navigation when `paymentLinkDisabled == true`.
4. **Link health & disablement:** allow admins to disable unsafe/unreachable links with a required reason, alert the seller in the dashboard, and surface high-click or reported domains in a link-health view.

## 4. Messaging & Notification Guardrails

- Tie threads to a listing or developer profile; restrict MVP messages to text and links (no file attachments).
- **Reuse existing threads** for the same participant pair + listing.
- **Rate-limit new accounts** (e.g. accounts `< 24h` old capped at `10 messages/hour`).
- Include **block/unblock** and **report** actions on every thread.
- Emit in-app notifications for messages, listing/verification decisions, billing events, boost usage, and reports, with per-item mark-read, delete, and mark-all-read actions.

## 5. Monetization, Entitlements & Boost Forfeiture

- **DB-backed plans with built-in fallbacks:** store plan specs (active listing caps, image limits, verification-tier gating, expiry window, included boost credits) in an admin-managed `plans` table with safe code fallbacks and delete guards.
- **Verification gating:** block paid seller tiers (e.g. `403`) if the account hasn't reached the required verification tier.
- **Grace period & downgrade pausing:** simulate/handle a 7-day failed-renewal grace period; pause excess active listings on downgrade rather than deleting them.
- **Boosts & sponsored caps:** support fixed-duration boosts (7/14/30 days via credit or purchase). Cap and clearly label **Sponsored / Featured** slots in search results (e.g. max 2 per page).
- **Boost forfeiture on removal:** when an admin removes a listing, clear `isBoosted`, `boostExpiresAt`, `featured`, and `sponsoredLabel`, **and** mark all active `boosts` records for that listing as `forfeited`.

## 6. Moderation, Appeals & Policy Baseline

- **Prioritize reports by severity** (`urgent` open first) and expose a target-context preview (listing summary, user profile/plan/status, message excerpt, or link click metrics).
- **Support appeals / counter-notices:** add `appealStatus` (`none`, `pending`, `upheld`, `rejected`), `appealNote`, and `appealedAt` to reports.
- **Status-aware moderation UX:** hide pending approve/reject buttons once processed; require a written reason for destructive actions (remove listing, suspend user, disable link, revoke badge).
- **Ship the 6 core legal/policy pages:** Terms of Service, Privacy Policy, Acceptable Use, Ownership & Licensing Rules, Off-Platform Payment Disclaimer, and Copyright / Takedown Process.
- **Idempotent dev seeding:** populate sample sellers, listings (including `in_review`), threads, pending queues, and billing events only when the target table is empty; allow opting out via `DISABLE_SEED=true`.
