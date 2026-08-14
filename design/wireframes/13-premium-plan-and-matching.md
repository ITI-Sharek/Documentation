# 13 · Premium plan and matching surfaces (TASK-6-01)

> **Status:** Sprint 6 design handoff. This is a low-fidelity interaction
> contract, not Figma approval. The Figma source of truth remains unresolved
> under DEC-027.

> **Current implementation sync (DEC-077/078/079/110, 2026-08-14):** The
> Bronze/Silver/Gold tiers, owner-side matching, invitations, and
> publish-time notifications described below are historical. Current plans
> are Free/Gold, owner Request limits are 5/30 per month, contributors have
> 1/5 daily Application limits, eligibility is plan-independent and runs
> before quota enforcement, and recommendations are pull-only for
> contributors (Gold up to 10). Use the current decision log and backend API
> contract for implementation.

## Policy guardrails

This design follows DEC-026, DEC-031, DEC-036, DEC-039, DEC-003, and the
current Subscription, Application, AI Match Result, and Task Invitation domain
contracts.

- Owner plans control monthly Contribution Request limits and owner-side
  matching benefits: Bronze 10, Silver 20, Gold 30 orders per calendar month.
- Silver owners see up to five matches. Gold owners see up to ten and may
  trigger the approved Gold auto-notification behavior. Bronze owners see an
  honest locked preview.
- **Superseded by DEC-079 (2026-08-14):** contributor Application submission
  *is* quota-limited again — 1 per UTC day on free, 5 on Gold. A daily
  Application counter, a quota-refusal state naming `used`, `limit`, and the
  refill instant, and an upgrade path are all in scope. The earlier guardrail
  forbidding them no longer applies.
- **Added by DEC-078 (2026-08-14):** a contributor may also be blocked from
  applying by the eligibility gate, which is independent of plan and identical
  for free and Gold. Never merge the two refusals into one screen state: a
  quota refusal says *"not today"* and an eligibility block says *"not yet, and
  here is the path"*. Neither may be presented as an upsell — the gate has no
  paid bypass, and offering one would be false.
- An invitation is not an Assignment, Application, selection, or priority
  guarantee. The contributor still uses the ordinary Application path and the
  owner still decides.
- “Priority visibility” is a presentation benefit only until a more specific
  backend contract exists. It must not silently reorder Applications, bypass
  owner review, change reputation, or imply selection.
- There is no checkout, billing, upgrade mutation, payment-provider error, or
  functional purchase CTA in this MVP. Non-Gold users may see a disabled
  upgrade action with: “Plan purchasing is not available during the MVP
  preview.”
- Explicit source-scoped skill-gap guidance is available to an active
  contributor for a published Contribution Request regardless of plan. It is
  not rejection-triggered, Gold-only, or an eligibility decision.
- `PROJECT_MATERIAL_ANALYSIS` is an entitlement-controlled future paid-state
  surface. In MVP it is available only when seeded, demo, or admin assignment
  supplies the entitlement; otherwise the UI explains the unavailable state
  without pretending that checkout exists.

## The public design seam

All surfaces consume one backend-owned `PlanStatus` read model. They do not
recalculate limits or infer benefits from the user's role, route, or plan label.
The design interface is intentionally small:

```text
PlanStatus
├─ roleContext: owner | contributor
├─ plan: bronze | silver | gold
├─ status: active | cancelled | expired
├─ source: default | admin | demo | payment_provider
├─ usage: { used, limit, periodStart, periodEnd } | null
├─ benefits: [{ key, state: included | unavailable | not_applicable, label }]
└─ entitlements: [{ key, state: granted | unavailable }]
```

The plan-status module is the deep module: settings, Request creation,
matching, dashboard, notifications, and guidance consume its small interface
while its implementation owns role-specific benefit rules. A future client
adapter can map the same read model to loading, error, and localized copy
without duplicating entitlement logic in each screen.

## Surface map

| Moment | Actor | Surface | What must be clear |
|---|---|---|---|
| Plan review | Owner/contributor | `/settings` → Subscription tab | Current plan, effective benefits, usage where applicable, and the disabled MVP upgrade state |
| Order creation | Owner | Project Requests → New Request | Remaining monthly owner orders before the form; reset date; exact consequence of reaching the limit |
| Application | Contributor | `/tasks/$taskId` | Application remains available under ordinary task rules; no plan quota or upgrade gate |
| Matching | Owner | Request → Matches tab and dashboard digest | Silver/Gold match depth, evidence, uncertainty, invitation meaning, and Bronze locked preview |
| Recommendations | Contributor | `/dashboard` | Gold recommendation entitlement or honest locked preview; applying remains independent |
| Notification | All | notification popover/inbox | Match-found or recommendation benefit, source task, and safe destination without selection language |
| Guidance | Contributor | published Request detail | Explicit guidance action is available independently of plan and does not judge eligibility |
| Material analysis | Owner | Project → Materials | Entitlement state and future paid-state copy; no checkout simulation |

## Wireframe A — Subscription tab

### Owner, Silver

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ SETTINGS / SUBSCRIPTION                                                 │
│                                                                         │
│ YOUR OWNER PLAN                                      [ SILVER ]          │
│ Active · assigned by administrator                                       │
│                                                                         │
│ REQUEST USAGE — AUG 1–31                                                │
│ 14 / 20 Contribution Requests     ██████████████░░░░░░  6 remaining     │
│ Resets September 1, 2026                                                 │
│                                                                         │
│ INCLUDED BENEFITS                                                        │
│ ✓ Up to 20 Contribution Requests per calendar month                    │
│ ✓ AI contributor matching — up to 5 suggestions per Request             │
│ ✓ Priority visibility where the owner-facing contract permits it       │
│ — Gold: up to 10 matches, auto-notification, and no platform commission │
│                                                                         │
│ [ Upgrade to Gold — unavailable in MVP preview ]                        │
│ Plan purchasing is not available during the MVP preview.                │
└─────────────────────────────────────────────────────────────────────────┘
```

### Contributor, any plan

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ YOUR CONTRIBUTOR PLAN                                [ BRONZE ]          │
│                                                                         │
│ APPLICATIONS                                       [ 1 of 1 today ]     │
│ Refills 00:00 UTC. Gold raises this to 5 per day.                      │
│ Some Requests also need approved skills at a set level.                │
│                                                                         │
│ BENEFITS                                                                │
│ • Basic task discovery and notifications                                │
│ • Verified profile and reputation                                        │
│ • Explicit skill-gap guidance when you request it for a published task │
│                                                                         │
│ [ Upgrade plan — unavailable in MVP preview ]                           │
│ Plan purchasing is not available during the MVP preview.                │
└─────────────────────────────────────────────────────────────────────────┘
```

The contributor card never uses the old “2/2 applications” or “upgrade to
avoid rejection” language. If future contributor benefits are assigned, they
appear as separate included benefits; the Application path remains unchanged.

## Wireframe B — Owner Request creation and limit states

### Before entering the form

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ MY PROJECT / REQUESTS                              [ + New Request ]    │
│                                                                         │
│ SILVER PLAN · REQUEST USAGE                                             │
│ 6 of 20 used · 14 remaining · resets September 1                         │
│ Your next Request can be published within the current allowance.        │
│                                                                         │
│ [ Create Contribution Request ]                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### At the limit

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ MONTHLY REQUEST LIMIT REACHED                                           │
│                                                                         │
│ You have used 10 of 10 Bronze Contribution Requests this month.         │
│ New Requests become available on September 1, 2026.                     │
│ Existing Projects, Requests, Applications, and Assignments are unchanged.│
│                                                                         │
│ [ View plan benefits ]   [ Upgrade — unavailable in MVP preview ]       │
└─────────────────────────────────────────────────────────────────────────┘
```

The blocked state is visible before the owner invests in the form. It states
the calendar period and preserves existing work; it does not erase drafts or
suggest that payment is available.

## Wireframe C — Request Matches tab

### Silver owner: top five

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ ADD JWT AUTHENTICATION / MATCHES                    [ SILVER · TOP 5 ]  │
│ AI suggestions use approved skills, reputation, task Requirements,      │
│ and authorized evidence. The owner decides; a match is not a selection.  │
│                                                                         │
│ #1  SARA AHMED  @sara-dev                         match relevance: high │
│     ✓ Node.js · verified   ✓ REST APIs · verified   — JWT not evidenced  │
│     Reputation: ★ 4.7 · 13 completed · 93% success                      │
│     Confidence: high                                                     │
│     “Strong Node.js and REST evidence; no direct JWT source was found.”  │
│     Sources ▸ requirement-1 · approved-skill-17                         │
│     [ View profile ] [ Invite to apply ]                                 │
│                                                                         │
│     Invitation copy: “Your verified skills appear to match this         │
│     Contribution Request. Review the Requirements and apply if          │
│     interested.”                                                         │
│                                                                         │
│ #2  …                                                                    │
│                                                                         │
│ Showing 2 of 5 available match suggestions                              │
│ [ Compare plans ]                                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

The card uses the shared AI explanation anatomy: relevance, confidence,
reasoning, matched/missing skills, uncertainty, and source attribution. A
percentage alone is not a sufficient explanation. “Invite to apply” never
becomes “Select contributor” or “You have been selected.”

### Bronze owner: locked preview

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ AI MATCHING                                                             │
│                                                                         │
│ ┌───────┐ ┌───────┐ ┌───────┐                                           │
│ │       │ │       │ │       │  Preview only                             │
│ └───────┘ └───────┘ └───────┘                                           │
│                                                                         │
│ AI matching is available on Silver (top 5) and Gold (top 10 +           │
│ approved auto-notification). Review the plan benefits to understand     │
│ the difference.                                                         │
│                                                                         │
│ [ View plan benefits ]                                                   │
└─────────────────────────────────────────────────────────────────────────┘
```

The preview does not leak contributor identity, evidence, or fabricated
scores. Loading, empty, unavailable, and provider-error states use the same
panel without making the whole Request page fail.

## Wireframe D — Contributor recommendations

### Entitled recommendation state

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ RECOMMENDED FOR YOU                                      [ GOLD ]         │
│ Based on your approved skills and verified contribution history.         │
│                                                                         │
│ BUILD GRAPHQL API                                      relevance: high   │
│ Project: Social Media Platform                                           │
│ Why: TypeScript (advanced), Node.js (intermediate), 3 approved sources  │
│ Uncertainty: no direct GraphQL delivery was found                        │
│ [ View Request ]                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Not entitled / not assigned

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ RECOMMENDED FOR YOU                                                      │
│ Personalized recommendations are not included in the current plan.      │
│ You can still browse every published Request and apply under the         │
│ ordinary rules.                                                          │
│                                                                         │
│ [ Explore Requests ] [ View plan benefits ]                              │
└─────────────────────────────────────────────────────────────────────────┘
```

This is a benefit explanation, not an Application restriction. It never
mentions a daily limit, rejected Application, or Gold-only skill-gap
guidance. Recommendations remain advisory and show why the task appeared.

## Wireframe E — Notifications, guidance, and Materials

### Match notification

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ 🔔 MATCH FOUND                                                           │
│ Your verified skills appear to match “Build GraphQL API.”                │
│ Review the Requirements and apply if interested.                         │
│                                                                         │
│ [ Open Request ]                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

The notification is ambient, durable, and recipient-safe. It never says
“selected,” “guaranteed,” or “your Application will be prioritized.”

### Explicit guidance entry point

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ REQUIREMENT COVERAGE                                                     │
│ JWT — not evidenced                                                      │
│                                                                         │
│ [ Get source-scoped guidance ]                                           │
│ This uses the Request's Requirements and your approved skills.           │
│ It is educational guidance, not an eligibility or Application decision.  │
└─────────────────────────────────────────────────────────────────────────┘
```

The action is available to an active contributor regardless of plan. Results
may include missing skills, technologies, resources, practice projects,
improvement steps, uncertainty, and source attribution. No plan upgrade CTA
is attached to this action.

### Project Material Analysis unavailable state

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ PROJECT MATERIAL ANALYSIS                                                │
│ Analyze selected, version-fixed Project Materials into private draft      │
│ suggestions when the entitlement is assigned.                            │
│                                                                         │
│ This capability is not assigned to the current plan.                     │
│ Plan purchasing is not available during the MVP preview.                 │
│                                                                         │
│ [ View entitlement details ]                                             │
└─────────────────────────────────────────────────────────────────────────┘
```

No upload or analysis begins from this state. The owner must have the explicit
entitlement and must still authorize an Analysis Set and Run.

## States and behavior

| State | Plan surface | Matching surface | Required next step |
|---|---|---|---|
| Loading | Skeleton with no guessed plan or limit | “Loading approved evidence…” | Wait; do not expose a stale action as enabled |
| Active | Plan, usage, period, benefits | Results or honest empty state | Use the contextual action |
| Near limit | Amber usage meter and remaining count | Matching remains available if entitled | Publish within allowance or view benefits |
| Limit reached | Creation disabled before form entry | Existing Requests remain readable | Wait for reset or use disabled upgrade preview |
| Expired/unavailable | Safe plan state with no fabricated entitlement | Locked/empty state | Contact supported administrator or view benefits |
| Matching in progress | Plan remains visible | Explain that AI is preparing suggestions | Wait, retry, or continue manual Application review |
| No matches | “No suggestions yet” | No invented contributor cards | Continue ordinary discovery and Applications |
| Provider/error | Plan page remains usable | Card-level error and retry | Retry without blocking Request management |
| Guidance requested | No plan gate | Structured final/SSE result | Review sources and next learning action |

## Responsive, RTL, accessibility, and motion

- Mobile owner flow puts limit status above the Request form and makes Matches
  a full-width segmented tab. Match cards stack identity, explanation, and
  actions; the plan chip remains visible in the header.
- Mobile contributor flow puts the recommendation explanation before the CTA;
  locked previews remain readable and never become disabled-looking dead ends.
- Arabic mirrors sidebar, meters, tabs, chevrons, and card alignment. Skill
  names, usernames, repository names, URLs, dates, and numeric ratios retain
  LTR isolation.
- Every benefit uses text plus icon/state, never color alone. Limit meters
  have a textual used/limit value and an accessible label.
- Focus order follows the decision: plan/limit context → explanation → action.
  Disabled upgrade controls are not keyboard traps and have explanatory text.
- Matching and recommendation cards respect reduced motion. Loading uses a
  static status fallback; no animation is required to understand a benefit.

## TASK-6-01 acceptance checklist

| Acceptance | Design evidence |
|---|---|
| Plan status displays | Wireframe A and the shared `PlanStatus` interface |
| Owner order-limit messaging | Wireframe B, before-form and reached-limit states |
| Future paid-state Material Analysis without checkout | Wireframe E entitlement state |
| Silver/Gold matching surfaces | Wireframe C, evidence-backed top-5/top-10 states |
| Gold recommended tasks | Wireframe D, entitled and locked states |
| Priority visibility indicators | Plan/status language is additive and never a selection guarantee |
| Benefits clear at order creation | Request usage appears before the form |
| No contributor Application quota/upgrade gate | Historical acceptance; current Free/Gold quota and plan-independent eligibility gate are documented above |
| Benefits clear during matching | Plan chip, match depth, confidence, reasoning, and invitation copy |
| Benefits clear in notifications | Match-found notification has safe copy and a Request destination |
| Benefits clear in guidance | Guidance is explicitly independent of plan and eligibility |
