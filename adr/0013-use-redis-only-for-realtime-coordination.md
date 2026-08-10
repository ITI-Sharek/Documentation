---
status: accepted
---

# Use Redis only for realtime coordination

Socket.IO uses Redis for cross-instance rooms and event fan-out, and Share-k stores only TTL-bound presence, typing state, rate-limit counters, and short call locks there. PostgreSQL remains authoritative for Messages, Notifications, receipt/read positions, call history, and reports; Redis failure degrades realtime presentation while durable state and reconnect recovery remain available, and Sprint 9 adds no Kafka or other broker.

## Considered options

Process-local socket maps were rejected because clients and HTTP commands may land on different backend instances. Persisting Messages or Notification truth in Redis was rejected because expiry, eviction, and operational loss would violate the durable-first contract. Adding Kafka was rejected because the MVP does not need another operational system for its approved scale and recovery model.
