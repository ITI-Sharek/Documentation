---
status: accepted
---

# End-to-end encrypt calls but keep chat server-readable

Every Assignment Call uses LiveKit end-to-end encryption with a fresh per-call key distributed only to the two authorized participants, while Messages and Chat Attachments remain server-readable under TLS, encryption at rest, strict Assignment authorization, and audited restricted access. This lets call media remain inaccessible to intermediaries while preserving authorized Message search, attachment malware scanning, revision history, retention cleanup, and bounded moderation evidence.

## Considered options

Provider-readable call media was rejected because Share-k neither records nor processes calls and LiveKit E2EE is available at no additional cost. Chat E2EE was rejected for the first release because it conflicts with approved server-side search, security scanning, edit history, retention enforcement, and targeted Communication Reports; product copy must not imply that chat has E2EE.
