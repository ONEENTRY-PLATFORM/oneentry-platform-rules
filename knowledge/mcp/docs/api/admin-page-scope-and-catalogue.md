# Catalogue categories for an admin with a page scope

Catalogue categories are pages of type `catalog_page`, so an admin account that carries `pages.scope` meets them through the page operations. `pages.scope` limits pages of the site; which categories the account opens follows its catalogue rights.

Read this before you confine an editor to part of the site and still expect them to work in the catalogue, and when a grant is refused with `403` naming `catalog.scope`.

→ `mcp/docs/api/admin-page-scope#the-value-is-a-list-of-page-ids-not-a-boolean` · `mcp/docs/api/admin-record-scope-and-field-access#which-records-an-admin-may-touch`

## Which categories a page scoped admin opens

The first row that matches the account decides.

| Catalogue rights in the permission map | Categories the account opens |
|---|---|
| `catalog.scope` with a list | those branches |
| `catalog` in `admins.modules`, no `catalog.scope` | the whole catalogue |
| neither, but the account holds interface modules based on the catalogue | the branches of those modules |
| none of these | only categories named in `pages.scope` itself |

The ordinary page keys still apply: `pages.get` to read a category, `pages.update` to change it, and so on. To keep an account out of the catalogue, do not give it the catalogue area; there is no need to list or exclude categories in `pages.scope`.

## Creating or moving a category to the top level

An account that opens the whole catalogue may create a category with `parentId: null`, copy a top-level category and move a category to the top level. An account confined to branches of the catalogue answers `403` with `SCOPE_DENIED` there: give a parent inside its branches.

Pages of any other type stay refused at the top level for every account with `pages.scope`.

## Changing a category into another page type

A top-level category cannot become a page of another type when the account reaches it only through catalogue rights. The update answers `403`, and so does a version restore that would do the same. A category inside a branch named in `pages.scope` can be changed.

A transfer between environments reports such a page as `blocked` with the reason `out_of_scope`.

## Site pages that sit under a category

A site page below an open category is open too. When `pages.scope` names such a page and the list request leaves its category out, for example `type: "common_page"`, the page is listed at the top level. Without that selection it is listed once, under its category.

## Granting catalogue access from a scoped account

An account with `pages.scope` cannot open categories to someone else that it does not open itself.

| Write | Refusal |
|---|---|
| Creating an admin, or changing an admin's permissions, so that more categories open | `403`, the message names `catalog.scope` |
| Creating or updating a catalogue interface module so that a holder in `adminIds` gains categories | `403` with `SCOPE_DENIED` |

Removing `catalog.scope` counts as opening more. Access the other account already had, and any narrowing, pass. An account that holds the whole catalogue, one without `pages.scope`, and the project owner grant as usual.

→ `mcp/docs/api/admin-page-scope#what-a-refusal-tells-you` · `mcp/docs/api/admins-and-permissions#never-replace-an-admins-permission-map`
