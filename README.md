# Share-k Product Documentation

This repository is the single canonical source for product behavior shared by
the frontend, backend, and AI repositories.

The local workspace is expected to use this layout:

```text
Sharek/
├── client/
├── server/
├── ai/
└── docs/       ← this repository
```

Canonical GitHub repository:
<https://github.com/ITI-Sharek/Documentation>

Clone it as the sibling `../docs` checkout and do not recreate shared documents
inside a code repository.

## Read first

1. [CONTEXT.md](./CONTEXT.md) — canonical domain language.
2. [Decision log](./product/governance/decision-log.md) — approved product policy.
3. [Accepted ADRs](./adr/) — hard-to-reverse architecture decisions.
4. [Product direction](./product/product-direction.md).
5. [Current implementation baseline — Sprint 4](./product/sprints/sprint-4-contribution-requests-proposals-and-advisory-fit.md).
6. [Approved next phase — Sprint 9 realtime communication and notifications](./product/sprints/sprint-9-realtime-communication-and-notifications.md), with its [contract outline](./architecture/contracts/realtime-communication-contract.md).
7. [State model](./architecture/state-model.md) and
   [domain model](./architecture/domain-model/_ERD-Overview.md).

## Structure

| Area | Purpose |
|---|---|
| `CONTEXT.md` | Ubiquitous language; no implementation details |
| `adr/` | Accepted cross-service architecture decisions |
| `product/` | Governance, PRD, backlog, journeys, roles, and sprint outcomes |
| `architecture/` | Conceptual domain model, state model, and cross-service contracts |
| `design/` | Shared experience direction, screen inventory, and wireframes |
| `archive/` | Historical or superseded material; never an implementation contract |
| `generated/` | Raw tool output awaiting deliberate review and promotion |

## Ownership boundary

Shared product policy belongs here. Repository-specific implementation
documentation remains with its code:

- `client/specs/` and frontend architecture documents;
- `server/specs/` and backend module/operations documents;
- `ai/` implementation specifications and agent contracts.

Repository-local specifications may add implementation detail but must not
contradict this repository. If a contradiction is found, record it in the
[conflict register](./product/governance/conflict-register.md) and resolve the
shared policy before implementation.

## Change workflow

1. Change the shared product contract here.
2. Record a decision in the decision log, and add an ADR only when the choice is
   hard to reverse, surprising, and based on a real trade-off.
3. Merge the docs change before dependent implementation.
4. Record the docs commit in each frontend/backend/AI implementation spec.
5. Never maintain hand-edited mirrors in code repositories.
