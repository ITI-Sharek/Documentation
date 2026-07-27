---
status: accepted
---

# NestJS derives the Advisory Fit Assessment band

FastAPI returns structured, evidence-citing findings for each Contribution Request Requirement, including support level, missing evidence, confidence, uncertainty, and explanation. NestJS validates those findings and their citations, deterministically derives the overall `STRONG`, `PARTIAL`, `LIMITED`, or `UNKNOWN` fit band, and assigns `UNAVAILABLE` when no valid assessment is available. This keeps AI analysis bounded to FastAPI while making persisted product semantics, owner sorting, and business state authoritative in NestJS; FastAPI never changes Application visibility, status, or Owner Decisions.

## Considered option

Allowing FastAPI to choose the overall band was rejected because model variability would make product labels and owner queue ordering unstable across retries or model versions.
