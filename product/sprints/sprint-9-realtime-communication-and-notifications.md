# Sprint 9 — Realtime Communication and Notifications

> **Status:** Product scope and shared understanding approved through `grill-with-docs`. Implementation remains gated on repository-local implementation specs and the slice release gates below.

**Sprint Goal:** Add Assignment-scoped chat and free one-to-one calls while making every Share-k Notification durable, localized, recoverable, and realtime across authenticated experiences.

## Binding references

- DEC-041–DEC-075
- ADRs 0007–0013
- `CONTEXT.md`
- `architecture/domain-model/COMMUNICATION.md`
- `architecture/domain-model/NOTIFICATION.md`
- `architecture/contracts/realtime-communication-contract.md`
- `design/information-architecture.md`
- `design/navigation-model.md`

## Product boundary

- One private Assignment Conversation exists per Assignment, only for its Project owner and assigned contributor.
- The conversation is writable during active collaboration and retained read-only for 12 months after completion/cancellation.
- Chat includes text, links, one-level replies, limited reactions, secure attachments, receipts, transient typing/presence, search, targeted reports, and participant export.
- Calls are on-demand, one-to-one, E2EE, audio/video/screen-share sessions using self-operated P2P WebRTC with a TURN relay fallback, staying within the configured TURN bandwidth budget.
- Notifications are persistence-first, semantic/localized, server-authoritative, reconnect-safe, and shared by every product workflow.
- No group chat/calls, scheduling, recording, transcripts, voice notes, rich HTML/Markdown, deep content-safety system, or chat E2EE enters this sprint. Call media itself stays free (direct peer-to-peer, no provider in the path); only the TURN relay fallback used when a direct path fails draws on a small, budgeted, usage-based allowance (see ADR 0016) — this is a narrower cost surface than a paid SFU plan, not the "paid communication provider" this sprint otherwise excludes.

## Delivery rule

Each slice is independently demoable behind its own feature flag. A later slice does not release until the preceding slice's contract, authorization, accessibility, RTL/LTR, reconnect, and failure-path tests pass.

Feature flags:

- `realtime_notifications`
- `assignment_chat`
- `chat_attachments`
- `assignment_calls`
- `browser_push`

## Slice 1 — Realtime foundation

### Outcome

Replace connection-bound notification behavior with one authenticated `/realtime` event channel backed by durable HTTP commands and PostgreSQL state.

### Acceptance

- All workflow modules persist through the shared Notification service before realtime publication.
- Login and reconnect recover missed Notifications through cursor pagination.
- Read/unread state synchronizes across tabs/devices and follows DEC-069.
- Notification records use semantic type, versioned template key, safe parameters, and authorized deep link.
- Arabic and English render from backend catalogs; retained entries re-render after language changes.
- User retention, category preferences, and quiet hours follow DEC-055–057.
- Socket failure never loses a Notification or changes workflow state.

## Slice 2 — Core Assignment Chat

### Outcome

Deliver the global drawer and `/messages` workspace for authorized Assignment Conversations.

### Acceptance

- Application acceptance creates exactly one Assignment Conversation atomically/idempotently with the Assignment.
- Only the current Project owner and assigned contributor can list, open, search, or mutate it.
- Message send/edit/retract/reply/reaction behavior follows DEC-042, DEC-046, DEC-051, and DEC-065.
- Unread burst grouping follows DEC-045; mute/call controls follow DEC-050.
- Presence and typing remain transient; receipts remain server-authoritative across devices.
- Completion/cancellation makes the conversation read-only without erasing history.

## Slice 3 — Attachments and safety

### Outcome

Add direct Chat Attachments without creating a second uncontrolled material/evidence path.

### Acceptance

- Up to five accepted attachments of 25 MB each may accompany one Message.
- Type allowlist, content validation, quarantine, three bounded scan attempts, and fail-closed download follow DEC-042/063.
- Attachments never automatically become Materials, evidence, or AI input.
- Targeted Communication Reports preserve only approved bounded evidence.
- Retention warning, purge, and private 24-hour export follow DEC-049/059.
- MVP excludes DLP, detonation, AI moderation, OCR inspection, and advanced analytics.

## Slice 4 — Assignment Calls

### Outcome

Add free, on-demand Assignment Calls with private media and reliable Share-k-owned lifecycle history.

### Acceptance

- NestJS authorizes every call and issues short-lived ICE server credentials (STUN URLs plus ephemeral TURN username/credential) behind an `IceServerProvider` boundary.
- Call media is self-operated P2P WebRTC with a TURN relay fallback; an exhausted TURN bandwidth budget fails closed with chat unaffected.
- DTLS-SRTP encrypts every call end-to-end between the two authorized participants by construction; recording and egress remain disabled.
- Device preview, explicit media activation, audio/listen-only fallback, and screen sharing follow DEC-062.
- Ring, busy, missed, decline, reconnection, and one-call-per-user behavior follow DEC-061.
- Calls persist across same-origin authenticated navigation and minimize without reconnecting.
- Calls warn at 50/58 minutes and end at 60; admin free-capacity warnings begin at 80%.
- Only call metadata is stored.

## Slice 5 — Closed-tab delivery and hardening

### Outcome

Complete free standards-based Web Push and prove the cross-device experience under realistic failures.

### Acceptance

- Device-specific opt-in Web Push delivers privacy-safe call/message alerts without a paid provider.
- Browser delivery is explicitly best-effort and invalid subscriptions are removed independently.
- Multi-tab event deduplication, reconnect gaps, token revocation, suspension, and authorization changes are tested.
- Incoming-call and Notification presentation meets DEC-057/070.
- Core flows meet WCAG 2.2 AA, keyboard/focus, reduced-motion, Arabic RTL, English LTR, responsive, and screen-reader requirements.
- Load tests cover agreed message limits, connected sockets, reconnect storms, and free-call capacity without making realtime delivery authoritative.

## Release invariants

1. No communication exists before Assignment.
2. No socket room, HTTP command, attachment URL, export, push payload, or TURN credential bypasses current server authorization.
3. Durable state commits before realtime publication.
4. Temporary realtime/provider failure degrades honestly and never corrupts workflow state.
5. Notifications remain free-provider-only during MVP; call media is free by construction (direct peer-to-peer, no provider in the path) and the TURN relay fallback stays within its configured monthly budget rather than a per-user or per-call charge.
6. Presence, receipts, call usage, and reports never become reputation, matching, Advisory Fit, or Owner Decision inputs.
7. PostgreSQL remains authoritative for user-visible communication and Notification state; Redis contains only expiring coordination/fan-out data.
8. Chat and the Notification Center support desktop and mobile web; screen sharing is desktop-web-only and every push/media capability is feature-detected.

## Runtime data boundary

- Socket.IO uses its Redis adapter for rooms and cross-instance event fan-out.
- Redis stores TTL-bound presence, typing state, rate-limit counters, and short call-concurrency locks.
- PostgreSQL stores Messages, Notifications, participant receipt/read positions, call history, reports, and all other durable state.
- Redis failure exposes degraded realtime status while safe durable HTTP commands continue; reconnect recovery reconciles from PostgreSQL.
- No Kafka or additional broker is introduced for Sprint 9.

## MVP reliability targets

| Target | Release gate |
|---|---|
| Message/Notification presentation | p95 within 2 seconds after database commit |
| Durable Message command | p95 within 750 ms, excluding attachment upload/scan |
| Reconnect recovery | First 100 missed events reconciled within 5 seconds |
| Online call invitation | p95 within 3 seconds |
| Call media connection | p95 within 8 seconds after both participants join |
| Post-commit authorized event loss | Zero |
| Load profile | 500 Share-k realtime sockets and 20 simultaneous two-person calls in the test environment |
| Cross-conversation delivery or authorization leakage | Zero tolerance |

## Browser and device support

- Full chat and Notification Center behavior is required on supported desktop and mobile browsers.
- Audio/video calls target current Chrome, Edge, Firefox, and Safari only where runtime capability checks pass.
- Screen sharing is required on supported desktop browsers and presents an explicit unavailable state on mobile web.
- Web Push is progressive enhancement; unsupported browsers retain durable in-app Notifications.
- Browser and permission failures provide actionable recovery without user-agent-name guessing.
- Acceptance covers Arabic RTL and English LTR on desktop/mobile plus the existing WCAG 2.2 AA assistive-technology matrix.
