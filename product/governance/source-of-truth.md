# Share-k — Source-of-Truth Hierarchy

> Adopted 2026-07-12 (DEC-020). When two sources disagree, the higher rank wins. Conflicts are recorded in `conflict-register.md`, never resolved silently.
>
> This hierarchy is canonical in the `sharek-docs` repository. Paths below are
> relative to its root unless prefixed with `client:`, `server:`, or `ai:`.

## Hierarchy

1. **Approved product decision log** — `product/governance/decision-log.md`
2. **Current PRD** — `product/prd/sharek-prd-2026-06-17.md`, excluding clauses explicitly marked historical or superseded
3. **Jira backlog** — https://karimmuhammad.atlassian.net/jira/software/projects/SK/boards/34
4. **Current UX phase brief + approved wireframes** — `design/` (wireframes are approved layout intent once referenced by a decision)
5. **API / OpenAPI contract** — `architecture/contracts/api-contract-additions.md` + backend OpenAPI when generated (implemented client surface documented in `client:docs/API.md`)
6. **Local exported backlog** — `product/backlog/sharek-backlog.md` (snapshot; Jira supersedes it)
7. **Historical architecture and design documents** — anything marked Superseded (e.g. `archive/master-brief.md`), plus pre-decision drafts

## Scope clarifications

- **Jira wins for**: task status, assignment, sprint scope, accepted implementation work.
- **Jira does not override**: approved product policy (rank 1) or PRD requirements (rank 2). A Jira ticket contradicting a decision-log entry is a conflict — register it.
- **Accepted ADRs and root `CONTEXT.md` operationalize rank-1 decisions**: they define hard-to-reverse architecture and current domain language. They do not override the decision log; conflicts must be registered.
- **The June 17 PRD is partially historical**: DEC-030–DEC-039 supersede its Application AI gate, contributor Application quotas, Gold-only guidance, Pinecone-specific direction, and owner-only authorship of new work. Its unaffected requirements remain rank 2.
- **ERD docs** (`architecture/domain-model/`) are the schema *reference*; where they lag the decision log, `_MVP-DECISION-DELTA.md` in that folder lists the binding changes until each entity file is updated.
- **`client:docs/ARCHITECTURE.md`** governs frontend code structure (with the client constitution controlling governance). Its *feature module list* beyond the PRD is architecture intent only — outside current MVP scope (DEC-017).

## Figma (DEC-020, DEC-027)

- Canonical file URL: **Pending human confirmation**
- Current authority status: Not available
- Implementation rule: No screen is considered Figma-approved until the canonical file URL and approved page/section are recorded.

When the URL is provided, record:

```md
- Canonical file URL:
- Approved page:
- Approved section:
- Approved by:
- Approval date:
- Status: APPROVED
```

- Every Figma page/screen carries one status: `DRAFT` · `READY_FOR_REVIEW` · `APPROVED` · `SUPERSEDED`.
- Only `APPROVED` screens are implementation-ready. The pre-redesign Figma file is `SUPERSEDED` in its entirety (per the UX phase brief).
- A local `.fig` filename without an accessible canonical URL must not be treated as the active source of truth (DEC-027).
