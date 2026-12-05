# Disabling or archiving a user

An administrator turns a site user off by setting `isActive: false` or `isArchived: true` on the user. Either one ends the user's access at once, on every device, and keeps it closed until an administrator turns the account back on.

Read it before disabling an account, before telling someone that a disabled person is locked out, and when a disabled user's sign-in answers `401` or `400`.

→ `mcp/docs/api/users-and-groups#working-with-users` · `mcp/docs/api/content-api-sign-in-and-cart#where-the-session-routes-live`

## How to disable or archive a user

Use `AdminUsersController_update` — `PUT /api/admin/users/{id}` — with `isActive: false` to disable, or `isArchived: true` to archive. The call answers `200`. Send the rest of the update body as usual; the user's form data is replaced by what the body carries.

```json
PUT /api/admin/users/512
{ "authProviderId": 7, "formData": { … }, "isActive": false }
```

→ `mcp/docs/api/users-and-groups#common-mistakes`

## Disabling signs the user out everywhere

The same write closes every session the user had. Nothing else is needed, and there is no separate sign-out to call on their behalf.

- An access token issued before the write answers `401` on routes that need a signed-in visitor.
- A refresh token issued before it is refused with `400`, and no new pair comes back.

→ `mcp/docs/api/content-api-sign-in-and-cart#why-a-cart-call-answers-401-for-an-expired-token`

## What a disabled user gets when signing in

While `isActive` is `false`, the Content API issues no new session:

| Call | Answer |
|---|---|
| sign-in with a password | `401` |
| sign-in with a one-time code | `401`, even with a valid code |
| sign-in through a social network | `401` |
| requesting a sign-in code (`generate-code`) | `400`, exactly as for a login that does not exist |
| account activation (`activate`) | `400`; the account stays disabled |

An archived user's password sign-in answers `401` as well.

The code request answers the same as for an unknown login, so a site cannot tell a disabled account from a missing one by that call. Do not read its `400` as proof that the login is wrong.

## Only an administrator turns the account back on

Neither activation nor a code sign-in re-enables an account an administrator disabled, whatever code the person holds. Write `isActive: true` on the user through `PUT /api/admin/users/{id}`; the person can then sign in again with their password. Sessions closed by the disabling do not come back, so they sign in afresh.

Activation still switches on a new registration that was never confirmed. That is the only account it turns on.

## Common mistakes

- **Disabling and then also calling sign-out for the user.** The disabling already closed every session.
- **Expecting a fresh code to unlock a disabled account.** Only the administrator's `isActive: true` does.
- **Reading the `400` on a code request as a wrong login.** A disabled account answers the same way.
- **Sending only `isActive` when the user has form data.** The update replaces the form data with what the body carries.

→ `mcp/docs/api/users-and-groups#common-mistakes` · `mcp/docs/api/content-api-sign-in-and-cart#signing-in-with-a-one-time-code-instead-of-a-password`
