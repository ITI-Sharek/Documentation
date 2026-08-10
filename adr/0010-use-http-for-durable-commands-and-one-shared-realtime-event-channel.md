---
status: accepted
---

# Use HTTP for durable commands and one shared realtime event channel

Share-k sends idempotent durable commands through authenticated HTTP APIs, commits resulting state to PostgreSQL, and then publishes committed outcomes through one authenticated Socket.IO `/realtime` connection per logged-in browser session. Only transient typing and presence signals bypass durable HTTP storage; conversation-room authorization is checked server-side, and LiveKit opens a separate connection solely for active call media.

## Considered options

Making WebSocket command delivery authoritative was rejected because reconnects, retries, acknowledgement loss, and offline recovery would create a second reliability model beside existing HTTP APIs. Separate sockets for notifications, chat, presence, and call invitations were rejected because they multiply authentication, reconnection, and cross-tab consistency work without providing useful domain isolation at MVP scale.
