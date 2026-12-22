# Content approval of pages items menus and blocks

An instance can put pages, items, menus and blocks through content approval. A record inside an approval flow is checked by a moderator before the site shows it. This document covers how approval changes the ordinary write operations of those areas and what the site serves meanwhile. Flows, statuses, approval requests and comments have their own operations, which you find with `cms_api_search { "query": "content-approval" }`.

Read it when a page, item, menu or block write answers `409 APPROVAL_LOCKED` or `403 APPROVAL_NOT_AUTHOR`, or a record saved through the Admin API is missing from the site.

→ `mcp/docs/api/version-history#autosaves-and-approval-milestones` · `mcp/docs/api/environment-transfer#a-target-entity-under-approval-is-skipped`

## Which records are inside a flow

A flow covers sections of the page tree for pages, catalog pages for items, and chosen menus and blocks. A record is inside the flow when it was created in a covered section after the flow existed, or moved into one later. Records that were already there when the flow was created stay outside it, and so does a record that is older than the flow and is moved into its section.

A menu or block chosen in a flow joins it at once, in the flow's final status: it counts as published.

To see where a record stands, read `GET /content-approval/items/by-entity/{entityType}/{entityId}`. It answers `404` for a record outside every flow. Otherwise `my.canEdit` says whether you may change it now and `my.lockReason` why not.

## Refused with 409 because the record is under approval

A record waiting in review, or published, cannot be changed. The call answers `409` with `code: APPROVAL_LOCKED` and changes nothing:

- update and delete, one record or many at once;
- visibility, publication schedule, page config, item status, template and category moves, removing an item from a category;
- writes of attribute values;
- adding, changing or removing a custom menu item;
- rolling back to an earlier version.

`reason` is `ready` when the author has sent the record for review and `published` when it is published. `entityType` names the area and `ids` the locked records. In a call over several ids one locked record refuses the whole call.

Do not retry, and do not delete and recreate the record. Tell the human which records are locked. A `ready` record becomes editable again when its author withdraws it, with `DELETE /content-approval/items/{id}/ready`. A `published` one is edited through a new version, which keeps the record on the site; see the next section. Moving it back to a draft status also makes it editable, but takes it off the site until it is published again.

## Editing a published record without taking it offline

Newer instances let an author or moderator of the flow prepare a new version while the site keeps serving the current one. The four areas share the same calls, `/content-approval/drafts/{pages|items|blocks|menus}/{id}`:

1. `POST` creates the version as a copy of the record. The approval item moves to the starting status of the flow.
2. `GET` reads it. Its counter is in `draft.revision`.
3. `PUT` changes it, with the same body as an ordinary update of the record. Send the counter in the `X-Draft-Revision` header to be refused with `409 APPROVAL_DRAFT_REVISION_CONFLICT` instead of overwriting a colleague; a server without a `headers` argument cannot set it, so there read the version again just before you write (`mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision`).
4. The version then goes through review like any draft. Moving the approval item to the final status, `POST /content-approval/items/{id}/move`, copies it into the record.

The order of blocks and the items of a menu live in `relations` of the version, in the order shown. A list you send there replaces the whole list, so send back every entry you want to keep. `403 FIELD_DENIED` means your account may not change that field of the record either.

`DELETE` drops the version and leaves the record as it is. An author can do it until the version is sent for review, a moderator at any time.

| Answer | Meaning |
|---|---|
| `409 APPROVAL_DRAFT_EXISTS` | there is a version already; read it and edit that |
| `409 APPROVAL_NOT_PUBLISHED` | the record is not published; edit it directly |
| `404 APPROVAL_DRAFT_NOT_FOUND` | the record has no new version |
| `409 APPROVAL_LOCKED` with `hasDraft: true` | you wrote to the record; write to its version |

The ordinary reads of the record show the published content the whole time. Read the version to check your edit.

## Publishing a new version at a set time

Send `publishAt` with the move to the final status. The site keeps the current content until then, and `newVersion.publishAt` of the approval item shows the time. A menu takes `publishAt` only for a new version and answers `400` to `unpublishAt`.

Moving the item out of the final status cancels the time. The record stays on the site.

When the time has passed, `publishAt` is `null` again and the version still exists, it could not be applied: usually another record took its marker or URL meanwhile. The record is unchanged. Move the item to a draft status, correct the version, and move it to the final status again.

## Finding records by approval state

On newer instances the admin lists of items, pages, blocks and menus return `approval` on each record: the status, `isFinal`, and `newVersion: true` while a new version is being prepared. It is `null` outside every flow. The same lists take `approvalStatusIds`, `approvalIsFinal` and `approvalNewVersion` in the query.

`approvalIsFinal=true` means "on the site", so it also returns a record whose new version is in progress. The `isFinal` field of that record is `false`, because it describes the step of the version. Read `newVersion` next to it before you call a record unpublished.

`GET /blocks/counts-by-type` takes the same filters. The statuses to filter by come from `GET /content-approval/items/statuses/{entityType}`.

## Changing positions is never locked

The position operations run as usual on records in review or published. The exception is a record with a new version: the order of blocks on a page or item, and the order of menu items, are part of the version. Those calls answer `409 APPROVAL_LOCKED` with `hasDraft: true`; change the order in the version. A page moved to another parent through its position operation stays in its flow, with the same status, and stays hidden from the site if it was hidden.

## Refused with 403 on a draft you are not an author of

A draft inside a flow can be changed only by the flow's authors and moderators. Any other account gets `403` with `code: APPROVAL_NOT_AUTHOR` on the operations listed above, even with every permission of the section and even as the project owner. Nothing changes.

No change to the permission map fixes this. The account has to be made an author or moderator of the flow.

## Refused with 403 when creating inside a flow

Creating a page or item in a section a flow covers is open only to the flow's authors and moderators. Any other account gets `403` with `code: APPROVAL_NOT_AUTHOR_HERE`, and nothing is created. A record an author creates there starts as a draft of the flow and does not show on the site.

## Moving a page or item into a flow section

Moving a record into a section a flow covers puts it into the flow, when the record is newer than the flow. That holds for every way of moving:

- a page: `PUT /pages/{id}` with a new `parentId`, `PUT /pages/move`, `PUT /pages/{id}/position`;
- an item: `PUT /items/{id}` with new `itemPages`, `POST /items/category/{id}/move`.

For an author or moderator the move succeeds. The record becomes a draft of the flow and disappears from the site until it is published. Any other account gets `403 APPROVAL_NOT_AUTHOR_HERE`, and nothing moves. Before such a move, tell the human the record will go offline.

## Why a saved record is missing from the site

The Content API does not serve a record of a flow until it is published:

- a read by id, URL or marker answers `404`, the same as a record that does not exist;
- the children of a page, menus, quick search, the item list of a category and its `total` leave it out;
- an item in a category page that is not published answers `404` as well, even when the item itself is outside every flow.

The Admin API is unchanged and reads every record. An admin read that works says nothing about the site. Do not switch visibility or repeat the write to make the record appear. It appears when a moderator publishes it.

## Rolling back an import that holds a record under approval

Deleting an import history entry checks every item, page and child page the entry would remove. One of them in review or published answers `409 APPROVAL_LOCKED`. A draft of a flow the caller is not an author of answers `403 APPROVAL_NOT_AUTHOR`. In both cases nothing is removed, including the records that are not locked.

## Common mistakes with approval

- **Retrying `409 APPROVAL_LOCKED`.** It stays locked until the author withdraws it or a moderator moves it to a draft status.
- **Moving a published record to draft to fix a typo.** The site loses it meanwhile. Create a new version.
- **Reading it as the `409` of a stale revision.** That one carries no `code`. Re-reading the record does not unlock an approval lock.
- **Granting permissions to fix `APPROVAL_NOT_AUTHOR`.** Flow membership decides, not the permission map.
- **Moving a page into a flow section without warning.** It goes offline until published.
- **Checking the site with an admin read.** The Admin API shows records the site does not serve.

→ `mcp/docs/api/content-api-reads#a-hidden-page-block-or-form-answers-404` · `mcp/docs/api/import#rolling-back-an-import-needs-the-rights-of-what-it-removes` · `mcp/docs/api/version-history#which-permission-each-call-needs`
