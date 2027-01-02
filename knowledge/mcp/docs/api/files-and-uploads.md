# Files and uploads

Uploading a file, referencing it from an attribute, and dealing with the fact that this server strips binary-looking values out of responses.

The shape of a file attribute's value depends on how many files it holds, which is the detail that breaks code written against a single example.

→ `mcp/docs/api/attribute-types` · `mcp/docs/server/response-shaping`

## Uploading goes through two tools of its own

`cms_api_call` sends every request body as **JSON**, and the upload operation wants `multipart/form-data` — so it has two tools instead: `cms_upload_file` for a file on the machine running the server, `cms_import_file_from_url` for one the server fetches. `cms_api_describe` still marks the operation as not callable through `cms_api_call`, and points at them.

Both are writes: `--allow=write`, audited, `dryRun` supported, and both refuse a source outside the bounds the operator set. Uploading outside MCP is what gives up the confirm gate, the permission check and the audit line, so prefer the tools.

→ `mcp/docs/server/cms-upload-file`

## Uploading

```text
cms_api_search { "query": "files" }
```

The binary goes in the multipart body; **everything else is a query parameter** — `type`, `entity`, `id`, `compress`, `edit` and `template`. The field name of the binary part is not enforced by the instance, so `file` and `files` both work.

An upload returns a record describing the stored file: its identity, its name, a download link and — only under the conditions in the next section — a preview link. Keep the **whole record**; that is what an attribute value references and what a site renders.

Uploads consume instance storage quota, so an upload made by mistake is not free. Do not re-upload a file to "make sure it worked"; read the record back instead.

## A visitor uploads through the public files route

A storefront does not need an admin session to attach a file. There is a public files route, reached with the site's app token, and it returns the same record the admin one does — a list, one entry per file part sent.

`type`, `entity` and `id` are **folder names and nothing else**. No entity is checked to exist: a well-formed address naming a record that was never created is accepted and simply produces a path nobody will look under. They are for tidiness, not for binding a file to anything.

The *shape* of the three is checked, though. On the public upload each of `type` and `entity` must be a single name of Latin letters, digits, `_` and `-`, and `id` must be a positive whole number written in digits:

- `0`, a negative number, a fraction, a leading zero, a non-numeric string and a number above `2147483647` are each answered `400` for `id`;
- a separator, a dot, a space, a non-Latin letter or a percent sign in `type` or `entity` is answered `400` as well — so percent-encoding a separator does not get it through either;
- the response names which parameter is at fault, and nothing is stored.

The admin upload applies the same rule to `type` and `entity`. Its `id` is a folder name too, of the same characters, but need not be a number: a name such as `attribute-settings` is accepted, and a separator, dot, space or percent sign is `400`.

The public download applies the public rule to `id`. The public delete and the admin download and delete apply a looser one: each value must still be a single segment, so a `/`, a `\`, or a bare `..` or `.` is `400`, but anything else passes, which keeps files stored under older, looser names removable.

Two things follow. An admin `id` that is not a whole number is refused on the public upload, so do not carry folder values from an admin script into a storefront without checking them; and a download answering `400` rather than `404` is telling you the parameters are malformed, not that the file is missing. Plain Latin names and whole-number ids are accepted everywhere — send the values you mean, and there is nothing to be gained by assembling a path inside them.

Two consequences worth saying out loud when advising on this:

- Anyone holding the site's public token can store a file on the instance, because the permission that governs the route is granted to the guest group by default. Storage quota is the exposed resource.
- The catalog this server searches is the Admin API only, so `cms_api_search` will never return this route. That is not evidence it does not exist.

→ `mcp/docs/server/api-catalog#paths-outside-the-admin-api-are-dropped`

## Admin uploads and deletes need file permissions

Two keys govern the admin file routes: `files.create` for the upload, `files.delete` for the delete. An admin holding neither still authenticates, still reads, and still downloads — only the two writes are refused, with `403 Forbidden resource`, and nothing is stored or removed. With no token at all the answer is `401` instead.

The editor route is gated action by action rather than as a whole: creating a folder needs `files.create`, removing a file or a folder needs `files.delete`, and its remaining actions are not gated. That operation declares no permission in the catalog, so the local pre-check has nothing to compare and cannot stop the call — the refusal arrives from the instance after the request went out.

Both keys are recent, so an admin provisioned before they existed does not hold them and an upload that worked for months begins answering `403`. Read the admin's map before concluding anything about the file: the account did not lose a right, the route gained a requirement.

The public files route is unaffected. It is governed by the user group's own file permission, and a `403` there is never fixed by granting an admin key.

→ `mcp/docs/api/admins-and-permissions#a-key-can-exist-without-any-admin-holding-it`

## Which files an upload refuses

Newer instances refuse two kinds of file with `400`, on the admin route, the public route and the project file library alike, and store nothing:

- **an empty file** of 0 bytes, always;
- **an executable**, judged by its extension in any letter case: `exe`, `msi`, `bat`, `cmd`, `ps1`, `vbs`, `sh`, `jar`, `apk`, `dmg`, `deb`, `rpm` and the like. The one exception is an extension that some attribute on the instance lists in its `checkingFilesValidator.extensions`.

Do not rename an executable to get it through, and do not add the extension to an attribute on your own: that opens it for every upload on the instance, the public one included. Ask the human.

There is no other allowlist. Any other part is stored whatever its name says it is — a document, a page, a vector image, a script with the extension `js`, a name carrying no extension at all. Older instances store executables and empty files too. A stored file is served back under a content type read off that name. Only content a browser shows without a document context opens in place: raster images (PNG, JPEG, GIF, WebP, AVIF, BMP, ICO, TIFF, HEIC/HEIF), audio, video, PDF and plain text. Every other type — HTML, SVG, any XML-based format such as RSS, Atom or MathML, JSON, archives, office documents — is served as a download (`Content-Disposition: attachment`): opening its `downloadLink` saves the file instead of displaying it, while an SVG placed in an `<img>` tag or a CSS background still displays as an image. Image previews keep the type of their source image and open in place, unless their preview template writes WebP (`mcp/docs/api/webp-previews`).

Three more limits apply on the way in:

- the maximum upload size configured on the instance, applied per file. Over it the answer is `400` and the message names the setting;
- the instance's storage allowance. Over it the answer is `400` as well, and nothing is kept;
- the permission that governs the route — `files.create` on the admin one.

What a particular field accepts is decided on the attribute instead. A file attribute carries validators holding the extensions and the size bounds a person picking a file is held to — those are stored for the editing panel and are not applied to a submitted value, so a file sent through the API is never measured against them, apart from the executable exception above. Read them as the project's own rule and check the file yourself before sending it.

→ `mcp/docs/api/attribute-sets#the-validator-name-comes-from-a-fixed-list`

## No preview template no preview and no error

`template` names a `/template-previews` record — either its numeric **id** or its string **identifier**. It is not a flag, and `template=1` is not an incantation: it means "preview template number one", which on a fresh instance does not exist.

A fresh instance has **no template-previews records at all**. Upload an image without a valid template id and the file is stored correctly, `previewLink` is simply absent, and nothing reports a problem. Thirty images later that is thirty images a site cannot render as thumbnails.

So, once per instance, before the first image:

1. `GET /template-previews`. If it is empty, create one — title, identifier, and the proportions you want generated.
2. Note its `id` or its `identifier` from the response. `template` accepts either form; naming a template that does not exist answers `400`, and no other parameter name is read.
3. Upload with `template=<that id or identifier>`.
4. Read the returned record and confirm `previewLink` is present. If it is not, the template id is wrong — do not vary `type` and `entity` hoping for a different outcome, they have nothing to do with it.

Previews are generated for `png`, `jpg`, `jpeg` and `webp` images, matched on the file extension in any letter case. Any other file — another image format such as `gif` or `avif`, or a document such as a PDF — is stored and answered `201` with no `previewLink` and no error, so check for `previewLink` in the response, not the status.

A preview is not only a thumbnail — the inline placeholder a site shows while the full image loads comes from it too, so an image without one cannot be rendered progressively. Settle the template id before the first upload, not after the last.

A file headed for a form submission is the exception: leave `template` out and the previews are filled in when the submission is created.

→ `mcp/docs/api/templates-and-previews#previews-for-images-sent-through-a-site-form` · `mcp/docs/api/baseline-data`

## What the two preview keys in a record hold

`previewLink` is not a single link. It is keyed by the **proportion markers** of the preview template the upload named, and each value is a pair: the inline placeholder as a `data:` URI first, the preview's own address second.

```json
{ "previewLink": { "main": [ "data:image/webp;base64,UklGRs4A",
                             "https://your-instance.example/photo.preview.main.png" ] },
  "defaultPreview": "main" }
```

`defaultPreview` names **which marker to use** by default. It is a key of `previewLink`, not an address — in an `<img src>` it renders nothing.

Both keys are absent when the upload named no valid `template`, so read them defensively.

## Referencing a file from an attribute

A `file` or `image` attribute holds references to uploaded files. Write the reference in the shape the attribute already uses — read an existing entity with a populated file attribute and copy it.

Like every attribute value, it lives two levels deep, under a locale key and then the attribute key. A file that is the same in every language still goes under each active locale.

→ `mcp/docs/api/attribute-sets#two-levels-always`

## A file belongs to the record it was uploaded under

The `type`, `entity` and `id` an upload takes decide where the file is kept, and `id` ties it to a record. Deleting that record removes the files uploaded under it, except one another record still refers to, which stays at its address.

A file uploaded under a different record is left alone when a record referencing it is deleted, even once nothing references it; only a delete removes it.

Form submissions are the exception, because a visitor's file is not tied to a record by its address. Deleting a submission removes the files a visitor uploaded for it once nothing else refers to them.

→ `mcp/docs/api/form-submissions#deleting-a-submission-deletes-its-files`

→ `mcp/docs/api/project-file-library#one-file-used-by-several-records`

## The public read answers a file value as a list

On the way in, a `file` or `image` value with one file is accepted **either way** — as the bare record or as a list holding it. Two or more files, and every `groupOfImages` value, are a list.

The two reads then disagree about the shape:

- **The public read always answers a list**, whatever was written. One file written as a bare record comes back as a list of one, and an emptied value — `""`, `null`, `[]` or `{}` — comes back as `[]`.
- **The admin read answers in the form you sent.** A bare record stays a bare record there, and `""` stays `""`.

Write the list. It is the form both reads agree on, it survives a second file being added, and it makes read-modify-write leave the value's shape alone.

Code reading the admin API still meets both forms, because a value may have been written either way:

```text
value is a list   → take the first element
value is an object → use it directly
```

A storefront reading the Content API can rely on the list and treat `[]` as no file.

## A file record has nowhere to keep alt text

The record an upload returns carries the file's identity, its name, its links, its size and its content type — and no `alt`, no `title`. There is nowhere in it to put the text a screen reader announces, and no image passes an accessibility review without one.

There is somewhere to put it one level up. When you write the file into an image or file attribute, the slot object keeps the keys you add to it: send `alt` and `title` alongside the upload's own fields and both come back from the public read of that attribute. Use exactly those two names — an agreed pair is what makes alt text readable across projects.

Those two names are also the pair the admin panel uses, on the same slot object — so text you set through the API is what a human sees and edits, and what a human types is what your next read returns. Where the wording needs reviewing or translating on its own schedule, a sibling attribute beside the image is still the better shape.

## Attaching a file to a form submission

A form's file field takes the **upload record itself**. Send the object the upload returned, inside a list, as the field's value: its content type, its keyed `previewLink` and its marker `defaultPreview` are all accepted as they arrived, so there is nothing to repack.

```json
{ "formData": { "en_US": [ { "marker": "photo", "type": "image",
                             "value": [ { "filename": "files/form/photo.png",
                                          "downloadLink": "https://your-instance.example/photo.png",
                                          "size": 3008 } ] } ] } }
```

`filename`, `downloadLink` and `size` are the trio a value must carry; leave one out and the answer is `400` naming the missing key. `image` and `file` take one entry, `groupOfImages` several.

A visitor uploads through the public files route with the site's app token and gets the same record, so a storefront attaches a photo to a review with no admin session.

If the field's attribute has a preview template assigned, the stored value comes back carrying `previewLink` and `defaultPreview` even though the upload answer had neither.

→ `mcp/docs/api/forms-and-form-data#fields-are-attributes`

## Deleting many files at once

The delete below removes one file per call; the project file library removes up to 100. Re-uploading a gallery leaves the previous files in storage, consuming quota, and finding them afterwards means matching by name.

So on a large run, settle the preview template and the file naming before the first upload rather than re-uploading to fix them.

→ `mcp/docs/api/project-file-library#a-used-file-is-not-deleted-without-force` · `mcp/docs/api/bulk-content-migration#uploading-many-files`

## Binary values are stripped from responses

This server replaces any long encoded-binary-looking string with a marker:

```json
{ "fileContent": "[stripped 184320 chars]" }
```

The rest of the response is intact — the id, the name and the download link all survive. Only the bytes are removed, so one embedded file cannot consume the whole response budget.

If you genuinely need the bytes, fetch them from the download link outside this server.

## Delete a file

Deleting removes the stored file, not the references to it. Attributes pointing at it are left with a reference that resolves to nothing, and the entity renders with a missing image rather than an error.

It answers `200` but keeps the file while another record refers to it, or when it was uploaded into the project file library. On the admin route a file a record version still needs leaves its address but is kept as a version (`mcp/docs/api/file-versions#rolling-back-a-record-brings-back-its-files`).

Find the references first. If you cannot establish what uses a file, say so before confirming the delete.

Nothing about the file limits the delete. Its type, its age and who put it there do not matter: a file a visitor stored through the public route is removed by the same call as one an administrator uploaded. The limit is the permission on the route — `files.delete` on the admin one; the public one grants storing and not removing by default, so removing is an administrator's call unless a group is given that permission too.

A `404` here is therefore about the file rather than about the shape of the name. Check `type`, `entity` and `id` against the values the upload used before concluding the file is already gone, and do not re-send the name trimmed in the hope of a different answer.

The delete call takes `type`, `entity` and `id` as its own parameters — the same folder values the upload used — and the file's name separately. That name is accepted in either form: the full path a stored record carries, or the last segment of that path on its own. Both address the same file, so handing back the name an upload returned removes it. The last segment alone is the form to prefer when you are unsure what an instance accepts. A name matching nothing stored under those folders answers `404`, and that `404` means the name, not the state of the file.

An image uploaded with a preview template is deleted together with its previews. Send the image's own name only: the files behind its `previewLink` addresses are removed by the same call, and their storage is returned to the quota with the image's. Deleting a preview address afterwards answers `404` — the preview is already gone, not misnamed.

## Development mode differences

An instance can be configured to keep uploads locally rather than in its usual storage. Where that is on, links and behaviour differ from production.

Do not assume a link you obtained on one instance works on another, and do not carry file references between instances — upload again on the target.

## Common mistakes

- **Reading `template` as a boolean.** It is a record id, and there are no records on a fresh instance.
- **Trying `type` × `entity` combinations when previews are missing.** The cause is the template, not those.
- **Storing only the download link in the attribute.** Put the whole record there.
- **Assuming the singular value shape.** It changes with the count.
- **Re-uploading to check the first upload worked.** Read the record; uploads cost quota.
- **Treating a stripped value as data loss.** The metadata is all there.
- **Expecting the instance to refuse a file the attribute does not allow.** It refuses only empty and executable files; the attribute's validators are the project's rule.
- **Changing folder values or the field name when an upload answers `503`.** The instance's storage is unavailable for a while; nothing was stored and no quota was used. Retry the same call after a pause, and report it to the instance operator if it persists.
- **Reading a `403` on upload or delete as a problem with the file.** The admin routes need `files.create` and `files.delete`.
- **Assembling a path inside `type`, `id` or `entity`.** Each is a single folder name; on either upload any character outside Latin letters, digits, `_` and `-` is a `400`, an encoded separator included.
- **Sending a decorative `id` on a public upload.** `0`, `-1`, `1.5` and `abc` are each a `400` there; it takes a positive whole number.
- **Deleting a file without finding its references.** Silent missing images.
- **Copying a file reference between instances.** Upload again instead.
- **Expecting an `alt` field on the upload record.** Put `alt` and `title` on the attribute slot instead.
- **Reading `defaultPreview` as an address.** It names a key of `previewLink`.
- **Repacking an upload record for a form submission.** It is taken as it is.
- **Re-uploading a gallery to fix a naming decision.** The old files stay.

→ `mcp/docs/api/verification-recipes`
