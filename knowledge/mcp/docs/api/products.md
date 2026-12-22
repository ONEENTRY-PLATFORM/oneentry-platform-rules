# Products

Products are catalogue entities: a general type, localized content, attribute values, a status, a place in the page tree, and optionally blocks.

Newer instances call products **items**: `/items/…`, `AdminItemsController_…`, `itemPages`, `catalog.items.*`. The rules below are the same under both names.

Two things about this area catch everyone: there is no plain list operation, and product updates have required and forbidden fields that are not obvious from the schema.

→ `mcp/docs/api/product-and-item-names` · `mcp/docs/api/attribute-sets` · `mcp/docs/api/product-statuses`

## Listing products

There is **no `GET /products`**. The listing operation is a `POST`, and the split between its query and its body is the part that catches everyone:

```text
cms_api_call { "opId": "AdminProductsController_findAll",
               "query": { "limit": 30, "offset": 0, "langCode": "en_US" },
               "body": [] }
```

**Paging and locale are query parameters. The body is an array of filter objects, and an empty array means no filter.** Sending `{ "limit": 30, "offset": 0, "langCode": "en_US" }` as the body answers `400 langCode must match /^[a-zA-Z_]{2,5}$/` — a message about the query parameter you did not send, describing a value that would have satisfied it. The body is bound to the filter array and never looked at for paging.

A `POST` for a read looks wrong and is correct here: the filter array is too large for a query string. `cms_api_search` will show you the operation; do not go looking for a `GET` variant. The catalog classifies this one as a **read**, so it works on a read-only server.

Do not wrap this call in a catch that turns a failure into an empty list. "The catalogue is empty" and "the request was malformed" then look the same, and the next run creates a second copy of everything.

For a name lookup there is a lighter quick-search operation that returns a minimal projection. Use it to resolve a name to an id, then fetch the full product by id.

## Create a product

The minimum is a general type, an attribute set, localized content and attribute values:

```json
{ "localizeInfos": { "en_US": { "title": "Blue mug" } },
  "attributeSetId": 5,
  "attributesSets": { "en_US": { "string_id42": "SKU-1", "integer_id43": 7 } } }
```

Both `localizeInfos` and `attributesSets` are usually loose fields, so copy the shape from the example in `cms_api_describe` rather than inferring it.

`productPages` — the sections the product sits in — is a list of **objects**, not of ids:

```json
{ "productPages": [{ "pageId": 674 }] }
```

A bare id answers `400` naming the field, the shape it expects and the value it received. An empty list is accepted and means no section yet. An update wants the same shape.

After creating, **read the product back by id**. A one-level attribute map is accepted, answers 201, and stores nothing.

The creation date is set by the platform. A `createdDate` in the body is ignored, so a product cannot be dated in the past or the future to move it in a list sorted by date; `updatedDate`, `revision`, `rating`, `isEdit` and `userEditId` in the body are ignored the same way.

## Update a product

Rules that are not visible in the schema:

- **Fields the product does not store are ignored.** `forms` is one: the schema lists it, the update answers 200 and saves nothing for it. Read the product back to see what was kept.
- **`createdDate`, `updatedDate`, `rating`, `isEdit` and `userEditId` are ignored.** The server owns them, so sending back the object you read is safe, and the creation date never changes after the product is created. `rating` is calculated by the platform from the product's reviews and cannot be set through create or update.
- **Some fields need their own permission on top of the update.** Changing `statusId` needs `catalog.products.editStatus`, `isVisible` needs `catalog.products.switching`, `templateId` or `shortDescTemplateId` needs `catalog.products.setTemplate`, and a different set of categories in `productPages` needs `catalog.products.updateCategories`. Without the key the update answers `403` naming the missing keys and writes nothing. Sending back the value the product already has needs no extra key.
- **`blocks` and `productPages` are left alone when omitted.** Send them only to change them — and note that `blocks: []` is then a real instruction, meaning "on no blocks", not a filler for a field you had nothing to say about.
- **`revision` guards against overwriting a colleague's edit.** The product read returns `revision`, a counter that grows on every write the Admin API makes to the product — an update, a status change, a template change, a visibility switch, a move to another category, a removal from one of several categories, a restore of a version-history snapshot (the counter keeps growing and is not rolled back to the snapshot value, so a stale form still gets 409), a bulk update through the import endpoints, a value written through `update-attribute-values`. A catalogue file import does not move it, so re-read the product after an import finishes. To have the update checked, send the `revision` you read in the `X-Product-Revision` request header: if it differs from the current one (older, or a value the platform never issued) the update answers 409 and writes nothing, so re-read the product and merge; a header that is not a whole number answers 400. Without the header there is no check and the last write wins, which is how every update runs on a server without a `headers` argument (`mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision`); a `revision` field in the body is ignored. The new value comes back in the `X-Product-Revision` response header of those calls (a status change, a template change or a category move names it only when it covers a single product; a removal from a category does not name it); the body stays `true`/`false`. Send that value with your next update.

Read the product first and send the smallest body that expresses your change. A large speculative body fails as one opaque error; a small one tells you what is wrong.

Shrinking a body is safe here and in most places, because updates merge. It is not safe everywhere: a menu item loses its parent and a form loses its bindings when the field is absent. Check the entity's own document first.

→ `mcp/docs/server/payload-conventions#an-omitted-field-can-mean-clear-it` · `mcp/operating-rules#operations-with-a-single-supported-path`

## One article number is one product

Variants that carry their own article number in the source — colours, sizes, finishes — are **separate products**, not one product with a variant field. The article number is what decides it: different numbers in the source, different products in the catalogue.

Two things follow that are easy to get half right:

- **A product holds only its own images.** Copying the whole gallery into every colour is the same mistake one step later. A source site that shows one shared gallery for every colour is not a model to copy.
- **The link between variants is a relation template**, not an attribute listing the other colours. The attribute the rule compares must be **indexed**, or the rule matches nothing and nothing says so.

Anything with a closed set of values — colour, badge, label, product kind — is a `list`, never free text. A filter can be built from a list and not from a string, and two spellings of one value become two filter entries.

The number itself is a **read** field. `sku` comes back on product reads and belongs to no create or update body: it mirrors the value of one attribute in the product's own set, so that attribute is where you write it. Sent at the top level it is accepted, stored nowhere, and absent from the response. To find which attribute a set uses for it, read a product that already has one and match its `sku` against its `attributesSets` values.

→ `mcp/docs/api/product-relations` · `mcp/docs/api/list-options-and-extra-values`

## There is no stock field

A product carries a status — available, unavailable — and no quantity of its own. A stock number is an ordinary numeric attribute.

Where the source does not publish quantities, agree a placeholder with the human and **record that it is a placeholder** in the handover. Statuses stay real regardless: a product unavailable on the source site is unavailable in the catalogue.

→ `mcp/docs/api/product-statuses` · `mcp/docs/api/bulk-content-migration#report-the-result-as-numbers`

## Prices and the price attribute

A price is an ordinary numeric attribute that has been marked as the product's price in its attribute set. That marking is what makes it appear as a price in listings, filters and order calculations rather than as a plain number.

Consequences worth knowing:

- A set may mark several attributes as prices — retail, wholesale — with one main price; what a buyer then sees and can order at is in `mcp/docs/api/product-price-types`.
- The value is a number or `null`. `null` means "no price set", not zero — do not coerce it.
- The product's own `price` is recomputed from that attribute, not set directly. A read straight after the write still shows the old number while the attribute already holds the new one — re-read after a pause, and never repeat the write.
- A set with no attribute marked as the price gives its products none: `price` reads `null` for every one.

## Products live in the page tree

A product is attached to a page of general type `catalog_page`, which is what gives it a place in the catalogue. The page relationship is how a site navigates to it.

Only that type is accepted: `productPages` pointing at any other page type answers `400` naming the field, on create and on update alike.

Resolve the parent page and check its general type before creating a product, and prefer the page URL over an id when you are given a target by a human.

→ `mcp/docs/api/pages`

## Statuses

A product carries a status resolved by marker, which is what a site uses to decide whether it can be bought. Statuses are instance data — read them, do not assume markers like "in stock". **A fresh instance has none**, so the first status is something you create.

Set the status by including `statusId` in the ordinary product update. There is also a bulk `set-status` operation taking `statusId` and a list of product ids; the older field name `id` is accepted for the same value, and a body with neither answers `400`.

A create does not take the status. A product create accepts `statusId` and answers `201` with the instance's default status in that field instead — the one carrying `isDefault` — so a product that must start on any other status needs a second call to set it. The `201` body already shows which status the product is on, so read `statusId` in it rather than assuming the value you sent.

Whichever route you take, read the product back by id and look at `statusId`. The response status is not evidence.

→ `mcp/docs/api/product-statuses` · `mcp/docs/api/silent-no-ops`

## Deleting several products at once

`DELETE /api/admin/products` takes the ids in the **body** and deletes them:

```text
DELETE /api/admin/products
{ "ids": [ 104, 105 ] }
```

Its published description disagrees with that. It declares `ids` as a **path** parameter while the path carries no place for one, so this server reads the operation as unsendable and `cms_api_describe` marks it `notExecutable`. The description is what is wrong here, not the route — the call works when the ids go in the body. Treat the `notExecutable` mark as a reason to check rather than a statement that the route is unusable, and say so if a human is relying on it.

The category route takes the same body and is the one to use where the products share a page:

```text
DELETE /api/admin/products/category/{pageId}
{ "ids": [ 104, 105 ] }
```

This route removes each product from that category only. A product that also sits in other categories stays in them; a product with no other category is deleted together with its data. `DELETE /api/admin/products/category-total/{pageId}`, which empties a whole category, follows the same rule, as does deleting one product from one category. `DELETE /api/admin/products` deletes the products everywhere.

The sibling `DELETE /api/admin/products/delete/multi` is the one to avoid: the same body answers `200 false` and deletes nothing, and a bare array or a query string answers `400` saying `ids must be a non-empty array`. For one product, the single-delete operation needs no category.

Whichever you use, this is a destructive call: dry-run it, show the human the target, and count what is about to go.

→ `mcp/docs/server/confirm-and-dry-run`

## Relations between products

Related, similar and recommended products come from relation templates and conditions rather than from a list stored on the product.

→ `mcp/docs/api/product-relations`

## Filtering a product list

Filters are the body of the list operation, and the body is an **array**: each element is one filter object, and `[]` asks for everything. Paging and locale stay in the query.

Only attributes that are indexed can be filtered on. A filter over a non-indexed attribute returns nothing rather than erroring, which reads as "no such products".

Filter objects accept only `attributeMarker`, `conditionMarker`, `conditionValue`, `statusMarker`, `pageUrls`, `title`, `isNested` and `ids`. Any other key answers `400` naming it (`property statusMarkr should not exist`) instead of being dropped; fix the spelling and resend. Counts and content listings apply the same check.

→ `mcp/docs/api/filters` · `mcp/docs/api/index-attributes#what-issync-tells-you-and-what-attributevalues-does-not`

## Common mistakes

- **Looking for `GET /products`.** It does not exist; the list is a `POST`.
- **Paging in the body of the list call.** It belongs in the query, and the error message blames `langCode` for it.
- **Swallowing a failed list into an empty result.** The next run creates duplicates of everything.
- **Reporting a bulk `set-status` from its response.** Read a product back by id; the status code is not evidence.
- **Sending `forms` on an update.** The schema accepts it and the save does not.
- **Updating from a stale read.** Echoing a product read minutes ago silently reverts anyone else's change to it. Send its `revision` in the `X-Product-Revision` request header to get a 409 instead; in the body it is ignored.
- **A one-level attribute map.** Silently empty. Read back.
- **Putting every colour in one product.** One article number, one product.
- **A free-text field where the values are a closed set.** Use a `list`.
- **Storing a rating or a review count as an attribute.** The platform calculates both.
- **Treating a `null` price as zero.**
- **Re-creating a product because the list did not show it yet.** Lists lag by seconds; read by id and never repeat a create.
- **Rewriting values because `attributeValues` came back empty.** `isSync` says whether they are absent or unpublished.
- **Deleting many products through the collection route.** It cannot carry the ids; use the category route with them in the body.

→ `mcp/docs/api/verification-recipes#products`
