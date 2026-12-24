# Administrator sign-in and the second factor

How `POST /api/admin/auth/login` answers, and what changes when the instance requires a second factor: sign-in becomes two calls, the first one carries no tokens, and a six-digit code arrives by e-mail.

Read this when a sign-in that used to return tokens returns something else, when a code is refused, or before pointing automation that signs in with a password at an instance.

→ `mcp/docs/api/settings#general-settings` · `mcp/docs/server/authentication#two-ways-to-authenticate`

## Sign in answers a challenge instead of tokens

The second factor is on unless the instance has explicitly set `user.adminMfaRequired` to `false`. Only then does `POST /api/admin/auth/login` with `login` and `password` answer `201` with a token pair and no `mfaRequired` key. Never assume the token-pair shape: an instance where nobody touched the setting asks for the code.

With the second factor on and the password correct, the same call answers `201` with a challenge and **no** `accessToken`:

```http
POST /api/admin/auth/login
{ "login": "automation", "password": "…" }

{ "mfaRequired": true,
  "mfaToken": "a1b2c3d4…f9e8",
  "method": "email",
  "expiresIn": 600 }
```

`mfaToken` is an opaque string that identifies this attempt, `method` is `email`, and `expiresIn` is the seconds the code stays valid. A six-digit code is sent to the e-mail address on the administrator's account.

Branch on the presence of `mfaRequired`, never on the setting. A wrong login or password still answers `401 Login or password incorrect`, whichever way the setting is set.

## Finish the sign-in with the e-mailed code

`POST /api/admin/auth/login/mfa` with the `mfaToken` from the challenge and the code from the e-mail answers `201` with the ordinary token pair:

```http
POST /api/admin/auth/login/mfa
{ "mfaToken": "a1b2c3d4…f9e8", "code": "123456" }

{ "userId": 7, "accessToken": "…", "refreshToken": "…" }
```

From there the tokens behave like any others — one session per admin account, and a later sign-in with the same account revokes them.

Two refusals, and they mean different things:

- `400` — `code` is not six digits, or `mfaToken` is missing. The attempt is still usable; send a well-formed body.
- `401 Invalid or expired sign-in code` — the code is wrong, the attempt has expired, the code was already spent, or the `mfaToken` is unknown. This one is terminal for that `mfaToken`.

A code works once. Asking the same `mfaToken` twice with the code that just worked is a `401`, not a second token pair.

## Getting a new code

There is no resend route. Call `POST /api/admin/auth/login` again with the same login and password: it answers a fresh challenge with a new `mfaToken`, and a new code is sent. The previous `mfaToken` is not usable afterwards.

Never loop on this to "make the code arrive". Each sign-in counts against the sign-in limit, and the codes do not queue — only the newest one works.

## When the code cannot be sent

If the instance cannot send the message, the sign-in call answers `503 Could not send the sign-in code` and no challenge comes back. Nothing is wrong with the login or the password.

This is an instance-side mail problem, not something a caller can retry its way out of. Report it; an operator has to fix outbound mail before anyone can sign in. An instance whose mail does not work and whose second factor is on has locked out every account that does not already hold a token.

## Too many attempts answers 429

Repeated calls to `POST /auth/login/mfa` for one account or from one address are limited. Over the limit the call answers `429 Too many sign-in code attempts, retry after the indicated delay` with a `Retry-After` header giving the wait in seconds.

The limit is checked before the code is looked at, so once it trips the call answers `429` **even with the right code in hand**. Wait out `Retry-After`; do not retry in a loop, because every attempt counts. A code cannot be found by trying values.

→ `mcp/docs/server/authentication#why-sign-in-answers-429`

## Resetting a forgotten admin password

Three calls, all without a session. `POST /api/admin/auth/send-code` with `{"email": "..."}` answers `201` with `{"codeLength": n}` for any address, whether or not an administrator has it, so the answer never confirms that an account exists. When one does, a code of `n` digits is mailed to it. `n` is the instance setting `user.adminPasswordResetCodeLength`, 8 when unset. The code is valid for 15 minutes, and each request answered `201` replaces it: only the newest code works. Older instances answer a bare `true` here; treat that as 8 digits.

`POST /api/admin/auth/verify-code` with `email` and `code` checks the code without spending it. Send `code` as a string of digits exactly as mailed: a code may start with zeros, and a number would drop them. `POST /api/admin/auth/change-password` with `email`, `code` and the new `password` sets the password and spends the code; sending the same code again answers `400 Invalid code`, as does an expired or replaced one. An address no administrator has gets the same `400 Invalid code` from both calls, so neither of them confirms that an account exists either.

A completed reset signs the administrator out of every session and then answers like `POST /api/admin/auth/login`. With the second factor off the body carries a token pair beside `login` and `userId`. With the second factor on it is the challenge described above, with no `accessToken`, and the sign-in finishes through `POST /api/admin/auth/login/mfa`. Branch on `mfaRequired` here too.

Wrong codes and code requests are limited separately; over either limit the call answers `429` with `Retry-After`. A new password that falls short of the instance requirements answers `400 PASSWORD_POLICY` and leaves the code usable.

→ `mcp/docs/server/authentication#why-sign-in-answers-429` · `mcp/docs/api/admin-account-ownership#no-operation-sets-another-admin-password` · `mcp/docs/api/admin-password-requirements#which-calls-check-the-password`

## Renewing an administrator token

`AuthController_refresh` — `POST /api/admin/auth/refresh` — takes the `refreshToken` from a sign-in and answers `201` with a whole new pair beside the `userId`:

```http
POST /api/admin/auth/refresh
{ "refreshToken": "…" }

{ "userId": 7, "accessToken": "…", "refreshToken": "…" }
```

The refresh token is **single use**. The one you sent stops working the moment the new pair is issued, so store the `refreshToken` out of every answer.

Renew once and share the result. When several calls send the same token at the same time, one answers `201` and the rest answer `401`; the pair from the `201` works.

Two refusals, and they are not interchangeable:

- `400` naming `refreshToken` — the field is missing or empty. A malformed call; fix the body and send it again.
- `401 Refresh token invalid` — the token is unknown, already spent, or was invalidated for the account. Terminal for that token; retrying cannot succeed. Use the pair from a renewal that already succeeded; without one, sign in again.

Expect the `401` rather than a `400` for a dead token, and never read it as the access token having expired — that is a different call failing for a different reason. A permission change made on the account invalidates its refresh token too.

→ `mcp/docs/api/admins-and-permissions#a-permission-change-signs-the-target-admin-out` · `mcp/docs/api/journal#what-closes-a-session-record`

## Renewing from a browser without storing the token

Every answer that carries a token pair also sets a `refreshToken` cookie: `HttpOnly`, `Secure`, `SameSite=Strict`, sent back only to paths under `/api/admin/auth`. That covers `POST /api/admin/auth/login`, `POST /api/admin/auth/login/mfa`, a completed password reset and every renewal. The challenge answer of a two-step sign-in sets none.

`POST /api/admin/auth/refresh` and `POST /api/admin/auth/logout` read the token from that cookie first and fall back to `refreshToken` in the body, so a browser on the same site can send an empty body and never hold the token in script. Sign-out still needs the access token in `Authorization`, and its answer clears the cookie.

The body keeps carrying `refreshToken`, and a body-only client works as before. A client that keeps a cookie jar must keep one jar per account: when both arrive, the cookie wins. With neither, the answer is `400` naming `refreshToken`.

## Turning the second factor on

`user.adminMfaRequired` is a boolean in the `user` section of the general settings, written with the ordinary general settings update under `settings.general.update`. It is on unless it holds exactly `false`: an instance where the key was never written requires the code. Only writing `false` turns the second factor off, and writing `true` or removing the value turns it back on.

Turning it on does not end sessions that are already open — a token issued before the change keeps working to its own expiry. Everything signing in after the change needs a code.

Before turning it on, or before an instance whose setting was never written starts asking for codes, check two things: that outbound mail works, and that nothing signs in with a login and a password unattended. Through this server, settings paths are permanently confirm-gated, so the write needs a confirm token from a dry run either way.

## What this means for unattended sign-in

Anything that signs in with a login and a password and cannot reach a human is stuck at the challenge. This server can reach one: with `ONEENTRY_CMS_LOGIN` and `ONEENTRY_CMS_PASSWORD` it asks the human at the connected MCP client for the code, finishes `POST /api/admin/auth/login/mfa` itself and renews the tokens from there.

Where no prompt can be shown — a client without that capability, or nobody at it — it needs `ONEENTRY_CMS_TOKEN` instead, a token obtained by completing the two steps by hand. Both paths: `mcp/docs/server/authentication#signing-in-when-the-instance-asks-for-a-code`.

→ `mcp/docs/server/configuration#environment-variables` · `mcp/docs/api/password-reset` · `mcp/docs/api/admins-and-permissions#personal-settings-live-on-the-admin-account`
