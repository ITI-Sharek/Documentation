---
status: accepted
---

# Preserve an append-only audit trail without event sourcing

NestJS-owned domain tables remain authoritative for current Share-k business state and are never reconstructed by replaying audit events. Every Contribution Request, Application, Owner Decision, Assessment Attempt, and Assignment transition appends a typed, versioned audit event atomically with its state change. Owner Decisions, Assessment Attempts, and relevant snapshots are immutable first-class records; corrections create linked superseding records instead of overwriting history.

Audit events identify the aggregate, actor, timestamp, reason, state transition, applicable decision and snapshot versions, correlation, causation, and idempotency identifiers. Payloads stay minimal and audience-safe: credentials, secrets, unrestricted private-source content, raw provider traces, and unnecessary full-record copies are prohibited. External event delivery uses a transactional outbox that is separate from the audit trail.

## Considered options

Event sourcing was rejected because Share-k needs trustworthy history without making replay correctness and event-schema evolution prerequisites for ordinary state reads. A single mutable audit snapshot was rejected because it cannot preserve retries, corrections, or the historical basis of consequential decisions.
