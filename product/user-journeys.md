# Share-k — Core User Journeys (Step 5)

> **Contributor policy correction (DEC-030–DEC-039, through 2026-07-27):** AI fit is owner-requested and advisory; every otherwise-valid Application enters owner review immediately; contributor quotas/Gold restrictions and GitHub-only evidence assumptions are superseded. GitHub OAuth links identity only; evidence authorization requires explicit repository selection. Use `contributor-experience-brief.md`, state-model v3, and the Sprint 4 specification for implementation.

> The original 38 journey items are grouped into 11 journey maps; Sprint 9 adds one shared Assignment Communication journey. Many items are stages of one continuous experience and designing them separately would fracture the flow. Every requested item is covered and cross-referenced.
> State labels reference `state-model.md`. Screens reference `screen-inventory.md`.

---

# Contributor journeys

## CJ-1 · Registration → Activation
*Covers: registration, role selection, GitHub connection, GitHub analysis, AI skill profile generation, pending admin review, profile approval (items 1–7).*

- **Entry**: home "Get started", pricing, or direct `/register` link.
- **Preconditions**: none (new user); has a GitHub account with some activity.
- **Goal**: become a fully active contributor able to apply to tasks.
- **Steps & decisions**:
  1. Register (email, password, name, platform username [DEC-016], language). **Decision: role** — contributor vs. owner, presented as two outcome-framed cards ("Contribute and build verified experience" / "Publish projects and find contributors"). Copy per DEC-001: "Choose how you want to use Share-k initially. Additional roles may be supported later." (no role switching in MVP UI; never say "never"). [Confirmed — register API]
  2. → `/onboarding` step 1: **Connect GitHub**. Consent screen lists exactly what is read (public repos, READMEs, languages, commit activity) and why, before redirecting to GitHub OAuth. [Confirmed FR-027–028]
  3. OAuth return → step 2: **Analysis**. Live progress through ingestion stages (`GITHUB_ACCOUNT.ingestion_status`) then AI profiling. User can leave; notification + resumable state. [Confirmed]
  4. → step 3: **Generated profile preview**. Skills with proficiency + confidence + evidence. Decision: contributor can flag an obviously wrong skill *before* admin review [UX-Required].
  5. → step 4: **Pending admin review**. Expectation-setting copy; "we'll notify you." Meanwhile: explore is open, applying is gated with the reason shown. [Confirmed FR-014]
  6. Admin decision → notification `skill_review` → **approved / partially approved / rejected** outcome screen.
- **Success**: ≥1 approved skill → activation moment (dashboard unlocks applying; celebrate briefly, then point to matched tasks).
- **Failure states**: OAuth denied/cancelled (retry, explain why GitHub is required — no GitHub-less path in MVP [Confirmed FR-011]); ingestion `failed` (retry CTA, support link); AI generation produces zero skills (honest empty result → guidance: "add public repos, then re-analyze"); admin rejects all (path: read reasons → dispute or improve GitHub → re-analyze).
- **Empty/loading**: analysis stage feedback is the loading state; never a blank spinner (Principle 4).
- **Permissions**: all steps require session; steps sequential.
- **Trust concerns**: OAuth scope fear → consent copy + "disconnect anytime" (settings). AI judging fear → preview + dispute path visibility.
- **Recovery**: every terminal failure has exactly one obvious next action (retry / re-analyze / dispute).
- **Notifications**: analysis complete; review decision (`skill_review`).

## CJ-2 · Discovery → Evaluation
*Covers: project discovery, project evaluation, contribution-task evaluation (items 8–10).*

- **Entry**: dashboard "recommended", sidebar Explore/Tasks, notification `task_recommendation` (Gold), public link.
- **Preconditions**: none to browse; approved profile to see personal fit.
- **Goal**: choose a Contribution Request worth applying to.
- **Steps & decisions**:
  1. `/explore` or `/tasks` → filter by stack/category/difficulty; semantic search ("realtime chat in Go"). [Confirmed FR-041–045]
  2. Project details → judge health: activity, languages, owner, open tasks. **Decision: worth my time?**
  3. Request details → Required/Preferred Requirements plus advisory requirement-vs-approved-skills hint. **Decision: apply, pick another, or prepare first?** The hint never changes the ability to apply.
- **Success**: confident apply decision (proceeds to CJ-3) — or a confident *not now* with alternatives ("4 similar tasks match you fully").
- **Failure/empty**: no results (widen-filters CTA); zero fully-matched tasks (nearest matches + what's missing); unauthenticated (fit panel replaced by join CTA).
- **Loading**: skeleton cards; filters stay interactive during fetch.
- **Trust concerns**: match hints must be evidence-based, uncertainty-aware, and clearly advisory.
- **Notifications**: none required; Gold recommendations arrive via `task_recommendation`.

## CJ-3 · Application → Owner Decision
*Covers: Application submission, owner review, acceptance/decline, and terminal sibling outcomes.*

- **Entry**: Request details → Apply.
- **Preconditions**: authorized contributor; Applications open; no prohibited duplicate.
- **Steps**:
  1. Apply modal: Contribution Approach plus Proposed Delivery Duration → submit.
  2. Ordinary non-AI rules pass; Requirement and authorized Evidence Snapshots are fixed.
  3. Application enters `PENDING_OWNER_REVIEW` immediately; contributor sees “Application sent to the Project owner.”
  4. Owner may inspect immediately and optionally request an Advisory Fit Assessment.
  5. Owner accepts → `ACCEPTED` + Assignment; or declines → `DECLINED_BY_OWNER`.
  6. When another Application is accepted, pending siblings become `NOT_SELECTED`.
- **Success**: accepted; contributor knows exactly what to do next.
- **Failure**: duplicate, closed/cancelled Request, missing authorization, or terminal state blocks submission explicitly. Assessment failure never affects the Application. Owner silence → day-3 nudge, day-5 overdue, day-7 `EXPIRED` with no reputation harm.
- **Decisions**: withdraw (allowed before acceptance [Confirmed]).
- **Trust**: selection is explicitly human; `DECLINED_BY_OWNER`, `NOT_SELECTED`, `EXPIRED`, and `REQUEST_CANCELLED` state their limited scope.
- **Notifications**: `application_status` on owner decision, sibling outcome, expiry, cancellation, and withdrawal.

## CJ-4 · Advisory Fit Assessment
*Covers: optional owner-requested evidence analysis for a pending Application.*

- **Entry**: owner opens any `PENDING_OWNER_REVIEW` Application and requests assessment.
- **Steps**:
  1. Share-k analyzes fixed Requirements against the fixed authorized Evidence Snapshot.
  2. FastAPI returns evidence-citing Requirement Findings; NestJS validates and derives Fit Band.
  3. Owner sees supporting/missing evidence, categorical confidence, uncertainty, and explanation.
  4. Owner still makes the decision; `UNKNOWN`, `UNAVAILABLE`, and low confidence remain neutral.
- **Success**: the owner gains inspectable context without delegating selection.
- **Failure**: system limit, no assessable evidence, bounded technical failure, or Application becoming terminal. None creates an admin eligibility queue or Application transition.
- **Trust**: missing evidence is not inability; the UI never uses pass/fail, score, or recommendation language.
- **Notifications**: no contributor eligibility notification is generated from assessment.

## CJ-4A · Contribution Proposal
*Covers: privately suggesting new Project work and following its attributed outcome.*

- **Entry**: active published Project accepting Proposals → “Suggest work.”
- **Preconditions**: active contributor and active published Project.
- **Steps**:
  1. Contributor enters title, problem/opportunity, proposed outcome, and Project benefit.
  2. Pre-submit disclosure explains that acceptance creates an attributed owner draft, another contributor may perform the work, and no Assignment/priority is granted.
  3. Proposal remains private and open until owner accepts, declines, requests revision, or contributor withdraws.
  4. A Revision Request changes no content; contributor may submit a new immutable Proposal Version.
  5. Acceptance → owner prepares an attributed draft; publication notifies and links the proposer.
  6. Decline → required reason, no reputation/eligibility effect.
- **Trust**: authorship and timestamps are preserved; Proposal Misuse Report starts moderation without promising an automatic theft/ownership verdict.

## CJ-5 · Delivery → Approval → Reputation
*Covers: work delivery via PR link, owner approval, rating & reputation update (items 16–18).*

- **Entry**: accepted application (notification or `/applications` "needs action" tab).
- **Preconditions**: `application.status = accepted`. [Confirmed]
- **Steps & decisions**:
  1. Work happens on GitHub (outside platform). Application detail shows deadline and expectations.
  2. **Submit delivery**: PR URL (validated format) + optional notes. [Confirmed — DELIVERY]
  3. Status `submitted` → `under_review` — "waiting on owner review."
  4. Owner outcome: **approved** (→ step 5) · **revision_requested** (feedback shown → contributor revises PR → resubmit; delivery returns to review [Confirmed — DELIVERY.status]) · **rejected** (reason + rating shown; dispute/report path for unfair treatment).
  5. Approved → completion moment: rating + feedback received, reputation delta shown ("4.6 → 4.7 · 6 completed · success 92%"), share-profile prompt. [Confirmed FR-065, REPUTATION_RECORD recalculation]
- **Success**: contribution counted, reputation visibly moved (Principle 8).
- **Failure**: wrong PR URL (inline validation); deadline passed before delivery (state shows it; owner may still review or cancel); repeated revision loops (each round preserves feedback history).
- **Trust**: rating criteria transparent; reputation formula explained on profile ("computed only from approved deliveries and owner ratings").
- **Notifications**: `delivery_update` on submit (to owner) and each outcome (to contributor).

## ACJ-1 · Assignment Conversation → Optional Call
*Shared by the accepted contributor and Project owner after Assignment creation.*

- **Entry**: Message button in the authenticated shell, `/messages`, Assignment deep link, grouped Conversation Activity Notification, or incoming-call surface.
- **Preconditions**: current user is the Assignment's owner or assigned contributor; an Assignment Conversation exists atomically with the Assignment.
- **Steps & decisions**:
  1. Open the conversation and recover durable history/unread state through HTTP; realtime accelerates new activity.
  2. Send plain-text Messages, one-level replies, small reactions, and up to five accepted 25 MB Chat Attachments. Attachments remain unavailable while scanning.
  3. Edit or retract a sent Message only before 15 minutes and before the other participant sends any later Message. Once that later Message exists, prior Messages cannot be edited or retracted.
  4. Optionally start an on-demand one-to-one call. The recipient may answer, decline, or miss it; media devices start off and require explicit activation.
  5. During an answered call, either participant may minimize it across same-origin authenticated navigation, control media, explicitly share a desktop screen, or end it.
  6. When the Assignment completes/cancels, the conversation becomes read-only. It remains available for 12 months, warns 30 days before purge, and supports requester-private export.
- **Success**: both participants coordinate inside the Assignment boundary without making communication a selection, reputation, matching, or AI input.
- **Failures/recovery**: realtime disconnect falls back to durable commands and HTTP reconciliation; scanning remains fail-closed; unsupported media permissions offer audio/listen-only fallback; provider/free-cap failure disables new calls while chat and Notifications continue.
- **Safety**: targeted reports preserve only the selected item, applicable revisions, and at most 10 surrounding Messages in each direction. Suspension revokes communication immediately without exposing private moderation details.
- **Notifications**: one grouped `conversation_activity` entry per unread burst; `assignment_call` for ringing/missed-call lifecycle; browser delivery is optional, content-free, and best-effort.

---

# Project owner journeys

## OJ-1 · Registration → First published project
*Covers: registration, GitHub connection, repository import, metadata review, project publishing (items 1–5).*

- **Entry**: home "I have a project" → register as owner.
- **Goal**: project live in contributor discovery.
- **Steps & decisions**:
  1. Register (role = owner) → `/onboarding`: connect GitHub (owner copy: "to import your repositories"). [Confirmed FR-001]
  2. Import: pick from repo list (`GET /github/repositories` [Existing]) or paste `owner/repo`. Import runs (`POST /projects/import/github` [Existing]) → draft project with fetched metadata. [Confirmed FR-034–035]
  3. **Review metadata**: fetched fields labeled "from GitHub"; owner edits description/tags, **decides category + difficulty** (these drive discovery filters and matching — help text must say so). [Confirmed FR-003, FR-036]
  4. **Publish** decision — consequence stated: visible to all contributors; metadata indexed for semantic search. [Confirmed FR-037–038]
- **Success**: published state + immediate next step: "create your first contribution request."
- **Failures**: repo not found / private / rate-limited (distinct, actionable errors); duplicate repo URL — already imported by anyone [Confirmed — unique constraint] (explain + support path); import partially fails (draft saved with missing fields flagged).
- **Empty/loading**: repo list skeleton; import progress with stage feedback.
- **Permissions**: owner or admin only. [Existing]
- **Trust**: owner must feel in control of what's published — nothing goes live without explicit confirm. [Confirmed]
- **Notifications**: none needed (synchronous flow).

## OJ-2 · Contribution request creation → AI matching
*Covers: contribution-request creation, AI contributor matching (items 6–7).*

- **Entry**: project Requests tab → "New request" (quota preview on button).
- **Preconditions**: published project; monthly order quota available. [Confirmed FR-050]
- **Steps & decisions**:
  1. Form: title, description, **required technologies** (decision: these are the AI gate criteria — inline guidance: "applicants are AI-checked against these; over-specifying filters everyone out"), difficulty, deadline, optional reward, max applicants. [Confirmed FR-047]
  2. Publish → task appears in contributor feed; requirements indexed. [Confirmed FR-048–049]
  3. **Silver/Gold**: Matches tab populates (top 5/10 with justification + confidence [Confirmed FR-074–075]). **Decision**: review matches → view profiles → **invite [APPROVED — DEC-003]** (invitation notifies via `match_found`; contributor still applies normally through AI validation and quota). Gold: best matches auto-notified on publish [Confirmed FR-075].
- **Success**: published request with visible pipeline; matches surfaced for premium.
- **Failures**: quota exhausted (blocked *before* form, reset date + upgrade path); zero matches (honest: "no strong matches yet — notify me" [UX-Required]); matching service down (tab shows retry, rest of page unaffected).
- **Trust**: match reasoning expandable; Bronze sees an honest locked preview, not a dark pattern.
- **Notifications**: Gold auto-notify to matched contributors (`match_found`).

## OJ-3 · Application review → Acceptance
*Covers: application review, contributor acceptance (items 8–9).*

- **Entry**: notification (`application_status`) or dashboard "needs review" → request Applications tab.
- **Preconditions**: Request published; at least one `PENDING_OWNER_REVIEW` Application.
- **Steps & decisions**:
  1. Applications list shows every pending Application with contributor, reputation, Contribution Approach, Proposed Delivery Duration, and profile link.
  2. Owner may request and inspect an Advisory Fit Assessment for any pending Application, but assessment is optional.
  3. **Decision: accept or decline.** Accept consequence [DEC-005]: Request → `ASSIGNED`; all other pending Applications → `NOT_SELECTED`; new Applications close. Decline → `DECLINED_BY_OWNER`.
- **Success**: accepted contributor; both sides know next steps (delivery expectations).
- **Failures**: no Applications after N days → calibration nudge; assessment unavailable → decide from the Application/profile or retry later.
- **Trust**: every card is human-reviewable; AI never creates the shortlist.
- **Notifications**: to contributors on accept/decline/not-selected; to owner when any new valid Application arrives.

## OJ-3A · Materials → AI Draft Suggestions (final stretch)

- **Entry**: owned draft or published Project → Materials.
- **Preconditions**: the complete safe file foundation is available; AI generation additionally requires `PROJECT_MATERIAL_ANALYSIS`.
- **Steps**:
  1. Owner uploads a supported asset; it remains unavailable until managed quarantine marks it safe.
  2. Owner chooses public visibility or grants one active Project assignee access to a Restricted Project Material.
  3. To use AI, owner selects exact supported document versions into an Analysis Set.
  4. Generate screen lists filenames and explains provider processing; explicit click records consent and starts one Analysis Run.
  5. Owner receives private suggestions and adopts/ignores each Project field or draft Contribution Request separately.
- **Failure**: unsupported/encrypted/no-text document, system limit, invalid model output, or provider failure causes no partial Project/Request change. Prior valid suggestions remain.
- **Privacy**: raw Material and embeddings stay isolated from discovery, matching, model training, and Advisory Fit Assessment.
- **Release rule**: if storage authorization, quarantine, revocation, deletion, and purge are incomplete, uploads and analysis move forward together.

## OJ-4 · Delivery review → Rating
*Covers: delivery review, contribution approval/rejection, contributor rating (items 10–12).*

- **Entry**: notification `delivery_update` or dashboard → request Delivery tab.
- **Preconditions**: delivery `submitted`. [Confirmed]
- **Steps & decisions**:
  1. Review surface: PR link (opens GitHub), contributor notes, task requirements side-by-side checklist.
  2. **Decision: approve / request revision / reject.** [Confirmed — DELIVERY_REVIEW.outcome]
     - Approve → **rating 1–5 required** + feedback (encouraged); consequence stated: "completes the contribution and updates @dev's reputation." [Confirmed]
     - Request revision → feedback required; contributor resubmits; loop preserved with history.
     - Reject → reason required; consequence on both sides explained.
  3. Post-approval: request → `completed`; closure summary.
- **Success**: reviewed delivery, rating captured at the moment of decision (not a separate chore — response rates die otherwise). [Confirmed FR-062–063 capture point]
- **Failures**: PR link dead/changed (report to contributor, request resubmission); owner disappears mid-review (delivery ages `under_review` — aging surfaced to admin [Proposed]).
- **Trust**: rating is consequential — the UI should slow this decision down slightly (confirm step), the opposite of most actions.
- **Notifications**: each outcome to contributor; completion to both.

---

# Admin journeys

## AJ-1 · Skill profile review
*Covers: review generated profile, inspect evidence, adjust proficiency, approve, reject (items 1–5).*

- **Entry**: `/admin/skill-reviews` queue (oldest first) or notification of new pending profile.
- **Preconditions**: admin role; profile with `pending` skills.
- **Steps & decisions**:
  1. Open review workspace: all generated skills + confidence + evidence summary; evidence panel deep-links (repos, files, commits); contributor's GitHub for spot-checks.
  2. Per skill, **decision: approve / adjust proficiency / reject**. Adjust records `original_proficiency`; reject requires a reason (`admin_notes`) — the contributor reads it, write for them. [Confirmed FR-024, FR-031]
  3. Ambiguous skill → skip and continue (partial review resumable); "needs clarification" state is [Proposed — not in ERD, see state-model.md §1].
  4. Finish review → summary confirm → contributor notified; approved skills become eligibility-active. [Confirmed FR-014]
  5. Next-in-queue → repeat (keyboard-driven throughput).
- **Success**: reviewed profile; contributor unblocked; audit trail complete (`reviewed_by`, `reviewed_at`).
- **Failures**: evidence links broken (mark skill "insufficient evidence" → reject with note); AI output malformed (flag for re-generation, never guess-approve — no silent trust decisions [Confirmed PRD AI acceptance criteria]).
- **Empty**: queue clear state.
- **Trust**: admin accountability — decisions logged and visible in the profile's review history.
- **Notifications**: `skill_review` to contributor on completion.

## AJ-2 · Disputes, reported inaccuracies & moderation
*Covers: reported inaccuracy review, application dispute review, platform report moderation (items 6–8).*

- **Entry**: `/admin/disputes` or `/admin/reports` queues (badged).
- **Preconditions**: open dispute (`skill_assessment` | `validation_decision`) or report (`fraud | misuse | reputation_manipulation | inaccurate_ai | harassment | other`). [Confirmed]
- **Steps & decisions**:
  1. **Dispute**: drawer shows contributor's reason + evidence vs. the original AI output (assessment or validation with justification/confidence/sources), side by side.
  2. **Decision: uphold / overturn / dismiss** + required resolution notes. Overturn triggers re-evaluation (skill re-review or validation override). Disputed claims never qualify while open. [Confirmed — DISPUTE rules]
  3. **Report**: inspect polymorphic target in context → investigate → **decision: resolve (with action: suspend user / archive project / correct record) or dismiss**, notes required. [Confirmed FR-025–026]
- **Success**: resolved with reasoning both parties can read; platform trust preserved.
- **Failures**: insufficient evidence (request more from reporter [Proposed]); repeat offender (user history visible in drawer).
- **Trust**: symmetric fairness — the contributor who disputed gets the resolution reasoning, not just a verdict.
- **Notifications**: resolution to involved parties (`system`).

---

## Journey-wide requirements

- **Every wait state names the next actor** (AI / admin / owner / you) — Principle 4.
- **Every failure state has exactly one primary recovery action.**
- **Notification types map to the semantic catalog** in `architecture/domain-model/NOTIFICATION.md` [Confirmed]. New workflows extend that catalog and its versioned templates; they never invent a separate delivery stack.
- **Quota touchpoints** (apply, create request) always show remaining usage before the act — Principle 7.
- **Bilingual**: journey copy exists in ar + en; RTL mirrors steppers and pipelines (see navigation-model.md).
