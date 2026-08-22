---
status: superseded
superseded-by: 0016
---

# Use free LiveKit behind a Share-k call-provider boundary

> **Superseded by [ADR 0016](0016-use-native-p2p-webrtc-for-assignment-calls.md).**
> Sprint 9 Slice 4 replaced LiveKit with self-operated P2P WebRTC signaling and a
> TURN relay fallback before any call code shipped — this document is kept for
> history and is no longer the accepted design. Do not implement against it.

The MVP uses LiveKit Cloud's free Build plan for production audio, video, and screen transport, while NestJS remains authoritative for Assignment authorization, short-lived room access, call lifecycle, and history. Provider-specific behavior stays behind a `CallProvider` boundary, recording/egress is disabled, local development may use the open-source LiveKit server, and exhausted free allowances make new calls temporarily unavailable without affecting chat or Notifications.

## Considered options

Building and operating raw WebRTC signaling, SFU, and TURN infrastructure was rejected as disproportionate MVP operational risk. A paid-only provider commitment was rejected because the product owner requires zero provider charges during MVP. Coupling Assignment state directly to LiveKit rooms was rejected because it would transfer Share-k authorization and lifecycle semantics into replaceable media infrastructure.

## Consequences

The provider's free hard cap is an accepted MVP availability limit. Current allowances must be verified before release; as checked on 2026-08-08, the Build plan includes 5,000 WebRTC participant-minutes, 50 GB downstream transfer, and 100 concurrent participants, and rejects new operations after exhaustion rather than billing overage.
