# Product price types

A product can carry several prices at once — retail, small wholesale, large wholesale — each held by its own price attribute in the product's attribute set. One of them is the main price; the others are price types that user groups are bound to.

Read this when a set needs more than one price, when a buyer sees a price other than the one you expected, or when an order refuses a price the product clearly has.

→ `mcp/docs/api/products#prices-and-the-price-attribute` · `mcp/docs/api/attribute-sets`

## Marking several attributes as prices

Mark each price attribute of a product set with `isPrice: true`. A price attribute must be of type `integer`, `real` or `float`.

Exactly one of them is the main price: the one with `isMainPrice: true`, otherwise the visible price attribute with the lowest `position`. A hidden attribute (`isVisible: false`) is never the main price, even when it carries `isMainPrice`.

A set write answers `400` when:

- more than one attribute has `isMainPrice: true`;
- `isMainPrice` is set on an attribute without `isPrice`;
- `isPrice` is set on a type other than the three numeric ones;
- `splitPrice` is set on an attribute without `isPrice`, or `splitParts` names an attribute id that is not in the set;
- more than one attribute has `isSku`, `isCurrency`, `isTaxRate`, `isProductPreview` or `isIcon`.

A set saved before these rules stays editable: a violation it already holds under the same key is not refused again.

## What price and prices mean in a response

A product with one price answers exactly as before — `price` is that price and there is no `prices` field.

With several prices:

- Content API: `price` is the price for this buyer, and `prices` lists every price of the product keyed by the attribute marker, `{ "title": "...", "value": 90 }`. Every price is public.
- Admin API: `price` is always the main price, and every entry of `prices` carries `isMain`.

The catalogue price range (`attributeMarker: "price"` in a filter) and the `additional.prices` minimum and maximum always use the main price, for every buyer.

```json
{ "id": 42, "price": 90,
  "prices": {
    "retail": { "title": "Retail", "value": 100 },
    "opt_small": { "title": "Small wholesale", "value": 90 } } }
```

## Why a public product has no price field

On newer instances every product read carries `isProduct`. It is `true` when the product's attribute set has a visible price attribute. It follows the set, so there is nothing to write.

With `isProduct: false` the Content API leaves `price` out altogether, along with `prices`; the Admin API still returns `price`. With `isProduct: true` and no `price`, the product has no price value yet.

So a site reads `price` only when `isProduct` is `true`, and treats a missing one as no price, never as zero. To make a record sellable, give its attribute set a price attribute.

## Which price a buyer gets

Bind a price type to a user group with the group's `priceMarker` — the marker of a price attribute. A buyer then gets, in this order:

1. the price named by `priceMarker` in the query of a Content API read;
2. otherwise the lowest of the prices bound to the buyer's groups;
3. otherwise the main price.

A guest is a member of the `guest` group, so binding that group changes the price every anonymous visitor sees.

A `priceMarker` that is not a price of any product in the response answers `400`. Asking for a price bound to another group answers `200` with that price: reading is open.

## Ordering at a price the buyer is not bound to

Reading any price is allowed; buying at it is not. An order or order preview whose signed price is neither the main price nor a price bound to one of the buyer's groups answers `400`, and nothing is created. Request the signed price again without `priceMarker` and order at that.

A line without a signed price is priced at the buyer's price as described above. A signed price issued before the product had several prices counts as the main price and is accepted.

A discount is computed from the buyer's price: a 10 % discount gives 90 on a retail price of 100 and 81 on a wholesale price of 90. Each price type keeps its own payment schedule (`splitPrice`, `splitParts`), and a buyer signs the schedule of the price they get. A refund returns what the line was sold at.

Subscription plans are always priced at the main price; group prices do not apply to them.

## Sorting a product list by a price type

`sortKey=price` sorts by the main price. Add `priceMarker` to sort by that price type instead — there is no separate sort key. Products without that price go last.

The same pair works on the Admin API product lists. There `priceMarker` only changes the order: `price` in the response stays the main price, and the sorted value is in `prices`.

An interface module's default catalogue order may carry the price type too: `scope.sort` accepts `priceMarker` together with `key: "price"`, and answers `400` for it with any other key.

## Common mistakes

- **Expecting a group-bound price to be the only one a buyer can see.** Prices are public; only ordering is limited.
- **Reading `price` on the Admin API as the buyer's price.** It is the main price there.
- **Hiding the main price attribute to retire it.** The next visible price by `position` becomes the main price.
