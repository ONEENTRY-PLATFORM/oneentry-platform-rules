# File versions, replacing and renaming a file

An uploaded file can get new content without changing its address, keeps its earlier content as versions you can read and bring back, and can be renamed with every link to it updated.

Read this before re-uploading a file to change it, before renaming one by hand, and when a deleted file comes back after a record is rolled back.

→ `mcp/docs/api/files-and-uploads#delete-a-file` · `mcp/docs/api/version-history`

## Which permissions these calls need

Reading the history, the space it takes and a version's content needs `files.read`. Replacing, restoring a version and renaming need `files.create`. Without the key the answer is `403`.

A file is addressed by `filename`: the full value the upload returned in `filename`, not the last segment. A preview address, or a value that is not a file of this project, answers `400`. A file under forms, orders, users, admins or payments answers `404` when the account lacks that section, and replacing or renaming a file that does not exist answers `404` too.

## How do I change a file without changing its address

`AdminFileVersionsController_replace` — `POST /files/replace?filename=<filename>` — takes a multipart body with exactly one file part, and answers `201` with an upload record whose `filename` and `downloadLink` are the old ones. Every record and site that links the file now gets the new content; the previous content becomes a version with `reason: replaced`.

- The new file must be of the same type: the same extension or the same content type. Anything else is `400`; upload it as a new file instead.
- A file that has previews needs `template` as well, and its previews are rebuilt from the new content. Without `template` the answer is `400`.
- The upload size limit, the storage allowance and the virus check apply as on an upload, with the same `400`.

Do not delete and re-upload to change a file: replacing keeps the address and the history.

## Reading the history of a file

`AdminFileVersionsController_list` — `GET /files/versions?filename=<filename>` — answers `{"filename", "exists", "items"}`, newest first. Each item carries `id`, `reason`, `size`, `mimeType`, `heldByVersions`, `createdBy`, `createdByLogin` and `createdDate`.

`reason` says how the version came to be: `replaced` by a replace, `restored` when another version was brought back over it, `deleted` when the file was deleted while a record version still needed it. `heldByVersions` counts the record versions that need it. `exists: false` means the file itself is gone and only its history is left.

`AdminFileVersionsController_content` — `GET /files/versions/{id}` — returns a version's bytes. A version has no public link, so this is the only way to see it.

`AdminFileVersionsController_usage` — `GET /files/versions/usage` — answers `{"count", "sizeKb"}`: how many versions the project keeps and the space they take, which is part of the storage used.

## Bringing back an earlier version

`AdminFileVersionsController_restore` — `POST /files/versions/{id}/restore` — makes that version's content current under the same `filename` and `downloadLink`, previews included, and answers `200` with the upload record. The content it replaces becomes a version with `reason: restored`. The restored version stays in the history. Restoring content identical to the current one changes nothing.

The restored copy counts against the storage allowance; over it the answer is `400`.

## Rolling back a record brings back its files

When a record version is rolled back, each file whose content changed after that version was taken gets back the content it had then. A file deleted since then comes back too, at its old address.

That is why a delete does not always free a file: deleting a file that some record version still refers to removes it from its address and from the project file library, but keeps its content as a version with `reason: deleted` until no record version needs it.

A version kept for record versions is removed, and its space freed, once the last record version holding it is trimmed by the version limit or deleted with its record. Versions no record version holds stay in the history until the file itself is deleted.

## Renaming a file

`AdminFileRenameController_rename` — `POST /files/rename?filename=<filename>` with `{"fileName": "car"}` — gives the file a new name in the same folder with the same extension, and answers `200`:

```json
{ "filename": "files/project/page/12/image/car.png",
  "downloadLink": "https://your-instance.example/files/project/page/12/image/car.png",
  "size": 3008,
  "previews": { "main": "https://your-instance.example/files/project/page/12/image/car.preview.main.png" },
  "updatedReferences": 2 }
```

- `fileName` follows the rule of a named upload: 1 to 100 Latin letters, digits, `-` and `_`, no extension. Anything else is `400`.
- A name already taken in that folder, by another file or by one of the new preview names, answers `409` and nothing changes. Renaming a file to its current name is `409` too.
- Previews, the history and the file's entry in the project file library, folder included, follow the new name. Used space does not change.

## What a rename does to links

Every record value, text and record version that refers to the old address is rewritten to the new one. `updatedReferences` counts the records that changed, not the versions.

The old address stops answering at once. A link copied outside the project — a published page, an e-mail, a bookmark — breaks, so rename before the file is shared, not after.

## Common mistakes

- **Sending the last segment as `filename`.** These calls need the full value the upload returned.
- **Replacing with a file of another type.** It is `400`; upload a new file.
- **Leaving out `template` when a file has previews.** It is `400`, and the previews would otherwise go stale.
- **Reading a kept `deleted` version as a failed delete.** A record version still needs it.
- **Renaming a file already linked from outside the project.** The old address answers `404`.

→ `mcp/docs/api/upload-file-name#which-names-are-accepted` · `mcp/docs/api/project-file-library#one-file-used-by-several-records`
