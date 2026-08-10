---
status: accepted
---

# Notifications are durable before realtime delivery

Share-k persists each Notification before attempting realtime delivery. The durable record and its server-owned read state are authoritative; socket delivery is an immediate, retryable acceleration channel, while login and reconnection recover missed Notifications through a paginated API and clients deduplicate repeated events by Notification ID.

## Considered options

Socket-only notification state was rejected because disconnects, sleeping devices, deployments, and transient network failures would silently lose user-facing events. Treating the client cache as authoritative was rejected because read state would diverge across devices and browser tabs.
