# 05 · Contribution Request details (`/tasks/$taskId`)

> Updated for DEC-036–039. Application submission has no AI gate or contributor-attempt quota. Exact route/API work remains contract-first.

**Job:** present explicit Requirements honestly, provide useful advisory context, and send an otherwise-valid Application directly to the Project owner.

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

No validation/loading outcome appears between these steps. The owner sees the Application immediately.

## Apply-button states

| Condition | Button state |
|---|---|
| Ordinary rules pass | `[Apply]` |
| Already applied | Replace with status + `[View Application]` |
| Applications closed | Disabled with close-time explanation |
| Request cancelled/assigned/completed | Hidden; lifecycle explanation shown |
| Contributor not authorized | Disabled with the actual non-AI authorization reason |

## Submission errors

- `ALREADY_APPLIED`
- `APPLICATIONS_CLOSED`
- `REQUEST_TERMINAL`
- `APPLICATION_NOT_AUTHORIZED`

There is no `eligible`, `ineligible`, `review_needed`, `validation_failed`, daily-quota, or AI-pass screen.

## Responsive and bidi behavior

- Mobile: verified-coverage panel collapses below Requirements; sticky Apply bar.
- RTL: layout mirrors, but repository names, code, URLs, technology tokens, and durations retain appropriate bidi isolation.
- Status and findings use icon plus text, never color alone.
