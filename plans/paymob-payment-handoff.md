# Paymob Sandbox Payment Initiative

Date: 2026-08-13  
Status: Approved for isolated sandbox engineering; not approved for MVP release  
Decision: DEC-077  
Provider: Paymob sandbox  
First purchase shape: one-time hosted checkout for a Share-k plan

## Outcome

Share-k may start a Paymob sandbox integration as a separate engineering track.
The work must remain disabled by default and must not make plan purchasing
available in the current MVP or Sprint 9 experience until the commercial
decisions, Paymob account setup, and release gates in this document are closed.

The first safe implementation slice is backend-only: establish the payments
module, a narrow provider contract, Paymob intention creation, callback HMAC
verification, configuration, and focused tests. It creates no payment rows,
checkout route, subscription mutation, or frontend purchase action.

## Current-phase assessment

**Verdict: suitable now as an isolated sandbox track; not suitable as a current
MVP feature.**

| Evidence | Effect on this initiative |
|---|---|
| Sprint 5 and Sprint 6 implementation are closed | Subscription plans and entitlements exist, so payment can later activate an established plan contract. |
| Sprint 9 is the approved next product phase | Payment work must not displace or silently enter the realtime phase release scope. |
| DEC-026 excludes a real provider from MVP unless a demo explicitly requires it | DEC-077 authorizes sandbox engineering only and preserves the production/MVP boundary. |
| The frontend worktree contains unrelated in-progress changes | Frontend payment work is deferred until that worktree is clean or explicitly handed over. |
| Prices, currency, eligible roles, duration, and change policy are unresolved | A customer-visible checkout and subscription activation cannot be implemented safely yet. |
| Paymob test credentials and dashboard configuration are not present in the repository | Live sandbox verification remains a human/account setup gate; credentials must never be committed. |

This initiative must be scheduled independently of Sprint 9. A later explicit
decision may promote it into a release phase after the exit criteria below pass.

## Confirmed boundaries

- Use Paymob in sandbox/test mode.
- Use Paymob's current intention flow and Unified Checkout redirect for the
  first browser integration.
- Treat a verified backend transaction callback as the source of truth.
- Treat the browser response redirect as display/navigation input only.
- Start with a one-time plan purchase. Recurring billing is out of scope.
- Keep payment processing independent of entitlement policy. The payments
  module records provider outcomes; the subscriptions module owns plan changes.
- Resolve the amount and currency from a backend-owned catalog. Never accept
  either value from the browser.
- Do not collect or store card numbers, CVVs, or other sensitive card data.
- Do not log API keys, HMAC secrets, client secrets, raw authorization headers,
  or unminimized callback payloads.
- Contributor reward funding, escrow, payouts, settlement, refunds, disputes,
  chargebacks, and recipient onboarding are a separate future product.

## Decisions required before customer-visible checkout

The following are deliberately not guessed:

1. Which role contexts may buy a plan: owner, contributor, or both?
2. What is the authoritative Bronze/Silver/Gold price catalog?
3. Which currency is enabled for the Paymob sandbox merchant account?
4. How long does a one-time purchase remain active?
5. Is the first plan-change policy upgrade-only, or may users downgrade?
6. What happens when a user with an active paid plan purchases another plan?
7. Is cancellation merely non-renewal/expiry, or is an operator refund path
   required before release?
8. Is Paymob sandbox checkout needed for the capstone demo, or is this strictly
   post-MVP validation?

Until these are recorded in the decision log, tickets after PAY-01 remain
blocked even if their engineering detail is otherwise clear.

## Provider flow and trust boundary

Paymob's current documentation describes this flow:

1. The backend creates a payment intention containing the amount, currency,
   allowed payment methods, and Share-k's internal reference.
2. The browser is redirected to Paymob Unified Checkout using the returned
   client secret.
3. Paymob processes or declines the transaction.
4. Paymob sends a transaction callback to the backend and redirects the browser
   separately for customer experience.
5. Share-k verifies the callback HMAC and its expected payment facts before
   recording success or activating a plan.

Official references, re-check before each provider-facing implementation:

- <https://developers.paymob.com/paymob-docs/integration-paths/apis>
- <https://developers.paymob.com/paymob-docs/developers/checkout-experiences>
- <https://developers.paymob.com/paymob-docs/developers/webhook-callbacks-and-hmac>
- <https://developers.paymob.com/paymob-docs/developers/quicklink-apis/overview>

The Paymob dashboard remains authoritative for the merchant's enabled test
currency, payment methods, integration IDs, credentials, callback URL, and
redirect URLs.

## Target module boundaries

```text
Authenticated browser
  -> subscriptions plan catalog / payment checkout command
  -> payments service
      -> Paymob adapter
      -> PaymentAttempt + PaymentWebhookEvent

Paymob transaction callback
  -> payments controller
  -> HMAC and payment-fact verification
  -> idempotent payment transition
  -> exported SubscriptionsService plan-assignment command
```

- `payments` owns provider configuration, calls, normalized provider errors,
  payment attempts, callback receipts, and payment status.
- `subscriptions` owns plan policy, plan history, entitlements, and usage.
- The payments module must call an exported subscriptions service; it must not
  write subscription-owned tables directly.
- The frontend consumes Share-k endpoints and redirects to Paymob. It never
  calls Paymob with a secret key and never determines whether payment succeeded.

## Delivery tickets

### PAY-00 — Close product and Paymob account prerequisites

Owner: product owner / Paymob account operator  
State: required before PAY-02  
Tracker: <https://github.com/ITI-Sharek/Documentation/issues/1>

- Record the eight decisions above.
- Create or confirm the Paymob sandbox merchant account.
- Obtain test secret/public keys, HMAC secret, and enabled integration IDs.
- Confirm sandbox currency and payment methods.
- Configure a public HTTPS callback plus success/failure redirects.
- Store credentials only in an approved secret store or local untracked env.

### PAY-01 — Build the feature-flagged Paymob provider foundation

Owner: backend  
State: safe to implement now  
Tracker: <https://github.com/ITI-Sharek/Sharek/issues/102>

- Add a standard NestJS `payments` module.
- Define only the provider operations required by this slice: create an
  intention and verify/normalize a transaction callback.
- Add a Paymob adapter using the repository's existing `fetch` and normalized
  `ApplicationError` patterns.
- Add disabled-by-default configuration and conditional credential validation.
- Use bounded request timeouts and reject malformed provider responses.
- Verify callback HMAC with SHA-512 and a length-checked constant-time compare,
  following Paymob's documented ordered transaction fields.
- Add focused unit tests for request mapping, timeout/provider failures,
  response validation, valid/invalid HMAC, and missing configuration.
- Add module README, env example documentation, and tracker entry.
- Do not add controllers, Prisma models/migrations, plan catalog, subscription
  writes, or frontend changes.

### PAY-02 — Add the authoritative catalog and payment persistence

Owner: backend  
State: blocked by PAY-00 and PAY-01  
Tracker: <https://github.com/ITI-Sharek/Sharek/issues/103>

- Add a backend-owned plan/role/amount/currency/duration catalog.
- Add `PaymentAttempt` with purpose, user, role context, selected plan, amount
  in minor units, currency, idempotency key, provider references, status, and
  timestamps.
- Add `PaymentWebhookEvent` with a provider event identity or deterministic
  fingerprint, minimized payload, verification/processing status, and unique
  duplicate protection.
- Define retry-safe payment state transitions and migration round-trip tests.

### PAY-03 — Add idempotent checkout and payment-status APIs

Owner: backend  
State: blocked by PAY-02  
Tracker: <https://github.com/ITI-Sharek/Sharek/issues/105>

Proposed API:

```text
GET  /subscriptions/plans
POST /me/subscription/checkout
GET  /me/payments/:paymentId
```

- Authenticate and authorize the selected role context.
- Resolve price and duration on the server.
- Create or reuse a pending payment for an idempotency key.
- Create a Paymob intention and return only the internal payment ID and hosted
  checkout data safe for the browser.
- Do not activate a plan from checkout creation or browser redirect data.

### PAY-04 — Process callbacks and activate subscriptions exactly once

Owner: backend  
State: blocked by PAY-02 and PAY-03  
Tracker: <https://github.com/ITI-Sharek/Sharek/issues/106>

Proposed API:

```text
POST /payments/paymob/webhook
```

- Verify HMAC before trusting callback data.
- Verify internal reference, amount, currency, provider identity, integration,
  and test/live environment against the stored attempt.
- Make duplicate delivery harmless.
- Persist callback outcome and payment transition atomically.
- On first verified success, call the subscriptions module to replace the
  active role-context plan and set source `payment_provider`.
- Failed, declined, invalid, mismatched, or redirect-only events never activate
  a subscription.

### PAY-05 — Add hosted checkout and result UX

Owner: frontend  
State: blocked by PAY-00, PAY-03, PAY-04, and frontend worktree handoff  
Tracker: <https://github.com/ITI-Sharek/Frontend/issues/37>

- Add accessible Arabic and English plan selection with server prices.
- Start checkout through the backend and redirect to Unified Checkout.
- Add a result route that polls Share-k payment status.
- Show pending, paid, failed, cancelled, timeout, and retry-safe states.
- Never present redirect query parameters as proof of success.

### PAY-06 — Pass the sandbox and release gate

Owner: cross-repository QA / operations  
State: blocked by PAY-00 through PAY-05  
Tracker: <https://github.com/ITI-Sharek/Sharek/issues/104>

- Use a public HTTPS test callback endpoint and Paymob test credentials.
- Complete a successful and a declined sandbox payment.
- Replay the callback and prove exactly-once activation.
- Prove invalid HMAC, wrong amount/currency/reference/environment, provider
  timeout, abandoned checkout, and redirect-without-callback behavior.
- Confirm no secret or sensitive payload appears in frontend output or logs.
- Run backend and frontend quality gates and document exact results.
- Obtain an explicit product decision before enabling checkout in any shared
  demo, staging, or production environment.

## Payment state proposal

```text
pending -> paid
pending -> failed
pending -> cancelled
paid    -> refunded   (reserved; no first-slice refund command)
```

- `paid`, `failed`, and `cancelled` are terminal for an attempt.
- A retry creates/reuses an attempt according to the idempotency contract; it
  does not move a failed attempt back to pending.
- A duplicate callback may append/recognize its receipt but cannot repeat the
  subscription transition.

## Release gates

The initiative may move from sandbox engineering to a user-visible phase only
when all of the following are true:

- PAY-00 decisions and account prerequisites are closed.
- PAY-01 through PAY-06 acceptance criteria pass.
- Product scope explicitly says whether checkout is part of the demo, a later
  beta, or production.
- The frontend worktree is clean or the existing work is explicitly handed off.
- Security review covers secrets, HMAC, replay/idempotency, minimized logs,
  provider timeouts, and callback exposure.
- The shared decision log, Subscription domain model, backend module docs, API
  contract, database plan, env examples, and operational runbook are current.

## Definition of done for the full initiative

- An eligible user can select a server-priced plan and enter Paymob sandbox
  Unified Checkout.
- A verified callback changes the payment and Subscription exactly once.
- Redirect data alone never changes payment or Subscription state.
- Duplicate, invalid, mismatched, declined, and abandoned flows are safe and
  visible to the user without leaking secrets.
- No contributor reward or recurring-billing behavior is implied or shipped.
- The sandbox release evidence is recorded and checkout remains disabled until
  an explicit release decision enables it.
