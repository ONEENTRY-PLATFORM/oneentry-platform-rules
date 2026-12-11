# Admins and admin permissions

An admin is an account that operates the admin panel and the Admin API. Its permissions are a map of dotted keys, and this server checks them locally before sending a request.

Admin mutations are permanently confirm-gated, so nothing in this area happens without a human agreeing to it in the conversation.

→ `mcp/docs/server/allow-levels#the-local-permission-pre-check` · `mcp/docs/api/users-and-groups`

## Permissions are dotted keys

Keys look like `menu.update`, `orders.get`, `settings.attributes.create`. The vocabulary is fixed by the platform: a key outside it cannot be held by anyone.

Each operation declares the key it requires. `cms_api_describe` shows it as `permission`, and `cms_whoami` shows what the current admin holds.

## An unrecognised permission key is refused with 400

A write that carries a key outside the vocabulary is refused with `400`, and **nothing** is stored — not the unrecognised key, and not the valid keys sent beside it. It applies to every write carrying a `permissions` map — creating an admin, updating one.

The response names every offending key in one go, so one call finds every mistake in the payload.

Take the vocabulary from `AdminsController_getAllAvailablePermissionsKeys` and send only keys it returns. A key that reads like the neighbour of a real one is not thereby real: `pages.get` exists, `pages.read` does not.

It matters most when you edit a map you just read: change the value you meant to change and send the rest back untouched.

## A recognised key with the wrong value is a different 400

The two refusals are told apart by their wording, not their status. One says the key is outside the vocabulary; the other says the key is real and the value is not the shape it takes, and names that shape. An unknown key is a name to fix; an invalid value is a value to fix on a grant that does exist. Either way nothing is stored, the valid keys sent beside the offending one included.

Most keys take `true` or `false`. A few do not: `admins.modules` takes a list of area identifiers, every `*.scope` key a non-empty list of record ids or `false` for no restriction, and `fields.access` an object of field rules.

`AdminsController_getPermissionsValueTypes` names those keys and the shape each expects. Call it before building a map out of the vocabulary — the key list alone does not say which keys are not flags.

The shapes are published, not enforced alike. A scope key or `fields.access` is refused when the value is the wrong shape; `admins.modules` stores whatever it is sent, `true` included. Read the map back after writing it.

→ `mcp/docs/api/admin-page-scope#the-value-is-a-list-of-page-ids-not-a-boolean` · `mcp/docs/api/admin-record-scope-and-field-access#which-records-an-admin-may-touch`

## Creating an admin can answer 405

An instance allows only so many admin accounts. Once it holds that many, `AdminsController_create` answers `405` and creates nothing. The check runs before the permissions map is read, so the status says nothing about the body: rewriting it, dropping keys or retrying answer the same.

Free a seat by deleting an account nobody uses, or tell the human the instance needs a larger allowance. Until then, delegate by editing an account that already exists.

## The local check and what it means

Before sending, this server compares the operation's required key against the admin's map. If it is missing, the call is refused locally:

```text
Admin #12 lacks the "menu.delete" permission required by AdminMenusController_remove.
No request was sent — ask for the grant instead of retrying.
```

Your operation was never sent, so nothing changed. The refusal is final: retrying, changing the body, or reaching for a neighbouring operation with the same requirement all fail identically.

Two things it does not tell you. If the server could not read the admin's permissions, the list is empty, the check is **skipped**, and refusals arrive as `403` from the instance instead — an empty `permissions` in `cms_whoami` means "unknown", not "none". And it knows a requirement for only some operations: where it knows none the call goes out, so a call that passed can still answer `403`.

Treat a call that was not refused locally as unverified, not as permitted.

→ `mcp/docs/server/allow-levels#the-local-permission-pre-check`

## Asking for a grant

Report it in one message: the exact key, the operation, and what you intended to do.

Then stop. Granting is their action.

A grant made while your session is open is not picked up until the session reconnects — the permission list is read once.

## Reading admin data needs a permission too

Reads are gated the same way writes are. An account that holds no keys reads nothing, and a missing key answers `403 Forbidden resource` on the read itself.

| What you are reading | Key |
|---|---|
| Pages | `pages.get` |
| Admin accounts | `admins.get` |
| Menus | `menu.get` |
| Users | `users.get` |
| The mail log of an event (`GET /events/{id}/email-logs`) | `users.get` |
| Journal entries and session traffic | `journal.get` |
| Attribute sets: the listing, one set and the attributes inside it | `settings.attributesSets.get` |
| Form submissions and their counts | `forms.data.read` |
| Modules with their settings, and custom module container state and logs | `settings.modules.get` |
| Templates and template previews | `settings.templates.get` |
| The error-code to page map (`GET /page-errors`) | `pages.get` |
| Usage counters and plan limits (`GET /immutable-settings`, `/immutable-settings/records-usage`) | `settings.general.get` |
| Order storages, their orders, order statuses and refund requests | `orders.storage.get` |
| Payment sessions, payment stages of an order and refunds | `payments.sessions.get` |
| Payment accounts | `payments.accounts.get` |
| Discounts, discount settings, coupons and bonus balances | `discounts.get` |
| Forms | `forms.get` |
| Events and their sender settings | `events.get` |
| Blocks | `blocks.get` |
| Products, hidden ones included, and related-product templates | `catalog.products.get` |
| Filters | `filter.get` |
| Subscription plans (a user's own subscriptions need `users.get`) | `subscriptions.get` |
| Collections / the rows inside them | `collections.collection.get` / `collections.row.get` |
| User groups | `userGroups.get` |
| Content API permission rules of user groups | `userPermissions.get` |
| User sign-in providers | `usersAuthProvider.get` |

One key covers every read of that data rather than a single route: the listing, reading one by id, and the search and pagination forms beside it all require it. A `403` on one is not worked around by reaching for a neighbour. The same keys apply to the developer API routes of these areas.

Helpers stay open. Checking whether an administrator login or email, a marker or a page URL is already taken, and reading the permission vocabulary, work without a read key. Checking whether a site user's login is taken (`POST /users/check-login-existence`) is the exception: it tells you whether a person is registered, so it needs `users.get` like any other user read. It compares the login the same way sign-up through an email provider does, ignoring letter case, so `{"exist": false}` means sign-up will not reject the login as taken. The admin panel issues more than a dozen reads on every load and only some are open this way: `GET /settings-general`, the module list `GET /modules/menu/all` (the same modules as `GET /modules`, without their `config` and `statusTransition`), and the self-read `GET /admins/me`, which returns the signed-in administrator's own account, answer for any signed-in admin, and `401` with no token. The rest are gated like any other read: reading **another** administrator's account by id needs `admins.get`, and so does the administrator listing.

## A key can exist without any admin holding it

The vocabulary is fixed at any moment but it is not frozen: keys are added to the platform over time, and an admin provisioned before a key existed does not hold it. Nobody is granted it retroactively.

So an operation that worked for months can begin answering `403` while every neighbouring operation still succeeds — the account did not lose anything, the operation gained a requirement. `forms.data.read`, `pages.get`, `menu.get`, `journal.get`, `menu.delete`, `files.create`, `settings.aiAccounts.update`, `uiComponentConfigs.edit`, `settings.modules.get`, `discounts.updatePriority` (reordering discounts), `filter.items.remove` on `AdminFiltersController_replaceAttributeItems` when the attribute already holds items in that filter (an empty attribute still needs only `filter.items.add`), `filter.items.remove` on `AdminFiltersController_deleteAttributeConfig` (removing an attribute from a filter's config; registering or pinning it stays on `filter.items.add`), and the `catalog.products.*` field keys of a product update are keys where this is the usual explanation.

`AdminsController_getAllAvailablePermissionsKeys` returns every key the instance recognises. Compare it against the admin's own map: a key in that list but not in the map is a grant to ask for; a key in neither is one you have misremembered.

→ `mcp/docs/api/form-submissions#both-read-routes-need-the-forms-data-read-permission` · `mcp/docs/api/files-and-uploads#admin-uploads-and-deletes-need-file-permissions` · `mcp/docs/api/attribute-sets#reading-one-value-by-its-attribute-marker`

## Signing every admin out has its own permission

`AuthController_logoutAllUsers` — `POST /auth/logout/all-users` — is gated by `admins.totalLogout`. Called with no token it answers `401`; called by an admin without the grant it answers `403 Forbidden resource`, and nothing is signed out.

The operation carries **no permission in the catalog**, so the local pre-check cannot stop the call: this refusal arrives from the instance after the request was sent.

Do not confuse it with the visitor route. Signing out one *customer* everywhere is a Content API concern on a different path.

| To sign out | Use |
|---|---|
| admins, across the instance | `POST /auth/logout/all-users` |
| one visitor, on every device | `POST .../users-auth-providers/marker/{marker}/users/logout-all` |

Treat it as destructive: it ends sessions belonging to people who did not ask for it. Show the human what you are about to do and wait.

→ `mcp/docs/api/content-api-sign-in-and-cart#where-the-session-routes-live`

## Exporting data has its own permissions

`users.export`, `orders.export` and `payments.export` govern the operations under `/export` — everything of a kind, or one auth provider, order storage or payment account at a time.

They are ordinary keys: each appears in the vocabulary, an admin provisioned with the instance holds all three, and an export asked for by a holder runs. Without the key the call answers `403 Forbidden resource` and nothing is exported, so handle it as any other refusal — name the key and ask for the grant.

Read the key names in that order — the entity first, `export` second. `export.users` is the shape people reach for; it is not in the vocabulary, so a grant under that name cannot be given.

`format` is required and takes `csv` or `xml`; anything else answers `400` before the export begins.

## Managing data environments has its own permission

`environments.manage` governs the registry of an instance's data environments. Reading it is open — the listing and reading one by id answer for any signed-in administrator, with no key at all. Creating one, editing it, deleting it, checking it and copying content between two all require the key, and answer `403 Forbidden resource` without it.

It is an ordinary key, like the export ones: it appears in the vocabulary, and an admin provisioned with the instance holds it. Read your own map in `cms_whoami` before asking anyone for the grant.

The catalog carries this key on the registry writes, on the three marker writes and on the transfer, so the local pre-check refuses those before any request when your map lacks it. The three marker-token operations do not carry it: there the refusal arrives from the instance as `403` after the request went out. Either way, a `403` on an environment operation is this key and nothing else.

Copying into the main set is a separate key, `environments.transferToPublic`, held by an admin provisioned with the instance but not implied by `environments.manage`. Such a copy also checks the write keys of every kind it would write — see `mcp/docs/api/environments#copying-content-from-one-environment-to-another`.

Holding it does not decide which environment you work *inside*. That is a request header the operator sets when the server starts, and no grant changes it.

→ `mcp/docs/api/environments#which-data-set-your-own-calls-reach`

## Personal settings live on the admin account

An administrator's own preferences are fields on its account, not settings of the instance: `selectedLanguage`, `selectedContentLanguage`, `selectedUITheme`, `keepNotifications` — a flag that stops the admin panel from hiding its own notifications on a timer — and `highContrast` — a flag that switches the admin panel to its high-contrast presentation. `GET /admins/me` returns all of them. `keepNotifications` is `false` on an account nobody has changed, including a freshly created one. `selectedUITheme` accepts `DARK`, `LIGHT` or `SYSTEM` (follow the appearance the operating system is set to) and is `SYSTEM` on a freshly created account; any other value answers `400` and leaves the stored theme unchanged.

`highContrast` is **nullable**, and the three values mean three different things. `null` — the administrator has not chosen, and the account follows the instance-wide `user.highContrastDefault` general setting. `true` or `false` — the administrator's own choice, which overrides that setting. A freshly created account is `null`, so a read that answers `null` is not a missing value and not an error.

Writing `false` is therefore not a no-op: it turns the high-contrast presentation **off** for an account that was following an instance default of `true`. Write `highContrast` only when a human asked for that mode specifically.

`AdminsController_selfUpdate` — `PUT /admins/{id}/me` — saves them on the caller's **own** account and needs no permission beyond a valid admin session. The `id` in the path must be the account the token belongs to; any other id answers `403` and writes nothing. It accepts only the five preference fields above, so it cannot change an account's permissions, login, email, password or anything else: every other key in the body is ignored, which is why the whole stored account can be sent to it unchanged. A field you leave out keeps its stored value. The answer is the same account record `GET /admins/me` returns, so the result can be read straight from the response.

```json
{ "selectedUITheme": "DARK", "highContrast": true, "keepNotifications": true }
```

On this route `selectedLanguage` accepts `en_US` or `ru_RU` — the languages the admin panel is presented in — and `selectedContentLanguage` a locale code; anything else answers `400`.

The ordinary `AdminsController_update` on the administrator's own id saves the same fields too, and it is the only way to set them on **another** administrator's account. It differs in two ways:

- The body must be a whole admin body. `{"keepNotifications": true}` on its own answers `400 All fields must be filled!` — send `login` and `email` beside it. Keys you leave out are left alone, `permissions` included, so this is not a write that can cost an account its rights.
- It needs `admins.update`, the same key as editing anybody else. An administrator without it has only the self-service route above.

On either route a value of the wrong type answers `400` naming the field. `highContrast` accepts `null` beside `true` and `false`, and sending `null` is how an account goes back to following the instance default; a key you leave out keeps whatever is stored. Read the account back through `GET /admins/me` to confirm the value landed.

→ `mcp/docs/api/settings#general-settings`

## Never replace an admins permission map

Grant or revoke individual keys. Replacing the whole map is how rights nobody noticed were needed disappear, and reconstructing it afterwards means guessing.

If a human asks you to "give this admin the same rights as that one", read both maps, list the differences, and let them confirm each addition.

Changing a map needs `admins.updatePermissions` on top of `admins.update`, whichever operation carries it. `AdminsController_updatePermissions` declares both keys. `AdminsController_update` declares only `admins.update`, so the local pre-check lets the call out, and the instance answers `403` when the body's `permissions` differ from the stored map and you lack `admins.updatePermissions`; nothing in that body is stored. A body that repeats the stored map unchanged is accepted, so a whole-admin update still works without the extra key.

Holding the key is not the whole rule: you cannot change your own map unless you are the project owner, and you cannot grant a key you do not hold.

→ `mcp/docs/api/admin-account-ownership#who-may-change-permissions`

## A permission change signs the target admin out

Changing another administrator's `permissions` ends every session that administrator has. The access token already in their hands answers `401` on its next request, their `POST /api/admin/auth/refresh` answers `401` too, and nothing short of a fresh sign-in brings them back. Anything holding that account's tokens — a script, another client, this server configured with that login — stops working at once, with no warning.

Only a real change does it. A `permissions` body that carries exactly the keys the admin already holds, in any order, leaves the session alone, and so does an update with no `permissions` key at all. The project owner changing its own permissions keeps its session.

Tell the human before you do it, naming whose session ends.

→ `mcp/docs/api/admin-account-ownership#admin-changes-sign-the-target-out`

## An admin update needs login and email beside permissions

`AdminsController_update` refuses a body that carries `permissions` without `login` **and** `email`: it answers `400 All fields must be filled!`, and the message names neither of them. A targeted "just add this one key" payload is the usual way into it.

Read the admin first and echo both values back with the map. The read is needed anyway — the map you send replaces the stored one, so you cannot build it without seeing what is there.

→ `mcp/docs/api/admin-sign-in#renewing-an-administrator-token`

## Admin mutations are permanently gated

Every mutating operation under the admins area requires a confirm token at every allow level. So does everything under platform settings, modules, user permissions, and group permission changes — the full list is in `mcp/docs/server/allow-levels#paths-that-are-always-confirm-gated`.

A dry run gives you the target; show it, wait for agreement, then confirm.

→ `mcp/docs/server/confirm-and-dry-run`

## Developer accounts

Accounts flagged as developer accounts belong to a different API surface, and the Admin API rejects them with `401`. If credentials that work elsewhere fail here, check that first.

→ `mcp/docs/server/authentication#developer-accounts-are-rejected`

## Admins are not user groups

Admin permissions govern the Admin API. Content API access is governed by user groups and their per-route permissions. Granting one never affects the other, and a Content API `403` is never fixed here.

→ `mcp/docs/api/users-and-groups#permissions-are-per-route-and-already-exist`

## Common mistakes

- **Retrying a permission refusal.** It cannot succeed.
- **Inventing a permission key.** The vocabulary is fixed, and a write carrying an unknown key is refused whole.
- **Replacing a permission map wholesale.** Rights disappear silently.
- **Reporting an export refusal as a platform limitation.** Those keys grant like any other.
- **Expecting a grant to apply mid-session.** Reconnect.
- **Creating an admin to work around a refusal.** Gated, capped, not the answer.
- **Reading a new `403` as lost rights.** The operation more often gained a requirement.
- **Calling the total logout to fix a stuck session.** It ends everyone else's too.
- **Moving an admin through its create or update body.** `position` and `positionId` in the `AdminsController_create` or `AdminsController_update` body are ignored, although the schema lists them, and the call still answers `201` / `200`. Reorder with `AdminsController_updateModulePosition`, which needs `admins.changePositions`.
- **Setting an admin's dates or a missing attribute set through its body.** `createdDate` and `updatedDate` in the `AdminsController_create` or `AdminsController_update` body are ignored: the platform sets the creation date once and never changes it. An `attributeSetId` that names no existing attribute set answers `404` and nothing is saved; send `null` to leave the admin without one.
