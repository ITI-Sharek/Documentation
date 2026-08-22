# Realtime Communication and Notification Contract Outline

> **Status:** Approved product-contract outline for Sprint 9 (DEC-041–075). Exact DTO field names, Prisma schema, indexes, transfer mechanics, and provider SDK calls belong in repository-local implementation specs. Backend routes remain unprefixed under DEC-024.

## Contract principles

1. Authenticated idempotent HTTP commands own every durable state change.
2. PostgreSQL commits before `/realtime` publishes a resulting event.
3. Realtime events may repeat or arrive after reconnect; clients deduplicate by `eventId` and reconcile gaps through HTTP.
4. Every Assignment Conversation, Message, attachment, export, report, call, Notification, and deep link is authorized for the current actor on every operation.
5. Redis coordinates rooms and transient state only. Call media travels directly between the two participants' browsers over DTLS-SRTP, falling back to a TURN relay (ciphertext only) when a direct path cannot be established; Redis and `/realtime` carry only the SDP/ICE signals that set that connection up, never media itself.
6. Error `code` values are stable contracts; human `message` text is localized presentation and must not drive client behavior.

## Shared pagination

Collection endpoints use opaque cursor pagination:

```json
{
  "items": [],
  "nextCursor": "opaque-or-null"
}
```

Clients must not derive ordering or authorization from cursor contents.

## Notification HTTP surface

```text
GET    /notifications
       ?cursor=&limit=&readState=&category=
GET    /notifications/unread-count
PATCH  /notifications/:notificationId/read-state
POST   /notifications/mark-all-read
GET    /me/notification-preferences
PATCH  /me/notification-preferences
POST   /me/browser-push-subscriptions
DELETE /me/browser-push-subscriptions/:subscriptionId
```

Notification presentation DTO:

```json
{
  "notificationId": "uuid",
  "type": "assignment_call",
  "templateKey": "assignment_call.missed",
  "templateVersion": 1,
  "title": "localized rendered title",
  "body": "localized rendered body",
  "deepLink": "/messages?conversation=uuid",
  "priority": "urgent | attention | ambient",
  "isRead": false,
  "readAt": null,
  "createdAt": "ISO-8601"
}
```

The API renders `title`/`body` from the semantic record and current preferred language. Browser-push payloads use a privacy-safe template that excludes Message content and attachment filenames.

Initial semantic categories:

```text
application_status
proposal_status
assignment_status
delivery_update
skill_review
material_status
match_found
task_recommendation
plan_limit
moderation
account_security
system
conversation_activity
assignment_call
```

Adding a category or template version is backward-compatible when unknown clients can fall back to `SYSTEM` presentation and the deep link remains safely authorized.

## Assignment Conversation HTTP surface

```text
GET    /assignment-conversations
       ?cursor=&limit=&unreadOnly=
GET    /assignment-conversations/:conversationId
GET    /assignment-conversations/:conversationId/messages
       ?cursor=&limit=&query=
POST   /assignment-conversations/:conversationId/messages
PATCH  /assignment-conversations/:conversationId/messages/:messageId
POST   /assignment-conversations/:conversationId/messages/:messageId/retract
PUT    /assignment-conversations/:conversationId/messages/:messageId/reactions/:emoji
DELETE /assignment-conversations/:conversationId/messages/:messageId/reactions/:emoji
PUT    /assignment-conversations/:conversationId/read-position
PATCH  /assignment-conversations/:conversationId/preferences
POST   /assignment-conversations/:conversationId/attachment-uploads
POST   /assignment-conversations/:conversationId/reports
POST   /assignment-conversations/:conversationId/exports
GET    /assignment-conversations/:conversationId/exports/:exportId
GET    /assignment-conversations/:conversationId/exports/:exportId/download
```

Assignment creation creates the single conversation atomically or idempotently. There is no public create-conversation command and no conversation before Assignment.

Message command outline:

```json
{
  "idempotencyKey": "client-generated opaque value",
  "body": "plain text",
  "replyToMessageId": "uuid-or-null",
  "attachmentUploadIds": ["uuid"]
}
```

Attachment upload intents are conversation-scoped, short-lived, single-use, and cannot become downloadable or bind to another Message/conversation. The backend implementation spec chooses buffered multipart versus private direct-object upload without changing the approved validation, quarantine, scanning, and authorization contract.

Message presentation includes stable identity/order, sender, body/tombstone, reply preview, reactions, mutation marker, attachment scan presentation, and created/edited timestamps. Delivery/read state is derived from participant positions rather than copied onto each stored Message.

## Assignment Call HTTP surface

```text
POST /assignment-conversations/:conversationId/calls
POST /assignment-calls/:callId/answer
POST /assignment-calls/:callId/decline
POST /assignment-calls/:callId/end
POST /assignment-calls/:callId/reconnect
GET  /assignment-calls/:callId/join-credentials
GET  /admin/communication-capacity
```

Only a writable Assignment Conversation may start a call. Start/answer/reconnect return short-lived participant-scoped join credentials (public STUN URLs plus ephemeral TURN username/credential, RFC 7635) only after current authorization, busy state, TURN-budget, suspension, quiet-hours, and call-disable checks. There is no provider webhook: NestJS is the sole authority for call lifecycle state, so nothing external is trusted to confirm it.

Join-credentials response:

```json
{
  "iceServers": [
    { "urls": ["stun:stun.example.com:19302"] },
    { "urls": ["turn:turn.example.com:3478?transport=udp"], "username": "...", "credential": "..." }
  ],
  "expiresAt": "ISO-8601",
  "maxDurationSeconds": 3600
}
```

Call outcomes:

```text
ringing
answered
missed
declined
failed_busy
failed_provider
ended
```

The stored event never contains media, screen content, E2EE keys, or transcript.

## `/realtime` event envelope

```json
{
  "eventId": "uuid",
  "type": "conversation.message.created",
  "version": 1,
  "occurredAt": "ISO-8601",
  "aggregateId": "uuid",
  "aggregateVersion": 12,
  "payload": {}
}
```

Durable event families:

```text
notification.created
notification.updated
notification.read_state_changed
conversation.created
conversation.message.created
conversation.message.updated
conversation.message.retracted
conversation.reaction.changed
conversation.read_position.changed
conversation.unread_count.changed
attachment.scan_state_changed
assignment_call.ringing
assignment_call.answered
assignment_call.declined
assignment_call.ended
assignment_call.availability_changed
```

Transient event families:

```text
conversation.typing.changed
participant.presence.changed
assignment_call.signal
```

Transient events have no recovery guarantee, may be dropped, and must expire client-side. An `aggregateVersion` gap in a durable family triggers an HTTP reconciliation fetch rather than speculative client state.

`assignment_call.signal` carries an SDP offer/answer or ICE candidate between the two call participants (client → server with an ack callback; server → the peer). It is the one transient family with per-delivery server-side authorization beyond socket auth — see the Assignment Call HTTP surface section above and the repository-local `assignment-call-authorization.service.ts` for the full check order (shape/size limits, live call state, sender suspension, offer/answer state-gating, per-socket rate limiting). `fromUserId` is always the authenticated socket's user, never read from the payload:

```json
{
  "callId": "uuid",
  "callSessionId": "uuid",
  "kind": "offer",
  "sdp": "...",
  "candidate": null,
  "signalSeq": 1
}
```

## Stable error-code outline

```text
ASSIGNMENT_CONVERSATION_NOT_FOUND
ASSIGNMENT_CONVERSATION_FORBIDDEN
ASSIGNMENT_CONVERSATION_READ_ONLY
MESSAGE_BODY_REQUIRED
MESSAGE_TOO_LONG
MESSAGE_RATE_LIMITED
MESSAGE_EDIT_WINDOW_CLOSED
MESSAGE_LOCKED_BY_PARTICIPANT_REPLY
MESSAGE_ALREADY_RETRACTED
CHAT_ATTACHMENT_LIMIT_EXCEEDED
CHAT_ATTACHMENT_TOO_LARGE
CHAT_ATTACHMENT_TYPE_UNSUPPORTED
CHAT_ATTACHMENT_CONTENT_MISMATCH
CHAT_ATTACHMENT_SCAN_PENDING
CHAT_ATTACHMENT_BLOCKED
CHAT_ATTACHMENT_SCAN_UNAVAILABLE
CHAT_ATTACHMENTS_DISABLED
CHAT_ATTACHMENT_FILE_REQUIRED
CHAT_ATTACHMENT_UPLOAD_NOT_FOUND
CHAT_ATTACHMENT_IDEMPOTENCY_CONFLICT
CHAT_ATTACHMENT_UPLOAD_RATE_LIMITED
CHAT_ATTACHMENT_DUPLICATE_UPLOAD_ID
ASSIGNMENT_CALL_DISABLED
ASSIGNMENT_CALL_QUIET_HOURS
ASSIGNMENT_CALL_PARTICIPANT_BUSY
ASSIGNMENT_CALL_RING_EXPIRED
ASSIGNMENT_CALL_FREE_CAPACITY_EXHAUSTED
ASSIGNMENT_CALL_PROVIDER_UNAVAILABLE
ASSIGNMENT_CALL_NOT_FOUND
ASSIGNMENT_CALL_INVALID_STATE
ASSIGNMENT_CALL_SIGNAL_REJECTED
ASSIGNMENT_CALL_SIGNAL_TOO_LARGE
ASSIGNMENT_CALL_SIGNAL_RATE_LIMITED
ASSIGNMENT_CALL_MAX_DURATION_REACHED
BROWSER_PUSH_SUBSCRIPTION_INVALID
NOTIFICATION_TEMPLATE_UNAVAILABLE
```

`CHAT_ATTACHMENTS_DISABLED` through `CHAT_ATTACHMENT_DUPLICATE_UPLOAD_ID` were added during Slice 3 implementation: the feature-flag gate, an unresolvable/foreign/expired/already-bound upload id at bind time, a replayed upload idempotency key with different content, the upload rate limit, and a duplicate upload id within one message's `attachmentUploadIds`. None narrow or replace an already-approved code.

`ASSIGNMENT_CALL_FREE_CAPACITY_EXHAUSTED` is repointed by Slice 4: it now means the TURN relay bandwidth budget is exhausted (see ADR 0016), not a LiveKit participant-minute cap — the code itself is unchanged, only what it measures. `ASSIGNMENT_CALL_NOT_FOUND` through `ASSIGNMENT_CALL_MAX_DURATION_REACHED` were added during Slice 4 implementation: an unresolvable/foreign call id, a command issued against a call no longer in the state it requires (e.g. answering a call that already ended), a signaling-authorization rejection (state-gate or suspended sender), an oversize SDP/candidate payload, the per-socket-per-call signal rate limit, and the 60-minute hard duration cap. None narrow or replace an already-approved code.

Not-found and forbidden responses must follow the repository's non-leaking contextual-authorization convention.

## Recovery and ordering

- A successful command response is authoritative even when its realtime event is delayed.
- Replayed idempotency keys return the original result; a different payload returns a conflict.
- Reconnect loads Notification and conversation cursors before declaring the client synchronized.
- Events for one aggregate use monotonic aggregate versions; no global ordering is promised across aggregates.
- Client optimistic state is permitted only when it can be rolled back from the durable command response.

## References

- `product/sprints/sprint-9-realtime-communication-and-notifications.md`
- `architecture/domain-model/COMMUNICATION.md`
- `architecture/domain-model/NOTIFICATION.md`
- ADRs 0007–0013
