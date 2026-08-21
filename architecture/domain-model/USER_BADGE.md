# Entity: USER_BADGE

## Description
An achievement awarded to a contributor for a verified platform milestone. The
first badge type is `first_contribution`, awarded the moment a contributor's
first Delivery is approved by an owner. Unlike REPUTATION_RECORD, a badge is
not a recalculated projection — it is an append-only award, granted at most
once per contributor per badge type.

## Attributes

| Attribute | Type | Constraints | Description |
|-----------|------|-------------|-------------|
| `id` | UUID | PK | Unique identifier |
| `user_id` | UUID | FK → USER.id, NOT NULL | The contributor who earned the badge |
| `badge_type` | ENUM | NOT NULL | `first_contribution` (closed set; extend as new badge types ship) |
| `source_delivery_id` | UUID | FK → DELIVERY.id, NULLABLE | The Delivery whose approval triggered the award |
| `awarded_at` | TIMESTAMP | NOT NULL, DEFAULT now() | When the badge was granted |

## Relationships

| Related Entity | Relationship | Description |
|---------------|-------------|-------------|
| USER | N:1 | A contributor may hold multiple distinct badge types |
| DELIVERY | N:1 (optional) | The approved Delivery that triggered the award, if any |

## Business Rules

1. **Award Once**: `UNIQUE(user_id, badge_type)` — a contributor holds each
   badge type at most once. A retried approval command resolves to the
   existing row instead of duplicating it.
2. **Eligibility Computed at Award Time, Not Recalculated**: `first_contribution`
   is granted synchronously inside the same transaction as the triggering
   Delivery approval, based on whether any other approved Delivery already
   exists for that contributor. It is not a materialized projection like
   REPUTATION_RECORD and is never recomputed after the fact.
3. **Notifies the Contributor**: Awarding a badge creates a durable
   `achievement`-category Notification for the contributor.
4. **Public Profile**: Badges are visible on the contributor's public profile
   alongside reputation data.

## Example

```json
{
  "badgeType": "first_contribution",
  "awardedAt": "2026-08-18T13:00:00.000Z",
  "sourceDeliveryId": "55555555-5555-4555-8555-555555555555"
}
```
