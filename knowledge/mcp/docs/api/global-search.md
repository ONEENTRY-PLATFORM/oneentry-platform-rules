# Global search

A cross-entity search that answers "where is this thing" across pages, items, blocks, forms, orders and the rest, rather than searching one listing at a time. There is an admin-side address and a public one, and this document covers both.

It is a lookup tool, not a reporting tool. For anything you need exhaustively, use the entity's own listing with filters — and know its limits before you promise a customer a site search built on it.

→ `mcp/docs/api/filters` · `mcp/docs/api/index-attributes`

## What it is for

Given a word a human used — an item name, a page title, an order reference — global search finds the entities matching it and tells you what kind each one is. From there you fetch the entity properly through its own operation.

That is the intended shape of the workflow: search to locate, then read to work.

```text
cms_api_search { "query": "search", "method": "get" }
```

This server exposes the admin side. The public address is `GET /api/content/search`, and a site calls it directly.

## The query parameter is called q

`q` carries the search text, and no other name works: `query`, `search` and `name` all answer `400`. That is worth knowing before concluding the address is wrong, because `name` **is** the parameter of a different route — the per-kind quick search below.

- `q` — one to two hundred characters, control characters rejected. The public address additionally refuses anything shorter than three characters with `Search query must be at least 3 characters`; the admin side accepts one.
- `langCode` — content is language-keyed, so a match in one language is not a match in another. Pass it explicitly.
- `types` — comma-separated kinds. Restricting them is the single most useful habit.
- `visibility` — admin side only; the public address always searches visible records and strips the flag from the answer.

## Results come back grouped in fives

The answer is `{ "query": …, "groups": [ { "type": …, "items": […], "hasMore": … } ] }` — one group per kind, each holding **five** items by default and its own `hasMore`. A group with no matches is left out entirely.

`limitPerType` raises that to twenty, and no further. So five results for a whole project is the default shape of the response, not evidence that the project holds five matching records — check `hasMore` before reading anything into the count.

`hasMore` says only that the candidates it collected did not fit on the page. It is not a count, and no total comes back, so never quote a number of matches from this response.

## Paging one kind needs limit and exactly one type

`limit` switches the call into paging a single kind, and it then demands one:

```text
GET /api/content/search?q=beneficiary&limit=50
→ 400 Drilldown mode (limit/offset) requires exactly one accessible type in `types`
```

Send `types` with exactly one kind you may actually search, and `limit` with `offset` page it. Two constraints bound the window:

- `limit` is at most 50;
- `offset + limit` may not exceed 200, and answers `400` when it does.

Inside that mode an empty group is kept rather than dropped, so the shape of the answer no longer depends on whether anything matched. On the last reachable page `hasMore` is `false` whether or not more records exist beyond the two hundredth.

## What the public search covers

The public address searches four kinds only — **items, pages, blocks and discounts** — and only records that are visible. A kind outside that set is dropped silently rather than refused, so asking for one and nothing else returns an empty answer, or the drilldown `400` above when `limit` is set.

Results follow the caller's read rights. When the reading group cannot read `/api/content/blocks`, the blocks group is left out, whatever `visibility` says; include or exclude lists on that record narrow the blocks returned. The search record's own `additionalData`, keyed by kind, filters markers too — `{"blocks": {"identifiers": [...], "isExclude": true, "isInclude": false}}`. With `isExclude` the listed markers are removed; with `isInclude` only the listed markers are kept; an entry with neither flag set does not filter.

Its permission record must be linked to the reading group. It is provisioned linked to the guest group, so a site usually has it, but an instance that predates the route may not.

→ `mcp/docs/api/content-api-permission-rules#the-five-rules-and-what-each-one-opens`

## Which kinds the admin side accepts

`types` is a closed vocabulary, and a name outside it answers `400` naming `types`. Whether that message also lists the accepted names depends on the instance version, so read them here:

```text
pages items blocks forms orders discounts collections filters
users user_groups users_auth_providers admins
menus events subscriptions workflows slides templates
attributes attributes_sets item_relations_templates
payment_accounts ai_provider_accounts custom_modules files
```

They are not the names of the entities' own routes, and a near neighbour is not accepted: `modules` and `form_data` are not kinds, and item statuses and order statuses are not searchable at all. A `400` here is a name to correct, never a sign the kind was refused for want of a permission — an unreachable kind is dropped in silence instead.

Drilldown mode is the exception that makes reachability visible. `limit` with a single `types` value answers `400 Drilldown mode (limit/offset) requires exactly one accessible type` when that kind is not reachable for you, and `200` when it is, whether or not anything matched. That is the cheapest way to tell "nothing matched" apart from "you cannot search this".

## Which kinds an administrator can reach

A kind is searched for an administrator only when both of these hold, and otherwise it is dropped in silence:

- the admin panel section that owns the kind is among the administrator's sections;
- the administrator holds the read key that the kind's own read routes require: `pages.get` for `pages`, `menu.get` for `menus`, `settings.attributesSets.get` for `attributes_sets` and `attributes`, `catalog.items.get` for `items`, `blocks.get` for `blocks` and `slides`, and likewise for every other kind whose reads are keyed.

Search never shows a title the administrator could not open: if reading the record by id answers `403`, the kind is absent from search too. Granting the section alone is not enough. `templates`, `ai_provider_accounts` and `custom_modules` need no key, because their reads need none.

→ `mcp/docs/api/admins-and-permissions`

## Settings records the admin search also finds

Six of those kinds are not content but configuration, and they behave alike:

| Kind | Found when the admin can reach |
|---|---|
| `filters` | the filters section |
| `payment_accounts` | the payments section |
| `ai_provider_accounts` | the platform settings section |
| `custom_modules` | the platform settings section |
| `users_auth_providers` | the users section |
| `item_relations_templates` | the catalogue section, **and** holds `catalog.items.get` and `catalog.items.updateRelationTemplate` |

Each of them also needs its read key, as above: `filter.get`, `payments.accounts.get`, `usersAuthProvider.get`; the two platform-settings kinds need none. Relation templates want two keys, the catalogue read and the right to edit templates, and without either the group is dropped in silence rather than refused. An administrator with no sections at all finds nothing anywhere.

**Only the title and the identifier are matched.** The stored configuration of an account — its keys, its secrets, its connection settings — is never searched and never returned, so a credential cannot be found through search even by an administrator who could read the record itself. Searching for a value you know is in there answers nothing, and that is the feature working.

`custom_modules` covers the modules an instance had uploaded to it. The built-in sections of the admin panel share those identifiers and are **never** returned, so searching `settings` or `catalog` under that kind answers nothing on every instance.

An item carries `type`, `id`, `identifier`, a `title` where the record has one, `matchedField` saying whether the hit was on the title or the identifier, and `isVisible` for the kinds that can be hidden — which `visibility` then filters on, exactly as it does for content.

## What global search never finds

- **File names.** Nothing is matched by the name of a file, and the attribute types that hold files, images, groups of images, JSON and captcha values are excluded from matching.
- **Fields marked as passwords.** Excluded from every mode.
- **Values of hidden attributes.** An attribute with `isVisible: false` in its attribute set finds no record of any kind, for every administrator. For users the sign-up form of their own provider decides, so one marker can be searchable for some users and not for others. The attribute itself is still found by its title under the kind `attributes`.
- **Content in another language.** It does not translate.
- **Anything unindexed.** What is searchable follows the same indexing rules as everything else.

For a public site that must find a document by what is written inside it, the texts still have to reach an index of the project's own — decide that early, because the public search will not grow into it.

→ `mcp/docs/api/file-content-search#a-result-is-a-whole-file-and-not-a-fragment` · `mcp/docs/api/index-attributes#what-an-index-attribute-is`

## The text inside documents is its own admin group

The admin address does search the **text inside** attached documents, under the kind `files`. The public address never does.

The group is separate from every other kind because its unit of result differs: an item is a **file**, not the record it hangs on. One document can be referenced by several records, and one record can carry several documents, so folding one into the other would lose either the document or the reference. An item carries the file, a title falling back to its storage key, and a fragment of the matching text.

Three conditions decide whether the group appears, and none of them answers an error:

- `files.contentSearch`, the same permission the standalone document search needs. Without it the kind is dropped from `types` like any other unreachable kind.
- The document-search section being reachable for that admin. Sections the admin cannot reach are left out of the search, so two admins can get different results for the same query.
- The plan including document search. Outside it the group is simply absent rather than refused — a `403` here would take down the whole search answer.

Everything the standalone search does applies to this group too: the settings that gate matching by meaning and by similar words, the fragment arriving with control-character marks rather than markup, and processing having to be enabled for anything to be there at all. It is a second entrance to one search, not a second search.

→ `mcp/docs/api/file-content-search#finding-a-document-by-meaning-or-past-a-typo`

## Results tell you what matched

A result identifies the entity, its kind, and which field the match came from. Use that: an item matched on its title is a different signal from one matched on a description fragment, and the field tells you whether the match is the one the human meant.

## Searching one kind by title alone

Each of pages, blocks and items also carries a quick search — `GET /api/content/pages/quick/search?name=…&langCode=…` — which matches the title in the requested language and returns identifiers and titles, nothing else. It takes `name`, not `q`, and on pages an optional `url` narrows it to one branch.

It is the cheap answer to "find the page called roughly this" and it does not cap its answer in groups of five.

On items the public quick search leaves out items with `isVisible: false`, so an empty answer for a hidden item does not mean the item is gone. The admin `GET /api/admin/items/quick/search` still returns hidden items; use it to confirm one exists.

## Semantic search over one kind of entity

Separately, seven kinds carry a `POST /{kind}/vector/search` route that matches by meaning rather than by word — items, pages, orders, users, discounts, admins and form data. It answers the question the word search cannot: "something like this", where the human's wording and the stored wording share no words.

**It exists on the Content API only.** Every admin variant of the address answers `405`, for all seven kinds, so this server cannot run a search by meaning at all. The call goes to the public address with an application token, exactly as the site would make it — and it is granted to the guest group by default:

```bash
curl -X POST "https://your-instance.example/api/content/pages/vector/search?langCode=en_US" \
  -H "x-app-token: <application token>" -H "Content-Type: application/json" \
  -d '{"queryText": "how do I buy past service"}'
```

**The address has a slash: `/vector/search`.** `/vector-search` with a hyphen is not an address at all and answers `404`. Read that `404` as a typo, never as "this instance cannot search by meaning" — it is the one mistake that turns a working capability into a feature you tell a customer they cannot have.

## Reading a semantic search answer

The answer is `{ "items": [...], "total": n }`, and a `POST` that worked answers `200` or `201` — accept either. All seven kinds add `indexReady`: `false` separates an empty answer from a kind nothing has been indexed for yet, and comes back at once. Two optional fields appear only when they apply: `lexicalOnly: true` and `langCode`, both explained below.

- `queryText` is required, up to 512 characters. `limit` defaults to 30 and `offset` pages, both as query parameters alongside `langCode`.
- `total` counts the matches the caller is allowed to read, before paging, and is itself capped by `maxHits` — 100 by default, 500 at most. A record the caller cannot read is left out before that cap is applied: it neither takes one of the `maxHits` places nor adds to `total`, so even `maxHits: 1` returns the best readable match.
- `vectorDistanceThreshold` tightens or loosens the match, from 0 to 2, lower being stricter. The bound is inclusive: a match exactly at the threshold is kept, so `0` returns exact matches. Every item of every one of the seven kinds carries its `distance` — the measure of how close the match is, where 0 is identical in meaning and larger is further away. Nothing has to be asked for in the body to get it.
- **It matches by meaning and by words at once.** A record that contains the words of the query comes back even when its `distance` is above the threshold, ranked together with the matches by meaning. An unrelated string usually comes back empty, but still rank on `distance` and cut the tail yourself rather than relying on an empty answer.
- **`distance` is on the scale of the instance's own model, and the model follows the instance's plan.** A threshold tuned on one instance does not carry over to another, nor across a plan change. Leave `vectorDistanceThreshold` out to get the instance's own calibrated default.
- `fallbackDefaultLocale: true` in the body covers a language nothing has been indexed in yet: the search runs over the instance's default language instead, the answer carries `langCode` with the language it searched, and the items are still returned in the language you asked for. It is off by default, so without it such a language keeps answering `indexReady: false`.
- The search covers **the whole instance**. There is no site, branch or parent parameter, so a project holding several sites gets all of them back and must narrow the results itself.
- Form data follows what the caller may read. Submissions of a private form never come back. Of the rest, only submissions in `sent` or `approved`, or with no status, are returned; `moderation`, `banned` and `deleted` are left out. When the form's binding limits visitors to their own data, a signed-in visitor gets only their own submissions and a guest gets none.
- Hidden pages (`isVisible: false`) never come back, and `total` does not count them. Submissions of a hidden form are left out the same way.
- Orders are the signed-in user's own: another user's orders never come back and are not counted in `total`.
- Discounts follow what the caller can use right now: a discount outside its start and end dates, or a personal discount for user groups the caller is not in, never comes back and is not counted.

When matching by meaning cannot run — the capability is unavailable for a moment, the instance is still preparing its records after a plan change, or that part of the search takes too long — the call still answers `200`, with `lexicalOnly: true`: the items are word matches only and each carries `distance: 1`. It is a normal, possibly less complete answer, not an error; do not retry it in a loop. Only when the word search itself takes longer than a few seconds does the call answer `503` — retry later or fall back to a filtered listing rather than rewriting the body. A `405` with a JSON body is the other answer entirely, and means you sent it to the admin address; a `405` with an HTML body on the public address is the instance under load, and the same request succeeds when resent after a pause.

Match quality follows what has been indexed, so a kind whose content was loaded recently can return less than you expect while the rest of the instance behaves normally.

→ `mcp/docs/api/index-attributes#why-a-search-by-meaning-finds-nothing-for-a-kind`

## Finding which attribute holds a value

To learn which attribute of which kind of record holds a value, rather than which records match, use the attribute value mode of the admin search.

→ `mcp/docs/api/attribute-value-search#what-one-row-of-the-answer-means`

## Using it well

1. Ask the human for the exact wording they saw, not a paraphrase.
2. Restrict to the kinds that make sense, and pass the locale explicitly.
3. Read `hasMore` before you report a count.
4. Take the identifiers from the results and read the entities properly.
5. If nothing matches, try the entity's own listing with a filter, or the search by meaning, before concluding the thing does not exist.

## Common mistakes

- **Calling the parameter `query` or `name`** and reading the `400` as a wrong address.
- **Reporting "the search returns five results"** as a defect. It is the default group size.
- **Sending `limit` without a single `types` value.** That is the drilldown `400`.
- **Expecting documents in the results.** File-bearing attribute values are never matched.
- **Reading a `400` on `types` as a refusal.** It is a name outside the vocabulary; a refused kind is dropped silently.
- **Expecting a settings record to be found by what is configured in it.** Only its title and identifier are matched.
- **Looking for an admin panel section under `custom_modules`.** Only uploaded modules come back.
- **Typing `/vector-search`** and concluding from the `404` that search by meaning does not exist.
- **Sending a search by meaning to the admin address.** Every kind answers `405` there.
- **Publishing semantic results unfiltered.** Hidden pages are among them.
- **Treating either search as a complete set.** Both are capped by design.
