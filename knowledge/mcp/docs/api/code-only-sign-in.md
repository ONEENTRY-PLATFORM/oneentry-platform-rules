# Code-only sign-in providers

A sign-in provider can be switched to sign visitors in by one-time code only, with no password at any step. The switch is the provider setting `config.systemCodeInsteadOfPassword`. Read this before turning it on, before building a sign-in form for such a provider, and when a password sign-in answers `400` saying password authorization is disabled.

The code exchange itself is the ordinary one-time code flow; this document covers only what changes when the provider allows nothing else.

→ `mcp/docs/api/content-api-sign-in-and-cart#signing-in-with-a-one-time-code-instead-of-a-password` · `mcp/docs/api/users-and-groups#what-a-sign-in-provider-create-or-update-refuses`

## Turning a provider into code-only mode

Set `config.systemCodeInsteadOfPassword` to `true` in `AdminUsersAuthProviderController_createProvider` (`POST /api/admin/users-auth-providers`) or `AdminUsersAuthProviderController_updateProvider` (`PUT /api/admin/users-auth-providers/{id}`). `false` or leaving the key out keeps password sign-in.

`config` is written as a whole object. An update whose `config` does not carry the key turns code-only mode off, so read the provider first and send its `config` back with every key you mean to keep:

```json
{ "isCheckCode": true,
  "config": { "systemCodeInsteadOfPassword": true } }
```

## Why turning on code-only mode answers 400

A create or update that sets the flag answers `400` with nothing written when:

| Trigger | Message names | Fix |
|---|---|---|
| `isCheckCode` of the resulting provider is not `true` | `requires isCheckCode to be true` | send `isCheckCode: true` in the same call |
| the provider has `type: "oauth"` | `is not available for an OAuth provider` | use it on a login-and-code provider only |
| the value is not a JSON boolean (`"true"`, `1`) | `must be a boolean` | send `true` or `false` |

`false` and an absent key are always accepted, whatever the rest of the provider says.

## Registering a visitor on a code-only provider

Sign-up takes no password: `POST /api/content/users-auth-providers/marker/{marker}/users/sign-up` and `POST /api/admin/users-auth-providers/{id}/users/sign-up` neither require nor check one, even when the provider's form marks a password field as required at sign-up. A password sent anyway is ignored and can never be used to sign in. Send the login and a notification contact, so the code has somewhere to go.

## Why password sign-in answers 400 on this provider

`POST /api/content/users-auth-providers/marker/{marker}/users/auth` without `code` answers `400 Password authorization is disabled for this auth provider` while the mode is on. The answer is the same for every login and every password, a correct one included, so it says nothing about whether the account exists.

Sign in with a code instead: `POST …/marker/{marker}/users/generate-code`, then `POST …/marker/{marker}/users/auth` with `code`. The answer is the usual token pair.

## How a site knows to show a code form

The public provider reads, `GET /api/content/users-auth-providers` and `GET /api/content/users-auth-providers/marker/{marker}`, return `config.systemCodeInsteadOfPassword`. When it is `true`, show a field for the code and no password field. A provider on which the setting was never written may return it as `null` or not at all; treat both as `false`.

## What happens to passwords while the mode is on

Setting a password still works: a reset by code and an account update both answer as usual and store the new password. It just cannot be used to sign in while the provider is code-only. Turning the mode off brings password sign-in back for every account that has a password.

## Common mistakes

- **Updating the provider without its `config`.** The mode is switched off.
- **Turning the mode on without `isCheckCode`.** It answers `400`; send both together.
- **Keeping a password field on the sign-in form.** Every password attempt answers `400`.
- **Reading a `400` on `auth` as a wrong password.** Ask for a code instead.

→ `mcp/docs/api/password-reset` · `mcp/docs/api/content-api-sign-in-and-cart#two-limits-guard-the-code-path`
