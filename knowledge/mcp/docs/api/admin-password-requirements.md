# Administrator password requirements and single sign-on

Which administrator passwords an instance accepts, where the requirements are set, which calls check them, and why a correct password can be refused when the instance signs administrators in through single sign-on.

Read this when creating an administrator answers `400` about the password, when a password reset is refused, or when a sign-in with the right login and password answers `403`.

→ `mcp/docs/api/admin-sign-in#resetting-a-forgotten-admin-password` · `mcp/docs/api/settings#general-settings`

## Why creating an admin refuses the password

`AdminsController_create` checks the new password against the instance requirements and answers `400` when it falls short:

```json
{
  "statusCode": 400,
  "code": "PASSWORD_POLICY",
  "message": "The password must contain at least 12 characters, a symbol",
  "violations": ["at least 12 characters", "a symbol"]
}
```

`violations` lists every unmet rule, so one call tells you everything to fix. Nothing is created. Branch on `code`, not on the message text.

Unless the instance changed them, the requirements are: at least 12 characters, an uppercase letter, a lowercase letter, a digit and a symbol. A symbol is anything that is not a letter, a digit or a space. Letters of any alphabet count, and length counts characters, not bytes.

When you generate a password for a new administrator, use a long random one that has all four kinds of character. It then passes any requirement an instance can set.

## Which calls check the password

Three calls set a password, and all three apply the same requirements:

- `AdminsController_create` — a new administrator.
- `AdminsController_update` with `password` on your own account. The current password is checked first: a wrong `currentPassword` still answers `403`, and only a correct one reaches the `400 PASSWORD_POLICY`.
- `POST /api/admin/auth/change-password`, the last step of a password reset. The code is checked first. A password that falls short answers `400 PASSWORD_POLICY` and **does not spend the code**: send the same code again with a better password.

Existing passwords are never re-checked. An administrator whose password predates stricter requirements keeps signing in with it until it is changed.

## Changing the requirements

They live in `user.adminPasswordPolicy` of the general settings, written with the ordinary general settings update under `settings.general.update`:

```json
{ "user": { "adminPasswordPolicy": {
  "minLength": 16,
  "requireUppercase": true,
  "requireLowercase": true,
  "requireDigit": true,
  "requireSymbol": false
} } }
```

Every key is optional; a key you leave out takes its default. `null` for the whole object restores all defaults. `minLength` accepts whole numbers from 8 to 64; anything else, or a non-boolean flag, answers `400` and nothing is written. The change applies to the next password set, not to existing ones.

Lowering the requirements weakens every administrator account on the instance. Do it only on the operator's explicit request.

## Sign-in answers 403 while single sign-on is on

An instance can sign its administrators in through an identity provider. `GET /api/admin/auth/sso` answers `{"enabled": true, ...}` when that is switched on; it needs no token.

While it is on, password sign-in is closed to everyone except the project owner:

- `POST /api/admin/auth/login` with a correct login and password answers `403` with `code` `PASSWORD_LOGIN_DISABLED` and no tokens.
- `POST /api/admin/auth/change-password` answers the same `403` after a valid code, and the code stays unspent.
- A wrong password still answers `401 Login or password incorrect`, so a `403` means the password was right.

The project owner keeps password sign-in as emergency access, because only the owner can change or switch off single sign-on. Sessions that were already open keep working to their expiry; the rule applies to the next sign-in.

Retrying cannot turn the `403` into tokens. The account has to sign in through the identity provider in a browser, or the operator has to switch single sign-on off.

## What this means for unattended sign-in

This server, configured with `ONEENTRY_CMS_LOGIN` and `ONEENTRY_CMS_PASSWORD` of an administrator who is not the project owner, cannot sign in to an instance with single sign-on on: it gets the `403` above where it expects tokens and starts unauthenticated.

Give it `ONEENTRY_CMS_TOKEN` instead, a token obtained from a session that signed in through the identity provider. Do not switch to the owner's credentials to get around it unless the operator asks you to.

→ `mcp/docs/server/authentication#two-ways-to-authenticate` · `mcp/docs/server/configuration#environment-variables` · `mcp/docs/api/admin-account-ownership#no-operation-sets-another-admin-password`
