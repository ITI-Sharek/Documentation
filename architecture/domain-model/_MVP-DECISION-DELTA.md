# ERD — MVP Decision Delta (binding)

> Approved decisions through 2026-08-14 (decision log DEC-001…079, `product/governance/decision-log.md`). This file lists required model changes from approved decisions. **Until each entity file is rewritten, this delta supersedes conflicting content in this folder** (source-of-truth.md). Backend owns later Prisma specification and migration work; this document does not authorize implementation.

## 1. USER — username + role model (DEC-001, DEC-016)

```text
users
+ username             VARCHAR(30)  UNIQUE (case-insensitive via username_normalized)
+ username_normalized  VARCHAR(30)  UNIQUE, NOT NULL
+ username_changed_at  TIMESTAMP    NULLABLE
~ role → primary_role  ENUM owner | contributor | admin   (rename; semantics: ONE active product role for MVP)
```
Rules: 3–30 chars; letters/numbers/hyphens/underscores; no leading/trailing punctuation; reserved words blocked; suggested from GitHub username, user-confirmed at registration; GitHub disconnect/rename never changes it; changes disabled for MVP (or max 1 per 90 days with old-URL redirects). Canonical route `/profile/:platformUsername`.
Future-compatibility: keep the model migratable to a `user_roles (user_id, role, status, activated_at)` table — no MVP implementation, no FK painting into a corner (e.g., don't overload `primary_role` with composite meanings).

## 2. APPLICATION — direct owner review + expiry (DEC-004, DEC-005, DEC-030, DEC-031, DEC-036)

```text
applications
~ status ENUM →  pending_owner_review | accepted | declined_by_owner |
                 not_selected | expired | withdrawn | request_cancelled
   (removes pending_validation, eligible, ineligible, review_needed,
    blocked_ineligible, validation_failed, and rejected_by_owner)
+ review_due_at            TIMESTAMP NULLABLE   (set on submission; +7 days)
+ expires_at               TIMESTAMP NULLABLE
+ expired_at               TIMESTAMP NULLABLE
+ requirement_snapshot_id  UUID NULLABLE        (fixed submission basis)
+ evidence_snapshot_id     UUID NULLABLE        (fixed authorized evidence basis)
```
Behavior: every otherwise-valid submission begins in `pending_owner_review` and is immediately visible to the owner. On acceptance, all sibling `pending_owner_review` → `not_selected` (+notify). Scheduled job: day-3 owner nudge, day-5 overdue flag, day-7 → `expired` (+notify contributor). Request cancellation changes non-terminal Applications to `request_cancelled`. `expired`, `not_selected`, `declined_by_owner`, `request_cancelled`, and `withdrawn` never feed reputation.

Advisory Fit Assessment is a separate optional aggregate. Assessment Requests, Attempts, findings, Fit Bands, confidence, uncertainty, and technical outcomes never transition Application status or create an admin eligibility queue.

## 3. CONTRIBUTION_REQUEST — extended lifecycle (§5)

```text
~ status ENUM → draft | published | assigned | in_progress | awaiting_delivery |
                delivery_submitted | completed | cancelled | expired
   (was: draft | published | assigned | completed | cancelled)
```
Note: `in_progress / awaiting_delivery / delivery_submitted` may be persisted or derived from DELIVERY — backend's choice, but the API must expose the composed state per the approved machine. `expired` = deadline passed unassigned. Reopen after cancel = explicit owner action.
Public route `/projects/:projectSlug` → **resolved by DEC-025**: PROJECT gains a platform-owned slug (see §10a).

## 4. DELIVERY — status machine v2 (§5)

```text
~ status ENUM → not_started | submitted | changes_requested | resubmitted | approved | rejected
   (was: submitted | under_review | approved | rejected | revision_requested;
    mapping: revision_requested→changes_requested · under_review dropped — review is an owner action, not a stored phase; not_started covers accepted-without-delivery)
```
Rules unchanged: approval requires rating 1–5; only approved deliveries create reputation events; prefer changes_requested before rejection.

## 5. TASK_INVITATION — new entity (DEC-003)

See `TASK_INVITATION.md`.

## 6. PASSWORD_RESET_TOKEN — new entity (DEC-012)

See `PASSWORD_RESET_TOKEN.md`.

## 7. USAGE_TRACKER — owner and contributor limits (DEC-031, DEC-036, DEC-079)

```text
~ action_type ENUM → order_created
   | application_submitted
```
Free contributors may create 1 successful Application per UTC day and Gold
contributors may create 5. The quota is resolved from the entitlements service
and enforced after the plan-independent eligibility gate; blocked eligibility
evaluations do not consume it. Assessment Attempts and entitlement-gated
Material Analysis Runs require their own idempotent technical/cost accounting
in their future specifications and are not Application states.

## 8. INGESTION progress (DEC-015)

`GITHUB_ACCOUNT.ingestion_status` (4 values) remains valid as fallback. Detailed contract adds a stage field (13-stage enum, see `architecture/contracts/api-contract-additions.md`) — either extend GITHUB_ACCOUNT or add an `ingestion_runs` table (backend's choice; API contract is what's binding).

## 9. Derived contributor eligibility (DEC-002)

`contributor_eligibility_status` (PENDING_PROFILE_REVIEW · VERIFIED · PROFILE_REJECTED · REANALYSIS_IN_PROGRESS · SUSPENDED) — computed for authorization + serialization; persist only if the backend prefers materialization. Only approved skills feed eligibility/matching, ever.

## 10a. PROJECT — platform-owned slug (DEC-025, resolves OQ-R5)

```text
projects
+ slug                 VARCHAR(80)  NOT NULL (after backfill)
+ slug_normalized      VARCHAR(80)  NOT NULL, UNIQUE INDEX projects_slug_normalized_unique
+ slug_generated_from  VARCHAR      NULLABLE   (optional for MVP)
+ slug_updated_at      TIMESTAMP    NULLABLE   (optional for MVP)
```
Rules: lowercase kebab-case (letters, numbers, hyphens; no repeated/leading/trailing hyphens); ≤80 chars; case-insensitively unique; generated at create/import from title or GitHub repo name; collision → short deterministic/random suffix (`share-k-7f3a`); uniqueness validated before publication; **immutable after publication** (title edits never change the URL — no redirect history needed in MVP). Lookup: `GET /projects/:slug` queries `slug_normalized`. Migration: generate for existing rows → resolve collisions → unique index → then NOT NULL. Database ids are never the canonical public URL.

## 10b. SUBSCRIPTION — entitlements without payments (DEC-026)

```text
subscriptions
+ source ENUM default | admin | demo | payment_provider   (MVP uses default/admin/demo; payment_provider reserved)
```
MVP: plan records + limits + entitlements (matching, notifications, guidance) enforced fully; plans assigned by admin or seeded for demo. **No** checkout, webhooks, refunds, invoices, recurring-billing sync, failed-payment handling, or commission settlement. Post-MVP: payments land behind a `PaymentProvider` interface (createCheckoutSession, cancelSubscription, handleWebhook, getSubscriptionStatus); provider undecided.

## 10c. Public serialization boundary (DEC-007)

Public payloads may include: display name, platform username, bio, **approved** skills, aggregate rating, completed public contributions, success rate, public GitHub link, public contribution history.
Never public: email, OAuth identifiers/tokens, pending/rejected skills, disputes, internal confidence diagnostics, private repos/evidence, application history, admin notes.

## 11. CONTRIBUTION PROPOSAL — new aggregate (DEC-037)

Specification must introduce separate persistence for:

- Contribution Proposal identity, Project, proposer, state, and timestamps;
- immutable contributor-authored Proposal Versions;
- owner Proposal Revision Requests;
- terminal Proposal Decline with contributor-visible reason;
- acceptance linkage to one attributed draft Contribution Request;
- Proposal Attribution that survives owner editing and publication; and
- Proposal Misuse Report linkage without storing unrestricted proposal content in an audit event.

The state machine is `pending_owner_response ↔ revision_requested → accepted | declined | withdrawn`, with no automatic expiry. Acceptance creates no Application, Assignment, or priority. Exact tables, keys, idempotency, and concurrency behavior belong in the Sprint 4 specification before implementation.

## 12. MATERIALS AND ANALYSIS — final stretch aggregates (DEC-038, DEC-039)

The safe stretch specification must introduce separate persistence for:

- Project Materials and Request Materials;
- immutable Material Versions and visibility;
- per-material grants to active Project assignees;
- quarantine/safety state and object-storage identity;
- version-fixed Analysis Sets;
- owner-authorized Analysis Runs; and
- individually adoptable AI Draft Suggestions.

Upload is not AI consent. Raw content, extracted text, and embeddings must not be copied into the append-only audit trail. Deletion preserves only non-content audit metadata and removes content from future access/retrieval before asynchronous purge. Exact schemas are deliberately deferred until the safe storage, authorization, deletion, and AI contracts are specified; incomplete upload safeguards are a release blocker rather than follow-up work.

## 13. ELIGIBILITY GATE — required skill levels and evaluations (DEC-078, ADR 0015)

Two new aggregates. Neither adds a value to the Application status enum: the gate
refuses before an Application row exists, so §2's enum stands exactly as written.

```text
contribution_request_skill_requirements
+ id                       UUID PK
+ contribution_request_id  UUID FK → contribution_requests  ON DELETE CASCADE
+ skill_name               VARCHAR
+ skill_name_normalized    VARCHAR    UNIQUE (contribution_request_id, skill_name_normalized)
+ required_level           ENUM beginner | intermediate | advanced
+ kind                     ENUM required | preferred
+ source                   ENUM ai_inferred | owner_override
+ confidence               ENUM high | medium | low        (never a percentage; never public)
+ position                 INT
```
Rules: editable only while the owning Contribution Request is `draft`; a write against a published Request is refused with `REQUEST_SKILL_REQUIREMENTS_FROZEN`; a draft update replaces the set atomically. `owner_override` rows always win over re-inference and survive it. Publication requires at least one `required` row (`REQUEST_SKILL_REQUIREMENTS_MISSING`). The frozen set is copied into the Application Requirement Snapshot (§2, `requirement_snapshot_id`) at submission, so editing a later draft can never alter an existing Application's basis. Public Request payloads expose skill names and levels but **never** `confidence`, `source`, or any model identifier.

```text
eligibility_evaluations                       (append-only; never updated or deleted)
+ id                            UUID PK
+ contributor_id                UUID FK → users
+ contribution_request_id       UUID FK → contribution_requests   NULLABLE
+ contribution_proposal_id      UUID FK → contribution_proposals  NULLABLE
+ outcome                       ENUM eligible | blocked
+ blocking_skills               JSONB   ({ skillName, requiredLevel, contributorLevel })
+ requirement_snapshot_version  INT
+ evaluated_at                  TIMESTAMP
  CHECK: exactly one of contribution_request_id / contribution_proposal_id is NOT NULL
```
Rules: written inside the submission transaction, for both outcomes. Ordering is `beginner < intermediate < advanced`; a required skill the contributor does not hold at all blocks; only **approved** skills count, per the §1 qualification rule in `state-model.md`. `preferred` rows never block. A blocked submission produces exactly one row with `outcome: blocked`, **no** Application row, **no** Application audit row, and **no** consumed daily-Application slot (DEC-079). A recorded blocked evaluation is the handle a contributor uses to request skill-gap guidance for that exact gap (ADR 0014's second trigger); guidance generation failure never removes the deterministic blocking-skill list. Backend owns Prisma specification and migration work; this delta does not authorize implementation.
