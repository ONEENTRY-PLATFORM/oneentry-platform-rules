# Reading the data of an interface module

The admin panel reads what an interface module shows by sending the module's `scope` values to ordinary listing operations, which accept the saved conditions as they are. An agent can do the same to see exactly what a module's admin sees, or to export it.

Read this when answering "what does this module show", when exporting a module's records, or when one of these listings answers `400`.

→ `mcp/docs/api/interface-module-scopes#what-the-scope-of-each-base-holds` · `mcp/docs/api/interface-modules`

## Reading what a module shows

| Base | Operation | Body |
|---|---|---|
| catalogue | `POST /items/page/{id}` | the module's `scope.filter` |
| catalogue | `POST /items/counts-by-pages` | `{ pageIds, filter }`; answers item counts keyed by page id |
| catalogue | `POST /items/quick/search` | `{ pageIds, isNested, filter, id }` |
| pages | `POST /pages/paginated` | `{ types, filter }` with `parentId` in the query |
| pages | `POST /pages/quick/search` | `{ pageIds, isNested, types, filter, id }` |
| orders | `POST /orders-storage/orders/paginated` | `{ storageIds, filter, search, sort }` |
| orders | `POST /orders/refund-requests/paginated` | `{ storageIds, filter, search, statuses, requestFilter }` |
| payments | `POST /payments/sessions/paginated` | `{ paymentAccountIds, storageIds, filter }` |
| users | `POST /users/paginated` | `{ groupIds, authProviderIds, filter, search, isActive }` |

Paging and `langCode` stay in the query. Everything after `filter` is optional and exists only in the request: a module's saved `scope` does not hold it. A misspelt key in the body is ignored rather than refused, so check that `total` changed.

→ `mcp/docs/api/page-listing-filters#narrowing-one-level-by-type-or-condition`

## An empty filter answers 400

`filter: []` answers `400 filter must be a non-empty array of conditions or null` on the pages, orders, payments and users operations. The item operations read `[]` as no conditions. To say "no conditions" everywhere, leave the `filter` key out.

## An id that no longer exists returns nothing

On the orders, payments and users operations, a storage, account, group or provider id that no longer exists narrows to nothing rather than answering `400`. An empty result after a module was edited is worth checking against the current ids before concluding there is no data.

The payment session listing needs at least one of `paymentAccountIds` and `storageIds`; an empty body answers `400`.

## What the paginated listings return

- **Payment sessions** — the same rows and order as `GET /payments/sessions`.
- **Users** — the same rows and order as `POST /users/all`; a user in two listed groups is one row. `search` is a case-insensitive part of the login. The conditions read the user form in the request's `langCode`, so a user with no values in that language passes only `nexs`.
- **Orders** — the order list of the listed storages, newest first unless `sort` says otherwise.

## Finding orders by text or sorting them

`search` is a case-insensitive part of the order number, the customer's login or a text field of the order form, such as a name or an email. To select one customer's orders exactly, use the condition `{ userId }` instead.

`sort` is `{ "key": "createdDate", "order": "ASC" }`; `key` is `createdDate` or `totalSum`, `order` is `ASC` or `DESC`, and both are required. Orders with no total come last in either direction.

## Finding refund requests that are already decided

A refund request listing answers only `pending` requests until you ask for others. Send `statuses`, a list of `pending`, `cancelled`, `approved` and `rejected`; on `GET /orders/refund-requests` send one `status` in the query.

`filter` and `search` select by the **order** of a request. To select by the request itself, send `requestFilter`, a list of conditions that must all pass, each exactly one of:

| Condition | Selects by |
|---|---|
| `{ dateField, from, to }` | the date the request was made; `dateField` is `createdDate` |
| `{ amountFrom, amountTo }` | the amount to return |
| `{ userId }` | the customer |

Bounds follow the rules of `mcp/docs/api/interface-module-scopes#orders-scope`.

## Finding inactive users

`isActive` is `true` or `false` in the body of the user listing and its export, and in the query of `GET /users`. Without it both kinds are returned.

## Exporting the records a module shows

| Operation | Permission | Answer |
|---|---|---|
| `POST /export/orders` | `orders.export` | a zip with one file per storage |
| `POST /export/payments` | `payments.export` | a zip with one file per payment account that has matching sessions, plus `_no-payment-account` for sessions whose account was deleted |
| `POST /export/users` | `users.export` | a zip with one file per auth provider that has matching users |

Each takes the same body as its listing, `search`, `sort` and `isActive` included, and a required `format` query parameter, `csv` or `xml`; without it the call answers `400`. An export with nothing to match answers an empty zip, not an error.

## Creating a user inside a users module

Send `groupIds` to `POST /users-auth-providers/{id}/users/sign-up`. The user and the groups are saved together, on top of the auth provider's own group. An unknown group answers `400` and no user is created, so a failed call needs no clean-up.

## Common mistakes

- **Sending `filter: []` to a pages, orders, payments or users listing.** Leave the key out instead.
- **Reading an empty list as "no data" after a module changed.** Check that its ids still exist.
- **Exporting without `format`.** It answers `400`; send `csv` or `xml`.
- **Looking for an approved refund request without `statuses`.** Only `pending` ones are listed by default.
- **Putting a request date into `filter`.** There it means the date of the order; use `requestFilter`.
- **Expecting a user listing in another language to match.** Conditions read the form in the request's `langCode`.

→ `mcp/docs/api/form-submission-scope-filters#keys-that-narrow-submissions-to-a-module` · `mcp/docs/api/users-and-groups`
