# Share-k — Product State Model **v4 (approved)**

> **Phase 0 correction (DEC-078, ADR 0015, 2026-08-14):** an Eligibility Evaluation sits ahead of `PENDING_OWNER_REVIEW` and can terminate a submission **before an Application row exists**. It also gates Contribution Proposal creation and new Proposal Versions. No Application status is added or restored — the refusal happens outside the machine.

> **Sprint 4 correction (DEC-036–DEC-039, 2026-07-27):** Application submission routes every otherwise-valid Application directly to owner review. Advisory Fit Assessment is an optional sidecar and never an Application gate. Contribution Proposal is a separate lifecycle. This version incorporates and completes the earlier DEC-030–DEC-035 correction.

> **Version note**: v4 adds the pre-submission Eligibility Evaluation to the Application and Contribution Proposal sections and leaves every other v3 machine intact. v3 superseded the v2 Application and Task Invitation gate semantics while preserving the approved Project, Contribution Request, Delivery, and profile states except where a newer decision says otherwise. The ERD/schema must migrate to match (`architecture/domain-model/_MVP-DECISION-DELTA.md`).
>
> Visual priority: **Blocking** (owns the screen) > **Attention** (badge/banner) > **Info** (chip) > **Quiet** (muted/history).
> Labels en / ar follow the controlled glossary (`arabic-glossary.md`, DEC-014). UI copy uses only the active language (DEC-008).

---

## 1. Contributor profile (DEC-002, §5)

Approved profile-level machine (persisted or deterministically derived per backend design; the *machine* is the contract):

```
NOT_STARTED → INGESTION_QUEUED → INGESTING → PENDING_ADMIN_REVIEW → APPROVED | PARTIALLY_APPROVED | REJECTED
                                   ↓                                            ↓ (re-analysis)
                              ANALYSIS_FAILED                          REANALYSIS_REQUESTED → INGESTION_QUEUED
SUSPENDED — admin action, any time
```

Plus per-skill statuses (unchanged, confirmed): `pending | approved | rejected | disputed`.
Derived `contributor_eligibility_status` for authorization: `PENDING_PROFILE_REVIEW · VERIFIED · PROFILE_REJECTED · REANALYSIS_IN_PROGRESS · SUSPENDED`.

| State | Label en / ar | Meaning · visibility | Actions / recovery | Priority | Notification |
|---|---|---|---|---|---|
| NOT_STARTED | Connect GitHub / اربط حساب GitHub | No GitHub connected; owner-only view | Connect | Blocking (onboarding) | — |
| INGESTION_QUEUED | Queued for analysis / في انتظار التحليل | Accepted, not started | Wait; leave-and-notify | Info | — |
| INGESTING | Analyzing… / جارٍ التحليل | Staged progress via ingestion contract (DEC-015) | Wait | Info / Blocking in onboarding | on completion |
| ANALYSIS_FAILED | Analysis failed / تعذّر التحليل | Terminal technical failure | **Retry**, support | Attention | `system` |
| PENDING_ADMIN_REVIEW | In review / قيد المراجعة | Human gate; copy: "Most profile reviews are completed within 48 hours." (DEC-011) | Explore meanwhile; applying gated | Attention until resolved | `skill_review` on decision |
| APPROVED | Verified / موثَّق | All reviewed skills usable; eligibility = VERIFIED | — | Positive moment | `skill_review` |
| PARTIALLY_APPROVED | Partially verified / موثَّق جزئيًا | **May apply using approved skills only** (§5 rule) | Review rejected skills → dispute or improve | Attention once | `skill_review` |
| REJECTED | Not verified / غير موثَّق | **Eligibility restriction, not account deactivation** (DEC-002): may browse, view reasons, re-analyze, dispute, edit profile; may not apply / be matched / appear verified | Dispute · re-analyze after meaningful GitHub changes | Attention | `skill_review` |
| REANALYSIS_REQUESTED | Re-analysis requested / طلب إعادة التحليل | Regeneration queued; current approved skills stay active until review completes | Wait | Info | on completion |
| SUSPENDED | Suspended / موقوف | Admin trust action (`USER.status`) | Contact support | Blocking | `system` |

**Qualification rules (§5, binding)**: only approved skills qualify. Pending, rejected, disputed, and unapproved low-confidence skills never qualify for eligibility or matching.

---

## 2. Project (unchanged from ERD)

`draft → published → archived`, with transient import UI states (importing, import-failed with distinct causes). The previously proposed `paused` and `unarchive` states were **not approved** — dropped from the model. Reopening/major lifecycle additions are post-MVP.

---

## 3. Contribution request (§5 approved)

```
DRAFT → PUBLISHED → ASSIGNED → IN_PROGRESS → AWAITING_DELIVERY → DELIVERY_SUBMITTED → COMPLETED
   └──────────────┴─── CANCELLED (owner, any pre-completion point; reopen = explicit owner action)
PUBLISHED → EXPIRED (deadline passes unassigned — approved state)
```

| State | Label en / ar | Rules · actions | Priority | Notification |
|---|---|---|---|---|
| DRAFT | Draft / مسودة | Owner-only; edit, publish (quota-checked), delete | Info | — |
| PUBLISHED | Open for applications / متاح للتقديم | Only state accepting applications | Info | owner: Application arrives |
| ASSIGNED | Assigned / تم إسناده | Acceptance moment; **other pending applications → NOT_SELECTED automatically** (DEC-005); closed to new applications | Attention (accepted contributor) | `application_status` all applicants |
| IN_PROGRESS / AWAITING_DELIVERY | In progress / قيد التنفيذ · Awaiting delivery / بانتظار التسليم | Work phase; UI may render these as one composed phase with the delivery panel | Info | — |
| DELIVERY_SUBMITTED | Delivery submitted / تم تسليم العمل | Owner review pending (delivery machine §4 drives detail) | Attention (owner) | `delivery_update` |
| COMPLETED | Completed / مكتمل | Requires approved delivery; reputation event fires | Quiet | `delivery_update` |
| CANCELLED | Cancelled / ملغى | Any pre-completion point; applicants notified with impact; **reopen requires explicit owner action** | Quiet / Attention to affected | `application_status` |
| EXPIRED | Expired / منتهي الصلاحية | Deadline passed without assignment | Owner: republish with new deadline | Quiet | owner `system` |

---

## 4. Application (DEC-004/005, DEC-030/031/036, DEC-078/079)

### Pre-submission gate (DEC-078, ADR 0015)

The Eligibility Evaluation runs **inside the submission transaction**, ahead of
the machine below. It is not a state — nothing is persisted as an Application
until it passes.

```
(submit) → Eligibility Evaluation ─ eligible ─→ daily allowance check ─→ PENDING_OWNER_REVIEW
                  │                                      │
                  └─ blocked ─→ 403 APPLICATION_BLOCKED_SKILL_GAP
                                (no Application row, no Application audit row,
                                 one append-only EligibilityEvaluation record,
                                 no daily slot consumed)
```

| Outcome | Meaning · rules | Actions / recovery | Priority | Notification |
|---|---|---|---|---|
| ELIGIBLE | The contributor's **approved** skills meet or exceed every `required` level in the Request's frozen Requirement Snapshot. `preferred` levels are ignored. Recomputed at submit — a verdict previously returned by `GET /tasks/:requestId/eligibility` is never trusted | Continue to the ordinary submission rules | — | — |
| BLOCKED | At least one `required` skill is missing from, or below, the contributor's approved set. Pending, rejected, and disputed skills never count. A contributor with no approved skills is blocked against **every** required skill, not an empty list | Response names each blocking skill with `requiredLevel` and `contributorLevel` (`null` when absent) · request skill-gap guidance for exactly that gap (ADR 0014, second trigger) · add repositories → re-analysis → admin approval → resubmit | **Blocking** (replaces the submit action; never rendered as a rejection) | — (synchronous refusal; guidance arrives asynchronously) |
| UNAVAILABLE | Inference or evaluation could not complete. **Fails open** — a retriable error distinct from a skill block. A provider outage must never look like a judgement about the contributor | Retry | Attention | — |

A block carries no reputation, profile, or eligibility-status effect and is
explicitly recoverable: approving a higher skill level flips the verdict with no
other action. Daily Application allowance (DEC-079) is checked only **after** the
gate passes, so a blocked attempt never consumes a slot.

### Application machine

```
(gate passed, otherwise-valid submit)
PENDING_OWNER_REVIEW ─ accept ─────────────→ ACCEPTED
        ├─ owner declines ─────────────────→ DECLINED_BY_OWNER
        ├─ another Application accepted ──→ NOT_SELECTED
        ├─ review window passes ───────────→ EXPIRED
        ├─ Request cancelled ──────────────→ REQUEST_CANCELLED
        └─ contributor withdraws ──────────→ WITHDRAWN
```

| State | Label en / ar | Meaning · rules | Actions | Priority | Notification |
|---|---|---|---|---|---|
| PENDING_OWNER_REVIEW | Sent to owner / أُرسل إلى صاحب المشروع | Entered immediately after ordinary non-AI submission rules pass. Aging: day-3 owner nudge, day-5 overdue in dashboard, day-7 expiry (DEC-004). Advisory assessment is optional and does not change this state | Contributor: withdraw · Owner: request assessment, accept, or decline | Info / **Attention (owner, escalating)** | `application_status` |
| ACCEPTED | Accepted — start working / مقبول — ابدأ العمل | Assignment; delivery expected | Submit PR link | **Attention (contributor)** | `application_status` |
| DECLINED_BY_OWNER | Not selected by owner / رفض من صاحب المشروع | Explicit Owner Decision; no profile, eligibility, reputation, or other-Application effect | Apply elsewhere · report abusive feedback | Info → Quiet | `application_status` |
| NOT_SELECTED | Not selected / لم يتم الاختيار | **Distinct from rejection** (DEC-005): another contributor chosen; copy: "Another contributor was selected for this request. This does not affect your eligibility status or reputation." | Apply elsewhere | Info → Quiet | `application_status` |
| EXPIRED | Expired / منتهي الصلاحية | 7-day owner silence (DEC-004); no reputation harm and not restorable | Reapply if the Request still accepts Applications | Info → Quiet | `application_status` (contributor) |
| REQUEST_CANCELLED | Request cancelled / أُلغي طلب المساهمة | The Contribution Request ended; carries no negative contributor judgment | Browse other Requests | Info → Quiet | `application_status` |
| WITHDRAWN | Withdrawn / تم السحب | Contributor exit before acceptance | — | Quiet | owner informed |

### Advisory Fit Assessment sidecar

```
NOT_REQUESTED
   └─ owner requests → REQUESTED
          ├─ valid complete assessment → STRONG | PARTIAL | LIMITED | UNKNOWN
          ├─ bounded attempts yield no valid assessment → UNAVAILABLE
          ├─ no assessable evidence → NOT_STARTED_NO_ASSESSABLE_EVIDENCE
          ├─ system limit → NOT_STARTED_SYSTEM_LIMIT
          └─ Application becomes terminal first → CANCELLED_NOT_NEEDED
```

Assessment state never changes the Application state above. Low confidence, inconclusive findings, and technical failure do not enter admin eligibility review. The owner may decide before, during, or after assessment processing.

Advisory Fit and the Eligibility Evaluation are **not** redundant and must not be
conflated: the gate is the coarse, level-based pre-filter answering *"may this
person apply?"* before an Application exists; Advisory Fit is the owner's
optional, evidence-cited, per-Requirement read on the applicants who got
through, answering *"which of these should I pick?"*. Advisory Fit remains
decision-neutral (DEC-030/036).

---

## 5. Contribution Proposal (DEC-037, DEC-078)

The same Eligibility Evaluation gates **both** Proposal creation and every new
Proposal Version, because a new version can escalate scope beyond what the
proposer can evidence. A proposer has no owner-authored Request to compare
against, so the required levels are inferred from the **proposal content**.
A block returns `PROPOSAL_BLOCKED_SKILL_GAP` — the same payload shape as the
Application block, one shape with two triggers — and leaves the aggregate
untouched: no proposal row on a blocked create, and the prior version stays
latest on a blocked version.

```
PENDING_OWNER_RESPONSE ─ owner requests revision ─→ REVISION_REQUESTED
        ↑ contributor submits new immutable version ┘
        ├─ owner accepts ─────────────────────────→ ACCEPTED
        ├─ owner declines with reason ────────────→ DECLINED
        └─ contributor withdraws ─────────────────→ WITHDRAWN
```

| State | Meaning · rules | Actions |
|---|---|---|
| PENDING_OWNER_RESPONSE | Private between proposer and Project owner; remains open without automatic expiry | Owner: accept, decline, request revision · Contributor: withdraw |
| REVISION_REQUESTED | Owner feedback changes no contributor-authored content; only a new Proposal Version can respond | Contributor: submit revision or withdraw |
| ACCEPTED | Creates an attributed, owner-controlled draft Contribution Request; grants no Assignment or selection priority | Owner completes/discards/publishes draft |
| DECLINED | Terminal, preserves all versions, requires contributor-visible reason, and has no reputation or eligibility effect | Contributor may submit a new Proposal |
| WITHDRAWN | Contributor terminally removes the pending Proposal from consideration | — |

Accepted Request publication shows Proposal Attribution. Proposal Misuse Reports initiate restricted moderation without automatically establishing copying, ownership, or infringement.

---

## 6. Delivery (§5 approved)

```
NOT_STARTED → SUBMITTED → (owner review) → APPROVED | CHANGES_REQUESTED | REJECTED
                                CHANGES_REQUESTED → RESUBMITTED → (owner review) …
```

| State | Label en / ar | Rules | Priority | Notification |
|---|---|---|---|---|
| NOT_STARTED | Awaiting delivery / بانتظار التسليم | Accepted application, no PR yet; deadline visible | Info | — |
| SUBMITTED | Submitted / العمل المُسلَّم — بانتظار المراجعة | PR link + notes in; **a submitted PR alone never counts as completion** (§5) | Attention (owner) | `delivery_update` |
| CHANGES_REQUESTED | Changes requested / مطلوب تعديلات | Preferred before final rejection (§5); feedback required; history preserved | **Attention (contributor)** | `delivery_update` |
| RESUBMITTED | Resubmitted / أُعيد التسليم | Back to owner review | Attention (owner) | `delivery_update` |
| APPROVED | Approved ✓ / معتمد ✓ | Rating 1–5 required; **only approved deliveries create completed-contribution reputation events** | Positive moment | `delivery_update` |
| REJECTED | Not approved / غير معتمد | Reason required; dispute/report path | Attention | `delivery_update` |

---

## 7. Task invitation (DEC-003, amended by DEC-030/031/036)

```
SENT → VIEWED → (contributor applies via normal flow — no state link)
  ├→ DECLINED
  └→ EXPIRED
```

| State | Label en / ar | Rules |
|---|---|---|
| SENT | Invitation sent / دعوة للتقديم | Source MANUAL_MATCH or GOLD_AUTO_MATCH; copy: "Your verified skills appear to match this contribution request. Review the requirements and apply if interested." Never "You have been selected." |
| VIEWED | Viewed / تمت المشاهدة | Contributor opened it |
| DECLINED | Declined / تم الاعتذار | Contributor opted out; owner sees aggregate, not shaming detail |
| EXPIRED | Expired / منتهية الصلاحية | `expires_at` passed or request closed |

**Hard rules**: invitation ≠ assignment and does not create an Application. A contributor still reviews the Request and submits through the ordinary flow. An invitation never affects reputation or grant selection priority.

---

## 8. Assignment communication (DEC-041–075)

### Assignment Conversation

```text
ACTIVE_WRITABLE ─ Assignment completes/cancels → TERMINAL_READ_ONLY
TERMINAL_READ_ONLY ─ 11 months elapsed → EXPIRING_SOON
EXPIRING_SOON ─ 30 days elapsed → EXPIRED_PURGED
```

`EXPIRING_SOON` is a presentation/cleanup phase inside the 12-month terminal retention period, not a reopening of write access. Active conversations do not expire because of age. Report-preserved evidence follows its separate moderation retention policy.

### Chat Attachment scan

```text
QUARANTINED_SCANNING ─ clean → CLEAN_AVAILABLE
        ├─ malware → BLOCKED_TOMBSTONE
        └─ three unavailable attempts → SCAN_UNAVAILABLE
```

No pending, blocked, or unavailable attachment is downloadable. Replacement always creates a new Message/attachment; scan failure never reopens Message editing.

### Assignment Call

```text
RINGING ─ answer → ANSWERED ─ hang up / timeout / auth loss → ENDED
   ├─ no answer after 30s → MISSED
   ├─ explicit refusal → DECLINED
   ├─ participant already in a call → FAILED_BUSY
   └─ provider/capacity failure → FAILED_PROVIDER

ANSWERED ─ unexpected disconnect → RECONNECTING ─ rejoin within 30s → ANSWERED
                                      └─ timeout → ENDED
```

Call states store lifecycle metadata only. They never store media, screen content, E2EE keys, or transcripts.

### Notification read/presentation lifecycle

```text
UNREAD ↔ READ ─ retention expiry → PRESENTATION_PURGED
```

Realtime delivery, browser delivery, toast display, and priority do not alter this durable lifecycle. Only an intentional deep-link open or explicit read command marks read.

---

## 9. Cross-cutting rules (carried from v1, still binding)

1. One shared `StatusChip` grammar: neutral (draft/info) · blue (in progress/waiting) · amber (needs *your* action) · green (positive terminal) · red (negative terminal) · violet (AI processing). Icon + text always; never color-only.
2. Waiting states name the next actor (AI / admin / owner / you), but AI processing is never shown as an Application gate.
3. Negative terminal states carry the reason and one recovery action; `DECLINED_BY_OWNER`, `NOT_SELECTED`, `EXPIRED`, `REQUEST_CANCELLED`, and Proposal `DECLINED` explicitly state their limited scope and lack of reputation/eligibility harm.
4. Notification records use the semantic categories approved in `architecture/domain-model/NOTIFICATION.md`; invitations continue to use `match_found`, while Assignment communication uses `conversation_activity` and `assignment_call`.
5. Arabic labels follow `arabic-glossary.md`; UI renders one language at a time (DEC-008).
