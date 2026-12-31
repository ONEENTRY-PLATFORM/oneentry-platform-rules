# Giving an admin a page without its subpages

`pages.scopeExact` is an admin permission that opens single pages. `pages.scope` opens a page together with everything below it; `pages.scopeExact` opens only the page itself.

Read this to delegate a landing page whose subpages belong to someone else, and when an account can edit a page but gets `403` on moving it, deleting it or adding a page below it.

→ `mcp/docs/api/admin-page-scope#the-value-is-a-list-of-page-ids-not-a-boolean` · `mcp/docs/api/admins-and-permissions#never-replace-an-admins-permission-map`

## Granting a page on its own

The value has the same shape as `pages.scope`: a non-empty list of whole positive page ids, or `false` for not set. `[]` and `true` answer `400`.

```json
{
  "permissions": {
    "pages.get": true,
    "pages.update": true,
    "pages.scope": [40],
    "pages.scopeExact": [12]
  }
}
```

This account works with page 40 and everything below it, and with page 12 alone.

- Either key is enough to limit the account. With `pages.scopeExact: [12]` and no `pages.scope`, page 12 is the only page of the site it opens.
- A page named in both keys opens with its subpages.
- Existing `pages.scope` values keep their meaning.

`AdminsController_getPermissionsValueTypes` lists the key as `number[]`.

## How the page looks in lists

The page is shown as a leaf: `childrenCount` is `0` even when it has subpages. Read that as "nothing here for this account", not as "the page has no subpages".

If the account also holds a page somewhere below it, that page is listed at the top level.

## What the account may do with the page

| Action | Answer |
|---|---|
| Read, update, show or hide, reorder the page | allowed, with the ordinary page keys |
| The same on one of its subpages | `403` |
| Create, copy or move a page under it | `403` |
| Move or delete it while it has subpages the account cannot open | `403`, whatever the delete flag |
| Turn it into a catalogue category while it has such subpages | `403` |
| Move it under a page inside `pages.scope`, or delete it, when it has no such subpages | allowed |

Every refusal carries `code: "SCOPE_DENIED"`. To move or delete a page that has subpages, use an account that holds the branch in `pages.scope`.

A transfer between environments follows the same rules and reports a refused page as `blocked` with the reason `out_of_scope`.

## Passing the right on to another account

An account limited by either key grants only what it has. A page it holds alone can be granted in `pages.scopeExact`, never in `pages.scope`. A branch root it holds can be granted either way. Leaving both keys out of the other account's map would lift the limit, so it answers `403`.

→ `mcp/docs/api/admin-page-scope#what-a-refusal-tells-you` · `mcp/docs/api/admin-page-scope-and-catalogue#granting-catalogue-access-from-a-scoped-account`
