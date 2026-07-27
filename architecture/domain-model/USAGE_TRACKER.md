# Entity: USAGE_TRACKER

> **Amended by DEC-031 and DEC-036 (2026-07-27).** Contributor Application-attempt and AI-validation-started counters are removed.

## Description

Tracks approved owner-side usage limits, currently creation of Contribution Requests. It does not decide Application eligibility or contain Advisory Fit Assessment state.

## Attributes

| Attribute | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Unique identifier |
| `user_id` | UUID | FK → USER.id, NOT NULL | Owner whose usage is tracked |
| `action_type` | ENUM | NOT NULL | `order_created` pending later terminology migration to Contribution Request |
| `period_date` | DATE | NOT NULL | Start of the applicable period |
| `count` | INTEGER | NOT NULL, DEFAULT 0 | Actions consumed in the period |
| `created_at` | TIMESTAMP | NOT NULL | Created |
| `updated_at` | TIMESTAMP | NOT NULL | Updated |

## Unique Constraint

`UNIQUE(user_id, action_type, period_date)` — one counter per owner/action/period.

## Business Rules

1. Owner-side Contribution Request usage remains plan/entitlement controlled.
2. Contributor Application submission has no current daily attempt quota.
3. Assessment Attempt safeguards and paid Material Analysis usage require separate idempotent accounting in their feature specifications.
4. No usage record may hide, block, rank, accept, or decline an Application.
5. Entitlements remain independent of payment processing under DEC-026.

## References

- DEC-026, DEC-031, DEC-036, DEC-039
