# Entity: SUBSCRIPTION

> **Current policy (DEC-026, DEC-031, DEC-039, and DEC-077):** adds `source` (`default | admin | demo | payment_provider`); MVP runs entitlements without payment processing. Paymob is approved only for an isolated, disabled-by-default sandbox engineering track until the commercial and release gates in `plans/paymob-payment-handoff.md` close. Contributor daily Application quotas and Gold-only contributor guidance are removed. Project Material Analysis is designed as a later paid feature but uses seeded/demo/admin entitlement assignment in Sprint 4.

## Description
Tracks plan and entitlement history. Owner plans may control owner-side limits and matching benefits. Contributor Application submission is independent of plan. A user can have subscription history, but only one active subscription per role context at any time.

## Attributes

| Attribute | Type | Constraints | Description |
|-----------|------|-------------|-------------|
| `id` | UUID | PK, NOT NULL, AUTO-GENERATED | Unique identifier |
| `user_id` | UUID | FK → USER.id, NOT NULL | The subscribing user |
| `plan_type` | ENUM | NOT NULL | One of: `bronze`, `silver`, `gold` |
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

| Plan | Monthly Orders | AI Matching | Visibility | Commission |
|------|---------------|-------------|------------|------------|
| Bronze | 10 | ❌ | Standard | Standard |
| Silver | 20 | Top 5 matches | Priority | Standard |
| Gold | 30 | Top 10 matches + auto-notify | Priority | No commission |

### Contributor Plans

Contributor commercial tiers may later control non-core benefits such as notifications, recommendations, or commission. They do not limit Application submission and do not unlock rejection-triggered guidance.

### Feature Entitlement

| Entitlement | Sprint 4 assignment | Effect |
|---|---|---|
| `PROJECT_MATERIAL_ANALYSIS` | Seeded, demo, or admin assigned; no checkout | Allows an owner to explicitly start a version-fixed Analysis Run after the safe Material foundation exists |

## Business Rules

1. **One Active Per Context**: A user can have at most one `active` subscription for `owner` and one for `contributor` at any time.
2. **Default Plan**: All new users start on Bronze. No payment is needed for Bronze.
3. **Upgrade/Downgrade**: Changing plans creates a new subscription record and marks the old one as `cancelled` or `expired`. The new plan's limits apply to future actions — existing contribution history is preserved.
4. **Limit Enforcement**: Plan limits are enforced via the `USAGE_TRACKER` entity, not directly by this entity. This entity provides the current plan context.
5. **Benefit Gating**: Premium owner features and `PROJECT_MATERIAL_ANALYSIS` check an explicit plan benefit or entitlement before execution.
6. **Core Workflow Independence**: Application submission and owner review never depend on a contributor subscription tier.
7. **Payment Activation Boundary**: Only a verified, persisted provider callback
   may trigger a future paid plan assignment. Checkout creation and browser
   redirects never activate a Subscription.

## PRD Traceability

| Functional Requirement | Description |
|----------------------|-------------|
| FR-010 | Enforce owner premium plan limits and benefits |
| FR-022 | Enforce contributor premium plan limits and benefits |
| FR-073 | Bronze owner: 10 orders/month, standard visibility |
| FR-074 | Silver owner: 20 orders/month, top-5 matching, priority |
| FR-075 | Gold owner: 30 orders/month, top-10 matching, auto-notify, no commission |
| DEC-031 | Removes contributor Application limits and Gold-only guidance |
| DEC-039 | Adds entitlement-gated Project Material Analysis without Sprint 4 checkout |
| DEC-077 | Allows an isolated Paymob sandbox track without adding checkout to the current MVP release |
