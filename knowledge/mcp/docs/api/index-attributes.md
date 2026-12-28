# Index attributes and when a value becomes searchable

An attribute has to be marked as indexed before it can be filtered on, sorted by, or found through search. Everything in this document follows from that.

The second half answers the question that brings most people here: why a value you just wrote is not in a list yet.

→ `mcp/docs/api/filters` · `mcp/docs/api/attribute-sets`

## What an index attribute is

An ordinary attribute holds a value on an entity. An **indexed** attribute additionally participates in querying: it can appear in a filter, in a facet, in a sort, and in search results.

Marking an attribute as indexed is a decision about the content model, not an optimisation. Attributes nobody queries do not need it; attributes a site filters on do.

## Declaring an attribute as indexed

The setting lives with the attribute in its attribute set. Find the operations with:

```text
cms_api_search { "query": "index attributes" }
```

When an attribute becomes indexed, existing values have to be picked up before they are queryable. That is not instantaneous on a catalogue of any size — expect a delay between the change and the data being fully usable, and verify with a query rather than assuming.

## When a written value becomes searchable

The line is between the **admin side and the public side**, not between one entity and a list.

An admin read reflects your write immediately — by id, and in an admin listing once the listing catches up, a few seconds later.

Every public Content API read lags by those same seconds, and that includes reading the one entity you just wrote by its address. So the read a site makes is not a way to confirm a write that has just gone in.

```text
write a page            → 200
admin read by id        → the new value, immediately
public read by url      → the previous value, for a second or three
public read by url      → the new value
```

Both answers are correct. They are two projections, and one of them catches up.

A second or three is the picture on an instance with little else going on. It is not a bound: on a loaded one the same wait has been measured in minutes, and longer again for an entity that is new rather than merely changed.

Check with a **paused read**, and do not repeat the write — a second write is never what a lagging read needs.

→ `mcp/docs/api/index-attributes#how-to-tell-when-a-value-is-public`

## A new attribute key is absent until it holds a value

An attribute you have just added to a set does not appear in the public answer at all until some entity has a value written into it. The key is missing rather than empty, and waiting does not bring it out.

That reads exactly like "the API does not have this field", and the conclusion people draw from it — that the write has to be repeated, or that the platform needs working around — is wrong both times. Write a value, wait, read again.

→ `mcp/docs/api/content-api-reads#why-a-public-read-still-shows-the-previous-value`

## Why a value you just wrote is missing from a list

In order of likelihood:

1. **Timing.** You looked too soon. Re-read by id on the admin side to confirm the write landed, then look again.
2. **The attribute is not indexed.** A filter on it matches nothing, silently.
3. **The attribute map was one level deep.** The write was accepted and stored nothing. Reading by id shows the attribute empty — this is the check that distinguishes it from timing.
4. **Wrong locale.** Values are locale-keyed; you may be reading a language you did not write.
5. **The response was truncated.** Your item may be beyond the cap. Check for a `_truncated` envelope.

## What not to conclude and what not to do

Do **not** repeat the write. A missing entry in a list is not evidence that the write failed, and a repeated create produces a duplicate that consumes the instance's record quota and has to be cleaned up by hand.

Do not conclude the field does not exist. The admin read by id is the authoritative and immediate one; a public read that disagrees with it is behind, not right.

Do not add retry loops that re-send writes. Retry the **read**, if anything.

→ `mcp/operating-rules#a-read-straight-after-a-write-can-lag`

## What isSync tells you and what attributeValues does not

Attribute values are published a moment after the write that carries them, and the boolean `isSync` on an item read is how you tell whether that has happened for the locale you asked for.

| `isSync` | What it says about the requested locale |
|---|---|
| `false` | A newer version of the values is on its way: they have never been published, or the copy you would read is older than the latest write. Read again. |
| `true` | Nothing is on its way — the published values match the latest write, or the locale declares none at all. |

`true` is therefore conclusive and `false` is the only value that means "wait". Read it on the **admin read by id**, which answers with `attributesSets` — your values exactly as you wrote them, present from the first read whatever the flag says. Values in `attributesSets` beside `isSync: false` is the ordinary picture a second after a create: the write landed, the published copy has not caught up.

An edit counts, not only the first publication. Changing a value on an item that is already published — or adding keys to its attribute set and filling them — turns the flag back to `false` until the new version publishes. So a populated `attributeValues` is not evidence on its own: beside `isSync: false` it is the previous version, and it can be missing keys you have already written successfully. Treat any read carrying `isSync: false` as provisional, whatever is in it, and judge completeness only once the flag is `true`.

A locale you never wrote answers `true` as well, because it declares nothing to publish. So `isSync` is per locale, not per item, and asking about a language the item has no values in is not a way to learn anything about the one it does.

On a public read, where the values arrive as `attributeValues`, the same flag splits an empty one: `attributeValues: {}` with `isSync: true` means the locale genuinely declares no values.

→ `mcp/docs/api/items#listing-items`

## An unpublished item can be missing rather than empty

Until publication catches up, the public side may not carry the item **at all** — the read by id answers `404` and the catalogue listing does not count it — rather than carrying it with an empty `attributeValues`. Which of the two you see depends on the instance, and nothing in either answer says which.

That `404` is the trap. It reads exactly like a create that failed, and it is not one: confirm with the admin read by id, which shows the item and its `attributesSets` immediately. Never repeat the create over it — you get a duplicate and the original publishes a moment later anyway.

`false` is also not guaranteed to become `true`. Where the attribute set is configured so that nothing in it is indexable, it stays `false` for good. Bound the loop by a small number of attempts with a pause between reads, then stop and report what is still `false` — do not keep reading, and do not rewrite the values to provoke it.

## Reading indexed values back

There is an operation returning the distinct values an indexed attribute currently holds across the catalogue. Two good uses:

- checking a filter value exists before sending a filter that would otherwise return nothing;
- seeing what a facet on a site will actually offer.

## Why a search by meaning finds nothing for a kind

Global search and the per-kind `POST /{kind}/vector/search` routes match by meaning, and a kind whose records carry no vector answers global search with nothing at all. A per-kind route answers it with word matches only and says so with `lexicalOnly: true`.

On a per-kind route the answer itself says which of the two it is: it carries `indexReady` beside `items` and `total`. All seven kinds do this — pages, discounts, users, admins, orders, form data and items. `true` means that kind and locale are covered and nothing matched the wording. `false` means nothing is covered there yet and no matching was attempted — report it as "this kind is not covered yet", never as "no results", and expect it back at once where a real search takes noticeably longer. The field follows the locale you asked for, so a kind covered in one language can answer `false` in another.

Global search does not carry the field. For it, the coverage report below is the way to tell an uncovered kind from a genuine miss.

`IndexAttributeController_getHealth` — `GET /index-attributes/health` — reports it per kind under `sinks.vectors.byTable`, with an entry each for pages, discounts, users, admins and orders. It requires `settings.index.manage` and answers `403` without it (`mcp/docs/api/admin-permission-catalog#which-key-starts-or-stops-a-full-reindex`):

```json
{ "sinks": { "vectors": { "byTable": {
    "pages": { "total": 14, "eligible": 14, "vectorized": 0,
               "missingSample": [1, 38, 39] } } } } }
```

`total` counts the records. `eligible` counts those carrying enough text to produce a vector — a record with no title and no usable attribute cannot. `vectorized` counts those that have one, and `missingSample` lists up to fifty ids that ought to and do not.

`eligible` above `vectorized`, or a non-empty `missingSample`, means the coverage is behind. Say so and name the kind. Rewriting the entities does not close the gap and a second search does not either; the platform's hourly maintenance pass does — it fills in only the records that have no vector yet. Expect the gap gone within about an hour. If the same ids are still listed after two passes, report that rather than waiting longer.

After the instance's plan changes, the instance prepares every record again for the model of the new plan: `vectorized` drops and climbs back while that runs, and the per-kind routes answer with `lexicalOnly: true` until a kind is nearly done. On a large catalogue that takes hours, not minutes.

The `vectorized` and `total` sitting beside `byTable` count items alone. Read the per-kind entries instead — the two outer numbers can look complete while a whole kind is uncovered.

→ `mcp/docs/api/global-search`

## Bulk changes take proportionally longer

Importing or updating many entities at once means the queryable side lags by more than seconds. Verify a bulk change by sampling — read a handful of entities by id, then check the listing once, rather than polling the listing repeatedly.

## How far behind the instance is right now

Before a bulk write, ask how much indexing work is already pending. `IndexAttributeController_getQueueStats` — `GET /index-attributes/queue-stats` — answers it, and the same object comes back as `queue` inside `GET /index-attributes/health`. The counters need no permission key; the health read requires `settings.index.manage`:

```json
{ "queue": "...", "waiting": 1495, "active": 2, "completed": 23,
  "failed": 184, "delayed": 1, "paused": false, "lagSeconds": 5400 }
```

`lagSeconds` is how long the oldest item still pending in this stage has been waiting. `null` means nothing is pending.

It is a measure of the backlog and not a forecast of anything. It does **not** say when a value you write now reaches the public read: on a loaded instance a value written to an entity that was already public has been measured fully public within ten minutes while `lagSeconds` stood above 90,000 — twenty-five hours — and the figure grew over that same interval rather than falling.

`waiting`, `active`, `completed`, `failed` and `delayed` count pending and finished work. `paused` says whether the work is stopped altogether — that is the one field that means indexing is not progressing. `queue` is a label naming which work these numbers cover; treat it as opaque and never parse it.

A large `lagSeconds` is a reason to add less work — to split a bulk write, or to hold it — because every write joins the end of the backlog. It is never a reason to wait a particular length of time, and never a reason to repeat a write that has not shown up yet.

## How to tell when a value is public

By reading the public endpoint, and by nothing else. No figure this API answers with tells you, and `lagSeconds` is the one most often mistaken for it.

So poll the read a visitor makes, with a pause between attempts and a bounded number of them, and let the answer decide. Two cases behave differently and neither follows the backlog:

- A value written to an entity that is **already public** is typically served long before the backlog drains. It can be in some reads before others while the change spreads, so a single read without it is not evidence that nothing is coming.
- A **brand-new** entity has to be published before any read of it answers at all, and on a loaded instance that has been measured at tens of minutes, after which its values arrive together. Ten minutes of polling is not grounds to call the write failed.

When the polling runs out, confirm on the admin read by id and report it as written and not yet public — never as a failed write, and never by writing again.

→ `mcp/docs/api/content-api-reads#why-a-public-read-still-shows-the-previous-value`

## The counters cover one stage and not the whole of indexing

These numbers describe one stage only: the one that makes written values queryable. Getting a value into the copy that search reads is separate work, and nothing about it appears in these counters.

So counters that do not move are not evidence that indexing has stopped. In the very same minute, entities can be going into search normally. `failed` accumulating is likewise a count of past failures, not a statement about now.

Judge progress by `GET /index-attributes/health` instead, which reports it per kind of entity:

```json
{ "pages": { "attributes": 2, "attributesInIndexCount": 2, "isProblem": false,
             "lastIndexedAt": "2026-09-30 14:08:22.667257+00" } }
```

`lastIndexedAt` moving forward is what says work is being done for that kind, and `attributesInIndexCount` closing on `attributes` is what says it is caught up. Read those two, for the kind you actually wrote to, before reporting that indexing is stuck.

→ `mcp/docs/api/import`

## Common mistakes

- **Filtering on a non-indexed attribute** and reading the empty result as "no matches".
- **Re-writing after a list looks stale.** Read by id instead.
- **Re-writing after a public read looks stale.** It lags the admin read; wait and read again.
- **Reading a new attribute key as unsupported** because the public answer does not carry it. Write a value into it first.
- **Verifying a bulk import by refreshing a listing.** Sample by id.
- **Starting a bulk write without checking the backlog.** Read `lagSeconds` first.
- **Waiting out `lagSeconds` before checking a write.** It measures the backlog, not the time to publication. Read the public endpoint instead.
- **Reading unmoving queue counters as indexing being stuck.** They cover one stage. Check `lastIndexedAt` per kind before concluding anything.
- **Assuming indexing is instant after marking an attribute.** Existing values are picked up progressively.
- **Reading an empty search by meaning as no match.** Check the coverage for that kind first.
- **Reading an empty `attributeValues` as "this item has no values".** Look at `isSync` before concluding either way.
- **Reading a `404` on the public side as a failed create.** The item may not be published yet; confirm on the admin read by id.
- **Polling until `isSync` turns `true`.** It may never turn. Bound the attempts and report what is still `false`.

→ `mcp/docs/api/verification-recipes`
