# WebP previews from a preview template

How to make a preview template write its previews as WebP whatever the format of the uploaded image, what the preview addresses then look like, and what happens to previews made before the switch.

Read it before promising a human smaller thumbnails, or when a preview address ends in an unexpected `.webp`.

→ `mcp/docs/api/templates-and-previews#template-previews` · `mcp/docs/api/files-and-uploads#what-the-two-preview-keys-in-a-record-hold`

## Turn on WebP previews for a template

A preview template carries a boolean `isWebp`. It is `false` unless you set it, and every read of the template returns it.

```json
{ "identifier": "cards", "title": "Cards", "isWebp": true,
  "proportions": { "main": { "default": true,
    "horizontal": { "width": 400, "height": 300 },
    "vertical": { "width": 300, "height": 400 },
    "square": { "side": 300 } } } }
```

Send it on create or on `PUT /template-previews/{id}`. Anything other than `true` or `false` answers `400` and nothing is stored.

With `isWebp: true`, every preview the template makes is encoded as WebP, whether the source is PNG, JPEG or WebP. The uploaded image itself is not converted; that is the separate `compress` option of the upload.

## What a WebP preview address looks like

The preview keeps the source file's extension and gains `.webp`: an image `photo.png` gets `photo.preview.main.png.webp` for the marker `main`. A WebP source keeps the plain form, `photo.preview.main.webp`. The preview is served as `image/webp`.

Take preview addresses from `previewLink` in the file's record, never by building them from the file name: with this flag the name depends on the template, not on the file.

## Previews made before the switch

Turning the flag on or off changes the format of previews cut from then on. Before telling a human that every thumbnail is now WebP, regenerate the template's previews and read an image record back: its `previewLink` addresses should end in `.webp`.

→ `mcp/docs/api/templates-and-previews#regenerate-previews-for-files-already-uploaded`
