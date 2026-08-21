# Proposal Fit Analysis — feature plan

**Status**: proposed · **Date**: 2026-08-19 · **Scope**: AI service, backend (NestJS), frontend (React)

A contributor writing a Contribution Proposal is measured, *before they can send it*, against
their own **approved** skill profile and the **verified projects** that evidence it. Two things
can stop the send:

1. **Skill coverage** — the proposal describes work needing skills the contributor holds no
   approved evidence for.
2. **Level floor** — the contributor holds the skill, but below the level the work implies or
   below the difficulty the **owner set on the Project**.

Either way the refusal names every blocking skill, the level demanded, the level held, *which
verified project backs that level*, and routes into skill-gap guidance. Nothing is a dead end.

---

## 1. What already exists (do not rebuild)

This feature is ~60% built. The plan below is mostly **exposure, evidence, and a floor** — not a
new gate.

| Capability | Where | State |
|---|---|---|
| Infer required skills + levels from proposal text | [proposal-eligibility.service.ts](../../server/src/modules/contribution-proposals/services/proposal-eligibility.service.ts) | ✅ works at submit time |
| Deterministic level comparison (`beginner < intermediate < advanced`) | [skill-level-comparison.ts](../../server/src/modules/eligibility/services/skill-level-comparison.ts), [skill-level.ts](../../server/src/shared/skills/skill-level.ts) | ✅ single total order |
| Hard block on submit + on new version | [contribution-proposals.service.ts:129](../../server/src/modules/contribution-proposals/contribution-proposals.service.ts#L129) | ✅ 403 `PROPOSAL_BLOCKED_SKILL_GAP` |
| Append-only audit of every verdict | `EligibilityEvaluation` | ⚠️ **not written on a blocked create** — see §4.2 |
| Skill-gap guidance from a block | [eligibility-guidance.service.ts](../../server/src/modules/skill-guidance/services/eligibility-guidance.service.ts) | ⚠️ needs an `eligibilityEvaluationId`, which the create path never produces |
| Confidence → level conversion | `_proficiency_from_confidence` in [ai/…/skill_profiling/router.py:432](../../ai/src/sharek_agents/agents/skill_profiling/router.py#L432) (`≥0.85 advanced`, `≥0.65 intermediate`, else `beginner`) | ✅ already done at profile-generation time |
| Requirement inference agent (work-only, no contributor data) | `POST /requirements/infer` | ✅ `extra="forbid"` privacy boundary |
| Evidence-grounded findings + capsules | `advisory_fit` agent | ✅ reusable vocabulary |
| Read-only pre-flight | `GET /tasks/:requestId/eligibility` | ❌ **Requests only** — no proposal equivalent |
| Frontend block panel | [eligibility-block-panel.tsx](../../client/src/modules/eligibility/components/eligibility-block-panel.tsx) | ✅ but only rendered *after* a refused submit ([proposals.new.tsx](../../client/src/routes/_appLayout/proposals.new.tsx)) |

### The four real gaps

- **G1 — no pre-flight.** The proposal bar comes from the proposal's own text, so today the
  contributor learns they are blocked only *after* pressing Send. "Disable the send button"
  is impossible without an analysis endpoint.
- **G2 — no owner floor.** `Project.difficulty` (`beginner|intermediate|advanced`, owner-set) is
  never consulted on the proposal path. `difficulty: null` is hardcoded into inference today.
- **G3 — verified projects are invisible.** The block says "you hold intermediate"; it never says
  *which analysed repository* produced that level, so the contributor cannot judge or contest it.
- **G4 — blocked creates are unguidable.** No `EligibilityEvaluation` row exists (the CHECK
  demands a target, and the Proposal was never written), so guidance cannot be requested for the
  most common block in the product.

---

## 2. Naming — do not call this "Advisory Fit"

[CONTEXT.md](../CONTEXT.md) reserves **Advisory Fit Assessment** for the *owner-facing, decision-neutral*
aid that ranks applicants, and DEC-078 draws a hard line: the gate answers *"may this person
submit?"*, Advisory Fit answers *"whom should the owner pick?"*. This feature is the first.

Ship it as **Proposal Fit Analysis** — a contributor-facing, pre-submit, evidence-grounded
projection of the same deterministic gate. `AdvisoryFitAssessment` and its tables are untouched.

New domain term for `docs/CONTEXT.md`:

> **Proposal Fit Analysis**: A contributor-requested, pre-submission projection of the Eligibility
> Evaluation for a Proposal draft. It names the skills the draft's own work implies, the level
> demanded (including the Project's owner-set difficulty floor), the contributor's approved level,
> and the verified evidence behind it. It is advisory to the client and never authoritative: the
> submit-time evaluation is recomputed inside the write transaction.
> *Avoid*: Advisory Fit Assessment, score, rank, screening.

---

## 3. Decisions taken

| # | Decision | Rationale |
|---|---|---|
| D1 | The owner bar on the Proposal path is **`Project.difficulty`** | Already owner-authored, already the three platform levels, no migration, no new owner UI. A per-project skill table is a later phase if owners ask for per-skill control. |
| D2 | Analysis is **explicitly requested** ("Analyse my fit"), not fired on every keystroke | Bounded provider cost; the inference call is on the request thread and takes seconds. Debounced auto-analysis would multiply calls per proposal with no better outcome. |
| D3 | The floor **lifts each inferred required level**: `effectiveLevel = max(inferredLevel, projectDifficulty)` | One comparison, one payload shape, one audit row. The alternative — a second independent verdict — would give the contributor two refusals in two formats for one situation. Each row carries `levelSource` so the UI can say *why* the bar is where it is. |
| D4 | Submit-time evaluation is **always recomputed** inside the transaction | The pre-flight answer is stale by construction (TOCTOU). Reusing the cached *inferred skills* is fine — the text is identical — but approved skills are re-read under the write's locks. |
| D5 | Provider outage **fails open** with a retriable 503, never a block | Existing rule in `ProposalEligibilityService.unavailable()`. Presenting an outage as "your skills are insufficient" is a false statement about a person that they cannot appeal. |
| D6 | Analysis calls are **quota'd separately** and never consume the proposal submission allowance | A contributor must be able to iterate a draft without spending their daily budget on it. |

---

## 4. Data model

### 4.1 `ProposalFitAnalysis` (new table)

Append-only. Anchors the pre-flight result, makes a refused create durable, and gives guidance
something to hang off.

```prisma
model ProposalFitAnalysis {
  id                String                        @id @default(uuid()) @db.Uuid
  contributor_id    String                        @db.Uuid
  project_id        String                        @db.Uuid
  /// sha256 of the normalized draft (title + problem + outcome + benefit + projectId).
  /// The client recomputes it to know whether the analysis still describes what is on screen.
  content_hash      String                        @db.Char(64)
  /// Snapshotted, not read live: the owner may change the Project after this ran.
  project_difficulty ProjectDifficulty?
  status            ProposalFitAnalysisStatus     @default(pending)
  outcome           EligibilityOutcome?
  /// [{ skillName, requiredLevel, levelSource, kind, contributorLevel, met, evidence[] }]
  skill_rows        Json                          @default("[]")
  /// Subset of skill_rows where met = false, in the same shape the 403 returns.
  blocking_skills   Json                          @default("[]")
  /// Evidence-grounded findings from the AI pass. Null until it lands / on outage.
  findings          Json?
  contract_version  String                        @db.VarChar(50)
  created_at        DateTime                      @default(now())
  /// Analyses go stale: the profile can be re-approved underneath them.
  expires_at        DateTime

  contributor User    @relation(fields: [contributor_id], references: [id], onDelete: Cascade)
  project     Project @relation(fields: [project_id], references: [id], onDelete: Cascade)
  evaluations EligibilityEvaluation[]

  @@index([contributor_id, project_id, content_hash, created_at])
  @@index([created_at])
}

enum ProposalFitAnalysisStatus { pending completed unavailable }
```

### 4.2 `EligibilityEvaluation` — third target (fixes G4)

```prisma
  proposal_fit_analysis_id String? @db.Uuid
```

Raw-SQL migration relaxes the existing CHECK from *exactly one of two* to **exactly one of three**
targets. A blocked create then records its refusal against the analysis, returns the id in the
403 metadata, and the existing guidance route works unchanged — closing the hole documented in the
comment at [contribution-proposals.service.ts:190](../../server/src/modules/contribution-proposals/contribution-proposals.service.ts#L190).

Migrations: `2026xxxx_proposal_fit_analysis` (table + enum), `2026xxxx_eligibility_evaluation_analysis_target`
(column + CHECK). Both additive; no backfill.

---

## 5. AI service (`ai/`)

### 5.1 `requirement_inference` — v2 contract

`RequirementInferenceInput` gains:

```python
source: Literal["contribution_request", "contribution_proposal"] = "contribution_request"
contract_version: Literal["requirement-inference-v1", "requirement-inference-v2"]
```

and the backend starts **sending `difficulty`** (currently hardcoded `null` for proposals) so the
model sees the Project's stated difficulty as context. The privacy boundary is unchanged: still no
contributor field, still `extra="forbid"`.

A proposal-specific system prompt branch in `prompts.py` — the input is a *contributor's proposal
of work* rather than an *owner's statement of requirements*, and the model must infer what the work
demands rather than echoing what the author claims they will do. v1 payloads keep the current
prompt, so the Request path is untouched.

### 5.2 `proposal_fit` — new agent, `POST /proposal-fit/analyze`

Reuses `advisory_fit`'s vocabulary and grounding service; only the prompt and the wrapper are new
(~150 lines + tests).

```python
class ProposalFitInput(ContractModel):
    analysis_id: str
    requirements: list[RequirementSnapshot]          # reused from advisory_fit
    evidence: list[EvidenceCapsule]                  # approved_skill | github_repository
    allowed_evidence_ids: list[str]
    requested_at: datetime
    contract_version: Literal["proposal-fit-v1"]

class ProposalFitResult(ContractModel):
    findings: list[Finding]   # SUPPORTED | PARTIALLY_SUPPORTED | NOT_EVIDENCED | INCONCLUSIVE
                              # + categorical confidence + citations to allowed evidence ids
    status: Literal["COMPLETED", "NOT_STARTED_NO_ASSESSABLE_EVIDENCE"]
```

Hard rules, enforced in schema and re-enforced by NestJS:

- **No verdict, no band, no score.** The agent returns findings about *evidence*; NestJS derives
  `eligible`/`blocked` deterministically from the level comparison (ADR 0015). This is what makes
  a refusal reproducible months later.
- **Closed citation set.** A citation outside `allowed_evidence_ids` fails validation — the agent
  cannot invent a repository the contributor does not have.
- Findings are **presentational only**: they explain *why* a level is or isn't evidenced. They never
  move a level up or down.

### 5.3 `skill_gap_guidance` — proposal source

`SkillGapGuidanceInput` gains `source: Literal["contribution_request", "contribution_proposal"]`
so the narrative says "the work you proposed needs…" rather than naming a Request that does not
exist. Additive, defaulted; no behavioural change on the existing path.

**Not doing**: routing proposals through `/advisory-fit/assess`. That contract requires an
`assessment_request_id`, is owner-scoped, and its results are presented to owners — reusing it
would blur exactly the boundary §2 protects.

---

## 6. Backend (`server/`)

### 6.1 Module placement

| Concern | Owner module | Why |
|---|---|---|
| Level comparison + floor | `eligibility` | It already owns the total order and the payload shape. |
| Analysis orchestration, caching, quota | `contribution-proposals` (`services/proposal-fit-analysis.service.ts`) | It owns the proposal aggregate and the submit path. |
| Approved skills + evidence capsules | `skill-profiles` (`SkillProfileSummaryService`) | It owns what "approved" means; nothing else may read those tables. |
| Project difficulty | `projects` (extend `lockProposalProjectContext` / add a read) | A module writes and reads only its own tables. |
| Guidance | `skill-guidance` | Unchanged; it just gets a working evaluation id. |

### 6.2 New pure function — `eligibility/services/skill-level-comparison.ts`

```ts
export function applyDifficultyFloor(
  requiredSkills: RequiredSkillLevelDto[],
  floor: SkillProfileProficiencyLevel | null,
): FlooredRequiredSkillDto[]   // adds levelSource: 'inferred' | 'project_difficulty'
```

`max(inferredLevel, floor)` per row, `levelSource` set to whichever won. Pure, clock-free,
table-driven off the existing `LEVEL_RANK` — no second ordering enters the codebase.
`findBlockingSkills` then runs unchanged over the floored rows, so the 403 payload shape does not
move; each blocking row simply gains `levelSource`.

### 6.3 New endpoints

```
POST /contribution-proposals/analysis        # contributor, own draft
     body: { projectId, title, problemOrOpportunity, proposedOutcome, projectBenefit }
     201:  ProposalFitAnalysisDto (skills + outcome immediately; findings pending)
     429:  PROPOSAL_ANALYSIS_QUOTA_EXCEEDED
     503:  PROPOSAL_ELIGIBILITY_UNAVAILABLE (retriable — same code as submit)

GET  /contribution-proposals/analysis/:analysisId    # poll for findings
```

`ProposalFitAnalysisDto`:

```ts
{
  analysisId, projectId, contentHash, projectDifficulty,
  outcome: 'eligible' | 'blocked',
  status: 'pending' | 'completed' | 'unavailable',
  skills: Array<{
    skillName, requiredLevel, levelSource: 'inferred' | 'project_difficulty',
    kind: 'required' | 'preferred',
    contributorLevel: Level | null, met: boolean,
    evidence: Array<{ evidenceId, type: 'approved_skill' | 'github_repository', label }>,
    finding?: { kind, confidence, explanation, citations }
  }>,
  blockingSkills: BlockingSkillDto[],          // identical shape to the 403
  eligibilityEvaluationId: string | null,      // present when blocked → unlocks guidance
  expiresAt
}
```

Deterministic part (skills, levels, outcome) returns **synchronously**; the AI findings land on a
BullMQ job and are polled, following the `eligibility-guidance` precedent — a contributor who is
blocked already knows why, and the narrative only adds to it.

### 6.4 Submit path changes ([contribution-proposals.service.ts](../../server/src/modules/contribution-proposals/contribution-proposals.service.ts))

Both `submit()` and `submitVersion()`:

1. Read `project.difficulty` inside the existing project lock; pass it as `difficulty` to inference.
2. If the body carries an `analysisId` whose `content_hash` matches this payload, is unexpired, and
   belongs to the caller → **reuse its inferred skills**, skipping the provider call. Otherwise
   infer as today.
3. Apply `applyDifficultyFloor` before `evaluate()`.
4. On block: `recordBlocked({ proposalFitAnalysisId })` on a fresh connection (survives the
   rollback), and put `eligibilityEvaluationId` in the 403 metadata. **This is the G4 fix.**
5. On success: unchanged — `recordEvaluation` against the created Proposal.

The verdict is still computed inside the transaction against freshly-read approved skills (D4).

### 6.5 Quota & config

- `ProposalAnalysisQuotaService` mirroring `ApplicationDailyQuotaService`: N analyses per
  contributor per UTC day (config, default 20). Refusal states `used`, `limit`, refill instant.
- Content-hash cache: an identical draft within the TTL returns the existing analysis instead of
  re-calling the provider (and does not consume quota).
- Env: `PROPOSAL_FIT_ANALYSIS_ENABLED` (defaults off in `test`, on elsewhere — same convention as
  `PROPOSAL_ELIGIBILITY_GATE_ENABLED`), `PROPOSAL_FIT_ANALYSIS_TTL_MINUTES` (default 60),
  `PROPOSAL_ANALYSIS_DAILY_LIMIT`.

---

## 7. Frontend (`client/`)

### 7.1 `contribution-proposals`

- `api/mutations/use-proposal-fit-analysis-mutation.ts` — POST the draft.
- `api/queries/use-proposal-fit-analysis-query.ts` — poll until `status !== 'pending'`.
- `utils/proposal-content-hash.ts` — same normalization + sha256 as the server, so the UI knows
  whether the analysis on screen still describes the text on screen. One shared normalization
  rule, documented in both places.
- `proposal-editor.tsx` gains an **"Analyse my fit"** action and a `fitState` prop:

| `fitState` | Send button | Copy |
|---|---|---|
| never analysed / draft edited since | disabled | "Analyse your fit to continue" |
| analysing | disabled + spinner | — |
| `eligible` for current hash | **enabled** | — |
| `blocked` for current hash | **disabled** | block panel above the editor, editor contents kept |
| `unavailable` (provider outage) | **enabled** | "We couldn't analyse this right now — you can still send" |

The outage row is deliberate (D5): an outage must never present as a personal refusal, and the
server-side gate still fails closed-with-a-retriable-error at submit if the provider is truly down.

### 7.2 `eligibility`

- `EligibilityBlockPanel` renders two new things per row:
  - **why the bar is there** — `levelSource: 'project_difficulty'` → "the owner set this project to
    advanced"; `'inferred'` → "the work you described needs advanced".
  - **what backs your level** — evidence chips naming the verified repositories/approved skills,
    each linking to the skill profile. This is G3, and it is what turns "you hold intermediate"
    into something the contributor can act on or dispute.
- Existing `readBlockingSkills(error)` keeps working: the 403 shape is unchanged, only extended.

### 7.3 `skill-guidance`

`EligibilityBlockPanel` already accepts `eligibilityEvaluationId`; it is currently hardcoded `null`
on the proposal route. Once §6.4 returns one, "Get guidance" works on the create path with no
component change — wire it in [proposals.new.tsx](../../client/src/routes/_appLayout/proposals.new.tsx)
and in the version-resubmit flow on `proposals.$proposalId`.

### 7.4 i18n

New keys in `client/messages/{en,ar}.json` under `proposalFit.*`: analyse action, the five button
states, `levelSource` explanations, evidence chip labels, outage copy, quota-exceeded copy.
Arabic copy ships in the same PR — the block panel is where a contributor is most likely to be
reading in their first language.

---

## 8. Delivery phases

Each phase is independently demoable and independently revertable behind its flag.

| Phase | Contents | Why this order |
|---|---|---|
| **P1 — floor + audit** (backend only) | `applyDifficultyFloor`, project difficulty passed to inference, `EligibilityEvaluation.proposal_fit_analysis_id` + CHECK, `recordBlocked` on create | Fixes G2 and G4 with no AI or UI change. Guidance starts working on the create path immediately. |
| **P2 — analysis endpoint** | `ProposalFitAnalysis` table, POST/GET routes, quota, cache, submit-path `analysisId` reuse | Fixes G1's server half. Testable with the existing inference agent alone. |
| **P3 — AI evidence findings** | `requirement-inference-v2` + proposal prompt, `proposal_fit` agent, findings job | Fixes G3's data half. P2 already works without it (`findings: null`). |
| **P4 — frontend** | Analyse action, Send gating, evidence chips, `levelSource` copy, guidance wiring, i18n | The user-visible feature. Lands last so the contract is already stable. |
| **P5 — docs & governance** | DEC-081, ADR 0016, `CONTEXT.md` term, module READMEs, `api-contracts.md`, Postman sync | Required by `docs/definition-of-done.md`. |

---

## 9. Tests

**AI** — `requirement_inference`: v1 payloads unchanged; v2 accepts `source`/`difficulty`; contributor
fields still rejected with 422. `proposal_fit`: citation outside `allowed_evidence_ids` → 502;
empty evidence → `NOT_STARTED_NO_ASSESSABLE_EVIDENCE`, never a fabricated finding.

**Backend** — `applyDifficultyFloor` truth table over all 9 (inferred × floor) pairs + null floor.
Analysis endpoint: caller isolation (cannot analyse as someone else, cannot fetch another's
analysis), quota refusal shape, cache hit does not consume quota, provider outage → 503 not a block.
Submit: floor blocks a contributor the inferred bar alone would have passed; stale/foreign/expired
`analysisId` is ignored and re-inferred; blocked create writes exactly one `EligibilityEvaluation`
and it survives the rollback; guidance can be requested with the returned id.

**Frontend** — the five-state Send matrix as an interaction test; edit-after-analysis re-disables
Send; outage leaves Send enabled; block panel renders both `levelSource` variants and evidence
chips; guidance button appears only with an evaluation id.

---

## 10. Risks

| Risk | Mitigation |
|---|---|
| Inference is non-deterministic — the same draft could analyse eligible then block at submit | Submit reuses the cached inferred skills when the content hash matches (§6.4 step 2), so within the TTL the bar is literally identical. Outside it, the honest answer is a re-analysis, and the block still names every skill. |
| The floor blocks contributors from *all* proposals on an advanced project | This is DEC-078's stated intent, but it is a real product consequence — surface it to the owner in the Project settings copy ("advanced projects only accept proposals from contributors with advanced approved evidence"), so difficulty is set deliberately. Worth an explicit product sign-off before P1 ships. |
| Analysis becomes a way to probe another contributor's profile | Every route is scoped to `actor.id`; there is no path that takes a contributor id, mirroring `EligibilityController`. |
| Provider cost grows with draft iteration | Explicit trigger (D2) + content-hash cache + daily quota (§6.5). |
| "Fit" language drifts into owner-facing surfaces | The new tables, routes, and DTOs are contributor-scoped; nothing writes `AdvisoryFitAssessment`. Enforced by the architecture check on module boundaries. |

---

## 11. Open items for product

1. **Sign-off on the difficulty floor's blast radius** (risk 2 above) — it is the one change that can
   silently close a project to a population of contributors.
2. **Preferred vs required on the proposal path**: inference emits both; only `required` blocks,
   consistent with the Request path. Confirm owners understand `Project.difficulty` lifts *required*
   rows only.
3. **Per-project skill bar** (owner-authored `ProjectSkillRequirement`) — deliberately deferred (D1).
   Revisit if owners ask for per-skill control rather than one project-wide difficulty.
