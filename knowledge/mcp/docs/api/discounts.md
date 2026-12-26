# Discounts

A discount reduces what a customer pays, according to conditions evaluated when an order is processed. Coupons are discounts a customer has to present.

Discounts affect money, so treat every change here as a business decision that needs a human's agreement.

→ `mcp/docs/api/orders` · `mcp/docs/api/items`

## The three enums

A discount payload is largely shaped by three closed vocabularies:

| Field | Values |
|---|---|
| Discount type | `NONE`, `PERCENTAGE`, `FIXED_AMOUNT`, `FIXED_PRICE` |
| Applicability | `TO_ITEM`, `TO_ORDER` |
| Kind | `DISCOUNT`, `BONUS`, `PERSONAL_DISCOUNT` |

`PERCENTAGE` takes a percentage off. `FIXED_AMOUNT` subtracts a sum. `FIXED_PRICE` replaces the price outright — the one most often chosen by mistake, because a "fixed" discount usually means the second.

`TO_ITEM` applies per matching item; `TO_ORDER` applies once to the order total. The same numbers under the two settings produce very different amounts.

## Finding the operations

```text
cms_api_search { "query": "discounts", "mutating": false }
cms_api_search { "query": "coupons" }
```

Read a working discount on the instance before creating one. It is the fastest way to see how the enums, the conditions and the localized labels fit together.

## Conditions decide what a discount applies to

A discount carries conditions narrowing which items or orders it touches — selected items, selected categories, attribute comparisons, thresholds.

Two things follow:

- Conditions over attributes work only on **indexed** attributes. A condition on a non-indexed attribute matches nothing, silently, and the discount appears not to work.
- A discount with no conditions applies broadly. That is occasionally intended and usually not.
- A category entry in a condition or in `exclusions` is `{"id": <category>, "isNested": <bool>}`. With `isNested: true` it covers the category and every subcategory below it; with `false` or omitted, only items placed directly in that category. Send `isNested: true` when the brief says "this section and everything in it".
- A `SUBSCRIBED` condition limits a discount to newsletter subscribers: `mcp/docs/api/subscriber-discounts#add-a-discount-for-subscribers`.

→ `mcp/docs/api/index-attributes`

## Stacking

Whether several discounts can apply to one order at the same time is an instance-level setting, not a property of an individual discount.

So the effect of adding a discount depends on the setting as well as on the discount. Check it before promising a human what the total will be.

When discounts stack, `maxDiscountValue` caps the whole reduction, not each discount on its own: item discounts and order discounts together never take more than that percentage off the original price of the items. With a 30% cap, an item discounted by 30% gets nothing more from a 20% order discount. Predict a total from the cap first, then from the individual discounts.

Gifts follow the same rule: only a discount that is applied gives its gift. With stacking off, that is the highest-priority discount of each item and the highest-priority order discount, so a lower-priority discount adds no gift even when its conditions match. `allowGiftStacking` is a separate setting and only decides what happens when several applied discounts give the same gift item: off, it is given once; on, its quantity adds up, one per discount. Different gift items from applied discounts are all given in both cases.

→ `mcp/docs/api/settings`

## How discounted amounts are rounded

Every money amount the discount calculation produces carries at most two decimal places: each discount taken off, each discounted item price, and the order totals (`totalSum`, `totalSumWithDiscount`, `totalDue`) in the preview and in the created order. A half cent rounds up, so 30% off 1.10 per item is 0.77, and a further 30% off that is 0.54.

Rounding happens at every step, so a chain of discounts can differ by a cent from multiplying the percentages. Compare the totals the platform returned rather than recomputing them; an order stored before this rule may still hold a longer fraction.

## Bonuses and personal discounts

`BONUS` and `PERSONAL_DISCOUNT` are the same machinery aimed differently: one accrues value to a customer, the other targets a specific customer or segment. Both use the same conditions and the same type enum.

A personal discount that is broader than intended is a discount for everyone. Read the conditions back after creating one, and check them against a customer who should **not** qualify.

## Why a public read cannot find a discount

`GET /api/content/discounts` and `/discounts/marker/{marker}` serve a discount only while it applies to the caller: inside its start and end dates and, when it is limited to user groups, to a signed-in member who is not in `userExclusions`. A guest counts as the `guest` group. Otherwise the discount is absent from the list and its marker answers `404`. The public answer carries no `userGroups`, `userExclusions` or bonus trigger, so judge who a discount reaches through the Admin API, never from a site.

The same holds wherever a public answer carries an applied discount inside `discountConfig`: an item card, an item list, an order preview, and the create, update and read answers of an order. The discount keeps its `conditions` there, without `userGroups` and `userExclusions`. Admin reads of an order return both fields.

## Discounts and existing orders

A discount is applied when an order is processed. Creating or changing one does not alter orders that already exist, and it should not — an order is a historical record of what was charged.

If a human wants an existing order adjusted, that is a refund or a manual change to that order, not a discount change.

## Create a discount

1. Read an existing discount to see the shape.
2. Choose the three enum values deliberately, and say in plain words what they mean before sending — "20% off each matching item" or "£5 off the order once".
3. Add conditions, and check them against one item that should match and one that should not.
4. Provide localized labels for every active locale; customers see them.
5. Dry run, show the human the resulting configuration, then send.

## Which identifier a discount accepts

The discount's `identifier` is the marker a site reads it by. It is required, starts with a letter and holds only letters, digits, `_` and `-` — the same rule the marker-validation operation and the public read by marker apply. A space, a leading digit or any other character answers `400` on create, and nothing is written.

A marker another discount already has answers `409`, on create and on update. Pick another marker; retrying the same one cannot succeed.

On update, an omitted `identifier` keeps the current one, and `null` or an empty string answers `400`. Only a changed marker is checked against the rule, so a discount stored with a marker outside it can still be saved with that marker left as it is.

## What a discount can point at

A discount is saved only when everything it names exists and can take effect. Otherwise the write answers `400` with a message naming the field, and nothing is stored:

- gifts, `exclusions`, `userExclusions`, `userGroups`, `attributeSetId` and every condition's `entityIds` take ids of existing records; the `400` names the field, such as `conditions[0].entityIds`, and lists each missing id;
- the threshold of a minimum-cart-amount or lifetime-value condition is `value.amount`, a number of zero or more — a string or a missing amount is rejected;
- a bonus trigger belongs only to a `BONUS` discount, and names the forms or the orders module; for orders it needs an existing order storage and a status of that storage;
- with discount type `NONE` the amount is stored as `0`, whatever was sent.

The kind (`DISCOUNT`, `BONUS`, `PERSONAL_DISCOUNT`) is fixed at creation. An update that sends a different kind answers `400`; sending the current kind back is accepted. To turn a discount into a bonus, create a new one.

On update, only references that differ from what is stored are checked, so a discount can still be saved with its existing gifts, groups and trigger sent back unchanged.

## Coupons

A coupon is a discount gated behind a code the customer supplies. The code is the identifier customers type, so it needs to be unambiguous — and once it is distributed, it cannot be changed without invalidating what was distributed.

## Which operation created a coupon decides its reuse

Two operations create coupons, and left alone they produce opposite behaviour:

| how the coupon was made | default |
|---|---|
| created from a code you supply | reusable — one code, valid for everyone, any number of times |
| generated from a mask | single-use — each code stops working after the order that used it |

`isReusable` is accepted in the create body of **both** operations, so the default is a default and not a property of the route. Send it explicitly whenever the distinction matters, and the operation you pick then only decides whether you name the code or have it generated.

On a "15% off your first order" discount that difference is the whole meaning: one setting gives fifteen per cent to everyone forever, the other gives each subscriber their own code that burns on use. Read the coupon back and check `isReusable` against what you promised the human.

A reusable code can still be capped per customer with `maxUsesPerUser`: `mcp/docs/api/coupon-uses-per-customer`.

## A discount with no limits is a discount for everyone

An empty `conditions` with no coupons applies to every order of every customer, without end. The object is created, the amount is right, a read confirms it — and the meaning is the opposite of what was asked for.

State the discount in words first: "fifteen per cent off the first order for someone who subscribed" carries three limits, and none of them is expressed by the amount. Then check each one against the object:

- **a coupon** is the gate — where coupons exist, the conditions apply only when one is used;
- **single use** is `isReusable: false`, which either operation accepts — do not leave it to the default;
- **conditions** narrow which items, categories or totals are touched.

One line to check before calling it configured: a discount that is not meant for everyone cannot have both `conditions` and its coupon list empty.

## Common mistakes

- **Choosing `FIXED_PRICE` when `FIXED_AMOUNT` was meant.** One sets the price, the other reduces it.
- **Confusing per-item and per-order applicability.** Very different totals.
- **Conditioning on a non-indexed attribute.** Silently matches nothing.
- **Omitting `isNested` on a parent category.** The discount then skips every item in its subcategories.
- **Creating a discount with no conditions and no coupons.** It applies to everything, for everyone.
- **Creating a coupon from a supplied code and calling it one-shot.** It is reusable unless you send `isReusable: false`.
- **Leaving `isReusable` to the default when the brief says otherwise.** The two operations default in opposite directions.
- **Expecting a discount to change existing orders.** It does not, by design.
- **Retrying a create that answered `409`.** The marker is taken; choose another.
- **Changing the kind of an existing discount.** It is fixed at creation; create a new discount instead.
- **Reordering discounts through the update body.** `position` and `version` sent to the discount update are ignored, so echoing a read back is safe but moves nothing. Change the order with `AdminDiscountsController_updatePosition`; the version number advances only when a snapshot is taken.
