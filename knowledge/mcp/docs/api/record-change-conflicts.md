# Updating a page, block or other record a colleague may be editing

An update replaces every field its body carries. Two people who open the same page, block or form and save one after the other can undo each other: the second save puts back what the first one changed. This page shows how to have the second save refused instead, on instances that offer the check.

Read it before updating a record you read earlier, and when such an update answers `409`.

→ `mcp/docs/api/user-change-conflicts` · `mcp/docs/api/payment-account-edits` · `mcp/docs/api/items#update-an-item`

## Which updates take a revision

| Update | Request header |
|---|---|
| `PUT /api/admin/pages/{id}` | `X-Page-Revision` |
| `PUT /api/admin/blocks/{id}` | `X-Block-Revision` |
| `PUT /api/admin/forms/{id}` | `X-Form-Revision` |
| `PUT /api/admin/templates/{id}` | `X-Template-Revision` |
| `PUT /api/admin/integration-collections/{id}` | `X-Collection-Revision` |
| `PUT /api/admin/discounts/{id}` | `X-Discount-Revision` |
| `PUT /api/admin/user-groups/{id}` | `X-User-Group-Revision` |
| `PUT /api/admin/slides/{id}` | `X-Slide-Revision` |
| `PUT /api/admin/attributes-sets/{id}` | `X-Attributes-Set-Revision` |
| `PUT /api/admin/menus/{id}` | `X-Menu-Revision` |
| `PUT /api/admin/filters/{id}` | `X-Filter-Revision` |
| `PUT /api/admin/item-statuses/{id}` | `X-Item-Status-Revision` |
| `PUT /api/admin/orders-storage/{id}` | `X-Orders-Storage-Revision` |
| `PUT /api/admin/orders-storage/{id}/order-statuses/{statusId}` | `X-Order-Status-Revision` |
| `PUT /api/admin/orders-storage/{id}/status-maps` | `X-Status-Map-Revision` |
| `PUT /api/admin/events/{id}` | `X-Event-Revision` |
| `PUT /api/admin/subscriptions/{id}` | `X-Subscription-Revision` |
| `PUT /api/admin/users-auth-providers/{id}` | `X-Users-Auth-Provider-Revision` |
| `PUT /api/admin/template-previews/{id}` | `X-Template-Preview-Revision` |

Items, site users and payment accounts have the same check under their own header names.

## Send the revision you read with the save

An admin read of the record by id carries `revision`, a string of digits. Send it back in the header of the update:

```text
GET /blocks/45
  → { "id": 45, "revision": "1797945008479707", … }

PUT /blocks/45
  X-Block-Revision: 1797945008479707
```

Pass the header in the `headers` argument of `cms_api_call`. Keep the value as the string you received and do not calculate with it.

A status map is read per axis with `GET /api/admin/orders-storage/{id}/status-maps/{axis}`. When that read answers `null`, no map is saved yet: send `0` as its revision.

| Situation | Answer |
|---|---|
| the record is unchanged since you read it | `200`, and the record is saved |
| the record was changed meanwhile | `409`, and nothing is written |
| the header is not a whole number | `400` |
| the body names a page, block or module that does not exist | `400`; the revision you hold stays valid |
| no header | no check: the last save wins |

→ `mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision`

## Several saves in a row

A checked update returns the new revision, so the next save does not need another read. Every update in the table except those of a user group, a slide and an attribute set returns it in the response header of the same name. A user group and a slide return it as `revision` in the body, and so does a page. An attribute set answers only `true`, so read the set again before each save. When the answer carries no new revision, read the record again before the next save: somebody changed it while yours was being written.

## What to do after a 409 on a save

1. Read the record again.
2. Apply your change to what you just read, not to the older copy.
3. Send the update with the new `revision`.

Do not repeat the same body with a fresh revision. That is accepted, and it reverts the other person's change.

A `409` can also mean that the marker is taken, or, on a form, that submissions would be deleted. Read the message before you retry.

## What changes the revision of a record

Every write of the record does, a visibility switch included. Attaching a block to a page, detaching it or switching its nesting there changes both records, whichever side you save it from. A page also changes when a child page is added to it or moved. A form also changes when a record it is bound to is deleted or renamed. A menu also changes when one of its pages is added, removed, pinned or moved under another entry, but not when its entries are only reordered. A status map also changes when a status it names is renamed. Clearing the last attribute value of a page or block can change it once more a few seconds later. An attribute set also changes when its attributes are reordered, and it can change when a page or item is saved or deleted while one of its attributes lists pages or items. So a `409` does not always mean that somebody edited the field you are changing.

## Fields you leave out stay as they are

Localized content and attribute values are replaced as a whole field, so two saves of different languages or different attributes still collide. Fields missing from the body are not touched. For a user group that includes `parentId`: leave it out to keep the group where it is, and send `null` to move it to the top level.

→ `mcp/docs/api/users-and-groups#common-mistakes`

## Saving an attribute set another person edits

The `schema` in the body replaces the whole schema of the set. A save from an older copy therefore removes attributes, list values and flags that somebody added after you read it. Send the revision with every schema update, and after a `409` add your change to the `schema` you just read.

→ `mcp/docs/api/attribute-sets#changing-an-attribute-afterwards`

## Common mistakes

- **Expecting `revision` on every instance.** When a read has no `revision`, the check is not available; read the record immediately before the update.
- **Sending `revision` in the body.** Only the request header is compared.
- **Relying on `version` for this.** It counts saved history snapshots, and an ordinary update does not move it.

→ `mcp/docs/api/pages` · `mcp/docs/api/blocks`
