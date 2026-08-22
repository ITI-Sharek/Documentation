---
status: accepted
---

# End-to-end encrypt calls but keep chat server-readable

Every Assignment Call is encrypted end-to-end between the two authorized participants, while Messages and Chat Attachments remain server-readable under TLS, encryption at rest, strict Assignment authorization, and audited restricted access. This lets call media remain inaccessible to intermediaries while preserving authorized Message search, attachment malware scanning, revision history, retention cleanup, and bounded moderation evidence.

> **Updated by [ADR 0016](0016-use-native-p2p-webrtc-for-assignment-calls.md)** (native P2P WebRTC
> replacing LiveKit): the mechanism below changed, the guarantee did not. Calls use WebRTC's mandatory
> DTLS-SRTP, negotiated directly between the two participants' browsers in the DTLS handshake — there is
> no per-call key for a server to distribute, because there is no server (nor any LiveKit-style SFU) in
> the media path to distribute one from. When a call relays through TURN because a direct path is
> unreachable, the TURN server forwards SRTP ciphertext it cannot decrypt; it never receives an
> encryption key. This is a **stronger** instance of the same guarantee this ADR already committed to,
> not a weaker one — there is no third-party media server to trust in the first place. The Chat clauses
> below are unaffected and stay as originally accepted.

## Considered options

Provider-readable call media was rejected because Share-k neither records nor processes calls, and WebRTC's mandatory DTLS-SRTP delivers end-to-end call encryption at no additional engineering or provider cost — it cannot be disabled by either peer. Chat E2EE was rejected for the first release because it conflicts with approved server-side search, security scanning, edit history, retention enforcement, and targeted Communication Reports; product copy must not imply that chat has E2EE.
