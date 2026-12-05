# Bulk image cleanup

Bulk image cleanup empties the image values of many products, pages or blocks in one call and deletes the files behind them. It runs in the background: you preview it, start it with the same body, then poll the job until it finishes.

Read it before removing images across a section, before deleting files nobody refers to any more, and whenever a cleanup call answers `403`.

→ `mcp/docs/api/files-and-uploads#delete-a-file` · `mcp/docs/api/admin-permission-catalog#which-permissions-count-as-sensitive`

## Which permissions a cleanup needs

Every cleanup call needs `files.cleanup`. It is a sensitive key: a map of "every permission" leaves it out, and an administrator who holds every other key may still lack it. Grant it only when a person asked for exactly this key.

The preview and the start also need the update key of the section being cleaned, for products `catalog.products.update`. Without it the answer is `403` with `code: PERMISSION_DENIED` and that key in `permission`.

`files.cleanup` is checked before the body is read, so an account without it gets the same `403` whatever it sends.

## Preview first then start with the same body

The three calls go in this order:

| Step | Operation | Answer |
|---|---|---|
| 1 | `AdminFilesCleanupController_preview` — `POST /files/cleanup/preview` | `200` with the counts; nothing changes |
| 2 | `AdminFilesCleanupController_start` — `POST /files/cleanup` | `201` with `{"jobId": "…"}` |
| 3 | `AdminFilesCleanupController_status` — `GET /files/cleanup/{jobId}` | `200` with the job state |

```json
POST /files/cleanup/preview
{ "scenario": "records", "section": "products", "ids": [101] }

{ "records": 1, "files": 1, "bytes": 67, "kept": 1 }
```

`records` is how many records lose image values, `files` how many files will be deleted, `bytes` their total size, `kept` how many files stay because something else still uses them. Show the preview to the person and send the start with the identical body. A different body cleans something you did not preview.

## The four cleanup scenarios

Every body carries `scenario` and `section`. `section` is `products`, `pages` or `blocks`.

| `scenario` | What it cleans | Extra fields |
|---|---|---|
| `section` | every image value of every record in the section | none |
| `records` | the image values of chosen records | exactly one of `ids` or `pageId` |
| `attribute` | the values of one image attribute in every attribute set of the section | `attributeMarker` |
| `orphans` | files in the section's folders that no record refers to; values are not touched | `ids` to look only in those records' folders |

An `orphans` cleanup skips every file uploaded within the last 24 hours, referenced or not. Run it again a day later to remove such a file.

## A file another record still uses is kept

A cleanup empties the values of the records it covers, but deletes a file only when nothing else refers to it. A file shared with a record outside the cleanup stays in storage, the other record keeps showing it, and it is counted in `kept`, not in `files`.

## Polling the cleanup job

```json
GET /files/cleanup/23

{ "jobId": "23", "state": "completed", "progress": 100,
  "result": { "records": 1, "files": 1, "bytes": 67, "kept": 1, "failed": 0 },
  "failedReason": null }
```

Poll until `state` is `completed` or `failed`. `result.failed` counts files that could not be deleted. A `failed` job explains itself in `failedReason`; preview again before repeating the run. An unknown `jobId` answers `404`.

## Refused with 400 or 403

| Answer | Trigger | Fix |
|---|---|---|
| `400` | `scenario` or `section` outside the listed values | use one of them |
| `400` | `records` with both `ids` and `pageId`, or with neither | send exactly one |
| `400` | `attribute` without `attributeMarker`, or naming an attribute that is not an image | name an image attribute of that section |
| `403` `PERMISSION_DENIED` | `files.cleanup` or the section's update key missing | ask for the key in `permission` |
| `403` `SCOPE_DENIED` | an id in `ids` the account may not touch, including one that does not exist; `ids` lists them | drop those ids |
| `403` `FIELD_DENIED` | a value it would empty is read-only or hidden for the account; `fields` names it | ask for the field rule to be lifted, or leave that attribute out |

→ `mcp/docs/api/admin-record-scope-and-field-access#making-a-field-or-attribute-read-only`

## Common mistakes

- **Starting without a preview.** The preview is the only look at the counts before files are gone.
- **Changing the body between preview and start.** The start cleans what its own body says.
- **Expecting `orphans` to remove a file uploaded today.** It skips the last 24 hours.
- **Reading `kept` as a failure.** Those files are still in use elsewhere and were kept on purpose.
- **Granting `files.cleanup` as part of a full permission map.** It is sensitive and given only on request.

→ `mcp/docs/api/admin-permission-catalog#a-403-names-the-missing-permission` · `mcp/docs/api/files-and-uploads#delete-a-file`
