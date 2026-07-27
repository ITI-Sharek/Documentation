# Documentation Agent Instructions

This repository owns Share-k's shared product contract.

Before changing product behavior, read:

1. `CONTEXT.md`
2. `product/governance/decision-log.md`
3. relevant files under `adr/`
4. the current sprint document
5. `architecture/state-model.md` and the relevant domain-model files

Use canonical terms from `CONTEXT.md`. Keep implementation details in the
frontend, backend, or AI repository that owns them. Do not restore manually
duplicated BMAD output to those repositories.

Historical files under `archive/` may explain prior decisions but are never
current requirements. Raw files under `generated/` require review before they
become authoritative.
