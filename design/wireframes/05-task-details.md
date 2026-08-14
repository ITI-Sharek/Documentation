# 05 · Contribution Request details (`/tasks/$taskId`)

> Updated for DEC-078/079 (2026-08-14). Eligibility is a plan-independent,
> deterministic gate before Application creation; the daily Application quota
> is checked only after the gate passes. Exact route/API work remains
> contract-first.

**Job:** present the frozen required-skill bar honestly, show advisory fit separately, explain any eligibility block, and send a gate-passing Application directly to the Project owner.

```text
┌──────────────────────────────────────────────────────────────────────┐
│ Requests / Add JWT authentication        ((Open for Applications))  │
│ Project: sharek-backend · Owner: @karim                             │
├───────────────────────────────────────┬──────────────────────────────┤
│ DESCRIPTION                           │ VERIFIED COVERAGE            │
│ Implement JWT-based authentication…   │ Node.js   ✓ approved         │
│                                       │ REST APIs ✓ approved         │
│ REQUIRED REQUIREMENTS                 │ JWT       — not evidenced    │
│ • Implement login and refresh flow    │                              │
│ • Protect private routes              │ Advisory only. This does not │
│                                       │ affect whether you may apply │
│ PREFERRED REQUIREMENTS                │ or the owner's decision.     │
│ • Prior JWT rotation experience       │                              │
│                                       │ [Apply]                      │
│ DETAILS                               │ [View Project]               │
│ Applications close  Aug 10            │                              │
│ Target completion  Aug 20             │                              │
│ Difficulty          Intermediate      │                              │
│ Reward              $120              │                              │
│                                       │                              │
│ PUBLIC REQUEST MATERIALS              │                              │
│ architecture-notes.pdf                │                              │
└───────────────────────────────────────┴──────────────────────────────┘
```

## Honesty contract

- Required and Preferred Requirements are separate.
- Technology tags never substitute for Requirements.
- The verified-coverage hint is deterministic and advisory, with no percentage, eligibility label, or pass/fail language.
- Missing evidence is displayed as “not evidenced,” not “incapable.”
- Raw Project/Request Materials are not Advisory Fit Assessment criteria.

## Apply flow

```text
Step 1 — Compose                       Step 2 — Sent
┌ Apply to this Request ────────────┐  ┌ Application sent ─────────────┐
│ Contribution Approach (optional) │  │ Sent to @karim for review.    │
│ [How I would perform this work…] │  │ The owner may decide directly │
│                                  │  │ or request an advisory         │
│ Proposed delivery duration       │  │ assessment.                    │
│ [ 5 ] days                       │  │                                │
│                                  │  │ [View Application]             │
│ [Cancel] [Send Application]      │  └────────────────────────────────┘
└──────────────────────────────────┘
```

No AI validation outcome appears between these steps. Eligibility is recomputed
inside submission; a passing Application reaches the owner immediately, while a
block names each required skill, required level, and contributor level and
offers the recovery path.

## Apply-button states

| Condition | Button state |
|---|---|
| Ordinary rules pass | `[Apply]` |
| Already applied | Replace with status + `[View Application]` |
| Applications closed | Disabled with close-time explanation |
| Request cancelled/assigned/completed | Hidden; lifecycle explanation shown |
| Eligibility gap | Disabled with each blocking skill and level; no paid bypass |
| Daily quota reached | Disabled with used, limit, and UTC reset time |
| Contributor not authorized | Disabled with the actual authorization reason |

## Submission errors

- `ALREADY_APPLIED`
- `APPLICATIONS_CLOSED`
- `REQUEST_TERMINAL`
- `APPLICATION_NOT_AUTHORIZED`
- `APPLICATION_BLOCKED_SKILL_GAP`
- `APPLICATION_DAILY_LIMIT_REACHED`

There is no `eligible`, `ineligible`, `review_needed`, `validation_failed`, or
AI-pass Application state. The eligibility block and daily quota refusal are
separate, actionable pre-submission states.

## Responsive and bidi behavior

- Mobile: verified-coverage panel collapses below Requirements; sticky Apply bar.
- RTL: layout mirrors, but repository names, code, URLs, technology tokens, and durations retain appropriate bidi isolation.
- Status and findings use icon plus text, never color alone.
