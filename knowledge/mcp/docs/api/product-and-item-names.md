# Products are called items on newer instances

Newer instances use the word item where older ones use product: in addresses, operation ids, field names, type values and permission keys. This documentation still says product. Read this before you copy a name from it into a call, and when a product read, filter or permission grant that looks right answers `400`, `404` or an empty list.

The entity itself is the same, and so is every rule about it. `catalog` keeps its name everywhere.

→ `mcp/docs/api/products` · `mcp/docs/api/admins-and-permissions`

## List catalog items or products under the right name

```text
cms_api_search { "query": "items" }
```

`AdminItemsController_findAll` (`POST /items/all`) in the answer means a newer instance. If only `AdminProductsController_findAll` (`POST /products/all`) exists, it is an older one, and the product names apply as written.

## Which operations replace the product ones

| Older name | Newer name |
|---|---|
| `/products/…`, `AdminProductsController_…` | `/items/…`, `AdminItemsController_…` |
| `/product-statuses/…`, `AdminProductStatusController_…` | `/item-statuses/…`, `AdminItemStatusController_…` |
| `/products/relations/…`, `ProductRelationTemplateController_…` | `/items/relations/…`, `ItemRelationTemplateController_…` |
| `/pages/{pageId}/products/{productId}/position` | `/pages/{pageId}/items/{itemId}/position` |
| `/blocks/{marker}/similar-products` | `/blocks/{marker}/similar-items` |

A newer instance still serves the older operations, marked deprecated. They do the same work. Prefer the newer ones in anything you write now, and take the exact operation id from `cms_api_search`: a method name can change too, as in `AdminItemsController_setStatusForItems`.

## Why a field you expect is missing from a response

On a newer instance the address decides the names in the answer. The older addresses answer with the older names. **Every other address answers with the newer ones**, including addresses that never had product in them, such as blocks and orders.

| Where | Older field | Newer field |
|---|---|---|
| a product's categories | `productPages` | `itemPages` |
| `customSettings` of a block | `productConfig`, `similarProductRules` | `itemConfig`, `similarItemRules` |
| the lines of an order | `products` | `items` |

So a block saved with `productConfig` is stored correctly and reads back as `itemConfig`. The setting is not lost; do not write it again.

In a request body the common older field names are still accepted. Do not rely on that for every field: read the record and send back the names it uses.

## Products not found or index attributes come back empty

The older type value is not translated in these calls:

| Call on a newer instance | With the older value | Send |
|---|---|---|
| `GET /index-attributes?type=products` | `200` with an empty list | `type=items` |
| `/entity-versions/products/{id}` | `400`, no version history | `items`, and `item_statuses` for statuses |
| `GET /related-data/graph/products` | `404 Unknown entity` | `items` |

The first one is the trap. An empty list there reads as "no attribute is indexed" and is only the wrong word.

General types and attribute set types are renamed too: `item`, `item_preview`, `item_block`, `similar_items_block`, `forItems`. Resolve them from the listing rather than by the older name.

## An admin lacks a product permission on a newer instance

A server up to version 0.1.26 refuses the older product operations there, before anything is sent, with a message such as `Admin #12 lacks the "catalog.products.update" permission`. The grant exists under the newer name, so asking for it does not help. Call the newer operation, `AdminItemsController_update` here, or update the server.

## Granting a product permission answers 400

The keys are `catalog.items.*` on a newer instance: `catalog.items.get`, `catalog.items.update`, `catalog.items.editStatus` and so on. A permission map holding a `catalog.products.*` key answers `400 Unknown admin permission(s)` and nothing is saved, the other keys of the map included.

Take the keys from `AdminsController_getPermissionsCatalog`, never from memory. `catalog.status.*` and `catalog.scope` did not change. In a field rule the section is `items`.

→ `mcp/docs/api/admin-permission-catalog#what-the-permission-catalog-returns`

## The revision header has two names

A newer instance accepts the revision of a product in `X-Item-Revision` or in `X-Product-Revision`, on either address, and answers `409` to a stale one. The new value comes back in `X-Item-Revision` only, so read that header. An older instance knows only `X-Product-Revision`.

→ `mcp/docs/api/products#update-a-product` · `mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision` · `mcp/docs/api/index-attributes`
