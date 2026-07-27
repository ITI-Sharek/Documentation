# Aggregate: ADVISORY FIT ASSESSMENT

> **Replaces `AI_VALIDATION_RESULT` under DEC-030 and DEC-036.** Exact tables and API contracts belong in the Sprint 4 specification; this file records the binding aggregate boundaries.

## Description

An optional, owner-requested, evidence-backed analysis of how one contributor's fixed authorized Evidence Snapshot relates to one Application's fixed Requirements. It informs human judgment and never produces an eligibility or selection decision.

## Components

### ASSESSMENT_REQUEST

Records the authorized Project owner's explicit request for one pending Application and its fixed snapshots.

Required semantics:

- identifies the Application, requesting owner, Requirement Snapshot, and Evidence Snapshot;
- is idempotent for the same owner intent;
- may produce multiple bounded Assessment Attempts;
- records `NOT_STARTED_SYSTEM_LIMIT`, `NOT_STARTED_NO_ASSESSABLE_EVIDENCE`, or `CANCELLED_NOT_NEEDED` without inventing a Fit Band; and
- never changes Application status or visibility.

### ASSESSMENT_ATTEMPT

An immutable record of one provider effort.

Required semantics:

- attempt number and link to the Assessment Request;
- structured Requirement Findings and evidence citations when returned;
- model/provider version, timing, correlation, and safe technical outcome;
- no raw unrestricted private evidence, credentials, secrets, or provider trace in the domain audit event; and
- retries/corrections create linked records rather than overwriting history.

### ADVISORY_FIT_ASSESSMENT

A valid complete result accepted by NestJS after validating findings and citations.

Required semantics:

- one finding per Requirement: `supported`, `partially_supported`, `not_evidenced`, or `inconclusive`;
- categorical confidence: `high`, `medium`, or `low`;
- explicit uncertainty and audience-safe explanation;
- deterministic NestJS-derived Fit Band: `strong`, `partial`, `limited`, or `unknown`;
- `unavailable` only when no valid complete assessment exists after bounded processing;
- Preferred Requirements never change the Fit Band; and
- no percentage score, eligibility flag, rank, recommendation, or Application transition.

### ASSESSMENT_PRESENTATION

Records the first visible presentation of a completed assessment in the authorized owner interface. It does not claim the owner read or understood it.

## Relationships

```text
APPLICATION 1 ── 0..N ASSESSMENT_REQUEST
ASSESSMENT_REQUEST 1 ── 0..N ASSESSMENT_ATTEMPT
ASSESSMENT_ATTEMPT 1 ── 0..1 ADVISORY_FIT_ASSESSMENT
ADVISORY_FIT_ASSESSMENT 1 ── 0..1 ASSESSMENT_PRESENTATION
```

## Business Rules

1. Only the authorized Project owner may request assessment for a pending Application.
2. Application submission never triggers assessment automatically.
3. FastAPI returns structured findings; NestJS validates them and derives product semantics.
4. Missing evidence is not proof of inability or ineligibility.
5. Low confidence, `unknown`, and `unavailable` never create admin eligibility review.
6. The owner may accept or decline without an assessment or while processing is pending.
7. Raw Project Materials and Request Materials are not Assessment criteria or evidence.

## References

- `CONTEXT.md`
- ADR 0001 — NestJS derives the Advisory Fit Assessment band
- ADR 0002 — Preserve an append-only audit trail without event sourcing
- DEC-030 and DEC-036
