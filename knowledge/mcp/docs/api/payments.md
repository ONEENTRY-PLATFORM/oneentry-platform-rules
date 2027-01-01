# Payments

Payment accounts connect an instance to a payment provider; payment sessions are individual attempts to take money. The order's payment state follows from those sessions rather than being written by hand.

This is the most consequential area of the API. Webhook paths are permanently confirm-gated, and refunds are not reversible.

→ `mcp/docs/api/orders` · `mcp/docs/api/order-statuses`

## Accounts and providers

An account holds the configuration for one provider on this instance: its credentials, its mode, and how it should behave. The account type says which provider it is; several are supported, and one type exists for custom arrangements handled outside any provider.

**No payment accounts are provisioned.** Every account on an instance was created by someone, so an instance may legitimately have none.

## Why a second account of the same provider is refused

Every provider type can be connected once per instance. Creating an account of a type that already has one, or changing an existing account to such a type, answers `400`. Only the `custom` type can repeat. To switch the provider's credentials or mode, update the account you have; do not add another.

An account's `identifier` is unique too. A create or update that reuses one held by another account answers `409`. Check a candidate first with `GET /api/admin/payments/accounts/marker-validation/{marker}` — it answers `valid: false` when the identifier is taken. Keeping an account's own identifier in an update is fine.

An update can also be checked against a colleague's edit, and that refusal is a `409` too.

→ `mcp/docs/api/payment-account-edits#why-does-an-account-update-answer-409`

## Never read or write credentials casually

An account's configuration contains provider credentials. Two rules:

- Do not print account configuration into a conversation, a report or a commit. If you must show that an account exists, show its type and its name.
- Do not create or modify an account on a human's behalf without them supplying the credentials in that moment and asking you to.

## Why a provider key reads back as asterisks

A provider credential that is set — `secretKey`, `apiSecretKey`, `signingSecretKey`, `serverKey`, `apiKey`, `callbackToken`, in `settings` or `testSettings` — reads back as `********` from every account call: list, read, create and update. An empty value stays empty, so you can still tell a key that is not set. The `status` of an account is worked out from the real keys, so a masked key still reports `connected`.

On update, `********`, an empty string or a credential left out of the body all keep the stored key. Only a new value replaces it, and `null` removes it.

Through this server a set key may show as the redaction placeholder instead of `********`; both mean the key is set. Leave the field out of the update to keep it.

→ `mcp/docs/server/response-shaping#credentials-are-redacted`

## Sessions are the lifecycle

A payment session represents one attempt: created, then moving through the provider's flow to a terminal state. The order's payment axis reflects where the session got to.

Creating a session yourself — `AdminPaymentsController_createPaymentSession`, `POST /payments/sessions` — needs `payments.settings.update`, not a sessions key; without it the call answers `403` with `code: PERMISSION_DENIED` naming that key, and no session is created. It also cancels the session the order is waiting on, so the visitor's open session reads back `canceled`. Never create one just to inspect a payment.

A finished order takes no new session: the call answers `400`. Finished means paid, or its order or payment axis is in a non-default status marked `isCancelFinal` or `isFinalSuccess`. An ordinary canceled status still accepts a new attempt.

You read sessions. You do not advance them by writing statuses — the provider's callbacks do that, and a hand-written status that contradicts the session is worse than none.

The one exception is an order whose payment account is of type `custom`, where there is no provider and no callback to wait for: the payment axis on such an order **is** written by hand, because nothing else will write it. For every other account type the write is refused or lands on a different axis, and the next link covers which.

→ `mcp/docs/api/order-statuses#the-payment-axis-is-managed-for-you`

## Holding an amount on the card and capturing it later

An order storage decides when a card payment is taken, through `captureMode` on the storage record (`POST` and `PUT /orders-storage`):

- `normal`, the default, charges the card as soon as the customer pays;
- `manual` only holds the amount on the card, and an administrator captures it later, in one go or in parts.

Manual capture works with Stripe accounts only. Creating a payment session for an order of a `manual` storage whose account is of any other type answers `400`, and no session is created.

A held session reads back with one of two extra statuses, and with `capturedAmount` beside `amount`:

| `status` | Meaning |
|---|---|
| `authorized` | the amount is held, nothing captured yet |
| `partially_captured` | part of the hold is captured, the rest still held |

`capturedAmount` is how much of the hold has been taken so far; it is `null` on a session that never held anything. Each move feeds the order's status maps: `authorized` fires `payment.authorized`, a partial capture `payment.partially_paid`, the final capture `payment.paid`, and releasing a hold nothing was taken from `payment.canceled`.

→ `mcp/docs/api/order-status-triggers#the-trigger-names-a-map-may-use`

## Capturing or releasing a held amount

Both calls act on a session that holds an amount and both need `payments.settings.update`.

`AdminPaymentsController_capturePaymentSession`, `POST /payments/sessions/{id}/capture`, takes money from the hold. The body depends on the order's payment strategy:

- a **split** order captures by stages, with `nextStages` — item id to stage markers, under the same ordering rules as creating a session. Capturing the last uncaptured stages is the final capture;
- any **other** order captures `amount`, in the order's currency, which is not final unless `isFinal: true` is sent. A body with no `amount` captures the whole remainder, and that capture is final.

After a final capture the rest of the hold is given back and the session is `completed`. Partial captures that leave a hold open need a card that allows several captures; with any other card the provider refuses them.

`AdminPaymentsController_releasePaymentSession`, `POST /payments/sessions/{id}/release`, gives back what was not captured. With nothing captured the hold is cancelled and the session reads `canceled`; after partial captures the remainder is released and the session reads `completed` on what was captured.

| Status | When |
|---|---|
| `400` | the session holds nothing — it is not `authorized` or `partially_captured` |
| `400` | the provider refused; the message carries its refusal code |
| `409` | another capture or release of the same session is still running — read the session, then decide |

```text
POST /payments/sessions/101/capture   { "amount": 40 }
POST /payments/sessions/101/capture   {}
POST /payments/sessions/102/capture   { "nextStages": { "100": ["part_a"] } }
POST /payments/sessions/103/release
```

## Why an order with a held amount refuses changes

While a session of an order is `authorized` or `partially_captured`, creating a new payment session for that order, or editing the order's items, answers `400`. Capture or release the hold first, then retry.

## Why webhook paths are gated

Provider callbacks arrive on webhook paths, and those paths are how the platform learns that money moved. Mutating anything under them is permanently confirm-gated at every allow level, regardless of configuration.

Reading is unaffected. If a task seems to require changing webhook configuration, stop and hand it to a human — this is infrastructure, not content.

→ `mcp/docs/server/allow-levels#paths-that-are-always-confirm-gated`

## Refunds

Two distinct things:

- a **refund** performed against a payment;
- a **refund request** raised by a customer, which an operator then acts on.

Reading requests is routine work. Issuing a refund is not: it moves money, it cannot be undone through the API, and a partial refund issued twice is a real loss.

Never issue one without explicit agreement in the conversation, quoting the order, the payment and the amount. Dry run first and show the target.

Only a `completed` session can be refunded. An amount still held on the card is released, not refunded.

## Diagnosing a payment that looks stuck

1. Read the order and note **all** its axes — the lifecycle may have moved while payment did not.
2. Read the payment session and see which state it reached.
3. Check whether the provider is configured on this instance at all.
4. Check the timing: a session that completed seconds ago may not be reflected in listings yet.
5. A session in `authorized` or `partially_captured` is not waiting for the provider. It waits for an administrator to capture or release it.

If the session is terminal and the order's payment axis disagrees, that is a platform-side issue to report, not something to fix by writing the status.

## Split payments and staged charges

Where an instance takes payment in stages, each stage is its own session against the same order. Reading only the first one gives a misleading picture of what has been collected.

Read all the sessions for an order before reporting what a customer has paid.

## Common mistakes

- **Writing an order's payment status.** It is derived.
- **Exposing account configuration.** It contains credentials.
- **Assuming a provider is configured.** Accounts are not baseline data.
- **Issuing a refund without explicit agreement.** Irreversible.
- **Reading one session and calling it the total paid.** Stages exist.

→ `mcp/docs/api/verification-recipes#orders`
