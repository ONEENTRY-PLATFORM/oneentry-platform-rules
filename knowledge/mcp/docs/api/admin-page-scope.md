# Confining an admin to part of the page tree

`pages.scope` is the admin permission that limits an account to one or more branches of the page tree. The ordinary keys decide whether an account may write pages at all; this one decides **which** pages it may write.

Read it before delegating a section of a site to someone, and when a page write answers `403` while the same account edits other pages happily.

→ `mcp/docs/api/admins-and-permissions#a-recognised-key-with-the-wrong-value-is-a-different-400` · `mcp/docs/api/pages#the-page-tree`

## The value is a list of page ids not a boolean

Almost every permission is `true` or `false`. Two are not: `admins.modules` takes a list of area identifiers, and `pages.scope` takes a list of page ids.

```json
{
  "permissions": {
    "pages.get": true,
    "pages.create": true,
    "pages.update": true,
    "pages.delete": true,
    "pages.scope": [12, 40]
  }
}
```

Those ids are the roots of the allowed branches. Each listed page and every descendant below it, to any depth, is in scope — the listed page itself included. To open a page alone, use `pages.scopeExact`: `mcp/docs/api/admin-page-scope-single-pages`. Catalogue categories follow the account's catalogue rights instead: `mcp/docs/api/admin-page-scope-and-catalogue`.

Nothing checks that the ids exist. A list naming a page that was deleted is stored happily and simply grants nothing, so read the pages back after granting.

## There is no empty list

`[]` is refused with `400`. So is `true`, a bare number, a string, and a list carrying `0`, a negative number, a fraction, a numeric string, or an id beyond the 32-bit range. The refusal names `pages.scope`, states the shape the value should have had, and stores **nothing** — not the scope, and not the valid keys sent beside it. It is a different message from the one an unrecognised key gets: read it as "this key was granted the wrong way", not as "this key does not exist".

To give an account the whole tree back, send its permissions **without the key**, or send `false` as the value. Both mean no restriction — `false` is what an editor sends when the branch list is left empty — and `true` is never accepted, because there is nothing for it to mean.

The map is written whole, so leaving the key out has to be deliberate: read the map, delete that one entry, send the rest back untouched.

→ `mcp/docs/api/admins-and-permissions#never-replace-an-admins-permission-map`

## How to tell which keys take a list

`AdminsController_getAllAvailablePermissionsKeys` returns the vocabulary as a flat list of names and says nothing about the shape each value takes. `AdminsController_getPermissionsValueTypes` fills that in. It returns only the keys whose value is not a boolean, each with the shape expected of it:

```json
{
  "admins.modules": "string[]",
  "pages.scope": "number[]"
}
```

A key absent from that response takes `true` or `false`. Call it before you build a permissions payload from the vocabulary — otherwise you send `true` for a key that wants a list, and the whole write is refused.

## Delegating a section of the site to an editor

Grant the page keys the editor needs and add `pages.scope` naming the roots of the branches they own. It goes in the same `permissions` map as everything else, when the account is created or later:

```json
{
  "login": "parks-editor",
  "email": "parks@your-instance.example",
  "permissions": {
    "pages.get": true,
    "pages.create": true,
    "pages.update": true,
    "pages.delete": true,
    "pages.scope": [12]
  }
}
```

That account edits every page under 12, answers `403` on a page in any other branch, and cannot create a root page. Two departments in one account are two ids in one list, not two accounts.

The boundary exists only while the key is in the map: an account without it is unrestricted, so a colleague who copies the permissions of an unscoped editor gets the whole tree.

Creating or updating an admin is confirm-gated, so show the map you are about to write and wait. If the create answers `405`, the instance is already holding as many admin accounts as it allows — grant the scope to an account that exists instead.

→ `mcp/docs/api/admins-and-permissions#creating-an-admin-can-answer-405`

## Which page operations the scope governs

| Operation | What has to be in scope |
|---|---|
| `AdminPagesController_create` | the `parentId` in the body |
| `AdminPagesController_update` | the page in the path, and a new `parentId` if the body moves it |
| `AdminPagesController_remove` | the page id in the path |
| `AdminPagesController_deleteMany` | every id in the body list |
| `AdminPagesController_moveMany` | every page moved, and the new parent |
| `AdminPagesController_copy` | the parent of the page, since the copy lands beside it |
| `AdminPagesController_setVisibility`, the page position operations | the page in the path |

Reads are governed too. Lists show only pages inside the branches, the root list shows the scope roots instead of the real roots, and reading a page outside the branches by id or URL answers `403`.

→ `mcp/docs/api/admin-record-scope-and-field-access#what-a-scope-changes-for-reads-and-writes`

## Creating a page needs a parent inside the scope

The check is on the parent, because that is what puts the new page inside a branch. A scoped account therefore **cannot create a root page**: a body with no `parentId`, or with `parentId: null`, answers `403`.

A `parentId` that is present but is not a positive whole number — `0`, a negative number, a non-numeric string, `true`, an id beyond the 32-bit range — answers `403` too, in a message about the unusable id rather than about root pages. Do not read that as an argument the operation would otherwise have accepted; a scoped account has no way to create a page outside its branches.

A `parentId` naming a page that does not exist answers `403` as well, not `404`. The same holds for the path id on update and delete: outside the scope and never existed are the same answer, so a `403` here is not evidence that the page is real.

## A bulk delete is refused whole

`AdminPagesController_deleteMany` checks every id before it deletes anything. One id outside the scope refuses the call and **nothing** is deleted — the ids that were in scope survive untouched.

An `ids` that is not a list, or a list carrying a value that is not a positive whole number, is refused the same way.

So a `403` from this operation never leaves a half-finished delete behind. Split the list, verify each id sits under one of your scope roots, and send it again.

## What a refusal tells you

The `403` carries `code: "SCOPE_DENIED"` and `permission: "pages.scope"`, and names the page ids that caused it in `ids` and in the message, so one call finds every offending id in the request rather than one per attempt. When the refusal is about the parent of a new page it says so instead.

A third wording appears when the id in the request cannot be used at all — not a positive whole number, or beyond the 32-bit range. It names the unusable id rather than the scope, and it is the answer on every operation in the table above, not only on create. Send a real page id and the call is judged on the scope again.

Read it as "this page is outside the branches I was given", not as "I lack the permission to edit pages". The two need different actions:

| Reading | Action |
|---|---|
| The account lacks `pages.update` | Ask for the key |
| The account has it, the page is elsewhere in the tree | Ask for the branch to be added to `pages.scope`, or work on a page inside it |

`cms_whoami` shows the map, so check whether `pages.scope` is in it before reporting a page write as impossible.

## Moving a page out of the branch is refused

A write that would put a page outside the branches is refused: an update whose `parentId` points elsewhere, a move under a parent outside the scope, and a move to the root all answer `403`. So a scoped account cannot lose a page by moving it away.

## The scope inside an environment

Admin accounts and their permission maps are shared by every environment, so the ids in `pages.scope` are ids of pages in the **main** data set. Pages in an environment are numbered on their own, and the same number there is usually a different page.

In a request that names an environment, each root stands for the environment's copy of that page: the page that arrived there by copying it from the main set. The copy and everything below it are in scope, whatever id the copy has.

- An environment page that merely shares a root's id is **out of scope** and answers `403`.
- A root that has no copy in that environment grants nothing there.
- A page created directly in the environment is in scope only when it sits under such a copy.

So to let a scoped editor work in an environment, copy their branch into it first; editing the scope list with environment ids does not help and widens the account in the main set instead.

→ `mcp/docs/api/environments#copying-content-from-one-environment-to-another`

## Common mistakes

- **Sending `[]` to lift the restriction.** It is a `400`. Omit the key or send `false`.
- **Granting it like a flag.** `true` is a `400` whatever else is in the map; the value is the list of roots.
- **Sending the ids as strings.** `["12"]` is refused; `[12]` is not.
- **Reading a `403` on a page write as a missing permission.** Check `pages.scope` first.
- **Retrying a bulk delete id by id after a `403`.** Nothing was deleted; fix the list instead.
- **Treating a `403` as proof the page exists.** A page that never existed answers the same.
- **Expecting a scoped account to read the whole tree.** It sees only its branches.

→ `mcp/docs/api/pages#update-a-page` · `mcp/docs/api/admins-and-permissions#the-local-check-and-what-it-means`
