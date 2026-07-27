# Entity: CONTRIBUTION_REQUEST

> **Amended by `_MVP-DECISION-DELTA.md` §3 and DEC-036–039.** Exact Requirements, snapshot, attribution, and material tables belong in the Sprint 4 specification.

## Description

An independently assignable unit of work within an owner-managed Project. Contributors may submit Applications while it is published and accepting them; at most one contributor is selected in the current model.

## Core Attributes

| Attribute | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID | PK | Unique identifier |
| `project_id` | UUID | FK → PROJECT.id, NOT NULL | Parent Project |
| `owner_id` | UUID | FK → USER.id, NOT NULL | Project owner |
| `title` | VARCHAR(255) | NOT NULL | Work title |
| `description` | TEXT | NOT NULL | Work description |
| `technology_tags` | JSONB | NULLABLE | Discoverability/context tags; never a substitute for Requirements |
| `difficulty` | ENUM | NULLABLE | `beginner`, `intermediate`, `advanced` |
| `applications_close_at` | TIMESTAMP | NULLABLE | Published cutoff for new Applications |
| `target_completion_date` | DATE | NULLABLE | Non-binding owner estimate |
| `reward` | DECIMAL(10,2) | NULLABLE | Optional reward |
| `reward_currency` | VARCHAR(3) | NULLABLE | Reward currency |
| `status` | ENUM | NOT NULL, DEFAULT `draft` | `draft`, `published`, `assigned`, `in_progress`, `awaiting_delivery`, `delivery_submitted`, `completed`, `cancelled`, `expired` |
| `proposal_id` | UUID | FK, NULLABLE | Accepted Contribution Proposal that originated the draft |
| `suggested_by_user_id` | UUID | FK → USER.id, NULLABLE | Public Proposal Attribution when proposal-derived |
| `published_at` | TIMESTAMP | NULLABLE | Publication time |
| `created_at` | TIMESTAMP | NOT NULL | Created |
| `updated_at` | TIMESTAMP | NOT NULL | Updated |

## Relationships

| Related Entity | Relationship | Description |
|---|---|---|
| PROJECT | N:1 | Request belongs to a published Project |
| USER | N:1 | Managed by the Project owner |
| REQUIREMENT | 1:N | Explicit Required or Preferred capability/outcome statements |
| APPLICATION | 1:N | Contributor submissions |
| CONTRIBUTION_PROPOSAL | 0:1 | Optional attributed origin |
| REQUEST_MATERIAL | 1:N | Public or Assignment Materials for human context |
| ASSIGNMENT | 0:1 | Created after one Application is accepted |

## Business Rules

1. Draft creation is limited to an owned published Project.
2. Only `published` Requests accepting Applications appear in the contributor feed.
3. Requirements are explicit statements classified Required or Preferred; technology tags are not Requirements.
4. Applications Close Time, Target Completion Date, Proposed Delivery Duration, and Agreed Delivery Due Date are distinct concepts.
5. Every otherwise-valid Application is visible to the owner immediately.
6. Advisory Fit Assessment is optional and never gates Applications.
7. Accepting one Application creates an Assignment, closes new Applications, and marks pending siblings `not_selected`.
8. Cancellation preserves Applications, assessments, decisions, attribution, and audit history.
9. A proposal-derived Request permanently displays Proposal Attribution after publication, but the proposer receives no Assignment or selection priority.
10. Request Materials are human context and never hidden Advisory Fit Assessment criteria.

## References

- `CONTEXT.md`
- ADRs 0001–0005
- DEC-036–039
