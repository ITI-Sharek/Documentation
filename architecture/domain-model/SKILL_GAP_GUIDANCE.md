# Retired Entity: SKILL_GAP_GUIDANCE

## Status

Retired from the current MVP domain by DEC-030 and DEC-031.

The former entity was triggered by an AI `ineligible` Application decision and restricted its output to Gold contributors. Both assumptions are superseded:

- every otherwise-valid Application enters owner review;
- Advisory Fit is optional and decision-neutral;
- AI does not reject an Application;
- contributor subscription tiers do not control Application submission or rejection guidance.

No table, relationship, event, endpoint, job, or UI should be implemented from the retired design. If personalized learning guidance is reconsidered later, it requires a new user goal, privacy boundary, source policy, and ADR independent of Application outcomes.

## Historical Traceability

The old proposal referenced FR-057, FR-080, FR-082, and FR-092. DEC-030 and DEC-031 supersede that MVP interpretation.
