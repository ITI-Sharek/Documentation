# Entity: SUBSCRIPTION

> **Current policy (DEC-026, DEC-031, DEC-039, DEC-077, DEC-078, and DEC-079):** adds `source` (`default | admin | demo | payment_provider`); the current commercial model has no Bronze/Silver/Gold ladder. `free` is the absence of a subscription and `gold` is the single paid plan. Paymob remains an isolated, disabled-by-default sandbox/capstone track; shared, staging, and production checkout remain gated by `plans/paymob-payment-handoff.md`. The eligibility gate is free and plan-independent. Contributor daily Application allowances are 1 on free and 5 on Gold; guidance remains plan-independent. Project Material Analysis is designed as a later paid feature but uses seeded/demo/admin entitlement assignment in Sprint 4.

## Description
Tracks plan and entitlement history. Owner plans may control owner-side limits and matching benefits. Contributor Application submission is bounded by the DEC-079 daily allowance and the plan-independent DEC-078 eligibility gate. A user can have subscription history, but only one active subscription per role context at any time.

## Attributes

| Attribute | Type | Constraints | Description |
|-----------|------|-------------|-------------|
| `id` | UUID | PK, NOT NULL, AUTO-GENERATED | Unique identifier |
| `user_id` | UUID | FK → USER.id, NOT NULL | The subscribing user |
| `plan_type` | ENUM | NOT NULL | One of: `free`, `gold` |
| `user_role_context` | ENUM | NOT NULL | One of: `owner`, `contributor` — determines which plan table applies |
| `status` | ENUM | NOT NULL, DEFAULT `active` | One of: `active`, `cancelled`, `expired` |
| `starts_at` | TIMESTAMP | NOT NULL | When the subscription becomes effective |
| `expires_at` | TIMESTAMP | NULLABLE | When the subscription period ends |
| `cancelled_at` | TIMESTAMP | NULLABLE | When the user cancelled (if applicable) |
| `created_at` | TIMESTAMP | NOT NULL, AUTO-GENERATED | Record creation time |
| `updated_at` | TIMESTAMP | NOT NULL, AUTO-UPDATED | Last modification time |

## Indexes

| Index Name | Columns | Type | Purpose |
|-----------|---------|------|---------|
| `pk_subscription` | `id` | PRIMARY KEY | Row identity |
| `idx_subscription_user` | `user_id` | B-TREE | Find subscriptions for a user |
| `idx_subscription_active` | `user_id, user_role_context, status` | UNIQUE (partial: WHERE status = 'active') | Enforce one active subscription per role context |
| `idx_subscription_expires` | `expires_at` | B-TREE | Find expiring subscriptions for batch processing |

## Relationships

| Related Entity | Relationship | FK Location | Description |
|---------------|-------------|-------------|-------------|
| USER | N:1 | `subscription.user_id` → `user.id` | Each subscription belongs to a user |

## Plan Limits Reference

### Owner Plans

| Plan | Monthly Contribution Requests | Matching / visibility | Commission |
|------|---------------|-------------|------------|------------|
| Free | 5 | Standard | Not surfaced in Phase 1 |
| Gold | 30 | Top priority | Not surfaced in Phase 1 |

### Contributor Plans

| Plan | Daily Applications | Matched projects | Guidance |
|---|---:|---:|---|
| Free | 1 per UTC day | None | Available; not plan-gated |
| Gold | 5 per UTC day | 10 | Available; not plan-gated |

The eligibility gate is identical for free and Gold contributors. It blocks
before an Application row exists when approved skills do not clear the frozen
required levels; an eligibility block never consumes an Application allowance.

### Approved Payment Catalog

| Plan | Price | Active duration | Purchase rule |
|---|---:|---:|---|
| Free | 0 EGP | No expiry | Absence of subscription; no checkout |
| Gold | 500 EGP | 30 calendar days | One-time purchase |

The catalog applies to both owner and contributor role contexts. Entitlements
remain role-specific. Gold is available to both owner and contributor role
contexts; there is no recurring billing.

### Feature Entitlement

| Entitlement | Sprint 4 assignment | Effect |
|---|---|---|
| `PROJECT_MATERIAL_ANALYSIS` | Seeded, demo, or admin assigned; no checkout | Allows an owner to explicitly start a version-fixed Analysis Run after the safe Material foundation exists |

## Business Rules

1. **One Active Per Context**: A user can have at most one `active` subscription for `owner` and one for `contributor` at any time.
2. **Default Plan**: Free is the absence of a subscription. No payment is needed for free.
3. **Paid Plan Duration**: Gold is a one-time 30-day purchase with no automatic renewal. Free has no payment or expiry.
4. **Upgrade/Downgrade**: While Gold is active, another Gold purchase is rejected until expiry. After expiry, Gold may be purchased again; there is no paid downgrade. A verified Gold callback starts a fresh 30-day period for that role context.
5. **Limit Enforcement**: Plan limits are enforced via the `USAGE_TRACKER` entity, not directly by this entity. This entity provides the current plan context.
6. **Benefit Gating**: Premium owner features and `PROJECT_MATERIAL_ANALYSIS` check an explicit plan benefit or entitlement before execution.
7. **Core Workflow Independence**: Application submission and owner review never depend on a contributor subscription tier.
8. **Payment Activation Boundary**: Only a verified, persisted provider callback
   may trigger a future paid plan assignment. Checkout creation and browser
   redirects never activate a Subscription.
9. **Refund Boundary**: There is no self-service cancellation or refund command
   in the MVP. A manual operator refund may handle duplicate, technical, or
   fraud cases before a real customer release.

## PRD Traceability

| Functional Requirement | Description |
|----------------------|-------------|
| FR-010 | Enforce owner premium plan limits and benefits |
| FR-022 | Enforce contributor premium plan limits and benefits |
| DEC-031 | Removes contributor Application limits and Gold-only guidance |
| DEC-039 | Adds entitlement-gated Project Material Analysis without Sprint 4 checkout |
| DEC-077 | Establishes the single paid Gold tier, owner limits, and matching boundary |
| DEC-078 | Establishes the plan-independent eligibility gate |
| DEC-079 | Establishes free/Gold contributor daily Application allowances |
