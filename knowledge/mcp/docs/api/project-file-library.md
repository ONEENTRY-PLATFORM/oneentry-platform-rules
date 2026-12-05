# Project file library

The project file library lists every file stored in the project in one place, whichever record it was uploaded under. It also takes uploads of its own, tells you where a file is used, deletes many files at once while keeping the ones still in use, and syncs itself with what is actually stored.

Read it before deleting files you did not upload yourself, and when a file you know exists is missing from the list.

→ `mcp/docs/api/files-and-uploads#delete-a-file` · `mcp/docs/api/admin-permission-catalog#a-403-names-the-missing-permission`

## Which permissions the file library needs

| Key | Opens |
|---|---|
| `files.read` | the list, one file with its usages, starting and reading a sync |
| `files.create` | uploading into the library |
| `files.delete` | deleting from the library |

`files.read` is not sensitive. Without the key the answer is `403` with `code: PERMISSION_DENIED` and the key in `permission`.

## Files of private sections need that section

Files stored under forms, orders, users, admins or payments are visible only to an administrator whose `admins.modules` includes that section. For anyone else such a file is absent from the list, and reading or deleting it by id answers `404`, as if it did not exist.

Files of pages, products, blocks and the library itself are visible to anyone holding `files.read`.

A missing file in the list is therefore often a missing section, not a missing file. Check the account's `admins.modules` before concluding the file is gone.

## Listing and filtering files

`AdminFileLibraryController_list` — `GET /files/library` — answers `{"items": [...], "total": 214}`. Each item carries `id`, `key`, `name`, `mimeType`, `kind`, `size`, `sourceType`, `downloadLink`, `uploadedBy`, `uploadedByLogin`, `createdDate`, `isUsed` and `usageCheckedAt`.

Narrow it with `q` (part of the name or key), `kind` (`image`, `video`, `audio`, `document`, `archive`, `other`), `sourceType`, `dateFrom` and `dateTo`, `sizeFrom` and `sizeTo` in bytes, and `unused=true`. Order it with `sortBy` (`createdDate`, `name`, `size`, `mimeType`) and `order`.

Page with `offset` and `limit`. `limit` above `100` answers `400`; page instead.

## Where a file is used

`AdminFileLibraryController_get` — `GET /files/library/{id}` — returns the item plus `usages`, one entry for each place that refers to the file at the moment of the call. An empty `usages` means nothing refers to it now.

`isUsed` in a list item is different: it is what the last sync found, and `usageCheckedAt` says when. A file uploaded since then has `isUsed: null`, and `unused=true` relies on the same snapshot. Before deleting, read the file by id for its current usages.

## A used file is not deleted without force

`AdminFileLibraryController_remove` — `POST /files/library/delete` — takes 1 to 100 ids. More than 100 answers `400`; split the list.

```json
POST /files/library/delete
{ "ids": [233, 234] }

{ "deleted": [234],
  "blocked": [{ "id": 233, "usages": [ … ] }] }
```

A file still in use is not deleted. It comes back in `blocked` with its usages, and the free files of the same call are deleted. Show the person the usages, and only then repeat the call for those ids with `"force": true`. A forced delete leaves the records that referred to the file pointing at nothing.

An id that does not exist, or that the account may not see, answers `404` for the whole call, and nothing is deleted.

## Uploading into the library

`AdminFileLibraryController_upload` — `POST /files/library` — is a multipart upload of one to 20 parts named `files`. `compress=true` converts images as the ordinary upload does. It answers `201` with one list item per file.

More than 20 files, or none, answers `400` and stores nothing. Upload larger sets in batches of 20.

These files belong to no record, so they are listed with `sourceType: library`.

## Syncing the list with storage

Some files reach the project without passing through the library, for example files of an import or files stored before the library existed. They appear in the list after a sync.

`POST /files/library/sync` starts one and answers `201` with `{"state": "active", "progress": 0, "syncedAt": null}`. Starting it again while it runs returns the running sync rather than a second one. Poll `GET /files/library/sync` until `state` is `idle`; `syncedAt` then says when it finished, and `isUsed` is filled in for every file.

A sync never changes a file's `key` or `downloadLink`. Links on sites and values in records keep working.

## Common mistakes

- **Forcing a delete before reading `blocked`.** The usages are the reason the file was kept.
- **Trusting `unused=true` for a fresh upload.** It reflects the last sync; read the file by id.
- **Reading a `404` on a private file as a deleted file.** The account lacks that section.
- **Sending more than 100 ids or 20 uploads.** Both are `400`; split the work.
- **Expecting a sync to move or rename files.** Addresses stay as they are.

→ `mcp/docs/api/files-and-uploads#delete-a-file` · `mcp/docs/api/admins-and-permissions#permissions-are-dotted-keys`
