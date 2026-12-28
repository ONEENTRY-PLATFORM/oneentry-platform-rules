# Pages

Pages are the content tree: a hierarchy of nodes, each with a general type, localized content, attribute values, and optional blocks and forms attached.

Most site structure work is page work, so this is usually the first entity area an agent touches.

→ `mcp/docs/api/general-types` · `mcp/docs/api/attribute-sets`

## What a page is made of

- a **general type** — `common_page`, `catalog_page`, `error_page` or `external_page`, which decides how the page behaves;
- a **page URL** — the stable string identifier a site uses to fetch it, the page's marker in everything but name;
- **`localizeInfos`** — title and content per locale;
- **`attributesSets`** — attribute values, keyed by locale and attribute;
- a **parent** and a **position** within it;
- optionally **blocks** and **forms** attached to it.

## Finding the operations

```text
cms_api_search { "query": "pages", "mutating": false }
cms_api_search { "query": "pages", "mutating": true }
```

Reads split into the root listing, the children of a node, a fetch by id, and a fetch by page URL. Prefer the URL-based read when you have one: it is the identifier that survives a move between instances.

## The page tree

Pages form a tree through a parent reference. A page with no parent is a root page; the root listing returns those and is where an exploration of an unfamiliar instance starts.

Two habits keep tree work correct:

- **Read the parent before creating a child.** You need its id, and you want to see what its existing children look like.
- **Do not build a tree bottom-up.** Create the parent, read back its id, then create children against it.

## Why a catalog page filter returns plain pages

A paginated page listing takes a page-type filter in its body and a `parentId` in the query, and that is how a catalogue tree is walked one level at a time. Filtering on `catalog_page` deliberately returns more than catalog pages: a plain page is included whenever a catalog page sits **anywhere below it**, at any depth, not only as a direct child. That is what lets a tree render plain pages as folders all the way down to a nested catalogue.

So read each row's own general type before you treat it as a catalogue. A row that came back under a `catalog_page` filter may still be a `common_page` acting as a folder; descend into it with another listing call on its id.

The same rule drives the boolean `hasNestedCatalogPages` on a page read. It is `true` for **every** ancestor of a catalog page, not just its immediate parent, so you can expand a branch from the root without probing each level first.

## The config object is a free map of numbers

`config` holds display settings as a flat object of **numbers only** — no strings, no nesting. The platform stores it without reading it, so the keys are a convention between whoever writes the page and whoever renders it. A catalogue page carries its item grid:

```json
{ "config": { "rowsPerPage": 2, "itemsPerRow": 5 } }
```

The schema's example shows different keys: a shape hint, not the vocabulary in use. Copy `config` from a sibling of the same kind and leave it `{}` otherwise — an invented key is accepted, stored and read by nothing.

## categoryPath is derived not written

`categoryPath` is the page URLs of a page's ancestors joined with `/` — `shop/category/soft_toy`. The same value appears on the link between an item and its catalogue page.

The platform maintains it, recomputing when the page is updated or repositioned. Do not write it, and do not use it as an identifier: a read by URL takes the page URL alone. A page of type `external_page` never gets one, so it is absent rather than empty.

## Positions inside a parent

Ordering among siblings uses a **lexorank string** on the parent-scoped operations, not a number. Never sort those values numerically, and never reorder by patching the field.

A children read returns siblings ordered by that string, highest first. The Content API returns the same children in the same order, but numbers them instead: the first child carries the **highest** number and the numbers count down to `1` for the last one. Sort that number descending to reproduce the order the panel shows — sorting it ascending reverses the list.

Find the dedicated position operation and use it — it is what renumbers the surrounding siblings correctly:

```text
cms_api_search { "query": "pages position" }
```

→ `mcp/docs/server/payload-conventions#position-is-a-lexorank-string-or-a-number`

## Ordering items on a page

An item's place in a page's catalogue is a lexorank position on the item-and-page pair, and it has its own operation:

```text
PUT /api/admin/pages/{pageId}/items/{itemId}/position
  { "position": { "leftObjectId": 19, "rightObjectId": null } }
```

Neighbours are named by item id. A neighbour left out — omitted or `null` — means "no neighbour on that side", which is how an item goes to either end of the row. A body carrying no `position` object answers `400` naming that field; `destinationId` on its own is not a substitute for it. In a row of one kind leave `leftObjectType` and `rightObjectType` out: a kind borrowed from another list answers `400` naming the side, the neighbour id and the kind that was looked for, and the item keeps the place it had.

An item can also be pinned to an ordinal place in a page's list. Pin and release go through `AdminItemsController_lockSorting`:

```text
POST /api/admin/items/positions/{positionId}/lock
  { "index": 2, "isLocked": true }    pin at the second place
  { "isLocked": false }               release
```

With `isLocked` in the body the call sets that state, so repeating it changes nothing. Without `isLocked` each call flips the current state, and a repeat from a stale screen releases a pin someone else set: send the explicit value whenever the intent is known. `isLocked` that is not a boolean answers `400`, pinning without `index` answers `400`, and an unknown `positionId` answers `404`. `index` is a whole number counted from 1 (the first place): a string, a fraction, zero or a negative number answers `400` and nothing is pinned.

While an item is pinned, moving it answers `409` and writes nothing, and so does a `swapData` whose destination is pinned. Release the pin, move the item, then pin it again if it should stay fixed.

Read the new order back with an item list sorted by position, and make that request address **one** page — either the per-page listing, or the general listing whose body is a single filter carrying one page URL. A position sort on a request that addresses no single page comes back in creation order instead, and the move reads as if it did nothing.

The public read of the same page by URL returns that order in the same direction, so `sortOrder` means the same thing on both sides. Sort descending to reproduce the order the panel shows.

## Create a page

1. Resolve the general type by name.
2. Read the active locale codes.
3. Read the attribute set the page kind uses and build the attribute keys from it.
4. Choose the parent and read it.
5. Dry run the create, then send it.
6. **Read the page back by id** and confirm the attributes are populated.

A page created without `localizeInfos` may be accepted and is unusable — it appears untitled in the admin panel and has nothing to render.

A `pageUrl` you send must contain at least one non-space character. An empty or whitespace-only `pageUrl` answers `400` on create and on update, and nothing is written. To create a page without an address, leave the field out instead of sending an empty string.

What a `pageUrl` may contain follows from the general type. An `external_page` holds a link: `http`, `https`, `mailto`, `tel`, or an address with no scheme such as `/about` or `#contacts`. Every other type holds a single path segment, so `:`, `/` and `\` are refused. Anything else answers `400` on create, on update and on a rollback to an older snapshot, and nothing is written. Changing `generalTypeId` checks the address the page already has against the new type, so send a fitting `pageUrl` in the same call. An address and type that both stay as they are pass unchecked.

To check a page URL before claiming it, use `GET /pages/validation/{id}/{pageUrl}` — and read the answer the right way round. It answers **`true` when the URL is already taken** by another page, `false` when it is free. The `id` is the page the URL is being considered for, so a page asked about its own current URL answers `false`.

That polarity is the reverse of the `marker-validation` operations used for almost every other entity, which answer `valid: true` when a marker is **free**. Two checks, opposite senses: read whichever you are calling rather than carrying the habit across.

## Update a page

**`version` is required**, and leaving it out answers `400` saying it must be a number. Read the page and send back the `version` you read.

A `version` **lower** than the stored one answers `409` and writes nothing. The number grows when a version-history snapshot of the page is taken, for example when a colleague leaves the page editor or the page is published. A value equal to or higher than the stored one is accepted.

So the safe shape is read-then-write. On a `409`, read the page again, apply your change to what you just read and send it with the new `version`; repeating the same body gets the same answer. The number does not move on every write, so an accepted update is not proof that nobody else changed the page: read it back.

`updatedDate` in the body is ignored — the server owns it — so sending back the object you read is safe.

An update merges: `parentId`, `attributesSets` and `generalTypeId` are all left as they are when the body does not carry them, so an edit to a page's content leaves it where it is in the tree.

`templateId` must name an existing template made for pages. An id that does not exist, or a template made for items or blocks, answers `400` naming the id, and nothing is written. Leave the key out to keep the template, send `null` to remove it. Deleting a template clears it on every page that used it: such a page reads back `templateId: null`, and an update that still carries the old id is accepted, saves the other fields and leaves the page without a template.

`parentId: null` is a different instruction. It means "move this page to the root", and it also decrements the former parent's `childrenCount` and recomputes the position — so never send `null` as a stand-in for "no opinion".

Read the page, change what you meant to change, send it back, then read it again and check `parentId` — not the fields you set, the ones you did not.

→ `mcp/docs/server/payload-conventions#an-omitted-field-can-mean-clear-it`

## Attaching blocks

Blocks are attached to a page rather than owned by it: the same block can appear on several pages. The page payload carries the attachment, and the block itself lives in the blocks area.

`PUT /pages/{id}` carries two arrays, and both hold **numeric block ids** — not markers:

- `blocks` — the blocks shown on the page itself;
- `nestedBlocks` — the blocks child items inherit automatically.

A marker in either array answers `400` and attaches nothing: both arrays take numeric ids only. So read the block and take its `id`, and treat a marker you were given as something to resolve first.

Both arrays are replace-in-full. Sending `blocks` without `nestedBlocks` leaves the nested set alone, and sending either as `[]` detaches everything in it.

→ `mcp/docs/api/blocks`

## Why a public page read answers 404 in one language

A public read resolves a page by its translations: the page exists in a language when `localizeInfos` carries that locale key. Ask for a language the page was never translated into and the read answers `404` — by id and by page URL alike — and the page is left out of that language's root listing, paginated listing and children of its parent. The Admin API returns the page whatever language you read it in, so compare against it before concluding the page is gone.

A page created with no `localizeInfos` at all counts as an `en_US` page: it answers on `en_US` and `404` on every other code.

Attribute values do not decide this, and they carry their own locale keys. A page that *is* translated into the language but whose `attributesSets` were written only for another one answers `200`, with `localizeInfos` for the language you asked for, `attributeValues: {}` and `isSync: false`. That is a missing translation of the values, not a missing page: write them under that locale key and read the page back.

→ `mcp/docs/api/menus#why-a-page-is-missing-from-a-menu-in-one-language`

## Why a page returns fewer blocks than you attached

A public read of a page's blocks is governed by the reading group's rules, and a read restriction caps the answer at a fixed number of records. This read is one the ceiling is applied to, so a page carrying more blocks than the ceiling comes back trimmed — even though other public listings on the same instance answer in full.

Nothing in the answer says so. These reads take no `limit` or `offset` and carry no total, so a trimmed response is indistinguishable from a page that genuinely has that many blocks, and the blocks past the ceiling cannot be reached from the site at all.

The comparison is the tell: read the same page's blocks through the Admin API, which the restriction does not touch. Two different counts mean the restriction, not a lost attachment.

Two ways to open it, both on the instance rather than in the request:

- raise `restrictedDataLength` under `user` in the general settings;
- grant the group unrestricted read on the page routes.

Either takes a few minutes to take effect.

→ `mcp/docs/api/content-api-permission-rules#a-restricted-read-caps-the-list-at-ten`

## Delete a page

Deletion is confirm-gated by this server because it is irreversible, and a page rarely stands alone: it may have children, attached blocks, forms, or items pointing at it as their catalogue parent.

Before confirming:

- read the page's children — deleting a parent affects them;
- check whether anything references its page URL;
- show the human the `target` from the dry run, quoting the page URL and title.

Both `DELETE /pages/{id}` and `DELETE /pages/delete/many` take a `flag` in the body, and the default is the narrowest of the four:

| `flag` | What goes |
|---|---|
| `self_only` | the default — the page alone |
| `with_children` | the page and its descendants |
| `with_items` | the page and the items on it |
| `with_children_and_items` | both |

Under the default, children are **promoted to the root**: they survive with `parentId: null` and `depth: 0`, which rearranges the tree rather than leaving a gap. Items on the page survive too. Neither is reported.

So the default is not the safe option, it is the one with the least obvious consequence. Name the flag explicitly, and tell the human which of the four outcomes they are confirming. `DELETE /pages/delete/many` takes `ids` beside the flag and applies it to all of them.

`DELETE /user-groups/{id}` follows the same pattern with two values, `self_only` and `with_children`, and the same default — so child groups lose their parent unless you say otherwise.

## Delete refused with 400 because someone has it open

A page or a catalog item that another admin has open in the editor cannot be deleted. The call answers `400` and nothing changes, not even the records in the same request that nobody has open:

```json
{
  "statusCode": 400,
  "message": "Page is being edited",
  "code": "RECORD_BEING_EDITED",
  "ids": [104],
  "editors": ["editor-login"]
}
```

`ids` are the open records and `editors` the logins of the admins working in them. For an item the message says `Item is being edited`. A page delete whose `flag` takes children or items along is refused for an open child page or item too, so the id may not be one you sent.

There is no override. Tell the human who has the record open, and repeat the call once they have closed it. After a lost connection the record is usually free again within twenty seconds, and at the latest within about a minute and a half. The calling admin's own open editor does not block the call.

## Common mistakes

- **Hardcoding a locale.** A page written only in `en_US` is blank in every other active language.
- **A one-level attribute map.** Accepted, stored empty, no warning. Read back.
- **Assuming a page URL is a route.** It is an identifier for the API, not a path on a website.
- **Using an id from another instance.** Page ids are local; the page URL is the portable handle.
- **Reordering by patching position.** Use the position operation.
- **Reading a `404` on a public page read as a deleted page.** The page may simply have no translation in the `langCode` you asked for.
- **Reading a trimmed block list as the whole set.** A read restriction caps it, and the response gives no sign.
- **Sending `parentId: null` to mean "leave it".** That is the instruction to move the page to the root.
- **Repeating an update that answered `409`.** The `version` in the body is older than the stored one. Read the page again and send the new number.
- **Attaching a block by its marker.** Both block arrays hold numeric ids.
- **Deleting a parent page and expecting the children to go.** They are promoted to the root.
- **Reading the page-URL check as "free".** It answers `true` when the URL is taken.
- **Treating every row of a catalog-filtered listing as a catalogue.** Ancestors of a nested catalog page come back too. Check each row's general type.
- **Reading a `403` on a page write as a missing permission.** The account may hold the key and be confined to another branch of the tree.

→ `mcp/docs/api/verification-recipes#pages` · `mcp/docs/api/admin-page-scope#which-page-operations-the-scope-governs`
