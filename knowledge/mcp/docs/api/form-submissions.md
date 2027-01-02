# Reading form submissions

What visitors submitted against a form: how the listing is called, how to narrow it to one page or one item, and what comes back. The listing has one supported method and two filters that are easy to confuse with each other.

Read this when a listing returns everything, nothing, or a shape you did not expect. Both operator read routes are permission-gated and the public read is gated by a flag on the form itself, so a `403` has two possible causes — start with the next section, then with the one on public reads.

→ `mcp/docs/api/forms-and-form-data` · `mcp/docs/api/rating-forms-and-reviews`

## Both read routes need the forms data read permission

Reading submissions requires `forms.data.read`. Two operations are behind it:

| Operation | Route |
|---|---|
| `AdminFormDataController_findByFormMarker` | `POST /form-data/marker/{marker}` |
| `AdminFormDataController_countSent` | `GET /form-data/count/{marker}` |

Without the grant both answer `403 Forbidden resource`. The message does **not** name the key, so a `403` on either route means this one and nothing else — there is no second permission to look for.

Two things make it easy to misread:

- **Holding the other form keys is not enough.** `forms.create`, `forms.update`, `forms.data.update` and `forms.data.delete` are separate grants. An admin can edit and delete submissions it is not allowed to list.
- **A read can be refused.** Elsewhere a permission stops a write; here it stops a `GET`. An empty-looking failure on the count route is a refusal, not a form with no submissions.

The counting route also answers a narrower question than the listing, so the two numbers rarely match by accident.

→ `mcp/docs/api/admins-and-permissions#a-key-can-exist-without-any-admin-holding-it`

## Creating or editing a submission needs a write key

An operator creates a submission — for example a reply to a review — and rewrites one with two operations, both behind `forms.data.update`, the key that also changes a submission's status:

| Operation | Route |
|---|---|
| `AdminFormDataController_create` | `POST /form-data` |
| `AdminFormDataController_updateUserDataById` | `PUT /form-data/{id}` |

Without the grant both answer `403 Forbidden resource` and nothing is stored. `forms.data.read` does not imply it: an account can list submissions it is not allowed to answer. The body is the one the visitor-side submission takes.

The values are compared with the form's fields before anything is stored, on both operations:

- a `marker` the form does not have, or a `type` that is not that field's own, answers `400`. Read the form's attribute set first and copy both from it;
- a `string`, `integer`, `real`, `float`, `json` or `barcode` value of the wrong kind, such as a list on a text line, answers `400` naming the marker;
- the same `marker` twice in one locale answers `400`. Send each field once per locale;
- markup in a plain value is cleaned, so what you read back can be shorter than what you sent. A value without markup, such as `Tom & Jerry` or `5 < 3`, comes back exactly as sent, so escape it when you put it into a page. Fields of type `text` and `textWithHeader` keep theirs, and a list value that is one of the field's own options is kept as it is.

An edit is checked the same way, except that entries you send back exactly as they were read are accepted. So an old submission can be returned whole after its form changed. The exception is a sensitive value you were allowed to read in clear: once its field has left the form, sending that value back answers `400`.

→ `mcp/docs/api/admins-and-permissions#a-key-can-exist-without-any-admin-holding-it`

## The listing is a POST with the filter in the body

Submissions are always read **by the form's marker**, and that route is a `POST` because the filter travels in the body rather than in the query string. There is no `GET` form of it. The flat listing of every submission answers `405` and names the per-form route instead — take the name and change the method too, not just the path.

When you only need a total, use the count route for the same marker rather than paging a listing to the end — but read the next section before you compare it with anything.

Values follow each field's type, so read them as you would any attribute value. Responses are capped by this server; page with the operation's `limit` and `offset`.

→ `mcp/docs/server/response-shaping`

## Why the count and the listing disagree

The count route counts only submissions that carry values, and only those in a visible status: `sent`, `approved`, or none at all. `deleted`, `banned` and `moderation` entries stay out of the total while the listing still returns them when you ask for those statuses, so the count can be **lower** than what you see.

Values are locale-keyed, and a listing returns only the submissions that carry values for the `langCode` you asked for. The count takes an optional `langCode` of its own. Without it, submissions in every locale are counted, so on a multilingual instance the count can be **higher** than a listing. Pass the same `langCode` to both and the two agree:

```text
GET  /form-data/count/{marker}?langCode=en_US
POST /form-data/marker/{marker}?langCode=en_US
```

If a total will not fall to zero after you delete every submission you can see, the remainder is in a status or a locale your listing did not ask for — not data you lost.

## Why a public read of a marker answers 403

A form carries `isPrivate`, and it decides whether the **public** listing of that marker is answered at all. A form is `isPrivate: true` unless someone set it otherwise, and while it is, the public read answers `403 This form's submissions are not publicly readable` — no items, no total, no partial answer. Holding `forms.data.read` does not change it: the grant governs the operator routes, this flag governs the public one.

Make a form's submissions readable by a storefront with an ordinary form update, then read the form back and check the value came through:

```json
{ "isPrivate": false }
```

The operator listing of the same marker is unaffected either way, so an operator read that works is no evidence that a visitor's will. When a storefront shows reviews or comments, check `isPrivate` on that form before looking anywhere else: a form nobody marked public refuses the read, and it refuses it the same way whether it holds two entries or two thousand.

A second cause answers the same route with a different message. The group a public caller belongs to carries include and exclude lists of form identifiers on its `/api/content/forms` permission record, under `additionalData`. With `isExclude` the listed identifiers are refused; with `isInclude` only the listed ones are allowed and every other marker is refused; an entry with neither flag set, or no entry at all, does not narrow anything. A refused marker answers `403 User doesn't have permissions to access the requested url due to identifiers restrictions`, and a group marked to skip permission checks is not subject to it.

So a `403` on the public read means one of two things, and the message tells you which: the wording about public readability is the form's own `isPrivate`, the wording about identifiers restrictions is the reading group's list. Fixing the first does nothing for the second. The operator listing of the same marker is governed by neither.

→ `mcp/docs/api/content-api-permission-rules#the-five-rules-and-what-each-one-opens`

→ `mcp/docs/api/forms-and-form-data#an-update-drops-every-config-you-do-not-send-back`

## Which statuses a public read returns

The public listing of a marker returns what a visitor may see, and the `status` key can only narrow that. Everyone gets submissions in `sent` or `approved`, and those with no status at all. A signed-in visitor also gets their own submissions in `moderation` and `banned`, which is how a site shows "your review is waiting for approval". `deleted` is never returned.

Asking for a hidden status is not an error: the answer is `200` with an empty list and a `total` of zero. So an empty public listing can mean that everything is still held for approval. Read the same marker through the operator listing, which returns every status, before you conclude that nothing was submitted.

On a form whose binding has `isModerate` on, a visitor's own edit sends the submission back to `moderation`, so an approved review leaves the public listing until an operator approves the new text. An edit made by an operator keeps the status.

## Reading the submissions of one page or item

`entityIdentifier` in the filter body is what separates one entity's submissions from another's. Send the same value the submission was made with as `moduleEntityIdentifier`: a page's textual identifier, an item's numeric id, a login for a user or an admin.

An integer value is matched against the entity's internal id as well as against that text, so an id copied out of a listing keeps working. A value too long to be an id — a phone number used as a login, say — is compared as text only, which is the correct reading of it.

```json
{ "entityIdentifier": "contacts-page", "status": ["sent"] }
```

## Which keys the filter body accepts

The body accepts these keys, the scope keys below, and no others:

| Key | What it does |
|---|---|
| `entityIdentifier` | narrows to one entity, as above |
| `parentId` | `0` returns root-level entries only; an id returns that entry's replies |
| `dateFrom`, `dateTo` | range over the submission time, see below |
| `status` | array of statuses, lowercase: `sent`, `moderation`, `approved`, `banned`, `deleted` |
| `userIdentifier` | the submitter's login |
| `isSentByAdmin` | `true` keeps only what an operator submitted |

Any other key answers `400 property <name> should not exist`, so a misspelled key is refused rather than dropped: a `400` here is telling you the key is wrong, not the value. The narrowing that is not in the body is `formModuleConfigId`, and neither is pagination: `formModuleConfigId`, `limit`, `offset`, `langCode` and the mode flags are query parameters, refused in the body like any other unknown key. A `400` naming one of them is about where you sent it, not about the listing lacking it.

The keys that narrow to a branch of pages, a category or a group of users — `pageIds`, `isNested`, `itemFilter`, `pageTypes`, `pageFilter`, `userGroupIds`, `userAuthProviderIds`, `userFilter` — have their own rules.

→ `mcp/docs/api/form-submission-scope-filters#keys-that-narrow-submissions-to-a-module`

A `parentId` that is not an integer answers `400`. A status outside the list answers `400` and the message names the five that are accepted, so send them lowercase.

## How to write a date bound the filter accepts

`dateFrom` and `dateTo` take `YYYY-MM-DD`, optionally followed by a time of day separated by a **space**. A bound the filter cannot read answers `400` before the listing runs, naming the field and both accepted formats.

```json
{ "dateFrom": "2026-08-01", "dateTo": "2026-08-31" }
```

An ISO timestamp is how this usually goes wrong: the `T` is refused with or without a zone, so replace it with a space. An unpadded `2026-9-1`, and a date that cannot exist like `2026-13-45`, are refused the same way — a `400` here is about the value, not the key.

A bound with no time of day covers that whole day: a `dateTo` of `2026-08-31` keeps a submission made at `23:40`.

A bound that carries a time of day narrows the range inside the day: `{"dateFrom": "2026-08-31 09:00:00"}` keeps only what was submitted from 09:00 onward, and a `dateTo` of `2026-08-31 09:00:00` drops everything submitted later that day. Both bounds are inclusive, and a time of day is written to the whole second — so the second named in the bound counts in full on either side. A `dateTo` of `2026-08-31 23:59:59`, the usual way to write "end of the day", therefore keeps a submission recorded a fraction of a second later, within that same second.

To leave a bound open, omit the key or send an empty string — both mean no bound on that side, so an unfilled filter field can go as it is.

## What formModuleConfigId narrows and what it cannot

`formModuleConfigId` is a **query parameter**, not a filter key — it goes on the URL beside `limit` and `offset`. In the body it answers `400 property formModuleConfigId should not exist`, which reads as the listing having no such narrowing at all:

```text
POST /form-data/marker/{marker}?formModuleConfigId=9
```

It narrows the listing to a single module binding, in both the plain and the extended mode. A config id belonging to another form returns no rows rather than every submission of the form — an empty answer there means the id is foreign, not that nothing was submitted.

The two halves of this call are checked differently, and that asymmetry is the trap: the body refuses an unknown key, the query string ignores one. A mistyped parameter name narrows nothing, answers `200`, and gives you the form's whole listing back — which reads as a binding that holds everything. Compare the total against the unnarrowed listing before believing it.

It **cannot** separate the entities of one form. A form has one config per module, so every page or item bound through that module shares the same config id; `entityIdentifier` is what tells them apart. Reach for `formModuleConfigId` when a form is bound to several modules and you want one of them.

## What a submission carries

Both modes return the same identity keys: `id`, `formIdentifier`, `time`, `formData`, the attribute set and module identifiers, and `entityIdentifier`, `entityId` and `formModuleConfigId` beside them. So the plain listing is enough to tell which entity a submission belongs to.

The extended mode is asked for with `isExtended=1` in the query, and it adds the comment fields — `parentId`, `depth` — and the submitter metadata, `status` among them. Ask for it when you are building a thread, not by default.

Submitter metadata is for operators: the address and device fingerprint of the visitor come back in the operator listing only. The public read of the same marker returns the submission without them, so a storefront cannot show them and does not leak them either.

## Submission status

Some submissions carry a status an operator moves through as they process it, with an operation of its own. Do not edit a submission's values to record that it was handled. Status decides whether a review counts towards a rating, and which statuses count is set out in one place.

→ `mcp/docs/api/rating-forms-and-reviews#which-review-statuses-the-aggregate-counts`

## Common mistakes

- **Looking for a `GET` listing.** It is a `POST` with the filter in the body.
- **Using `formModuleConfigId` to separate pages.** One config per module; that is what `entityIdentifier` is for.
- **Reading an empty answer as "no submissions".** A foreign config id returns nothing.
- **Filtering the listing by form identifier.** It comes back empty; use the count route.
- **Asking for the extended mode by habit.** The plain one already names the entity.
- **Paging from the body.** `limit` and `offset` are query parameters; in the body they answer `400`.
- **Sending `formModuleConfigId` in the filter body.** It is a query parameter; in the body it answers `400`.
- **Trusting a narrowing you spelled wrong in the query.** It is ignored, and you get the whole listing with a `200`.
- **Sending a status in upper case.** The five values are lowercase.
- **Sending an ISO timestamp as a date bound.** The `T` is refused; use a space.
- **Reading a `403` as a missing form.** Both read routes need `forms.data.read`.
- **Reading the public listing of a form nobody marked public.** It answers `403` until the form carries `isPrivate: false`.
- **Reading an identifiers-restriction `403` as `isPrivate`.** That one is the reading group's form list, not the form.
- **Comparing the count against a listing.** They have different scopes; pass the same `langCode` to both.

→ `mcp/docs/api/forms-and-form-data#a-form-must-be-bound-before-it-accepts-submissions` · `mcp/docs/api/verification-recipes#forms`
