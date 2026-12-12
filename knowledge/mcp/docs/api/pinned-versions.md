# Pinning a version of a record

A record's version history keeps only its most recent snapshots. Pinning a snapshot keeps it out of that trimming, so an approved or reference state of a record stays available for reading and rollback however many edits follow.

Read this before pinning or unpinning a version, when a pin answers `400`, or when you need to know how many more versions a record may pin.

→ `mcp/docs/api/version-history#the-four-version-history-operations` · `mcp/docs/api/version-history#which-permission-each-call-needs`

## How to pin and unpin a version

| Operation | Call | Does |
|---|---|---|
| `AdminEntityVersionsController_pinVersion` | `POST /entity-versions/{entityName}/{entityId}/{version}/pin` | pins the snapshot, with an optional note |
| `AdminEntityVersionsController_unpinVersion` | `POST /entity-versions/{entityName}/{entityId}/{version}/unpin` | removes the pin and its note |
| `AdminEntityVersionsController_getPinSlots` | `GET /entity-versions/{entityName}/{entityId}/pin-slots` | how many pins the record may keep, uses, has left |

The pin body is optional: `{"note": "Approved for launch"}`, a string of up to 255 characters. Both write calls answer `201`. Pinning a version that is already pinned replaces its note and records you as the one who pinned it; it takes no extra place.

`entityName` takes the same values as the rest of the version history; any other value answers `400`. A version number the record does not have answers `404`.

## What a pin response contains

The pin and unpin answers carry the pin marks of the version and nothing of its content:

```json
{
  "id": 41, "entityName": "pages", "entityId": 12, "version": 3,
  "isPinned": true, "pinNote": "Approved for launch",
  "pinnedByAdminId": 7, "pinnedByLogin": "editor", "pinnedAt": "2026-12-12T09:30:00.000Z",
  "slots": { "limit": 10, "used": 1, "remaining": 9 }
}
```

`slots` is the record's pin count after this call, the same three numbers `pin-slots` returns. To see the snapshot itself, read the version with `AdminEntityVersionsController_getVersion`, which needs the read key of that kind of record.

The list and single-version reads carry `isPinned`, `pinNote`, `pinnedByAdminId`, `pinnedByLogin` and `pinnedAt` on every version. Add `?pinned=true` to `GET /entity-versions/{entityName}/{entityId}` to list only the pinned ones.

## What pinning changes about trimming old versions

- A pinned version is never trimmed and does not count toward the number of snapshots a record keeps. Taking new snapshots drops only the oldest unpinned ones, so a list can hold that number of unpinned snapshots plus every pinned one.
- This holds for approval milestones too: a pinned milestone stays when older milestones are cleared.
- A pinned version can be rolled back to like any other.
- Unpinning deletes nothing by itself. It puts the version back under the ordinary rule, and the next snapshot of the record may then drop it if it is among the oldest. Unpin only a version you no longer need.
- Deleting the record still removes all of its versions, pinned ones included.

## Refused with 400 because the pin limit is reached

A record may keep only a bounded number of pinned versions. Pinning one more answers `400` with a message naming the bound that applies, and nothing is pinned. Re-pinning a version that is already pinned is never refused.

Check `pin-slots` before pinning: `limit` is the bound, `used` the pinned versions of this record, `remaining` how many more it may pin. When `remaining` is `0`, unpin a version you no longer need first, or ask the operator to raise the project setting described below. Two pins sent at the same time never leave a record past its bound.

## How the number of pins per record is set

Two values decide the bound, and the lower one applies:

- **The plan bound.** Read it from `GET /settings-general` as `system.common.maxPinnedVersionNumber`. It is part of the plan limits and is not changed through the API.
- **The project setting** `user.maxPinnedVersions` in the general settings, written with `PUT /settings-general` under `settings.general.update`. It takes a whole number from `1` up. A value above the plan bound answers `400` naming the plan bound, and nothing is saved; zero, a negative or a fractional number also answers `400`. Write `null` to clear it, and the plan bound applies again. Leaving the key out of an update keeps the stored value.

The `limit` in `pin-slots` and in the pin answers is always the bound in force, so read it there rather than computing it.

→ `mcp/docs/api/settings#general-settings` · `mcp/docs/api/settings#plan-limits-are-not-yours-to-set`

## Which permission pinning needs

Pinning and unpinning need the **update** permission of that kind of record, the same key as taking a snapshot or rolling back. A read permission alone answers `403`. Reading `pin-slots` needs the **read** key of the history instead, as any other history read does.

The same record rules as a rollback apply: an account limited by `pages.scope` pins only pages inside its branches, and only the project owner may pin a version of the owner's own admin record.

Pins and unpins are recorded in the admin journal with the note, like snapshots and rollbacks.

→ `mcp/docs/api/version-history#which-permission-each-call-needs` · `mcp/docs/api/version-history#rolling-back-a-page-outside-your-page-scope`
