# Entity: SKILL_GAP_GUIDANCE

## Status

The former Application-linked entity is retired. The current MVP supports an
ephemeral, explicit guidance recommendation under ADR 0014.

The retired entity was triggered by an AI `ineligible` Application decision and
restricted its output to Gold contributors. Both assumptions remain
superseded:

- every otherwise-valid Application enters owner review;
- Advisory Fit is optional and decision-neutral;
- AI does not reject an Application;
- contributor subscription tiers do not control Application submission or
  guidance.

## Current explicit guidance contract

- Trigger: an authenticated active contributor explicitly requests guidance for
  a currently published Contribution Request.
- Input: fixed Requirement Snapshots, approved skill snapshots, bounded source
  capsules, an allowlist of source IDs, and a contract version.
- Output: missing or below-target skills, recommended technologies, learning
  resources, practice projects, optional source-backed improvement steps, safe
  source attribution, and technical metadata.
- Safety: “missing” means not evidenced in the supplied snapshot, never
  incapability or ineligibility. AI never produces an Application status,
  decision, score, rank, or tier recommendation.
- Ownership: NestJS authorizes the request and assembles snapshots; FastAPI
  performs structured analysis; no business table is written by the AI
  service.
- Delivery: JSON and a final-result SSE transport are supported. The complete
  structured result is validated before emission.
- Failure: empty source scope returns
  `NOT_STARTED_NO_ASSESSABLE_EVIDENCE`; provider limits return
  `NOT_STARTED_SYSTEM_LIMIT`; malformed or timed-out provider output fails
  closed without partial guidance.

No Application-linked table, relationship, event, or rejection-triggered job
should be implemented from the retired design. Saved learning plans or richer
resource catalogs require a separate approved decision.

## Historical Traceability

The old proposal referenced FR-057, FR-080, FR-082, and FR-092. DEC-030 and
DEC-031 supersede that MVP interpretation. ADR 0014 defines the current
independent guidance slice.
