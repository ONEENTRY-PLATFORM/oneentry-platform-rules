# Order change conflicts

An order update sends the whole order back, so two people editing the same order at the same time overwrite one another unless the update says which copy it was made from. The admin read of a single order hands you that marker, and the update refuses to run when it no longer matches.

Read this before you change an order anyone else may be changing — a human in the admin panel, a storefront, another agent, or a second run of your own task.

→ `mcp/docs/api/orders#verifying-an-order-change` · `mcp/docs/server/confirm-and-dry-run`

## Read the order version before you change it

The admin read of a single order answers a `version` field next to the order:

```text
GET /api/admin/orders-storage/{id}/order/{orderId}?langCode=en_US
```

```json
{
  "id": 421,
  "version": "9f2b1c0d4e5f60718293a4b5c6d7e8f90112233445566778899aabbccddeeff0"
}
```

Treat the value as opaque. It is not a number, not a date and not ordered: the only thing you may do with it is send it back. Order listings do not carry it — one read of one order is where it comes from.

## Send the version back as expectedVersion

Put the value you read into the update body under `expectedVersion`:

```text
PUT /api/admin/orders-storage/{id}/order/{orderId}?langCode=en_US
```

```json
{
  "formIdentifier": "checkout-form",
  "paymentAccountIdentifier": "usd-payment",
  "expectedVersion": "9f2b1c0d4e5f60718293a4b5c6d7e8f90112233445566778899aabbccddeeff0"
}
```

The field is optional and additive: every other field of the update keeps its meaning.

## What a 409 on an order update means

The order changed between your read and your update. Nothing was written, so no part of your edit landed and no part of the other change was lost.

Recover in three steps, in this order:

1. read the order again, and take the new `version` with it;
2. re-apply your intent to the order you just read — never re-send the body you had prepared, because it carries the fields the other change rewrote;
3. send the update with the new `version` as `expectedVersion`.

Show the human what the other change did before you resend, if your edit and theirs touch the same line. Do not retry the identical body: it answers `409` again, and if the order happens to settle it overwrites them.

## Leaving expectedVersion out keeps the old behaviour

Without the field the update writes what it was sent, whatever is stored — last write wins. That is still the behaviour of every client that has not been updated, so leaving it out is not an error and existing integrations keep working.

It is the wrong choice for an agent. A long task reads an order, thinks, and writes seconds or minutes later; anything that happened in that window disappears with no sign in the response, because the update answers `200` either way.

## Two updates sent at the same time

Two updates carrying the same `expectedVersion` do not both succeed, even when they arrive together: one answers `200` and the other `409`. There is no window in which both are accepted, so the recovery above is all you need — you never have to serialise your own calls.

## What the version covers

Everything an update can change on that order: the order record itself and the lines on it, including what was ordered, the quantities and the prices recorded for them.

That is the point of checking it — a quantity changed by someone else is exactly the edit that is invisible in your copy of the order. Any change to any of it makes your value stale, including a change made by the storefront or by a status move rather than by another admin.

## Your own update makes your version stale

After your update answers `200`, the version you sent is no longer current. Read the order again before the next change rather than reusing the value, or your second update answers `409` against your own first one.

A card or a task that edits an order repeatedly should keep the version of its last read separately from the order it is editing, and refresh it on every read.

## Where the check is available

The admin single-order read and the admin order update are the pair that work together. Public storefront reads do not answer a `version`, so plan storefront order changes without it and keep them short.

→ `mcp/docs/api/orders#common-mistakes` · `mcp/docs/api/order-status-triggers`
