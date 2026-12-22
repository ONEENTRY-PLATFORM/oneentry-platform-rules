# Page marker addresses in the Content API

A page's marker is its `pageUrl`. Every other entity is read by `marker`, so the Content API also accepts that word for pages: three addresses take a marker, and each page in the answer carries a `marker` field. Read this when a site reads pages by marker, or when a marker address answers `405` on another API.

→ `mcp/docs/api/pages` · `mcp/docs/api/content-api-permission-rules`

## Which addresses read a page by marker

| By marker | The same read by page URL |
|---|---|
| `GET /api/content/pages/marker/{marker}` | `GET /api/content/pages/url/{url}` |
| `GET /api/content/pages/marker/{marker}/children` | `GET /api/content/pages/{url}/children` |
| `GET /api/content/pages/marker/{marker}/blocks` | `GET /api/content/pages/{url}/blocks` |

Both columns give the same answer, including the `404` for a page that does not exist or has no translation in the requested language. The page URL addresses keep working, so an existing site needs no change.

`/pages/marker/children` and `/pages/marker/blocks`, with nothing between the two words, read the children and the blocks of a page whose marker is literally `marker`.

## What the marker field on a page holds

In a Content API pages response every returned page carries `marker` next to `pageUrl`, always with the same value. It is read-only: to change it, update `pageUrl` through the Admin API.

```json
{ "pageUrl": "summer_sale", "marker": "summer_sale" }
```

## Why a marker address answers 405

The marker addresses exist on the Content API only. The Admin API and the Developer API answer `405` to them and return `pageUrl` without `marker`. In Admin API reads and writes, use `pageUrl`.

## Which permission governs a marker address

The rule set on the matching page URL address governs both. Grant or restrict that one and the marker address follows. There is no separate record for a marker address, and the list of addresses you can pick a permission for leaves it out.

→ `mcp/docs/api/content-api-permission-rules`
