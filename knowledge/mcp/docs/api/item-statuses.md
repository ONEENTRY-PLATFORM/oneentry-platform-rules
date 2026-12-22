# Item statuses

An item status says what can be done with an item — whether it is available, hidden, out of stock, or in whatever other state the instance defines.

Statuses are instance data. The markers below a customer uses are theirs, not the platform's, so read them rather than assuming.

→ `mcp/docs/api/items` · `mcp/docs/api/baseline-data`

## Statuses are resolved by marker

Each status has a marker, a stable string that a site and an API client use to identify it. The numeric id exists but is local to the instance.

Use the marker. An item payload that references a status by an id copied from elsewhere points at a different status or at nothing.

## Read the statuses first

```text
cms_api_search { "query": "item statuses", "mutating": false }
```

The listing gives you every status with its marker and its localized labels. Do this before writing a status onto an item, and before writing any code path that branches on one.

There is no platform-wide set of markers. `in_stock` is a plausible marker and also a guess — an instance may call the same idea something else entirely.

**On a fresh instance the list is empty.** Statuses are not seeded, so a new project starts with none and every item in it is statusless until you create one. An empty list here is the normal starting state, not a sign that you are reading the wrong endpoint.

→ `mcp/docs/api/baseline-data#empty-and-needed-anyway`

## Marker validation

There is an operation that checks whether a marker is free before you create a status with it. Use it rather than discovering the collision from a failed create, especially when a human has asked for a specific name.

A marker must start with a Latin letter and hold only Latin letters, digits, `_` and `-`; anything else, a space included, answers `400`.

## Create a status

Statuses are customer data, so creating one is legitimate. Before you do:

- confirm the concept is not already covered by an existing status under a different name;
- pick a marker that reads well and will not need renaming, because things reference it.;
- provide localized labels for every active locale — the label is what a human sees in the admin panel and on a site.

Dry run, send, then read the list back and confirm the marker is what you intended.

## Setting a status on an item

The status is part of the item payload: include `statusId` in the ordinary item update. Read a comparable item first to see the exact field.

There is also a dedicated bulk `set-status` operation. It takes the status id as `statusId`, and accepts the older field name `id` for the same value; a body carrying neither answers `400` rather than clearing the status. A successful bulk write re-indexes, so the new status shows up in the item listing on its own.

Whichever you use, read an item back **by id** and look at `statusId` before reporting anything.

Because a status change is what makes an item buyable or unbuyable, treat it as a content change with business meaning: say which items you are about to change and to what, before you do it in bulk.

→ `mcp/docs/api/silent-no-ops`

## What making a status the default changes

A status has an `isDefault` flag, and at most one status holds it. Writing `isDefault: true` on a status is an item change, not a label change: shortly after the call returns, every item with no status carries the new default. The previous default loses the flag, and items that hold it keep it.

To move those items as well, send `moveItemsFromPreviousDefault: true` in the same create or update body. Only items on the previous default move; items on any other status are never touched. The flag is a one-off instruction, not a stored field, and a value that is not a boolean answers `400`.

```json
{ "isDefault": true, "moveItemsFromPreviousDefault": true }
```

Moving items off the previous default changes what a site shows for them, and it cannot be told apart afterwards from a status set by hand. Ask the human before you send the flag, and name the status those items hold now.

Editing anything else on a status, its labels included, leaves items alone. Read a few items back by id afterwards.

## Statuses and site behaviour

A status affects what the Content API exposes and what a site shows. Two implications:

- Changing a status can make an item disappear from a customer-facing listing. That is the intended mechanism, and it is also how an accidental bulk change becomes visible to real users.
- Deleting a status that items still reference leaves those items pointing at nothing. Reassign first, then delete.

## Common mistakes

- **Guessing a marker.** Read the list.
- **Referencing a status by id.** Ids are local to the instance.
- **Deleting a status still in use.** Reassign the items first.
- **Creating a near-duplicate.** Two statuses meaning the same thing split the catalogue in ways that are tedious to unpick.
- **Sending `position` or `version` in a status update.** Both are ignored. Reorder with `AdminItemStatusController_updateModulePosition`; the version number advances only when a snapshot is taken.

→ `mcp/docs/api/verification-recipes#items`
