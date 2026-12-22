# Editing a payment account without losing changes

Two things about payment accounts on newer instances: how to stop a save from overwriting a colleague's edit, and how to give an account attribute values of its own. Read this before updating an account somebody else may have open.

Credentials follow their own rules, which are in the main payments document.

→ `mcp/docs/api/payments#why-a-provider-key-reads-back-as-asterisks` · `mcp/docs/api/attribute-sets`

## Why does an account update answer 409

Two causes share the status, and `message` tells them apart: the `identifier` is taken by another account, or the account changed since you read it.

The second check runs only when you ask for it. An admin read of an account carries `revision`, a string of digits. Send it back in the `X-Payment-Account-Revision` request header of the update:

```text
GET /payments/accounts/12
  → { "id": 12, "revision": "1797945008479707", … }

PUT /payments/accounts/12
  X-Payment-Account-Revision: 1797945008479707
```

- The account is unchanged: `200`, and the answer carries the new `revision`. Use that one for the next update.
- The account was changed meanwhile: `409`, and nothing is written. Read it again, apply your change to what you read, and send that.
- The header is not a whole number: `400`.
- No header: no check, and the last write wins.

The create answer has no `revision`, so read the account by id before the first guarded update. Pass the value as the string you received and do not calculate with it.

Pass it in the `headers` argument of `cms_api_call`. A server without that argument updates unchecked, so there read the account immediately before the update.

→ `mcp/docs/server/cms-api-call#send-a-request-header-such-as-a-revision`

## Attribute values on a payment account

An account can carry an attribute set, for example an icon or a note shown at checkout. The set must be of type `forPaymentAccounts`; a set of any other type answers `400`.

Send `attributeSetId` and `attributesSets` in the account create or update. `attributesSets` has the usual two levels, locale and then attribute key. Admin reads return both fields. The Content API returns `attributeValues` instead.

→ `mcp/docs/api/attribute-sets#two-levels-always` · `mcp/docs/api/payments#never-read-or-write-credentials-casually`
