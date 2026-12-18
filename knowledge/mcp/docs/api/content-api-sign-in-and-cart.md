# Visitor sign-in and the guest cart

What a site does on its account and cart pages: register a visitor, sign them in, and keep a cart for someone who has not signed in at all. All of it is the Content API, so this server cannot make these calls — you are writing the code that will.

Four requirements below are invisible in the schema, and some of them are met with a success answer that stores nothing.

→ `mcp/docs/api/users-and-groups` · `mcp/docs/api/content-api-reads`

## The guest cart needs a UUID in x-guest-id

A cart belonging to nobody is keyed by the `x-guest-id` request header, and the value has to be a **UUID v4**. Without a signed-in visitor, every cart call refuses anything else:

```text
GET  /api/content/users/me/cart         (no x-guest-id)
  → 400 x-guest-id is required
POST /api/content/users/me/cart/items   x-guest-id: shop-visitor-0001
  → 400 x-guest-id must be a UUID
```

A prefixed value such as `guest_<uuid>` and other UUID versions are refused the same way. A signed-in visitor does not need the header, and its value is ignored.

The wishlist at `/api/content/users/me/wishlist` keeps its guest list under the same header and answers the same two `400`s on all four of its calls.

Generate one UUID v4 per visitor, store it where the site keeps it between page loads, and send the same value on every cart call.

## The cart lives under users me cart

The path is `/api/content/users/me/cart`, with `/items` beneath it for adding and removing. `/api/content/users/cart` — the address most people try first — answers `404 Cannot GET`.

That `404` is a wrong path and not a missing feature, and it is worth checking before anything else when the cart appears not to exist.

## Sign-up and sign-in do not take the same body

Two operations one path segment apart, with opposite requirements:

| | `sign-up` | `auth` |
|---|---|---|
| `formIdentifier` in the body | optional | rejected as not allowed |
| `langCode` in the body | required | rejected as not allowed |
| `formData` | optional, locale-keyed when sent | not sent |
| `x-device-metadata` header | not needed | required |

So a body that registers a visitor cannot be reused to sign them in, and the error it gets back names the field rather than the difference.

A registration therefore needs no more than the locale and the credentials. Omit `formIdentifier` and the form attached to the auth provider in the URL is used; send it and the value you send is honoured:

```json
{ "langCode": "en_US",
  "authData": [ { "marker": "email", "value": "visitor@your-instance.example" } ] }
```

## Registering a visitor who has no password yet

A shop that records a buyer after payment has a login and a contact address but no password. When the provider's form contains a password field, `sign-up` refuses such a body with `400 Login or password values are missed` — unless the body says so explicitly:

```json
{ "langCode": "en_US",
  "withoutPassword": true,
  "authData": [ { "marker": "email", "value": "buyer@your-instance.example" } ],
  "notificationData": { "email": "buyer@your-instance.example" } }
```

The account is created with no usable password: until one is set, every password sign-in answers `401 Login or password incorrect`. The visitor gets in later in one of two ways, both on the same provider marker:

- **Choosing a password.** The ordinary reset sequence — ask for a code, send it back with the new password — works on every provider. Fill `notificationData.email` at registration, or the code has nowhere to go.
- **Signing in by code.** On a provider created with `isCheckCode` set, the code sign-in below works without any password, and it also activates the account that provider leaves inactive at registration.

Three rules hold the flag:

- It is a JSON boolean. `"true"` or `1` answers `400`; `false` or leaving it out keeps the password required.
- It cannot travel with a password. A body carrying both answers `400 Password must not be sent when withoutPassword is true`, and no account is created — drop one or the other.
- Any caller of the route may set it. It only takes the password away from the account being created; a visitor who registers with a password of their own choosing already has more.

→ `mcp/docs/api/password-reset#two-calls-in-order`

## An email login is unique regardless of case

Under an email sign-in provider one mailbox is one account however the address is spelled. `sign-up` answers `400` saying the login already exists when the address differs only in case from one already registered — `ANN@your-instance.example` after `ann@your-instance.example`. The same rule holds on the account page a visitor changes their own address from, and on the Admin API calls that register a user or edit their card. It is the ordinary taken refusal, so it fires on a login held by a removed user or by a user of a different provider just as readily. Under a phone provider the comparison is exact.

Signing in is not case-tolerant in the same way. The address is stored exactly as it was sent, and `auth`, the one-time-code routes and the password change all match it character for character. A visitor registered as `Ann@your-instance.example` must send that spelling: `auth` answers `401 Login or password incorrect` — exactly what a wrong password gets — and the code routes answer `400 User not found`, as though no such account existed.

So the two rules only agree if the site picks one spelling. Lowercase the address in your own form before you send it — to `sign-up`, to `auth` and to the code routes alike — and neither the duplicate refusal nor the failed sign-in can happen.

A visitor may respell their own address in a different case on the account page: their own account never counts as taken. Sign-in then expects the new spelling.

→ `mcp/docs/api/users-and-groups#the-islogin-field-is-what-a-user-signs-in-with`

## Changing the address a visitor signs in with

The profile update takes the sign-in field — the one flagged isLogin — like any other field of the form, and writing it moves the credential: from then on the visitor signs in with the new value and the old one stops working. Send it in `formData` under its own marker, exactly as you would any other field.

The value is stored as sent rather than escaped, and the refusals are the same ones an operator meets in the admin panel. Read them before you build the account page, so the site can tell the visitor which of them it hit.

→ `mcp/docs/api/users-and-groups#the-islogin-field-is-what-a-user-signs-in-with`

## Removing a key from the visitor state object

The profile update also takes `state`, a free-form object the site keeps its own visitor data in — recently viewed items, consent flags, saved addresses. What you send is a **patch over the stored object, not a replacement**, and it is read one key at a time:

| What the patch carries | What the stored object ends up with |
|---|---|
| a key with a value | the value replaces whatever that key held |
| a key with `null` | the key is removed |
| no such key | the stored value is kept |
| no `state` at all | the whole object is kept |

```json
{ "formIdentifier": "visitor-form", "langCode": "en_US",
  "state": { "consent": null, "recentlyViewed": [] } }
```

Against a stored `{ "consent": {...}, "profile": {...}, "recentlyViewed": [...] }` that answers `200` and leaves `{ "profile": {...}, "recentlyViewed": [] }`: `consent` is gone, `recentlyViewed` is the new empty list, `profile` was never mentioned and is untouched.

There is no call that replaces the object wholesale, so omitting a key never clears it — list every key you want gone, each with `null`. Only the top level is read this way: a key whose value is an object is replaced entirely, and a `null` nested inside that object is stored as a value like any other.

## Sign-in needs the x-device-metadata header

`auth` without it answers `400` naming the header and nothing else. The value is a JSON object, the same shape the visitor form route takes:

```json
{ "fingerprint": "web-3f0c2a91-1d44-4a0b-9d2e-6b71f0c2a913",
  "deviceInfo": { "os": "web", "browser": "site", "location": "en_US" } }
```

Registration does not ask for it. The requirement appears at sign-in, which is why it usually surfaces after the account already exists.

Two different `400`s come out of it, and they mean different things: `Missing x-device-metadata header` when it is absent, `Invalid x-device-metadata format` when the value is not JSON, `fingerprint` is not a string, or `deviceInfo` is not an object.

→ `mcp/docs/api/rating-forms-and-reviews#importing-reviews-from-another-system`

## What a failed sign-in answers

`auth` does not reveal whether a login exists. An unknown address, a removed account and a wrong secret all get the same `401` — `Login or password incorrect` on the password path, `Login or code incorrect` on the code path — and the message never repeats the login. `401 User is not activated` comes only after the password was accepted; show the activation prompt on that message alone.

## Where the session routes live

There is no `auth` prefix. Signing out and renewing a token live under the **auth provider's marker**, next to sign-in, which is why looking for `/api/content/auth/logout` returns `404` and reads as "sign-out is not supported":

```text
POST .../users-auth-providers/marker/email/users/auth        sign in, returns a token pair
POST .../users-auth-providers/marker/email/users/refresh     exchange a refresh token for a new pair
POST .../users-auth-providers/marker/email/users/logout      sign out on this device
POST .../users-auth-providers/marker/email/users/logout-all  sign out everywhere
GET  .../users-auth-providers/marker/email/users/sessions    list the active devices
```

`email` is the marker of the default password provider; substitute the one you are using.

**Only some of them want `x-device-metadata`.** `auth`, `refresh`, `logout` and OAuth sign-in require it. `logout-all` and `sessions` identify the caller from the bearer token alone and answer normally without it — so a client that sends the header everywhere is not wrong, but one that cannot build it can still sign out of everything.

## What a fingerprint decides

The fingerprint in `x-device-metadata` is the identity of the *device*, and three behaviours follow from it:

- Signing in again with the **same** fingerprint replaces that device's session and leaves other devices alone. Repeat sign-in is therefore always safe and always returns a fresh pair — it does not accumulate sessions.
- Signing in with a **different** fingerprint adds a session beside the first. `sessions` lists them, one entry per device.
- `refresh` must carry the fingerprint the refresh token was issued to.

Closing a session ends its access token **immediately**, before the token's own expiry. So sign-out is real server-side state, not a client discarding a cookie.

What a read with such a token answers depends on the route. One that requires a signed-in visitor answers `401`. One open to anyone answers normally — but treats the caller as **anonymous**, applying the guest group's rules and returning exactly what a caller holding no token at all would see. A `200` after sign-out is therefore not evidence that the visitor is still signed in; compare the body against an anonymous call before concluding anything from the status alone.

The same applies to every bearer the instance cannot tie to a live session: one whose signature does not check out, one carrying a payload assembled by hand, and one left over from an earlier sign-in on the same device after a later sign-in replaced that session. None of them carries the group membership of the visitor named inside it — group-restricted content answers to a live session or not at all.

## Why a cart call answers 401 for an expired token

The cart and wishlist belong to someone, so these routes do not fall back to guest. On every method under `users/me/cart` and `users/me/wishlist`, a bearer token that does not identify a live session answers `401`, whether or not `x-guest-id` is sent:

```text
GET /api/content/users/me/cart   Authorization: Bearer <expired token>
  → 401 Invalid access token
```

A closed or replaced session answers `401 Your token is expired`. Do not branch on the message: the status is the signal. Exchange the refresh token at `users/refresh` and repeat the call with the new access token, and it sees the visitor's own cart. When the refresh is refused, drop the stored token and carry on as a guest: the request has to arrive with no `Authorization` header at all, and with a UUID v4 in `x-guest-id`.

Sending no token keeps the guest rules above. Everywhere else an expired token follows the rule for any other token without a live session: routes open to anyone answer as for an anonymous caller.

## Signing in with a one-time code instead of a password

An auth provider created with `isCheckCode` set signs a visitor in by code, and its form does not need a password attribute at all. Two calls, both on the same provider marker:

```text
POST /api/content/users-auth-providers/marker/email/users/generate-code
  { "userIdentifier": "visitor@your-instance.example", "eventIdentifier": "auth" }
POST /api/content/users-auth-providers/marker/email/users/auth
  { "authData": [ { "marker": "email", "value": "visitor@your-instance.example" } ],
    "code": "407063" }
```

`eventIdentifier` is not a free label: it must name an **existing send-code event** of the forms module. No such event, or an event carrying that identifier with a different form type, answers `404 Event "<identifier>" with formType "send_code" not found`, and no code is created or destroyed. An empty or absent value is refused earlier, with `400 eventIdentifier should not be empty`.

A success there means the event was found — not that anything reached the visitor. Delivery still depends on the account having the notification contact filled in.

→ `mcp/docs/api/events#configuring-a-form-submitted-email-event`

The code is delivered to the visitor through the provider's notification channel, never in the response. `auth` answers with the same token pair the password path returns, and a code works once — a second attempt with it answers `401`. A code may also be passed as an `authData` entry whose marker is `code`; on a provider with `isCheckCode` a non-empty entry of that name switches the request to the code path, so do not leave a stale one in the body of a password sign-in.

Registration through such a provider issues the first code by itself, so ask for one only when the visitor needs a new one.

The same code, asked for the same way, is what a forgotten-password reset takes — on every provider, whatever its activation setting says.

→ `mcp/docs/api/password-reset`

## Two limits guard the code path

Both answer `429`, and both are per visitor rather than per address:

- **Asking for another code too soon.** A code can be reissued about half a minute after the previous one was sent; inside that window the call is refused and the code already sent stays valid. Show the visitor a countdown rather than retrying.
- **Getting the code wrong five times.** The fifth wrong code destroys the code being guessed, so the correct value stops working too, and the visitor has to request a new one. The count is shared by every call that checks a code — sign-in, code check, activation and password change alike. Requests sent at the same moment do not get extra tries: past the fifth, they are refused without the code being compared. Asking for a new code does not reset the count either: the new code starts with the wrong tries of the one it replaces.

A code destroyed this way also delays the next one. Asking for a new code right after answers `429` with the number of seconds to wait in the message: one minute after the first destroyed code, doubling with each further one within a day, never more than fifteen minutes. A correct code clears that history. Show the visitor the wait rather than retrying.

## notificationData carries the email address only

On registration, `notificationData` takes `email` and nothing beside it. The phone fields are refused as a string and as an array alike, so there is no value that gets them through — leave them out:

```json
{ "notificationData": { "email": "visitor@your-instance.example" } }
```

Sending `email` as a list is refused too. It is one string.

## Checking that the whole chain works

Register, sign in, keep the `accessToken`, and read the visitor back — the profile comes back carrying the form fields the registration wrote. For the cart: add an item, read the cart, remove it, read again.

Run the cart half **twice** with the same guest id, in two separate requests. One request that adds and reads is not a check: the answer to the add is an echo, and only a later read proves the cart survived.

→ `mcp/docs/api/verification-recipes#the-general-pattern`

## Common mistakes

- **A guest id that is not a UUID v4, or none at all.** Every cart and wishlist call answers `400` naming the header.
- **Treating a `401` from the cart as a failed visitor.** Refresh the token and repeat the call.
- **Looking for the cart under `users/cart`.** It is `users/me/cart`.
- **Reusing the registration body for sign-in.** Two of its fields are rejected there.
- **Sending a password together with `withoutPassword`.** It answers `400`; the flag means the account starts without one.
- **Omitting `x-device-metadata` at sign-in.** It answers `400` naming the header.
- **Requesting a fresh code on every click.** Inside the reissue window it answers `429`; the code already sent is the working one.
- **Putting phone fields into `notificationData`.** Only `email` is accepted.
- **Expecting a `state` key to clear because you left it out.** Send it as `null`.

→ `mcp/docs/api/forms-and-form-data` · `mcp/docs/api/content-api-reads`
