# Items were called products on older instances

This documentation says item everywhere. Older instances use the word product for the same entity: in addresses, operation ids, field names, type values and permission keys. Read this when `cms_api_search` finds only product operations, when a brief or an old integration says product, or when a read, filter or permission grant written with the older word answers `400`, `404` or an empty list.

Product and item are one entity under two names, and every rule about it is the same. `catalog` keeps its name everywhere.

→ `mcp/docs/api/items` · `mcp/docs/api/admins-and-permissions`

## List products or catalog items under the right name

```text
cms_api_search { "query": "items" }
```

`AdminItemsController_findAll` (`POST /items/all`) in the answer means the names in this documentation apply as written. If only `AdminProductsController_findAll` (`POST /products/all`) exists, the instance is an older one: put product back wherever these pages say item, using the tables below.

## Which older operations the item ones replace

| Name in this documentation | Name on an older instance |
|---|---|
| `/items/…`, `AdminItemsController_…` | `/products/…`, `AdminProductsController_…` |
| `/item-statuses/…`, `AdminItemStatusController_…` | `/product-statuses/…`, `AdminProductStatusController_…` |
| `/items/relations/…`, `ItemRelationTemplateController_…` | `/products/relations/…`, `ProductRelationTemplateController_…` |
| `/pages/{pageId}/items/{itemId}/position` | `/pages/{pageId}/products/{productId}/position` |
| `/blocks/{marker}/similar-items` | `/blocks/{marker}/similar-products` |

An instance that has the item operations still serves the product ones, marked deprecated. They do the same work, but write anything new with the item names. Take the exact operation id from `cms_api_search`: a method name can differ too, as in `AdminItemsController_setStatusForItems`.

## Why a product field is missing from a response

The address decides the names in the answer. The deprecated product addresses answer with product names. **Every other address answers with item names**, including addresses that never had product in them, such as blocks and orders.

| Where | Older field | Field now |
|---|---|---|
| the categories of an item | `productPages` | `itemPages` |
| `customSettings` of a block | `productConfig`, `similarProductRules` | `itemConfig`, `similarItemRules` |
| the lines of an order | `products` | `items` |

So a block saved with `productConfig` is stored correctly and reads back as `itemConfig`. The setting is not lost; do not write it again.

In a request body the common older field names are still accepted. Do not rely on that for every field: read the record and send back the names it uses.

One field keeps the word: `isProduct`, which says whether an item can be sold (`mcp/docs/api/item-price-types#why-a-public-item-has-no-price-field`).

## Products not found or index attributes come back empty

Send the current type value in these calls:

| Call | With the older value | Send |
|---|---|---|
| `GET /index-attributes?type=products` | the attributes of items, or `200` with an empty list on some instances | `type=items` |
| `/entity-versions/products/{id}` | `400`, no version history | `items`, and `item_statuses` for statuses |
| `GET /related-data/graph/products` | `404 Unknown entity` | `items` |

The first one is the trap. An empty list there reads as "no attribute is indexed" and may be only the wrong word.

Any other unknown `type` in that call answers `400 Invalid type. Allowed: …`, and the message lists the accepted values. Take the value from that list. An instance that answers an empty list instead does not check the value, so compare your spelling with `items`, `pages`, `users` or `orders` before concluding anything.

General types and attribute set types follow the same rule: `item`, `item_preview`, `item_block`, `similar_items_block`, `forItems`; an older instance has `product`, `forProducts` and so on. Resolve them from the listing.

## An admin lacks a product permission it holds

A server up to version 0.1.26 refuses the deprecated product operations on an instance that has the item ones, before anything is sent, with a message such as `Admin #12 lacks the "catalog.products.update" permission`. The grant exists as `catalog.items.update`, so asking for it does not help. Call the item operation, `AdminItemsController_update` here, or update the server.

## Granting a product permission answers 400

The keys are `catalog.items.*`: `catalog.items.get`, `catalog.items.update`, `catalog.items.editStatus` and so on. A permission map holding a `catalog.products.*` key answers `400 Unknown admin permission(s)` and nothing is saved, the other keys of the map included. An older instance knows only the `catalog.products.*` spelling.

Take the keys from `AdminsController_getPermissionsCatalog`, never from memory. `catalog.status.*` and `catalog.scope` are the same on both. In a field rule the section is `items`.

→ `mcp/docs/api/admin-permission-catalog#what-the-permission-catalog-returns`

## The revision header has two names

An item update accepts the revision in `X-Item-Revision` or in `X-Product-Revision`, on either address, and answers `409` to a stale one. The new value comes back in `X-Item-Revision` only, so read that header. An older instance knows only `X-Product-Revision`.

→ `mcp/docs/api/items#update-an-item` · `mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision` · `mcp/docs/api/index-attributes`
