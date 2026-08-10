---
status: accepted
---

# Store semantic Notifications and render localized copy

Notification records store a semantic type, versioned template key, structured audience-safe parameters, recipient, and authorized deep link rather than treating a rendered English title/body as authoritative. Backend-owned Arabic and English catalogs render both in-app and browser delivery in the recipient's current preferred language, retained entries re-render after a language change, and unknown template versions fall back to generic localized copy without losing their destination.

## Considered options

Persisting only rendered copy was rejected because it freezes the language selected when the event occurred and cannot serve background browser delivery plus later language changes consistently. Frontend-only localization was rejected because browser notifications may be emitted without an open frontend and multiple clients would duplicate template contracts.
