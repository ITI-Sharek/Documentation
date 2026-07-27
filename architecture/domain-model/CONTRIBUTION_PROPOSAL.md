# Aggregate: CONTRIBUTION PROPOSAL

> New under DEC-037 and ADR 0003. Exact tables, indexes, idempotency, and concurrency rules belong in the Sprint 4 specification.

## Description

A contributor-authored suggestion, private between that contributor and a published active Project's owner while pending, for new work within the Project. It is not an Application, Assignment offer, or Contribution Request.

## Components

- **Contribution Proposal** — identity, Project, proposer, current state, and lifecycle.
- **Proposal Version** — immutable contributor-authored title, problem/opportunity, proposed outcome, and Project benefit.
- **Proposal Revision Request** — owner feedback that changes no Proposal content.
- **Proposal Decline** — terminal owner response with contributor-visible reason.
- **Proposal Attribution** — permanent public credit on the resulting published Contribution Request.
- **Proposal Misuse Report** — evidence-backed moderation entry point without an automatic ownership/copying verdict.

## Lifecycle

```text
PENDING_OWNER_RESPONSE ↔ REVISION_REQUESTED
        ├─ ACCEPTED
        ├─ DECLINED
        └─ WITHDRAWN
```

Pending Proposals do not expire automatically.

## Business Rules

1. Only an active contributor may propose work for an active published Project accepting Proposals.
2. Pending content is visible only to proposer and owner in ordinary use; restricted moderators may access it only for a filed case or required safety investigation.
3. Only contributors author Proposal Versions. Owners request revisions rather than edit them.
4. Acceptance creates one attributed, owner-controlled draft Contribution Request.
5. Acceptance creates no Application or Assignment and grants no selection priority.
6. The owner may edit the resulting draft; attribution means “originated from,” not approval of every later word.
7. Decline is terminal, preserves versions, requires a reason, and has no reputation or eligibility effect.
8. Withdrawal is available only before acceptance or decline.
9. Accepted/declined/withdrawn threads do not reopen; materially new work uses a new Proposal.
10. Share-k preserves authorship and timestamps and supports moderation but does not automatically decide similarity or legal ownership.

## References

- `CONTEXT.md`
- ADR 0003
- DEC-037
