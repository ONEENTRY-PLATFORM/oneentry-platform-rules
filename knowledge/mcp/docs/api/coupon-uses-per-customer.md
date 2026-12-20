# Coupon uses per customer

How to cap how many times one customer may use a reusable coupon, how to change or remove that cap later, and what counts as a use.

Read it before promising a human "one use per customer" on a shared code, or when a customer reports that a coupon stopped working for them.

→ `mcp/docs/api/discounts#which-operation-created-a-coupon-decides-its-reuse` · `mcp/docs/api/orders`

## Set a per-customer limit when creating a coupon

Both coupon create operations, `AdminDiscountsController_createCoupon` and `AdminDiscountsController_generateCouponsByMask`, accept `maxUsesPerUser`: a whole number from 1 to 2147483647. Omit it or send `null` for no limit.

```json
{ "code": "WELCOME10", "isReusable": true, "maxUsesPerUser": 1 }
```

The limit only matters on a reusable coupon (`isReusable: true`). A single-use coupon stops working after one order anyway, whoever placed it. Read the coupon back and check both `isReusable` and `maxUsesPerUser`.

## Change or remove the limit of an existing coupon

`PUT /api/admin/discounts/{id}/coupons/{couponId}` (`AdminDiscountsController_updateCoupon`, permission `discounts.update`) changes the limit and nothing else:

| Body | Effect |
|---|---|
| `{ "maxUsesPerUser": 3 }` | the limit becomes 3 |
| `{ "maxUsesPerUser": null }` | the limit is removed |
| `{}` | nothing changes |

It answers `200` with the coupon, in the same shape as the coupon list. A value outside 1 to 2147483647, a fraction or a string answers `400` and the stored limit stays. A coupon that belongs to another discount answers `400`: take `{id}` from the coupon's `discountId`. A coupon id that does not exist answers `404`.

The new limit applies from the next coupon check. Orders already placed are never re-evaluated, so lowering a limit does not take a discount away from an existing order.

## What counts as one use

A use is an order of the same signed-in customer in which the coupon was actually applied. The code is matched without regard to letter case.

- An unpaid order counts.
- An order in a status marked as a final cancellation, on the order axis or the payment axis, does not count.
- A deleted order does not count.
- The order being recalculated or paid does not count against itself.

Two orders placed at the same moment by the same customer are checked one after the other, so they cannot both slip under the limit.

## Why a limited coupon is refused

Coupon validation answers `valid: false` with an `error` text:

- `Coupon requires a signed-in user`: a coupon with a limit is never accepted from a guest, because uses are counted per customer. The public check `ContentDiscountsController_validateCoupon` counts for the customer whose token is sent; without a token it answers as for a guest.
- `Coupon usage limit per user has been reached`: this customer has as many counted orders as the limit allows. Raise the limit, remove it, or cancel an order with a final-cancellation status.

A coupon without a limit behaves as before: guests may use it and nothing is counted.
