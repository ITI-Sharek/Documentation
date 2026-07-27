# Entity: APPLICATION

> **Amended by `_MVP-DECISION-DELTA.md` §2 and DEC-036 (2026-07-27).** This entity no longer contains AI-validation states. Advisory Fit Assessment is an optional related aggregate.

## Description

Represents a contributor's submission asking to be selected for one published Contribution Request. Every otherwise-valid Application enters owner review immediately; AI never decides whether the owner may see or select it.

## Core Attributes

| Attribute | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Unique identifier |
| `contribution_request_id` | UUID | FK → CONTRIBUTION_REQUEST.id, NOT NULL | Request being applied to |
| `contributor_id` | UUID | FK → USER.id, NOT NULL | Applying contributor |
| `contribution_approach` | TEXT | NULLABLE | Request-specific explanation of how the contributor intends to perform the work |
| `proposed_delivery_duration_days` | INTEGER | NOT NULL | Delivery duration proposed by the contributor |
| `requirement_snapshot_id` | UUID | FK, NOT NULL | Fixed Requirement Snapshot at submission |
| `evidence_snapshot_id` | UUID | FK, NOT NULL | Fixed authorized Evidence Snapshot at submission |
| `status` | ENUM | NOT NULL, DEFAULT `pending_owner_review` | `pending_owner_review`, `accepted`, `declined_by_owner`, `not_selected`, `expired`, `withdrawn`, `request_cancelled` |
| `submitted_at` | TIMESTAMP | NOT NULL | When the Application was submitted and entered owner review |
| `review_due_at` | TIMESTAMP | NULLABLE | Owner-review target used by the approved aging workflow |
| `expires_at` | TIMESTAMP | NULLABLE | Terminal owner-review expiry time |
| `expired_at` | TIMESTAMP | NULLABLE | When expiry occurred |
| `created_at` | TIMESTAMP | NOT NULL | Created |
| `updated_at` | TIMESTAMP | NOT NULL | Updated |

Exact snapshot tables, concurrency tokens, idempotency keys, and migration details belong in the Sprint 4 feature specification.

## Relationships

| Related Entity | Relationship | Description |
|---|---|---|
| CONTRIBUTION_REQUEST | N:1 | Application targets one Request |
| USER | N:1 | Submitted by one contributor |
| ASSESSMENT_REQUEST | 1:N | Owner may request zero or more immutable assessment attempts/corrections over the fixed snapshots |
| OWNER_DECISION | 0:1 | Explicit owner acceptance or decline |
| ASSIGNMENT | 0:1 | Created only when the owner accepts |
| DELIVERY | 0:1 | Delivery made through the resulting Assignment |

## Status Lifecycle

```text
PENDING_OWNER_REVIEW ─ accept ─────────────→ ACCEPTED
        ├─ owner declines ─────────────────→ DECLINED_BY_OWNER
        ├─ another Application accepted ──→ NOT_SELECTED
        ├─ review window passes ───────────→ EXPIRED
        ├─ Request cancelled ──────────────→ REQUEST_CANCELLED
        └─ contributor withdraws ──────────→ WITHDRAWN
```

Advisory Fit Assessment state runs beside this machine and never transitions it.

## Business Rules

1. **Immediate Owner Review**: Every otherwise-valid submission starts in `pending_owner_review` and is visible to the owner immediately.
2. **No AI Gate**: No AI result hides, blocks, ranks, accepts, declines, or routes an Application to admin eligibility review.
3. **Ordinary Blockers Only**: Closed/cancelled Requests, duplicate submission, missing authorization, or terminal state may prevent submission.
4. **Unique Application**: A contributor cannot hold duplicate Applications for the same Request under the approved reapplication policy.
5. **No Contributor Attempt Quota**: Legacy daily Application-attempt limits are removed by DEC-031.
6. **Fixed Basis**: Requirement and authorized Evidence Snapshots are fixed at submission for every later Assessment Request.
7. **Optional Assessment**: The owner may request an Advisory Fit Assessment but may decide without it or while it is pending/unavailable.
8. **Human Decision**: Acceptance and decline are explicit Owner Decisions. Acceptance creates an Assignment and changes sibling pending Applications to `not_selected`.
9. **Scoped Outcomes**: `declined_by_owner`, `not_selected`, `expired`, `request_cancelled`, and `withdrawn` do not affect profile status, platform eligibility, reputation, or unrelated Applications.
10. **Withdrawal**: The contributor may withdraw before an Owner Decision.

## References

- `CONTEXT.md`
- ADR 0001 — NestJS derives the Advisory Fit Assessment band
- ADR 0002 — Preserve an append-only audit trail without event sourcing
- DEC-030, DEC-031, DEC-036
