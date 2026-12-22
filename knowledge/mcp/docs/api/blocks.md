# Blocks

A block is a reusable content unit attached to pages: a banner, a text section, a product carousel, a slider. One block can appear on many pages, which is what makes it worth being a separate entity.

Blocks are addressed by marker, and their behaviour is decided by their general type.

→ `mcp/docs/api/block-types` · `mcp/docs/api/pages`

## What a block is made of

- a **marker** — the stable string identifier, portable between instances;
- a **general type** — which kind of block this is, and therefore which settings it carries;
- **`localizeInfos`** — title and content per locale;
- **`attributesSets`** — attribute values, keyed by locale and attribute;
- **settings** specific to the block type;
- attachments to pages, each with a position.

## Finding the operations

```text
cms_api_search { "query": "blocks", "mutating": false }
cms_api_search { "query": "blocks", "mutating": true }
```

There is a fetch by marker as well as by id. Prefer the marker: it is the identifier a site uses and the one that survives being carried to another instance.

## Create a block

1. Resolve the general type by name — read `mcp/docs/api/general-types` if you are not sure which.
2. Pick a marker. It appears in site code and in other configuration, so choose one that will not need renaming.
3. Read the active locales and the block attribute set.
4. Dry run, send, read back by marker.

A block created with no `localizeInfos` shows as untitled in the admin panel and is hard for a human to find again.

## Which marker and general type a block accepts

A block create needs both a marker and a general type, and refuses either one when it is not usable:

- **marker** (`identifier`): a non-empty string, a letter first, then letters, digits, `_` or `-`. That is the format the public read by marker accepts. A missing, empty, `null` or off-format marker answers `400` and creates nothing;
- **general type** (`generalTypeId`): an integer id of a general type that exists on the instance. Anything else answers `400`;
- a marker another block already holds answers `409`. Pick a free one; do not retry the same body.

The template and the attribute set are optional:

- **template** (`templateId`) and **attribute set** (`attributeSetId`): either `null` or left out (the block has none), or a positive whole number that is the id of a template / attribute set existing on the instance. A fraction, zero, a negative number, a string, a number too large to be an id, or an id nothing has answers `400` and writes nothing.

On an update both fields may be left out. Sent as `null` or empty they answer `400`. The format, the existence of the type, template and attribute set, and the `409` are checked only for a value that **changes**, so a block stored earlier with an off-format marker stays editable when its marker is sent back unchanged.

## Attaching a block to a page

Attachment lives with the page, not with the block, and carries a position within that page. So "add this block to the home page" is a page update, not a block update.

Create or locate the block first, then attach it **by its numeric id**. The page's `blocks` and `nestedBlocks` arrays hold ids; a marker sent in either answers `400` and attaches nothing.

Attachment also works from this side, through `blockPages` — see the next section for what that field does to nesting.

**Then read the page through the public route a site uses.** The admin read of a page and its block can look healthy while the public projection is not what you meant — that read is the one a visitor gets, so it is the one that proves the attachment.

→ `mcp/docs/api/content-modelling#attribute-first-block-second-new-set-last`

## Adding a block to many pages or products at once

`AdminBlocksController_attach`, `POST /blocks/{id}/attach`, **adds** a block to the pages and catalogue products you name and leaves its existing placement alone. Use it for a selection. `blockPages` in a block update is the complete placement, so sending only the selected pages there detaches the block from all the others.

```json
{ "pageIds": [12, 15], "itemIds": [104], "isNested": false }
```

- The answer is `201` with the number of new links, `{ "pages": 2, "items": 1 }`. A target the block is already on counts as nothing, so `0` is not a failure.
- `isNested: true` also puts the block on the products of a catalogue page. It applies to every page of the call, those already linked included. Send pages that need different values in separate calls. Leaving it out does not clear nesting that is already set.
- An id that does not exist answers `400` naming it, and so do two empty lists and a list of more than 1000 ids.
- The call needs its own key, `blocks.attach`.

Older instances do not have this operation. There, read `blockPages`, add your pages to the array and send it back whole.

## What an update does to the pages a block is on

`blockPages` distinguishes absent from empty, and the two mean opposite things:

- **omitted** — the attachments are left as they are, nesting included. An edit to the block's own content does not move it;
- **`[]`** — the block is detached from every page it was on, and the call answers `200`.

So an empty array is a deliberate instruction, not a safe default for a field you had nothing to say about. Leave it out unless you mean it.

Read the block, change what you meant to change, send it back, then read it again and look at `blockPages`. That habit is still what catches the difference between the two.

## A bare page id in blockPages keeps the nesting

Each entry in `blockPages` is either a numeric page id or an object, and the two are not equivalent:

```json
{ "blockPages": [ 12, { "pageId": 34, "isNested": true } ] }
```

A bare id attaches the block to that page and **leaves `isNested` as it already was**. It does not mean "not nested": send `12` for a page the block is nested on and it stays nested, which is how an attachment survives an edit that looks like it should have flattened it.

Only `{ "pageId": 12, "isNested": false }` clears nesting. Read `blockPages` back after writing it and check the flag on each entry rather than inferring it from the shape you sent.

→ `mcp/docs/server/payload-conventions#an-omitted-field-can-mean-clear-it`

## Ordering blocks on a page

Blocks on a page are ordered. As everywhere in parent-scoped ordering, use the dedicated position operation rather than patching a field, so the surrounding blocks are renumbered correctly.

→ `mcp/docs/server/payload-conventions#position-is-a-lexorank-string-or-a-number`

## Block settings

Each block type carries its own settings object: how many items to show, which source to draw them from, how to filter them. `cms_api_describe` gives you the schema, and it is usually a loose field — copy the shape from the example, or from an existing block of the same type.

The most reliable way to configure an unfamiliar block type is to read a working block of that type on the same instance and change one field at a time.

## Which block settings are keyed by locale

Three keys of the settings object, `customSettings`, are written per locale, the same way as `localizeInfos`: `productConfig`, `condition` and `similarProductRules`.

```json
{
  "customSettings": {
    "productConfig": {
      "en_US": { "quantity": 4, "countElementsPerRow": 4 },
      "de_DE": { "quantity": 8, "countElementsPerRow": 4 }
    },
    "condition": {
      "en_US": { "name": "cost", "costFrom": 0, "costTo": 130 }
    }
  }
}
```

An admin read returns the whole map. A public read returns only the entry for the requested `langCode`, without the locale key.

Nothing is taken from another locale. On a locale with no entry, a public read answers `{}` for `productConfig` and `condition` and `[]` for `similarProductRules`, and the block's product list on that locale has no filter and no item limit. A site in several languages needs these keys set for each of them.

→ `mcp/docs/server/payload-conventions#localizeinfos-is-keyed-by-locale-code`

## Blocks that fill themselves

The dynamic block types — trending, recently viewed, recommendations, cart and wishlist companions, and the rest — do not hold a product list. They compute their contents when a site asks, from the block's settings and the visitor's context.

Two consequences when one looks empty:

- There may be nothing wrong with the block. The rule behind it may simply match nothing for that visitor.
- Editing the block's own content will not change what it shows. Change the settings or the underlying relation.

→ `mcp/docs/api/block-types` · `mcp/docs/api/similar-product-blocks` · `mcp/docs/api/product-relations`

## Delete a block

Deletion is confirm-gated. Before confirming, check which pages the block is attached to — the dry run's `target` shows the block, not its attachments, so that is a separate read.

A deleted block leaves those pages without it, silently.

## Common mistakes

- **Addressing a block by id across instances.** Use the marker.
- **Attaching a block that does not exist yet.** Create first, attach second.
- **Sending only the new pages in `blockPages`.** It detaches the rest; use the attach call.
- **Editing content on a dynamic block.** Its contents come from settings, not from its own body.
- **Patching a position field.** Use the position operation.
- **A one-level attribute map.** Accepted, stored empty. Read back.
- **A `productConfig` with no locale key.** Accepted, then reads empty publicly on every locale.
- **Settings for one locale only.** The other locales show the unfiltered, unlimited product list.
- **Creating a block for a single page.** That is what an attribute is for.
- **Checking only the admin read after attaching.** Read the page publicly too.

→ `mcp/docs/api/verification-recipes#blocks`
