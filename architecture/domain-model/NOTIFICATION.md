# Entity: NOTIFICATION

## Description
Durable in-app notifications for all user-facing Share-k workflows, including application and assignment changes, delivery, moderation, account security, conversation activity, calls, matching, recommendations, and system alerts.

Notifications are durable-first under DEC-044 and ADR 0007. Realtime delivery accelerates presentation but is not the source of truth.

## Attributes

| Attribute | Type | Constraints | Description |
|-----------|------|-------------|-------------|
| `id` | UUID | PK | Unique identifier |
| `user_id` | UUID | FK → USER.id, NOT NULL | Notification recipient |
| `type` | ENUM | NOT NULL | `application_status`, `proposal_status`, `assignment_status`, `delivery_update`, `skill_review`, `material_status`, `match_found`, `task_recommendation`, `plan_limit`, `moderation`, `account_security`, `conversation_activity`, `assignment_call`, `system` |
| `template_key` | VARCHAR | NOT NULL | Stable semantic presentation template |
| `template_version` | INTEGER | NOT NULL | Version of the template/parameter contract |
| `parameters` | JSONB | NOT NULL | Structured audience-safe values required by the template |
| `deep_link` | VARCHAR | NULLABLE | Authorized destination for the recipient |
| `is_read` | BOOLEAN | DEFAULT false | Read status |
| `read_at` | TIMESTAMP | NULLABLE | When read |
| `created_at` | TIMESTAMP | NOT NULL | Created |

## Relationships

| Related Entity | Relationship | Description |
|---------------|-------------|-------------|
| USER | N:1 | Sent to a user |

## Business Rules

1. Notifications are role-aware: owners get application/delivery notifications; contributors get status/match notifications.
2. Premium-tier notifications (skill-matched, AI-recommended) only sent to eligible plan tiers.
3. Gold owners get automatic notifications for best-matching contributors.
4. Recipient-facing Notification content follows the user's approved retention setting and is purged at expiry; independently required workflow audit records follow their own retention contract.
5. A Notification is persisted before any realtime emission is attempted.
6. Login and reconnect fetch missed Notifications through a paginated durable API; realtime events may be delivered more than once and clients deduplicate by Notification ID.
7. Read/unread state is server-authoritative and synchronizes across devices and browser tabs.
8. Socket failure never removes or suppresses the durable Notification.
9. An unanswered Assignment Call creates a durable `assignment_call` missed-call Notification.
10. Chat uses one Conversation Activity Notification per continuous unread burst, not one Notification per Message. Later Messages update its unread count and latest safe preview; reading the conversation closes the burst, and later unread activity creates a new Notification.
11. Notification events share the authenticated `/realtime` connection with communication events, but Notification creation/read commands remain durable HTTP operations and PostgreSQL stays authoritative.
12. Every Share-k module that creates a user-facing alert uses the shared persistence-first Notification service and `/realtime` publication path. Modules must not emit standalone user-facing socket alerts without an authoritative Notification.

## Platform event coverage

The shared rule covers Application and Owner Decision changes, Contribution Proposal responses, Assignment and Delivery activity, skill-review outcomes, actionable Material/attachment scan outcomes, reports and moderation, matching/recommendations, account/security/system alerts, Conversation Activity Notifications, and missed calls. Adding a new workflow category extends the semantic template catalog rather than creating another delivery stack.

## Localization

1. The authoritative Notification record stores semantic type, versioned template key, structured parameters, recipient, and deep link rather than a permanently rendered English title/body.
2. Backend-owned Arabic and English catalogs render in-app and browser presentation using the recipient's current preferred language.
3. Changing preferred language re-renders retained Notification Center entries; user-authored Message content is never translated.
4. An unknown template/version renders a safe generic localized alert while preserving its authorized deep link.
5. Parameters must be audience-safe and must not contain Message text or Chat Attachment filenames for browser delivery.

## Delivery channels for the communication phase

1. Durable in-app Notifications appear through realtime badges and toasts across authenticated member routes.
2. Browser notifications are optional, require explicit browser permission, and apply to incoming calls, missed calls, and new Assignment Message activity while Share-k is backgrounded.
3. Browser notifications expose only the sender and event type; Message content and Chat Attachment filenames are prohibited.
4. Chat email, SMS, and native mobile push are outside this phase.
5. Existing non-chat product alerts continue to use the in-app Notification system.

## Browser Push Subscriptions

1. Closed-tab browser delivery uses the standard Web Push protocol and a service worker without a paid push provider.
2. Each device requires explicit opt-in and owns its own revocable Browser Push Subscription.
3. Incoming-call push opens the device-preview route and can join only while the approved 30-second ring window remains active; otherwise it resolves to missed-call presentation.
4. Browser/OS delivery is best-effort and never represented as guaranteed. The durable in-app Notification remains authoritative.
5. Expired, rejected, or revoked subscriptions are removed automatically and do not affect other devices.

## User-visible retention

1. Each user chooses a Notification Center retention period of 30, 90, 180, or 365 days; the default is 90 days.
2. There is no indefinite-retention option.
3. Increasing the period cannot restore Notifications already purged. Decreasing it schedules entries newly outside the chosen period for cleanup.
4. At expiry, Share-k purges recipient-facing template parameters, deep link, cached presentation, and other display metadata while retaining only minimal identifiers required by an independently auditable originating workflow.
5. The preference affects Notification Center entries only and never changes the retention of Messages, Assignments, Applications, Deliveries, moderation evidence, or audit records.

## Notification preferences

1. Required in-app categories cannot be disabled: account/security, moderation, Application decisions, Assignment changes, Delivery actions, Contribution Proposal responses, and missed calls.
2. Conversation Activity Notifications follow the approved per-conversation mute settings.
3. Matching, recommendations, reminders, and other non-critical categories may be disabled independently.
4. Every browser-notification category is optional and independently configurable. Disabling browser delivery never disables its durable in-app Notification.
5. Share-k preference state synchronizes across devices; the browser's permission grant remains device-specific.

## Read state

1. Passive presentation in a toast, popover, or Notification Center list does not mark a Notification read.
2. Opening its authorized deep link marks it read. Users may also explicitly mark one Notification read or unread.
3. `Mark all as read` applies to every currently retained Notification and requires confirmation when the unread count exceeds the UI's approved bulk-action threshold.
4. Reading an Assignment Conversation marks its grouped Conversation Activity Notification read.
5. When a target no longer exists or is no longer authorized, opening the Notification marks it read and presents a safe unavailable state without confirming restricted details.

## Realtime presentation priority

1. `urgent` is reserved for an incoming Assignment Call and may use a ringing overlay and sound unless muted or inside quiet hours.
2. `attention` covers security, moderation, Application decisions, Assignment changes, Delivery actions, Contribution Proposal responses, and failed/blocked uploads; it uses a toast plus badge.
3. `ambient` covers Conversation activity, matching, recommendations, reminders, and informational system events; it uses a badge and a preference-controlled optional toast.
4. Presentation priority changes interruption only and never changes persistence, retention, authorization, or domain significance.

## Quiet hours

1. Users may configure an optional daily quiet-hours schedule in their selected timezone; it is disabled by default.
2. Quiet hours suppress browser notifications, notification sounds, and incoming Assignment Call ringing, but Messages, durable in-app Notifications, and unread counts continue normally.
3. A call attempted during quiet hours becomes a missed call. The caller sees only `Unavailable`, never the recipient's schedule or timezone.
4. Account-security alerts may remain visible inside an active Share-k session but never force browser sound during quiet hours.

## PRD: FR-075 (auto-notify), FR-078–FR-080 (tier-based notifications)
