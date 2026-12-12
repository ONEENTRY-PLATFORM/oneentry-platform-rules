# Project file library

The project file library lists every file stored in the project in one place, whichever record it was uploaded under. It also takes uploads of its own, groups files into folders, tells you where a file is used, deletes many files at once while keeping the ones still in use, and syncs itself with what is actually stored.

Read it before deleting files you did not upload yourself, and when a file you know exists is missing from the list.

→ `mcp/docs/api/files-and-uploads#delete-a-file` · `mcp/docs/api/admin-permission-catalog#a-403-names-the-missing-permission`

## Which permissions the file library needs

| Key | Opens |
|---|---|
| `files.read` | the list, the folders, one file with its usages, starting and reading a sync |
| `files.create` | uploading into the library, creating and renaming folders, moving files |
| `files.delete` | deleting files or an empty folder from the library |

`files.read` is not sensitive. Without the key the answer is `403` with `code: PERMISSION_DENIED` and the key in `permission`.

## Files of private sections need that section

Files stored under forms, orders, users, admins or payments are visible only to an administrator whose `admins.modules` includes that section. For anyone else such a file is absent from the list, and reading or deleting it by id answers `404`, as if it did not exist.

Files of pages, products, blocks and the library itself are visible to anyone holding `files.read`.

A missing file in the list is therefore often a missing section, not a missing file. Check the account's `admins.modules` before concluding the file is gone.

## Listing and filtering files

`AdminFileLibraryController_list` — `GET /files/library` — answers `{"items": [...], "total": 214}`. Each item carries `id`, `key`, `name`, `mimeType`, `kind`, `size`, `sourceType`, `downloadLink`, `uploadedBy`, `uploadedByLogin`, `createdDate`, `isUsed`, `usageCheckedAt` and `folderId`.

Narrow it with `q` (part of the name or key), `kind` (`image`, `video`, `audio`, `document`, `archive`, `other`), `sourceType`, `dateFrom` and `dateTo`, `sizeFrom` and `sizeTo` in bytes, `unused=true`, and `folderId`. Order it with `sortBy` (`createdDate`, `name`, `size`, `mimeType`) and `order`.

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

These files belong to no record, so they are listed with `sourceType: library`. Add `folderId` to put them straight into a folder; a folder that does not exist answers `404` and nothing is stored.

## One file used by several records

A file picked from the library into an attribute or a text is referenced, not copied: every record holds the same address. Clearing the attribute or deleting one of those records removes only that record's reference. The stored file stays, and its address keeps answering `200`, while another record still refers to it.

A file uploaded into the library is never removed by clearing a field or deleting a record, even when nothing refers to it any more. It leaves storage only through the library delete above, with `"force": true` while it is in use, and its space returns to the storage allowance then, not when a field is cleared.

## Grouping files into folders

Folders only group files in the library. Moving a file or renaming a folder never changes a file's `key`, its `downloadLink` or any value that refers to it.

| Operation | Call | Answers |
|---|---|---|
| `AdminFileLibraryController_folders` | `GET /files/library/folders` | `200`, a flat list of `id`, `name`, `parentId`, `createdDate`; build the tree from `parentId` |
| `AdminFileLibraryController_createFolder` | `POST /files/library/folders` `{"name", "parentId"}` | `201` with the folder; `parentId` left out makes a top-level one |
| `AdminFileLibraryController_renameFolder` | `PUT /files/library/folders/{id}` `{"name"}` | `200` with the folder |
| `AdminFileLibraryController_deleteFolder` | `DELETE /files/library/folders/{id}` | `200` `true` |
| `AdminFileLibraryController_move` | `POST /files/library/move` `{"ids", "folderId"}` | `200` `{"moved": [ids]}` |

- A name is trimmed and must then be 1 to 100 characters with no `/`, `\` or control characters, or the answer is `400`. Two folders under one parent cannot share a name, letter case ignored: `409`.
- Only an empty folder is deleted. One that still holds files, including files the account may not see, or other folders answers `409` and nothing is removed. Move the files out first; files are never deleted with a folder.
- A move takes 1 to 100 ids. `"folderId": null` takes the files out of every folder. An unknown or hidden file, or an unknown folder, answers `404` and nothing moves.
- `folderId` on the list returns the files directly in that folder, not in its subfolders. Without it the list holds every file, foldered or not.
- A folder cannot be moved under another one; create the new folder and move the files.
- Folders belong to the data environment the request is made in. A folder or file id from another environment answers `404`.

## Syncing the list with storage

Some files reach the project without passing through the library, for example files of an import or files stored before the library existed. They appear in the list after a sync.

`POST /files/library/sync` starts one and answers `201` with `{"state": "active", "progress": 0, "syncedAt": null}`. Starting it again while it runs returns the running sync rather than a second one. Poll `GET /files/library/sync` until `state` is `idle`; `syncedAt` then says when it finished, and `isUsed` is filled in for every file.

A sync never changes a file's `key` or `downloadLink`. Links on sites and values in records keep working.

## Common mistakes

- **Forcing a delete before reading `blocked`.** The usages are the reason the file was kept.
- **Trusting `unused=true` for a fresh upload.** It reflects the last sync; read the file by id.
- **Reading a `404` on a private file as a deleted file.** The account lacks that section.
- **Sending more than 100 ids or 20 uploads.** Both are `400`; split the work.
- **Expecting a sync or a folder move to change an address.** Addresses stay as they are.
- **Clearing a field to free the space of a library file.** Delete it in the library.

→ `mcp/docs/api/files-and-uploads#delete-a-file` · `mcp/docs/api/admins-and-permissions#permissions-are-dotted-keys`
