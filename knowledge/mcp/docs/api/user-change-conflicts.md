# Updating a user somebody else may be changing

An update of a site user writes every field the body carries. If a colleague archived the user, moved them to another group or corrected their form data after you read the record, sending your older copy puts the old values back. This page shows how to have such an update refused instead, on instances that offer the check.

Read it before updating a user from a record you read earlier, and when `PUT /api/admin/users/{id}` answers `409`.

→ `mcp/docs/api/users-and-groups#working-with-users` · `mcp/docs/api/disabling-a-user#how-to-disable-or-archive-a-user`

## Send the revision you read with the update

An admin read of a user, by id or in a list, carries `revision`, a string of digits. Send it back in the `X-User-Revision` request header of `AdminUsersController_update`:

```text
GET /users/512
  → { "id": 512, "revision": "1797945008479707", … }

PUT /users/512
  X-User-Revision: 1797945008479707
```

Pass the header in the `headers` argument of `cms_api_call`. Keep the value as the string you received and do not calculate with it.

| Situation | Answer |
|---|---|
| the user is unchanged since you read it | `200`; the body is `true` and the new revision is in the `X-User-Revision` response header |
| the user was changed meanwhile | `409`, and nothing is written |
| the header is not a whole number | `400` |
| no header | no check: the last write wins |

For several updates in a row, use the revision from each answer for the next one, or read the user again.

→ `mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision`

## What to do after a 409 on a user update

1. Read the user again.
2. Apply your change to what you just read, not to the older copy.
3. Send the update with the new `revision`.

Do not repeat the same body with a fresh revision. That is accepted, and it reverts the other person's change.

## What changes the revision of a user

Every write of the user does: form data, notification contacts, `isActive`, `isArchived`, `langCode`, and a change of group membership. Activity of the person on the site can change it too, for example their cart. So a `409` does not always mean that a field you are editing differs. Compare the fresh record with the one you read before deciding that somebody edited it.

## Common mistakes

- **Reading the user once and updating it later without the header.** An archived user comes back when the older copy says `isArchived: false`.
- **Expecting `revision` on every instance.** When a read has no `revision`, the check is not available; read the user immediately before the update.
- **Sending `revision` in the body.** Only the request header is compared.

→ `mcp/docs/api/users-and-groups#common-mistakes`
