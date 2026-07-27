---
status: accepted
---

# Shared product documentation has one repository

Share-k keeps domain language, product decisions, accepted ADRs, sprint
outcomes, conceptual models, and shared contracts in one dedicated
documentation repository used by frontend, backend, and AI developers. Code
repositories retain only implementation-specific documents and pointers to the
shared repository, avoiding the drift created by hand-maintained client/server
BMAD copies.

## Considered options

Manually duplicated documentation was rejected because the copies had already
diverged. Submodules and generated mirrors were deferred because they add
workflow and synchronization overhead that the current team does not need.
