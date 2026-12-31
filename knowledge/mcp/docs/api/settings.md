# Settings

Instance-wide configuration: general settings, plan limits, discount behaviour, notification sender details, usage counters. Each is a **single record** — there is no meaningful second one.

Several of these paths are permanently confirm-gated, and the ones that are not still affect the whole instance.

→ `mcp/docs/api/baseline-data#settings-records-are-singletons` · `mcp/docs/server/allow-levels` · `mcp/docs/api/application-tokens`

## Settings records are singletons

General settings, plan limits, usage counters, discount settings and event notification settings each exist exactly once, provisioned with the instance.

**Update them. Never create them.** A create succeeds silently, leaves two records, and the platform reads only one — which makes the change appear to do nothing and leaves a second record nobody knows about.

## General settings

Instance-level presentation and behaviour: date formatting, image handling and similar. Small in scope, wide in effect — a date format change is visible everywhere at once.

Read the record, change the one field, dry run, send, read back.

Several keys in the `user` section change what every administrator gets rather than how content looks:

- `user.highContrastDefault` (boolean, `false` when unset) makes the high-contrast presentation the default for every administrator whose own `highContrast` is still `null`. An administrator who has chosen a mode keeps it.
- `user.adminMfaRequired` (boolean, on when unset; only `false` turns it off) makes administrator sign-in two-step. Turning it on does not end sessions that are already open, but every sign-in after it needs an e-mailed code.
- `user.adminPasswordResetCodeLength` (integer from 6 to 10, 8 when unset) sets how many digits the e-mailed admin password reset code has. Any other value answers `400` on save. It applies to codes requested after the save; a code already sent keeps its length. See `mcp/docs/api/admin-sign-in#resetting-a-forgotten-admin-password`.
- `user.adminPasswordPolicy` sets what a new administrator password must contain (length and kinds of character). Unset means 12 characters with an uppercase letter, a lowercase letter, a digit and a symbol: see `mcp/docs/api/admin-password-requirements#changing-the-requirements`.
- `user.journalRetention` decides how long the admin journals are kept and carries `immutable`, a one-way switch that makes them append-only. Never set `immutable` without the operator's explicit yes: see `mcp/docs/api/journal-retention-and-export#making-the-journal-append-only`.
- `user.aiCallLimit` and `user.aiJobRetention` cap AI calls per window and set how long AI job texts are kept; lowering the retention clears older texts for good. Confirm with the operator first: see `mcp/docs/api/ai-gateway#project-settings-for-ai-calls-and-job-texts`.
- `user.maxPinnedVersions` (whole number from 1, at most the plan bound `system.common.maxPinnedVersionNumber`; `null` clears it) caps how many versions one record may pin: see `mcp/docs/api/pinned-versions#how-the-number-of-pins-per-record-is-set`.
- `user.dateFormat` and the rest of the section behave like any other setting: send only the keys you are changing, and the keys you leave out keep their stored values.

`user.ipCheck.apiKey`, the key of the visitor IP check service, reads back as `********` once it is set. Sending `********` back keeps the stored key; only a new value replaces it.

A boolean key refuses anything but `true` and `false` — `"yes"` answers `400` naming the key, and nothing in the section is written.

→ `mcp/docs/api/admins-and-permissions#personal-settings-live-on-the-admin-account` · `mcp/docs/api/admin-sign-in#turning-the-second-factor-on`

## Why a human uses an entity name you cannot find

A project can rename the main entities for the people who work in it: items become lessons, administrators become teachers. The names are in `user.entityNames` of `GET /settings-general`, keyed by language and entity, each with `singular` and `plural`.

They change only what a human sees. Addresses, field names and permission keys keep the original words, so "add a lesson" still means creating an item. When a request names something no document mentions, read this setting before asking, and answer the human in their words.

Two entities cannot share a name: the update answers `400` naming both, and the default name of an entity nobody renamed counts too.

An interface module can override these names for itself, so a difference between the two is expected. Changing the project names does not check them against the names of the modules.

→ `mcp/docs/api/interface-modules#why-a-module-calls-an-entity-by-another-name`

## One general setting can be read without a token

`GET /api/admin/settings-general/public` answers `200` with exactly one field and nothing else:

```http
GET /api/admin/settings-general/public

{ "highContrastDefault": false }
```

No `Authorization` header, no permission. It exists so a sign-in screen can present itself correctly before anyone has signed in. Use it to confirm what `user.highContrastDefault` is set to without holding a token; everything else in the general settings still needs one.

## Plan limits are not yours to set

Limits on requests, storage, record counts, admin seats and upload sizes describe what the instance is entitled to. They are managed by whoever provisions the instance, and this server keeps that whole path permanently confirm-gated.

Read them when you need to explain a limit — "creates are failing because the record limit is reached" is a genuinely useful diagnosis. Do not edit them to make a limit go away.

→ `mcp/docs/api/baseline-data#every-needless-record-consumes-instance-quota`

## The record limit and what it feels like

When an instance reaches its total record limit, **every** create fails, including ones unrelated to whatever filled the quota. The symptom is confusing precisely because it is global.

Two things follow: check the counters before concluding that a specific create is broken, and treat accidental duplicates as something to clean up rather than tolerate.

## What the monthly request counters count

`GET /api/admin/immutable-settings` returns `requestsCountForAdmin` and `requestsCountForContent`: the requests the instance answered on the Admin API and on the Content API in the current billing month, which starts at `monthStart`. Reading it, and its per-table breakdown `GET /api/admin/immutable-settings/records-usage`, needs `settings.general.get`.

- Every answered request counts, refusals such as `400`, `401` and `403` included. Health checks, `429` and `503` answers do not.
- The values trail live traffic by a few seconds. Do not poll them to confirm one call.
- The month moves forward in 30-day steps from `monthStart`. The step resets both counters and `eventEmailsCount`, whether or not the instance sent any e-mail.
- They report usage. No monthly request cap stops calls; the request limits work per time window.

## Discount settings

Whether discounts stack is an instance setting, not a property of a discount. Any promise about what a customer will pay depends on it.

Read it before configuring discounts, and mention it when explaining a total to a human.

→ `mcp/docs/api/discounts#stacking`

## Notification sender settings

The sender identity used for outbound notifications. Changing it changes what customers see on every message the instance sends afterwards.

An address that does not pass the receiving side's checks results in messages that quietly do not arrive. Treat a change here as something to verify with a real send, not just a successful write.

The address must be on one of the project's allowed email domains (listed in the general settings under `system.common.emailDomains`). Any other domain is rejected with 400 `Sender domain is not allowed` and nothing is stored. A project with no allowed domains configured accepts any domain.

## Captcha and system settings

Some system settings — captcha keys among them — are permanently confirm-gated. They involve credentials issued by an external service, and rotating them affects every form on the site at once.

Read them to confirm whether a mechanism is configured. Leave changes to an operator who has the new values in hand.

## Changing any setting

1. Read the record first, in full.
2. Change one field.
3. Dry run and show the human the current value alongside the new one.
4. Send, read back, and confirm nothing else moved.

Settings are the area where a well-meaning "tidy up" does the most damage, because a single record affects everything and nothing points at it to warn you.

General settings also carry a `fileContentSearch` section, which decides whether documents attached to records are searchable by their contents. It is off until someone turns it on.

A `vocabulary` block inside that same `fileContentSearch` section tunes how public search queries are corrected — see `mcp/docs/api/search-query-correction#tuning-correction-for-a-project`.

→ `mcp/docs/api/file-content-search#nothing-is-indexed-until-someone-turns-it-on`

## Common mistakes

- **Creating a settings record.** Silently duplicates.
- **Raising a plan limit to fix a failure.** Not yours; diagnose instead.
- **Ignoring the stacking setting** when predicting a discounted total.
- **Changing a sender address without verifying delivery.**
- **Sending a whole settings object back with one field changed** and overwriting fields you never read.
