# Exporting content for a period to CSV

How an admin downloads the records of chosen sections, created or changed within a period, as one ZIP of CSV files, and how a flow in Integrations runs that export on a schedule and delivers it by e-mail or to another system.

Read this when someone asks for "everything changed last week" as spreadsheets, for a regular CSV feed of content, or when a content export answers `403`, `409` or `410`. For a full copy of a project, use the project export instead.

→ `mcp/docs/api/project-data-export#what-the-project-export-archive-contains` · `mcp/docs/api/workflows#build-a-schedule-no-endpoint-offers`

## Which permission a content export needs

Every content export operation needs `content.export`. Without it the call answers `403` and names the key. The key is not sensitive: an export never shows more than the admin can already read. The project owner holds it out of the box; grant it to anyone else who asks for it.

The key alone exports nothing. Each module also needs its own read keys, listed in the next section.

## Which modules a content export can include

`modules` takes one or more of these values. Each brings its files into the archive, and only if the admin holds every key in its row.

| Module | Files | Keys needed |
|---|---|---|
| `pages` | `pages.csv` | `pages.get` |
| `products` | `products.csv` | `catalog.products.get` |
| `blocks` | `blocks.csv` | `blocks.get` |
| `forms` | `forms.csv` | `forms.get` |
| `formData` | `form_data.csv` | `forms.data.read` |
| `users` | `users.csv` | `users.get`, `users.export` |
| `orders` | `orders.csv`, `order_items.csv` | `orders.storage.get`, `orders.export` |
| `payments` | `payments.csv` | `payments.sessions.get`, `payments.export` |
| `discounts` | `discounts.csv` | `discounts.get` |
| `menus` | `menus.csv`, `menu_items.csv` | `menu.get` |
| `collections` | `collections.csv`, `collection_rows.csv` | `collections.collection.get`, `collections.row.get` |

A requested module the admin cannot read is skipped silently. When none of the requested modules is readable, the request answers `403`. Read `modules` of the finished export to see what actually went into the archive.

## How to choose the period of a content export

- `dateFrom` is the inclusive start; without it there is no lower bound.
- `dateTo` is the end. A date such as `2026-11-30` covers that whole day; a date with time is inclusive to that moment. Without it there is no upper bound.
- Send a date (`YYYY-MM-DD`) or a date with at least hours and minutes. A time without an offset is read as UTC. A month, a year or a week form answers `400`.
- `dateField` is `updated` (the default) or `created`. Orders have no change date, so both values use the order date; order items and menu items follow their order and their menu. For submissions, `created` is when the form was sent.

`dateFrom` later than `dateTo` answers `400`, and nothing is queued.

## How to run a content export from start to download

The archive is built in the background, as with the project export.

1. `AdminContentExportController_request` (`POST /api/admin/export/content`) with `{ "modules": ["pages", "products"], "dateFrom": "2026-11-01", "dateTo": "2026-11-30", "dateField": "updated" }` answers `202` with `id`, `status: "waiting"`, `modules`, `dateField`, `dateFrom` and `dateTo`.
2. Poll `AdminContentExportController_get` (`GET /api/admin/export/content/{id}`) until `status` is `completed` or `failed`. The status values, `files` with row counts and `expiresAt` read as in the project export.
3. `AdminContentExportController_download` (`GET /api/admin/export/content/{id}/download`) returns the ZIP.

`AdminContentExportController_list` (`GET /api/admin/export/content`) lists the calling admin's content exports, newest first. The admin panel socket may also send a `contentExport` event; polling is the reliable signal.

There is no hourly limit, but an admin runs one content export at a time.

## Why a content export answers 403 or 409 or 410

| Status | When | What to do |
|---|---|---|
| `400` on request | an unknown module, an empty `modules`, or a period that is reversed or not a day or a date with time | fix the body |
| `403` on request | no `content.export`, or no readable module among those requested | ask for the key the body names, or for a module's read keys |
| `409` on request | the same admin's previous content export is still waiting or running | poll that one, then start the next |
| `409` on download | not ready yet | keep polling |
| `410` on download | older than 24 hours, the archive is deleted | start a new export |
| `404` | another admin's export, or one that does not exist | only the admin who requested it can read it |

## What records a content export leaves out

- Records outside the admin's record scopes: the archive holds the same records the section's own lists show to that admin. An empty scope gives an empty file.
- Fields hidden by field rules. Masked fields stay masked in the file, also for an admin allowed to view masked values in full.
- Everything the project export never carries: sensitive and password fields, secrets, payment links.
- In `users.csv`, the notification e-mail and phone stay empty when the sign-up form marks them as sensitive, as in the users export.

Rights are read again when the archive is built, so a grant withdrawn meanwhile narrows the archive. The archive format, `ref` links, language columns and `files/` are those of the project export, without the languages and settings files.

## Export content on a schedule from Integrations

A flow in Integrations can run a content export with the `content-export` node, typically after an interval node and before a `notification` or `http request` node. Its settings:

- `modules` — the values above.
- `period` — `day`, `week`, `month` (24 hours, 7 days, 30 days before the run) or `sinceLastRun`.
- `dateField` — `created` or `updated`.
- `emptyExport` — `send`, or `skip` to stop the flow when the export has no rows.
- `linkBaseUrl` — the address of the admin panel, used to build the download link.

The node runs with the rights of the admin who saved it, and every rule above applies. Saving a flow that makes you the owner of a `content-export` node answers `403` naming `content.export` when you lack it. If the owner loses the key later, the run fails with `403`.

The node outputs the ZIP in `payload`, with `filename` and `headers` ready for an `http request` node, and a `contentExport` summary: `id`, `modules`, `files`, `total`, `dateFrom`, `dateTo`, `dateField`, `expiresAt`, `downloadPath`, `downloadUrl`.

## Why sinceLastRun sends the same period again

`sinceLastRun` starts where the last confirmed delivery ended; the first run covers 24 hours. A delivery is confirmed only when the output of the `notification` or `http request` node is wired back into the `content-export` node: a `2xx` answer, or an e-mail sent to every recipient. A refused or partial delivery, or a restart before confirmation, leaves the window where it was, so the next run exports that period again. Without the wire back the window never moves.

A test run that returns the output to you delivers nothing and does not move the window. An `http request` node passes a non-`2xx` answer on as output: route on `statusCode` if the flow must react to it.

## Who can open the download link from an e-mail

The e-mail carries no attachment. `downloadUrl` opens a page of the admin panel, which asks the reader to sign in and then downloads the archive.

- `AdminContentExportController_link` (`POST /api/admin/export/content/{id}/link`, `content.export`, own completed export) answers `201` `{ "path", "expiresAt" }`. The link lives as long as the archive, 24 hours.
- `ContentExportLinkController_download` (`GET /api/admin/export/content-links/{token}`) returns the ZIP only to the signed-in admin who ran the export and still holds `content.export`: `401` without sign-in, `403` without the key, `404` for another admin or a wrong or expired link, `410` once the archive is deleted.

Other recipients of the e-mail cannot download the archive. Give them their own export, or deliver the ZIP to a system through an `http request` node.

## Common mistakes

- **Expecting a module without its read keys.** It is skipped; check `modules` of the finished export.
- **Starting a second export while one runs.** That is `409`; poll the first.
- **Sending a month as `dateTo`.** Send a day; it covers the whole day.
- **Forwarding the e-mail link to someone else.** Only its owner can download.

→ `mcp/docs/api/admin-permission-catalog#which-permissions-count-as-sensitive` · `mcp/docs/api/workflow-nodes#configure-the-interval-node`
