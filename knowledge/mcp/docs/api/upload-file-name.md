# Choosing the stored name of an uploaded file

An admin upload can name the file it stores, so its address is readable and predictable instead of a generated identifier.

Read this before building links that depend on a file's address, and before reading a `409` on an upload as a server fault.

→ `mcp/docs/api/files-and-uploads#uploading` · `mcp/docs/api/files-and-uploads#no-preview-template-no-preview-and-no-error`

## How do I upload a file under a name I choose

Add the query parameter `fileName` to the admin upload, next to `type`, `entity` and `id`. The value is the name **without an extension**: the extension of the uploaded file is appended to it. With `compress=true` an image is converted first, so the stored name ends in the converted extension, such as `.webp`.

The record that comes back carries the chosen name in its stored name and its download link. Leave `fileName` out, or send it empty, and the file gets a generated name exactly as before.

`fileName` is read only on the admin upload. The public files route ignores it and always generates the name.

## Which names are accepted

A name is 1 to 100 characters of Latin letters `A–Z` and `a–z`, digits `0–9`, hyphen `-` and underscore `_`. Anything else is answered `400`, and the message names `fileName`:

- a space, a dot, a slash, a backslash, `..`, a percent sign or a non-Latin letter;
- 101 characters or more.

A name applies to a single file. Sending it with more than one file part is answered `400` and nothing is stored: upload the files one at a time.

## What happens when the name is already taken

The name must be free in the same folder, which is the folder `type`, `entity` and `id` describe. The check includes the extension, so `report.pdf` and `report.docx` can sit side by side.

When a file with the same name and extension is already there, the upload is answered `409` and **the existing file is not changed**. Nothing is stored, and the storage quota is not charged. Choose another name. To change the content of the existing file, replace it under its own address (`mcp/docs/api/file-versions#how-do-i-change-a-file-without-changing-its-address`). There is no overwrite switch on the upload.

Two uploads that race for one free name end with one `201` and one `409`; the stored file is the winner's.

If the instance cannot confirm whether the name is free, it answers `503` and stores nothing. Retry later; do not retry under the same name in a tight loop.

## How previews are named under a chosen name

Image previews follow the chosen name with the usual preview suffixes, for example `banner.png` gets `banner.preview.<preview-key>.png`. Deleting the file by its stored name removes its previews with it, the same as for a generated name.

If a preview cannot be written, the upload fails and the named file is removed again, so a retry with the same name is accepted.

## Common mistakes

- Putting the extension in `fileName`. `photo.png` is refused for its dot; send `photo`.
- Expecting the name to replace an existing file. It never overwrites: a taken name is `409`.
- Sending one name with several files. Upload them one by one, each with its own name.
- Sending `fileName` to the public files route and expecting it to be used. Only the admin upload reads it.
