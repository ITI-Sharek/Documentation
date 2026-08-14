# Share-k — Entity Relationship Overview

> Updated 2026-08-08 through DEC-075. This is a conceptual product model, not an implementation schema. The binding order is the product decision log, root `CONTEXT.md`, accepted ADRs, `_MVP-DECISION-DELTA.md`, then feature specifications. Prisma tables and migrations require a later approved spec.

## Core relationships through Sprint 9

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    USER ||--o{ APPLICATION : submits
    USER ||--o{ CONTRIBUTION_PROPOSAL : authors

    PROJECT ||--o{ CONTRIBUTION_REQUEST : contains
    PROJECT ||--o{ CONTRIBUTION_PROPOSAL : receives
    PROJECT ||--o{ PROJECT_MATERIAL : stores
    PROJECT ||--o{ ANALYSIS_SET : scopes

    CONTRIBUTION_REQUEST ||--|{ REQUIREMENT : declares
    CONTRIBUTION_REQUEST ||--o{ APPLICATION : receives
    CONTRIBUTION_REQUEST ||--o{ REQUEST_MATERIAL : stores
    CONTRIBUTION_REQUEST ||--o| ASSIGNMENT : results_in
    CONTRIBUTION_REQUEST o|--o| CONTRIBUTION_PROPOSAL : attributed_origin

    APPLICATION ||--o{ ASSESSMENT_REQUEST : may_receive
    APPLICATION ||--o| OWNER_DECISION : receives
    APPLICATION ||--o| ASSIGNMENT : accepted_source

    ASSESSMENT_REQUEST ||--o{ ASSESSMENT_ATTEMPT : produces
    ASSESSMENT_ATTEMPT ||--o| ADVISORY_FIT_ASSESSMENT : may_complete_as
    ADVISORY_FIT_ASSESSMENT ||--o| ASSESSMENT_PRESENTATION : first_presented_as

    CONTRIBUTION_PROPOSAL ||--|{ PROPOSAL_VERSION : preserves
    CONTRIBUTION_PROPOSAL ||--o{ PROPOSAL_REVISION_REQUEST : receives
    CONTRIBUTION_PROPOSAL ||--o{ PROPOSAL_MISUSE_REPORT : may_raise

    PROJECT_MATERIAL ||--|{ MATERIAL_VERSION : versions
    REQUEST_MATERIAL ||--|{ MATERIAL_VERSION : versions
    PROJECT_MATERIAL ||--o{ MATERIAL_ACCESS_GRANT : restricts
    ANALYSIS_SET }o--o{ MATERIAL_VERSION : selects
    ANALYSIS_SET ||--o{ ANALYSIS_RUN : authorizes
    ANALYSIS_RUN ||--o{ AI_DRAFT_SUGGESTION : produces

    ASSIGNMENT ||--|| ASSIGNMENT_CONVERSATION : owns
    ASSIGNMENT_CONVERSATION ||--o{ MESSAGE : contains
    MESSAGE ||--o{ CHAT_ATTACHMENT : includes
    ASSIGNMENT_CONVERSATION ||--o{ ASSIGNMENT_CALL : hosts
```

## Core entity meanings

| Entity/Aggregate | Meaning |
|---|---|
| PROJECT | Owner-managed collaboration space; draft, published, or archived |
| CONTRIBUTION_REQUEST | Independently assignable work with explicit Required/Preferred Requirements |
| APPLICATION | Contributor submission that enters owner review immediately |
| OWNER_DECISION | Explicit human acceptance or decline |
| ASSIGNMENT | Active relationship created by accepting an Application |
| ASSIGNMENT_CONVERSATION | Persistent private communication record for one Assignment |
| MESSAGE | Ordered participant-authored communication in an Assignment Conversation |
| CHAT_ATTACHMENT | Immutable scanned Message file, isolated from Materials and AI evidence |
| ASSIGNMENT_CALL | On-demand one-to-one audio/video session for an active Assignment Conversation |
| ASSESSMENT_REQUEST | Owner's explicit request for optional Advisory Fit Assessment |
| ASSESSMENT_ATTEMPT | Immutable bounded provider effort |
| ADVISORY_FIT_ASSESSMENT | Valid evidence-backed findings and NestJS-derived Fit Band; never a decision |
| CONTRIBUTION_PROPOSAL | Private contributor-authored work suggestion |
| PROPOSAL_VERSION | Immutable contributor-authored revision |
| PROPOSAL_ATTRIBUTION | Public credit on the proposal-derived Request |
| PROJECT/REQUEST_MATERIAL | Versioned owner-provided collaboration assets |
| MATERIAL_ACCESS_GRANT | Revocable authorization for one active assignee and one Restricted Project Material |
| ANALYSIS_SET | Version-fixed owner-authorized Project Material selection |
| ANALYSIS_RUN | Explicit paid-entitlement action that may produce private suggestions |
| AI_DRAFT_SUGGESTION | Individually adoptable, non-authoritative owner draft content |

## Binding constraints

### Application and assessment

- Every Application that passes the deterministic eligibility gate and ordinary rules starts in `pending_owner_review`.
- Advisory Fit AI never hides, blocks, ranks, accepts, declines, or creates admin eligibility review.
- Eligibility is a deterministic comparison of frozen required skill levels against approved contributor skills; it is separate from plan entitlements.
- Assessment is optional, owner-requested, and fixed to submission snapshots.
- FastAPI returns structured evidence-citing findings; NestJS validates and derives Fit Band.
- Confidence is categorical. `unknown` and `unavailable` are decision-neutral.
- Accepting one Application creates an Assignment and marks pending siblings `not_selected`.

### Contribution Proposal

- Pending Proposals are private and have no automatic expiry.
- Only contributors author immutable versions; owners request revisions.
- Acceptance creates an attributed owner-controlled Request draft, not an Assignment.
- Attribution grants no ownership or selection priority.
- Evidence-backed moderation replaces automatic similarity or legal-ownership judgments.

### Materials and analysis

- Upload and AI authorization are separate.
- Every file replacement creates an immutable Material Version.
- Restricted Project access uses explicit per-material grants to active assignees.
- Analysis Sets select exact versions; later replacement does not change old runs.
- Raw content and embeddings remain purpose-isolated and never enter fit assessment.
- Safe storage/access is a release prerequisite; incomplete safeguards defer the entire stretch slice.
- AI output is private, individually adopted, and never automatically published.

## Existing adjacent domains

Identity/authentication, GitHub source authorization, skill profiles, delivery/review, reputation, subscriptions/entitlements, notifications, reports/disputes, matching/guidance, usage accounting, and AI observability remain separate aggregates. Their existing detail files continue to apply except where the decision delta or newer decision log explicitly supersedes them.

## Detail files

| Area | Detail |
|---|---|
| Binding changes | [_MVP-DECISION-DELTA.md](./_MVP-DECISION-DELTA.md) |
| User | [USER.md](./USER.md) |
| Project | [PROJECT.md](./PROJECT.md) |
| Contribution Request | [CONTRIBUTION_REQUEST.md](./CONTRIBUTION_REQUEST.md) |
| Application | [APPLICATION.md](./APPLICATION.md) |
| Advisory Fit | [ADVISORY_FIT_ASSESSMENT.md](./ADVISORY_FIT_ASSESSMENT.md) |
| Contribution Proposal | [CONTRIBUTION_PROPOSAL.md](./CONTRIBUTION_PROPOSAL.md) |
| Materials and Analysis | [MATERIALS_AND_ANALYSIS.md](./MATERIALS_AND_ANALYSIS.md) |
| Assignment Communication | [COMMUNICATION.md](./COMMUNICATION.md) |
| Delivery | [DELIVERY.md](./DELIVERY.md) |
| Delivery Review | [DELIVERY_REVIEW.md](./DELIVERY_REVIEW.md) |
| Subscription | [SUBSCRIPTION.md](./SUBSCRIPTION.md) |
| Usage | [USAGE_TRACKER.md](./USAGE_TRACKER.md) |
| AI observability | [AI_TRACE_LOG.md](./AI_TRACE_LOG.md) |
