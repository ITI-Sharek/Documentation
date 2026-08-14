---
status: accepted
---

# AI-inferred required levels are an authorization input with a human override

A Contribution Request carries a set of required skills and levels. An AI agent
infers that set from the Request's own content; the owner may correct it while
the Request is a draft; it freezes at publication; and it is snapshotted onto
every Application at submission. NestJS — never the model — compares the
snapshot against the contributor's **approved** skills and derives the verdict.

This is the first place where an AI output is an input to an authorization
decision rather than advice. ADR 0001 keeps that split intact by moving the
judgement out of the model: the agent returns findings about *the work*, and
deterministic backend code turns findings into a refusal. The agent never sees
contributor data, so it cannot form an opinion about a person.

Four properties make the refusal defensible:

- **Human override.** The owner may add, edit, or delete any inferred row before
  publication. An overridden row is marked `source: owner_override` and survives
  re-inference. The bar a contributor is measured against is therefore always
  one a human could have set.
- **Freeze at publication.** The set becomes immutable when the Request is
  published, and each Application snapshots it. A later edit can never
  retroactively change why someone was blocked.
- **Deterministic derivation.** The verdict is a comparison over the ordered
  levels `beginner < intermediate < advanced`, computed inside the submission
  transaction. Identical inputs always produce the identical refusal, so the
  reason is reproducible for a dispute months later.
- **Recoverability.** The refusal names each blocking skill, its required level,
  and the contributor's current level, and routes to adding repositories and
  requesting re-analysis. It is free and universal — no tier gates it.

Only `required` rows can block. `preferred` rows are advisory and never affect
eligibility. Pending, rejected, and disputed skills never count toward the bar,
per the qualification rule in `architecture/state-model.md` §1.

Provider failure **fails open**. When inference is unavailable for a
Contribution Proposal, submission returns a retriable error that is distinct
from a skill block. An outage must never be presented as a judgement about a
contributor's ability.

## Considered options

**Evaluate against the live model at submit time** — rejected. Refusals would
not be reproducible: the same contributor and the same Request could yield
different verdicts on different days, and a dispute would have no artefact to
examine. It also puts provider latency and provider downtime on the submission
path.

**Derive the bar from the Request's `difficulty` field alone** — rejected. One
Request with a hard React requirement and an easy CSS requirement would get a
single bar for both, blocking contributors who are entirely capable of the work
and admitting ones who are not. The bar has to be per skill to be honest.

**Let the model return the verdict** — rejected. It reverses the ADR 0001 split
that the whole product's AI posture rests on, and it would make a refusal
unexplainable in terms the contributor can act on.

**Keep the gate advisory (warn, do not block)** — rejected by DEC-078. A warning
does not deliver the pre-qualification the product claims; owners still receive
Applications from contributors with no evidence of the required capability, and
the screening burden the product exists to remove stays with them.
