# Aggregate: ASSIGNMENT COMMUNICATION

> Approved Sprint 9 product contract from the completed `grill-with-docs` phase. Repository-local implementation specs may add detail but must not weaken these boundaries.

## Components

- **Assignment Conversation** — the single persistent private conversation belonging to one Assignment.
- **Message** — ordered communication authored by one conversation participant.
- **Chat Attachment** — an immutable scanned file belonging to one Message.
- **Assignment Call** — one on-demand audio/video session between the conversation participants.

## Authorization and lifecycle

1. One Assignment has exactly one Assignment Conversation.
2. Only the Assignment's Project owner and assigned contributor participate.
3. The conversation is writable while Assignment collaboration is active.
4. Completion or cancellation makes the conversation read-only; it remains available as history rather than being deleted.
5. Members access conversations from the authenticated global drawer or `/messages`. Public and unauthenticated surfaces expose no messaging UI.

## Chat Attachment acceptance

- Maximum size: 25 MB per attachment.
- Maximum count: five attachments per Message.
- Accepted formats: JPEG, PNG, WebP, GIF, PDF, plain text, Markdown, and DOCX.
- Rejected formats include archives, executables, scripts, audio, and video.
- Declared extensions and media types are insufficient; actual content must be validated.
- Every attachment remains quarantined and unavailable for download until malware scanning succeeds.
- A Chat Attachment remains private to the conversation participants and immutable after sending.
- A Chat Attachment never automatically becomes a Project Material, Request Material, contributor evidence, or AI input.

## Attachment scan presentation and MVP safety depth

1. The Message appears immediately while each new Chat Attachment shows `Scanning` and cannot be previewed or downloaded.
2. A clean result replaces the placeholder with the ordinary attachment UI through realtime delivery.
3. A malware verdict leaves a permanent `Attachment blocked` tombstone for both participants and privately notifies the sender.
4. A temporarily unavailable scanner leaves the file quarantined and retries up to three times. Exhaustion shows `Scan unavailable—upload again later`, never a malware claim.
5. Attachment failure does not remove the Message or reopen its edit window; replacement requires a new Message.
6. The MVP reuses the existing quarantine and scanner abstraction and implements only allowlisted size/type/content validation, bounded malware scanning, and fail-closed download access.
7. DLP, sandbox detonation, AI content moderation, OCR inspection, and advanced security analytics are outside this phase.

## Message mutation

1. A sender may edit a Message until the earlier of:
   - 15 minutes after it was sent; or
   - the other participant sends any later Message in the conversation.
2. When the other participant sends a Message, all earlier Messages from the sender become non-editable even if their 15-minute windows have not elapsed.
3. Reactions, read receipts, and typing indicators do not close the edit window because they are not Messages.
4. An edited Message displays an `edited` marker. Earlier versions are preserved for restricted moderation and are not shown in ordinary conversation history.
5. A sender may retract a Message under the same time-and-reply boundary. Retraction leaves a visible `Message removed` tombstone rather than removing the history entry.
6. Messages and their revisions are never hard-deleted through ordinary participant actions.
7. Moderators cannot browse Assignment Conversations routinely. Preserved content becomes accessible only for a reported Message or a formally opened safety investigation.

## Message composition and discovery

1. Message bodies support plain text, line breaks, and safely detected clickable links; they do not render arbitrary HTML or Markdown.
2. A Message may reply to one earlier Message and display a bounded quoted preview.
3. Participants may use a small approved emoji-reaction set.
4. Chat Attachments may include captions.
5. Threads, forwarding, mentions, polls, voice notes, stickers, and GIF search are outside the first release.
6. Authorized participants may search Message text and Chat Attachment filenames only within Assignment Conversations they are permitted to access.

## Lightweight communication limits

1. A Message body contains at most 4,000 Unicode characters.
2. One sender may create at most 20 Messages per minute in one Assignment Conversation.
3. One sender may perform at most 10 Message edit/retract commands per minute and 30 reaction changes per minute.
4. Typing events are throttled to one every two seconds and expire after five seconds.
5. Limited durable commands return a stable error code and retry time and are never silently dropped.
6. Repeated failed attachment uploads may use stricter undisclosed internal protection; no behavioral scoring or complex abuse-detection system is introduced in this phase.

## Unread conversation activity

1. Messages maintain their own durable, server-authoritative unread state and realtime badge count.
2. The first unread Message in a continuous unread burst creates one Conversation Activity Notification.
3. Later Messages in the same burst update that Notification's unread count and latest safe preview rather than creating additional Notification Center entries.
4. Reading the Assignment Conversation marks the grouped Notification read. A later unread burst creates a new grouped Notification.
5. Missed-call Notifications remain separate from grouped Message activity.

## Delivery, read, and typing state

1. `sent` means the server durably accepted the Message.
2. `delivered` means at least one active device belonging to the other participant acknowledged the Message.
3. `read` means the other participant opened the conversation and advanced their server-owned read position past the Message.
4. Delivery and read progress use one position per participant per Assignment Conversation rather than mutable receipt rows for every Message; positions synchronize across devices and tabs.
5. Read receipts are part of the initial work-collaboration contract and cannot be disabled by a participant.
6. Typing indicators are transient, expire automatically, and are never persisted.

## Presence

1. `online` means at least one authenticated participant device has an active realtime connection.
2. `away` applies after five minutes without user activity; otherwise a participant without an active/eligible connection appears `offline`.
3. Presence is transient and no exact last-seen timestamp is exposed.
4. Presence cannot be hidden in the first release.
5. Presence is collaboration context only and must never affect reputation, performance measurement, Advisory Fit, matching, or an Owner Decision.

## Targeted moderation

1. Either participant may file a Communication Report against one Message, Chat Attachment, or Assignment Call history event.
2. The report preserves the targeted item, its revision history where applicable, and at most the 10 preceding and 10 following Messages that exist when the report is filed.
3. The reporter selects a structured category and may add an explanation.
4. Only moderators assigned to the report or a formally opened safety investigation may access the preserved evidence; unrelated conversation history remains unavailable.
5. Filing a report does not automatically remove content, end the Assignment, affect reputation, establish misconduct, or notify the reported participant.
6. Suspension, content restriction, or Assignment intervention requires a separate auditable moderator action.

## Retention

1. Active Assignment Conversations are not deleted because of age.
2. The complete read-only conversation, Chat Attachments, and Assignment Call metadata remain available for 12 months after Assignment completion or cancellation.
3. Participants receive an expiration warning 30 days before that period ends.
4. At expiration, Share-k purges Message content and attachment files and retains only minimal non-content audit metadata.
5. Evidence already preserved by a Communication Report follows the moderation case's separate retention policy and is not purged with ordinary conversation history.

## Participant export

1. Either currently authorized participant may request an export before the Assignment Conversation expires.
2. The export includes participant-visible Message history, edit/retraction markers, reactions, Assignment Call metadata, and clean Chat Attachments. Moderation evidence and internal audit fields are excluded.
3. Export generation is asynchronous and produces a ZIP containing human-readable HTML, structured JSON, and included attachments.
4. The private download is available only to its requesting user and expires after 24 hours.
5. Exporting does not extend conversation or attachment retention.
6. Share-k audits the requester and export time without copying exported content into the audit trail.

## Participant interruption controls

1. A participant may mute Message notifications for one hour, eight hours, or until manually restored.
2. Muting does not change unread counts, hide Messages, or prevent delivery.
3. A participant may disable incoming Assignment Calls for one conversation; the other participant sees only `Calls unavailable` and no private reason.
4. A participant cannot block Message delivery while the Assignment remains active.
5. Communication Reports handle unsafe content, while any delivery restriction requires a separate auditable moderation action.

## Suspension

1. Suspension immediately revokes the user's Share-k realtime connections and unexpired TURN credentials and ends any active Assignment Call.
2. A suspended user cannot send Messages, download Chat Attachments, request exports, or start/join calls.
3. Existing conversation history remains visible to the other participant under its ordinary retention policy; that participant sees only `Participant unavailable`, never private suspension details.
4. Suspension does not automatically cancel the Assignment or penalize either participant. An active Assignment requires explicit owner/admin resolution.
5. Communication Report evidence and audit history remain preserved under their respective policies.

## Assignment Calls

1. Either participant may start an Assignment Call while the Assignment Conversation is writable.
2. A call is one-to-one and supports audio, video, camera/microphone controls, and screen sharing.
3. The invited participant receives realtime ringing. An unanswered call creates a durable missed-call notification.
4. Calls cannot start after completion or cancellation makes the conversation read-only.
5. Scheduling, calendar integration, group calls, and recording are outside the first release.
6. Every call leaves a conversation event containing the caller, start time, outcome (`answered`, `missed`, `declined`, or `failed`), end time, and duration when applicable.
7. Share-k stores no call audio, video, screen-share content, or transcript.
8. A user may participate in only one active Assignment Call across Share-k. A call rings for 30 seconds; no answer becomes `missed`, an explicit refusal becomes `declined`, and an attempt involving a user already in another call becomes `failed_busy` with privacy-safe `Participant unavailable` copy.
9. Simultaneous start requests resolve atomically and the first valid call wins.
10. An answered call allows 30 seconds for reconnection after an unexpected disconnect before it ends.
11. Starting or answering opens a device preview before joining. Camera and microphone begin off and require explicit activation; the user may choose camera, microphone, and speaker devices and see permission failures before connection.
12. Camera denial still permits audio-only joining, and microphone denial permits listen-only joining.
13. Screen sharing starts only through an explicit in-call action and browser confirmation.
14. Device choices may be remembered locally on that device, but Share-k never remembers automatic camera or microphone activation.
15. An active call persists across same-origin Share-k route changes while the user remains authenticated, including public-facing content routes viewed while signed in.
16. The participant may minimize the call into a persistent compact bar with mute, camera, return, and hang-up controls.
17. Signing out, losing authorization, closing the last Share-k tab, or leaving the Share-k origin ends the call after confirmation where the browser permits it.
18. Route navigation never restarts the `RTCPeerConnection` or creates another Assignment Call history event.

## Call provider boundary and MVP cost constraint

1. The MVP self-operates call media transport: NestJS mints public STUN plus short-lived TURN relay credentials, and must not attach a paid always-relaying media provider or enable billable overages beyond the configured TURN bandwidth budget.
2. `TURN_MONTHLY_BUDGET_BYTES` is a monthly relay-bandwidth budget, not a hard technical cap. Unlike a participant-minute allowance, whether a given call relays through TURN at all is unknown until ICE negotiation happens — most calls between ordinary networks connect directly (peer-to-peer) and cost nothing; only calls that cannot establish a direct path relay. The budget is therefore measured after the fact from the TURN provider's usage API, polled daily, and current provider pricing/allowances must be rechecked before implementation or release.
3. When the TURN bandwidth budget is exhausted, Share-k stops issuing new call join credentials and presents calls as temporarily unavailable until the budget resets; chat and Notifications continue normally.
4. NestJS owns Assignment authorization, call lifecycle/history, and issuance of short-lived ICE server credentials (STUN URLs plus ephemeral TURN username/credential). The TURN relay transports media only, when a call cannot connect peer-to-peer, and owns no Assignment Conversation or Share-k business state.
5. Provider-specific code stays behind an `IceServerProvider` boundary. Local development runs a self-hosted `coturn` container without changing the Share-k call contract; production uses a managed TURN relay provider. Recording and egress remain disabled — there is no media server in the direct-connection path to record from, and the TURN relay (when used) forwards ciphertext it cannot decode.
6. One Assignment Call lasts at most 60 minutes. Participants receive warnings at 50 and 58 minutes, and the call ends automatically at 60 minutes with quota-preservation copy.
7. Admins may view aggregate monthly TURN relay bandwidth usage and receive a warning at 80% of budget. This data is not shown as a user plan, quota, performance signal, or reputation input.
8. At 100% of the TURN bandwidth budget, new calls remain unavailable until the budget resets while chat and Notifications continue. No per-user paid upgrade or call quota is introduced during MVP.

Official references:

- <https://www.rfc-editor.org/rfc/rfc7635> — TURN REST API / `use-auth-secret` ephemeral credentials
- <https://www.rfc-editor.org/rfc/rfc8656> — TURN
- <https://developers.cloudflare.com/realtime/turn/> — production TURN provider pricing/allowances
- <https://github.com/coturn/coturn> — self-hosted TURN server used in local development

## Share-k realtime boundary

1. Each logged-in browser session uses one authenticated Socket.IO `/realtime` connection for Notifications, committed Message events, unread updates, presence, typing, and Assignment Call invitations.
2. Durable commands—including Message send/edit/retract, read progress, and call start/answer/decline—use idempotent HTTP APIs and commit to PostgreSQL before related realtime events are emitted.
3. Only transient signals such as typing, presence, and call media signaling (SDP offer/answer and ICE candidates) may be sent as non-durable socket commands.
4. The server authorizes every Assignment Conversation room join from current Assignment state; successful socket authentication alone grants no conversation access. Every call media signal is independently re-authorized against current call state on delivery — socket authentication alone grants no call-signaling access either.
5. The two participants' browsers establish a separate direct (or TURN-relayed) `RTCPeerConnection` media path only during an active Assignment Call; only its setup signals travel over `/realtime`, never media itself.

## Encryption boundary

1. Every Assignment Call uses WebRTC's mandatory DTLS-SRTP end-to-end encryption, negotiated directly between the two authorized participants' browsers. There is no per-call key to distribute because there is no server or SFU in the media path to distribute one from; a TURN relay, when a call uses one, forwards ciphertext it cannot decrypt and never receives the media-encryption key.
2. Chat is not end-to-end encrypted. Messages and Chat Attachments use TLS in transit, encryption at rest, current Assignment authorization on every operation, and audited restricted access.
3. Server-readable chat is required for authorized search, malware scanning, Message revision history, retention cleanup, and targeted Communication Report evidence.
4. Browser notifications remain content-free, and product copy must never describe chat as end-to-end encrypted.
5. Recording and egress remain disabled and Share-k stores no call media or transcript; DTLS-SRTP is mandatory in the WebRTC specification and cannot be disabled by either participant.

Official references: <https://www.rfc-editor.org/rfc/rfc5764> (DTLS-SRTP), <https://www.rfc-editor.org/rfc/rfc8827> (WebRTC security architecture), <https://www.rfc-editor.org/rfc/rfc8656> (TURN), <https://www.rfc-editor.org/rfc/rfc7635> (TURN REST credentials)

## References

- `CONTEXT.md`
- `design/information-architecture.md`
- `design/navigation-model.md`
