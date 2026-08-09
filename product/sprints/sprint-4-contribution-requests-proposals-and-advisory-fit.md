# Sprint 4 — Contribution Requests, Proposals, and Advisory Fit

**Sprint Goal:** Enable owners to publish Contribution Requests, receive every valid Application, optionally request evidence-backed Advisory Fit Assessments, and make human selection decisions; allow contributors to suggest attributed Project work. Safe material-assisted drafting is a final stretch outcome.

**Duration:** Week 4

## Binding policy

This sprint follows the root `CONTEXT.md` and ADRs 0001–0005.

- AI never decides Application eligibility, visibility, acceptance, or decline.
- Every Application that passes ordinary non-AI submission rules enters the owner's review queue immediately.
- An Advisory Fit Assessment is owner-requested, optional, evidence-backed, and advisory.
- Confidence is categorical (`HIGH`, `MEDIUM`, or `LOW`), never a percentage or eligibility score.
- An unavailable or inconclusive assessment does not alter the Application.
- Contribution Proposals are attributed work suggestions, not Applications or promises of assignment.
- Material upload and AI-assisted drafting ship only if the complete safe stretch slice is ready.

---

## Feature 1: Contribution Request management

### User Story 4.1 — Create and publish a Contribution Request

> **As a** Project owner,
> **I want to** define and publish a Contribution Request for one of my published Projects,
> **So that** contributors can understand and apply for independently assignable work.

**Acceptance Criteria:**

- The owner can create a draft from an owned, published Project.
- The draft includes:
  - title and description;
  - Required and Preferred Requirements;
  - optional technology tags and difficulty;
  - Applications Close Time;
  - optional Target Completion Date and reward.
- Technology tags do not replace explicit Requirements.
- The owner can edit or discard an unpublished draft.
- Publishing is explicit and subject to the owner-side request entitlement or limit.
- Only published Requests appear in the contributor feed.
- Cancelling a published Request is auditable and preserves Applications, assessments, and decisions.

**Priority:** High
**Related Tasks:** TASK-4-01, TASK-4-02, TASK-4-03

---

## Feature 2: Discovery and Application

### User Story 4.2 — Browse published Contribution Requests

> **As a** contributor,
> **I want to** browse published Contribution Requests,
> **So that** I can find work aligned with my interests and demonstrated capabilities.

**Acceptance Criteria:**

- The feed contains only published Requests that are still accepting Applications.
- Cards expose title, Project, technology tags, difficulty, Applications Close Time, Target Completion Date, and reward when present.
- Contributors can filter by supported structured fields.
- Request details expose Required and Preferred Requirements separately.
- Any contributor-facing fit hint is advisory and never hides a Request.

**Priority:** High
**Related Tasks:** TASK-4-01, TASK-4-03

### User Story 4.3 — Submit an Application

> **As a** contributor,
> **I want to** apply to a published Contribution Request,
> **So that** the owner can consider my Contribution Approach and proposed delivery duration.

**Acceptance Criteria:**

- An otherwise-authorized contributor can submit one Application per Request while Applications are open.
- The Application may include a Contribution Approach and must include a Proposed Delivery Duration.
- Submission fixes the Requirement and authorized Evidence Snapshots used by any later assessment.
- The Application enters `PENDING_OWNER_REVIEW` immediately.
- No AI call runs automatically on submission.
- The owner can see the Application immediately.
- A duplicate, closed, cancelled, unauthorized, or terminal submission is rejected by an explicit non-AI rule.
- The contributor may withdraw before an Owner Decision.
- Contributor application-attempt quotas and AI-pass messaging are absent unless a later approved contract reintroduces them.

**Priority:** High
**Related Tasks:** TASK-4-03, TASK-4-05

### Journey — Application reaches the owner without an AI gate

1. Sara reviews a published Contribution Request and its explicit Requirements.
2. Sara submits a Contribution Approach and Proposed Delivery Duration.
3. Share-k validates only ordinary submission rules and stores fixed snapshots.
4. Sara sees “Application sent to the Project owner.”
5. The owner sees Sara immediately and may decide with or without requesting an assessment.

---

## Feature 3: Optional Advisory Fit Assessment

### User Story 4.4 — Request an Advisory Fit Assessment

> **As a** Project owner,
> **I want to** request an evidence-backed assessment for a pending Application,
> **So that** I can inspect how demonstrated capabilities relate to each Requirement without delegating my decision to AI.

**Acceptance Criteria:**

- Only the authorized Project owner may create an Assessment Request for a pending Application.
- Assessment is never triggered automatically by Application submission.
- The Request uses the Application's fixed Requirement and Evidence Snapshots.
- FastAPI returns structured Requirement Findings with citations, confidence, uncertainty, and explanation.
- Findings are limited to `SUPPORTED`, `PARTIALLY_SUPPORTED`, `NOT_EVIDENCED`, or `INCONCLUSIVE`.
- NestJS validates citations and findings and deterministically derives `STRONG`, `PARTIAL`, `LIMITED`, or `UNKNOWN`; `UNAVAILABLE` means no valid complete assessment exists.
- Preferred Requirements never change the Fit Band.
- `NOT_STARTED_NO_ASSESSABLE_EVIDENCE` creates no Assessment Attempt or Fit Band.
- `NOT_STARTED_SYSTEM_LIMIT` is retriable and says nothing about the contributor.
- Bounded technical failures create immutable attempts and may end as `UNAVAILABLE`.
- If the Application becomes terminal before pending work is needed, the Request becomes `CANCELLED_NOT_NEEDED`.
- Assessment state never changes Application visibility, status, or Owner Decision.

**Priority:** High
**Related Tasks:** TASK-4-04, TASK-4-05

### User Story 4.5 — Review assessment findings

> **As a** Project owner,
> **I want to** inspect supporting evidence, missing evidence, confidence, and uncertainty,
> **So that** I can make my own contextual decision.

**Acceptance Criteria:**

- Each Required and Preferred Requirement is presented separately.
- Confidence is `HIGH`, `MEDIUM`, or `LOW`.
- Missing, stale, conflicting, or audience-restricted evidence is explicit.
- `NOT_EVIDENCED` is not displayed as “incapable,” “ineligible,” or “failed.”
- `UNKNOWN` and `UNAVAILABLE` remain decision-neutral.
- Low confidence and technical failure never create an admin eligibility queue.
- The owner may accept or decline while an assessment is pending or unavailable.
- The first visible presentation of a completed assessment is recorded without claiming it was read or understood.

**Priority:** High
**Related Tasks:** TASK-4-04, TASK-4-05, TASK-4-06

---

## Feature 4: Human Owner Decision

### User Story 4.6 — Accept or decline an Application

> **As a** Project owner,
> **I want to** decide among all pending Applications,
> **So that** selection remains an explicit human responsibility.

**Acceptance Criteria:**

- The owner queue contains every `PENDING_OWNER_REVIEW` Application, not an AI-filtered subset.
- An assessment is optional and never a prerequisite for either decision.
- Accepting creates an immutable Owner Decision and Assignment.
- Accepting one Application changes other pending Applications for that Request to `NOT_SELECTED`.
- Declining creates `DECLINED_BY_OWNER`; it has no effect on the contributor's profile, eligibility, reputation, or other Applications.
- Owner silence may expire an Application under the separately approved review window.
- A contributor can report abusive or inappropriate decision feedback without reopening the Application.

**Priority:** High
**Related Tasks:** TASK-4-06, TASK-4-07

---

## Feature 5: Contribution Proposals

### User Story 4.7 — Suggest new Project work

> **As a** contributor,
> **I want to** privately suggest useful work for a published Project,
> **So that** its owner may adopt the idea as an attributed Contribution Request.

**Acceptance Criteria:**

- Any active contributor may submit to an active, published Project.
- Proposal submission requires a title, problem or opportunity, proposed outcome, and Project benefit.
- The contributor is told before submission that acceptance:
  - creates an attributed owner-controlled draft;
  - gives the proposer no Assignment or selection priority; and
  - may result in another contributor performing the work.
- Pending Proposals are visible only to the proposer and Project owner during ordinary use.
- Pending Proposals do not expire automatically.
- Submitted Proposal Versions are immutable.
- The owner may request a revision, but only the contributor can author a new Proposal Version.
- The contributor may withdraw before acceptance.
- No subscription or Application quota is consumed.
- Project-level proposal intake can be disabled; ordinary rate limiting, blocking, reporting, and moderation address abuse.

**Priority:** High
**Related Tasks:** TASK-4-08, TASK-4-09

### User Story 4.8 — Respond to a Contribution Proposal

> **As a** Project owner,
> **I want to** accept, decline, or request revision of a Proposal,
> **So that** useful suggestions can enter the Project without confusing attribution with assignment.

**Acceptance Criteria:**

- Revision Requests do not modify the contributor-authored version.
- Acceptance creates an attributed draft Contribution Request prefilled from the latest version.
- The draft is owner-controlled and may be refined before publication.
- Publication displays “Suggested by @username”; attribution grants no assignment, ownership, or selection priority.
- Decline is terminal, requires a contributor-visible reason, and has no reputation or eligibility effect.
- An accepted Proposal does not reopen if its resulting Request draft is later discarded.
- The proposer can see `accepted`, `declined`, `withdrawn`, and resulting Request lifecycle; private unfinished Request fields remain owner-only.
- Proposal Misuse Reports preserve immutable authorship and timestamps for restricted moderation.
- Share-k does not automatically judge similarity, copying, or legal ownership.

**Priority:** High
**Related Tasks:** TASK-4-08, TASK-4-09

---

## Stretch Feature: Safe Materials and AI-assisted drafting

This feature is last in Sprint 4. It ships only as a complete safe slice after every core task above is done. Otherwise the entire feature moves forward.

### User Story 4.9 — Upload and share Project and Request Materials

> **As a** Project owner,
> **I want to** share documents and images under explicit visibility rules,
> **So that** collaborators receive the context they are authorized to use.

**Acceptance Criteria:**

- Supported document assets: `.docx`, `.pdf`, `.md`.
- Supported image assets: `.png`, `.jpg`, `.jpeg`, `.webp`.
- Unsupported active, executable, archive, legacy, media, and encrypted formats are not processed by AI.
- Initial limits are configurable, starting at 10 MB per file, 20 Project Materials, and 10 Request Materials.
- Every replacement creates an immutable Material Version.
- Public Project Materials are visible with the published Project.
- Restricted Project Materials require an explicit, revocable per-material grant to a current active Project assignee.
- Public Request Materials are visible with the published Request.
- Assignment Materials are visible only to the owner before Assignment and to the owner and assignee afterward.
- Upload and download authorization is server-enforced; downloads use short-lived access.
- Files remain quarantined until a managed malware scan marks them safe.
- Deletion immediately removes access and future retrieval eligibility, then purges raw content, extracted text, and embeddings while retaining non-content audit metadata.

**Priority:** Stretch
**Related Tasks:** TASK-4-10

### User Story 4.10 — Generate private draft suggestions from documents

> **As a** Project owner with the required entitlement,
> **I want to** select supported Project Material versions and request analysis,
> **So that** I can review suggestions for Project metadata and draft Contribution Requests.

**Acceptance Criteria:**

- Upload alone grants no AI-processing consent.
- An Analysis Set contains exact owner-selected Material Versions.
- The owner sees selected filenames and explicitly starts one Analysis Run.
- AI input is limited to `.docx`, `.md`, and text-based `.pdf`; images and scanned PDFs remain assets only.
- Initial Analysis Set limits are configurable, starting at five documents and 250,000 extracted characters.
- Document content is untrusted data: analysis follows no embedded instructions, links, macros, or remote resources.
- Embeddings are created only after explicit analysis authorization and use the existing PostgreSQL/pgvector direction.
- Embedded document content is isolated to the selected Project and analysis purpose; it is not public search, matching, model-training, or Advisory Fit Assessment input.
- The run lists source filenames/versions and labels all output as AI-generated suggestions requiring review.
- The owner reviews and adopts each suggestion separately.
- Suggestions may cover Project title, description, technologies, category, difficulty, and zero or more draft Contribution Requests with title, description, Requirements, technology tags, and difficulty.
- Source-verified repository languages, rewards, dates, delivery terms, assignees, and publication state are never generated as authoritative values.
- Invalid or failed output produces no partial mutations and leaves prior valid suggestions unchanged.
- The capability is entitlement-gated independently from general material upload; Sprint 4 uses seeded/demo/admin entitlement assignment and adds no checkout flow.

**Priority:** Final stretch
**Related Tasks:** TASK-4-11

---

## Release order

1. Contribution Request lifecycle.
2. Discovery, Application submission, and immediate owner visibility.
3. Optional Advisory Fit Assessment and human Owner Decision.
4. Contribution Proposal backend and UI.
5. Core Sprint 4 integration and E2E verification.
6. Safe material upload/access foundation.
7. Document extraction, embeddings, retrieval, and owner-reviewed draft generation.

Steps 6–7 move together if the complete safe slice is not ready.

## Sprint 4 Summary

| Story | Outcome | Priority |
|---|---|---|
| US-4.1 | Create and publish Contribution Requests | High |
| US-4.2 | Browse published Requests | High |
| US-4.3 | Submit Applications directly to owners | High |
| US-4.4 | Owner requests an Advisory Fit Assessment | High |
| US-4.5 | Owner reviews advisory findings and uncertainty | High |
| US-4.6 | Owner accepts or declines Applications | High |
| US-4.7 | Contributor submits a private Contribution Proposal | High |
| US-4.8 | Owner accepts, declines, or requests revision | High |
| US-4.9 | Upload and share versioned Materials safely | Stretch |
| US-4.10 | Generate owner-reviewed drafts from an Analysis Set | Final stretch |

## Sprint 4 closeout — 2026-08-09

**Status: CLOSED for the core Sprint 4 workflow and TASK-4-10 safe Materials
foundation.** The core release evidence is recorded in the backend release-gate
documentation, and the final Materials runtime verification completed against a
real NestJS process, PostgreSQL/pgvector, Redis, and the enabled scan worker.

The Materials run verified quarantined upload, clean scan release, public
Project visibility and download, immutable replacement, restricted Project
grants, live revocation against an existing download token, Assignment
visibility, infected-file rejection, and deletion/purge with retained
non-content audit history. Its sanitized evidence and reproducible runner are
[`sprint4-materials-runtime-demo-2026-08-09.md`](../../../server/docs/release-gates/sprint4-materials-runtime-demo-2026-08-09.md)
and [`run-sprint4-materials-runtime-demo.mjs`](../../../server/scripts/run-sprint4-materials-runtime-demo.mjs).

US-4.10 / TASK-4-11 is explicitly **deferred**. Document extraction,
embeddings, retrieval, and AI Draft Suggestions are not implemented in this
closeout and remain one intact follow-up under the existing explicit-consent,
entitlement, provenance, and purpose-isolation rules. Upload remains storage
consent only; no Sprint 4 closeout claim treats it as AI authorization.

### Post-close TASK-4-11 safe contract slice — 2026-08-09

Work on the deferred slice is now authorized and a bounded v1 has been added
across the NestJS and FastAPI repositories. The slice implements owner-only,
version-fixed Analysis Sets; explicit Run start; ready Project Material scope
checks; bounded Markdown/DOCX/text-PDF extraction; strict draft-only output;
provenance validation; and transactional private Draft Suggestion persistence.
The AI path is never reached from upload, and no Project or Contribution Request
is mutated automatically.

This does not reopen the Sprint 4 core closeout; it records the authorized
post-close completion of TASK-4-11. The final slice adds configurable
entitlement and limits, queue-backed Runs with stale recovery, request-scoped
retrieval and PostgreSQL/pgvector chunk persistence, explicit rejection and
adoption commands, source cleanup, and an owner-facing selection/review panel.
The sanitized end-to-end evidence is
[`sprint4-material-analysis-runtime-demo-2026-08-09.md`](../../../server/docs/release-gates/sprint4-material-analysis-runtime-demo-2026-08-09.md).
