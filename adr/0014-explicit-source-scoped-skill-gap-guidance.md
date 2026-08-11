---
status: accepted
---

# Explicit source-scoped contributor skill-gap guidance

Share-k may provide educational skill-gap guidance only after an explicit
contributor request for a currently published Contribution Request. Guidance
is independent of Application outcomes, Advisory Fit, Owner Decisions, and
subscription tier. AI does not reject, rank, score, accept, decline, or change
Application state.

The NestJS skill-guidance module authorizes the active contributor, reads the
published Contribution Request through the owning Contribution Tasks service,
reads approved skills through the owning Skill Profiles service, and sends
fixed snapshots to the authenticated FastAPI AI contract. FastAPI returns
strict structured recommendations only. No guidance result is persisted as a
business record in this slice, and the retired Application-linked
`SkillGapGuidance` entity remains unused.

The input contains only requirement snapshots, approved skill snapshots, and
bounded source capsules. The AI service may cite only the supplied source IDs.
Learning resources and URLs must be source-backed; unsupported resources are
omitted. Improvement durations are optional and are omitted unless a supplied
source supports them. Private repository contents, credentials, raw prompts,
and unrestricted evidence are not returned to the client or written to logs.

The public backend interface is:

- `POST /contributors/me/skill-gap-guidance`
- `GET /contributors/me/skill-gap-guidance/stream?contributionRequestId=<uuid>`

The internal AI interfaces are authenticated bearer-token routes for the JSON
result and a final-result SSE transport. The streamed transport is delivery
only: the complete structured result is validated before it is emitted.

## Considered options

The former Gold-only rejection-triggered Application flow was rejected because
DEC-030 and DEC-031 made Advisory Fit decision-neutral and removed contributor
tier gates. Application-linked persistence was rejected for this slice because
guidance is an explicit educational request rather than authoritative domain
state; a future saved-learning workflow requires a separate decision.
