# Searching inside attached documents

Admin-side search over the **text of files** attached to records as attribute values — a price list, a warranty, a specification. A separate surface from the entity search: its own operations, own permissions, own unit of result.

Read this when a human asks to find a document by something written inside it, or when a search that should match a document returns nothing.

→ `mcp/docs/api/global-search#what-global-search-never-finds` · `mcp/docs/api/files-and-uploads#referencing-a-file-from-an-attribute` · `mcp/docs/api/settings#changing-any-setting`

## Nothing is indexed until someone turns it on

Document processing is **off on a new instance and stays off after an upgrade**. Until it is enabled, no file is ever read, and the search answers an empty list.

Enable it in general settings, under a `fileContentSearch` section. Send the section whole: a partial body replaces the keys you send and keeps the rest, so read before you write.

Enabling it does **not** pick up files that were already attached before that moment. Coverage stays at zero, and the search stays empty, until something reprocesses them. After enabling, call `AdminFileContentController_rebuild` with `{ "scope": "missing" }` once. It finds the files already held in attribute values of the enabled owner sections and accepts them for processing. Files attached or changed later are picked up without it.

On a large instance that one call accepts the whole existing corpus at once. Warn the user before calling it there, since processing a large corpus takes a long time.

```jsonc
// PUT general settings, body
{
  "fileContentSearch": {
    "enabled": true,
    "formats": ["txt", "md", "html", "pdf", "docx", "odt", "epub", "rtf"],
    "maxCharsPerFile": 500000,
    "ownerTables": ["products", "pages", "blocks", "slides", "templates", "discounts", "forms", "events"],
    "ocr": { "enabled": false, "maxPages": 50 },
    "language": { "mode": "auto", "fixed": "english", "allowManualOverride": true },
    "search": {
      "queryLanguageMode": "auto",
      "enableInfixStage": true,
      "enableFuzzyStage": true,
      "enableSemanticStage": false
    }
  }
}
```

Turning it **off** later does not delete anything. Existing documents stay searchable; only new work stops.

Not every plan includes the feature. Sending `fileContentSearch.enabled: true` on an instance whose plan excludes it answers `403`, and the setting is left unchanged. Read `capability.tariffAllows` from `AdminFileContentController_getStatus` before you offer to turn it on: `false` there means the answer is a plan change, not a setting. Turning the switch off, and changing any other key of the section, is accepted on any plan.

## Which sections can have their files searched

`ownerTables` decides which sections are read. It accepts every section whose records carry an attribute set, because that is where a file attribute can live:

`products`, `pages`, `blocks`, `slides`, `templates`, `discounts`, `forms`, `events`, `orders`, `form_data`, `user_groups`, `users`, `admins`

The first eight are on by default. `users`, `user_groups` and `admins` are **accepted but off**, and stay off through an upgrade: the documents there belong to customers and staff, and reading them into a search index is a decision somebody makes rather than something an upgrade does. Add them only when a human asked for exactly that, and say what it means first — every admin holding `files.contentSearch` and that section can then read the text of those documents.

`orders` and `form_data` — documents attached to an order or sent through a form — are **accepted but off** for the same reason, and they carry one extra condition. Their files are not held as attribute values, so the checkbox alone covers nothing that already exists: only orders and submissions written **after** it was added are picked up on their own. To reach the ones already there, send one `{ "scope": "missing" }` rebuild after enabling the section, exactly as after first enabling processing. Without that call the search answers an empty list for a contract attached to last month's order, and nothing in the response says why. Neither section is ever searchable through the public search.

A section left out of `ownerTables` is not read at all: no index entry appears for its files, so an absent entry is the expected answer rather than a sign that processing failed. Turning the section on and then saving the record again is what creates the entry.

Each section is also filtered per admin: a result names its owner record, and both the result and that name are limited to the sections the admin can reach. Two admins can get different result counts for the same query, and neither is wrong.

## Two permissions nobody holds yet

`AdminFileContentController_search` and the index listings need `files.contentSearch`. Rebuilding and editing index entries need `files.contentIndex.manage`.

Both are **new keys that no admin holds until someone grants them**, including the first admin of the instance. A `403` here is almost always that, not a misconfigured feature.

`AdminFileContentController_getStatus` needs **neither** key and answers for any admin. Call it first: it tells you whether this instance can search file content at all, so a `403` from the search or the listings means the grant is missing rather than the feature being unavailable here. Report those two as different things — one is a grant a human can make, the other is not.

They are deliberately separate from `files.create` and `files.delete`: being allowed to upload a file is not being allowed to read the text of every document on the instance. Granting the upload permissions does nothing for this search.

→ `mcp/docs/api/admins-and-permissions#asking-for-a-grant`

## The public search is a narrower surface with the same shape

`GET /api/content/files/search` searches the same document text for a visitor. It answers the same envelope — `total`, `offset`, `limit`, `queryLanguage`, `warnings`, `items` — with the same snippet convention and the same pagination ceiling, so everything below about languages, warnings and snippets applies unchanged.

Four differences decide whether a call works:

- **`q` must be at least three characters.** Two are accepted on the admin side and answer `400` here.
- **Only records a visitor may read contribute their files.** A record hidden from the site contributes nothing, and neither does one its groups may not read. Sections the instance holds for staff and customers are narrowed to the caller: the administrator section is never searched publicly at all, and the user and user-group sections return only the caller's own records, so a guest gets nothing from them.
- **A result carries fewer fields.** `id`, `storageKey`, `extension`, `title`, `langCode`, `pageCount`, `rank`, `snippet`, `owners`, `ownersTotal` — and nothing describing the state of the index. Do not expect `status`, `isExcluded`, `truncated`, `lowConfidence`, `langSource`, `langConfidence` or `tsConfig` here; read those from the admin index listing.
- **The query is corrected first.** A typo is replaced by the word it most likely meant, the answer says so with `correctedQuery` and the warning `corrected`, and `correct=false` searches as written — see `mcp/docs/api/search-query-correction#correction-inside-the-public-searches`.
- **`ownerTables` in settings still decides.** What the instance does not process is not searchable publicly either, and the same request may be filtered further by the permission record's own section restrictions.

The route needs a permission record for its path linked to the caller's group, like every public read. Without it the call answers `403` naming the route rather than an empty list — grant it the same way as any other public route. A new instance links it to the guest group.

**Admin and public results differ legitimately and neither verifies the other.** A document found as an administrator and missing for a visitor usually means its record is hidden or closed to that group, not that the document fell out of the index. Check the record before touching anything about processing.

→ `mcp/docs/api/content-api-permission-rules#give-a-group-a-route-it-does-not-have-yet`

## A result is a whole file and not a fragment

`GET /files/search` takes `q` (two characters or more) and answers files. One file appears once however many times the term occurs inside it.

```jsonc
{
  "total": 1,
  "offset": 0,
  "limit": 10,
  "queryLanguage": { "resolved": ["english"], "source": "explicit", "candidates": ["english"] },
  "warnings": [],
  "items": [
    {
      "id": 138,
      "storageKey": "files/project/product/123/docs/9f2c.txt",
      "extension": "txt",
      "title": null,
      "langCode": "en",
      "tsConfig": "english",
      "langSource": "detected",
      "langConfidence": 0.95,
      "pageCount": 1,
      "truncated": false,
      "isExcluded": false,
      "status": "done",
      "rank": 0.07,
      "snippet": { "text": "…", "pageFrom": 1 },
      "owners": [{ "tableName": "products", "dataId": 123, "title": "Price list", "langCode": "en_US" }],
      "ownersTotal": 1
    }
  ]
}
```

`owners` is the first few records that reference the file and `ownersTotal` is how many there are in all — one document is routinely attached to many records. `title` is the document's own title where the format carries one and `null` where it does not; the original file name is not recoverable, so label a row by its owner.

Filters `extensions`, `ownerTables`, `localeCodes` and `onlyTruncated` are comma-separated. `offset + limit` may not exceed 200; beyond that the call answers `400`.

## The snippet marks matches with control characters

`snippet.text` wraps each match in `U+0002` … `U+0003`. It is **not** markup, and that is deliberate: the text comes from a document nobody on the instance wrote, so returning markup would put document content into whatever renders it.

Split the string on those two characters and emphasise the parts between them. Never hand `snippet.text` to anything that interprets markup, and never assume the matched span equals what the human typed — it will not, because matching is by word form.

## Always tell the human which language was searched

`queryLanguage` comes back on every response and is the difference between a working search and one that looks broken. A single word does not reveal its language, so the instance resolves it from the writing system of the query and from the languages the documents here are actually in.

- `source: "explicit"` — the caller passed `langCode` and it was used.
- `source: "script"` or `"facet"` — resolved from the query's writing system, then narrowed by what exists here.
- `source: "configured"` — taken from the instance setting.
- `source: "fallback"` — nothing resolved; matching is literal, with no word-form matching.

Pass `langCode` when the human tells you the language. An unknown value is refused with `400` and the message lists what this instance accepts, so read that list rather than guessing.

## An empty result that has a reason says so

`warnings` is not decoration. An empty list because processing is off looks exactly like an empty list because nothing matched, and only this field tells them apart.

- `processing_disabled` — the index is not being kept up to date. Counts may be stale.
- `query_too_common` — the query was made only of words too common to match on. Ask for a more specific term; do not retry.
- `query_language_capped` — more candidate languages than the instance will search at once. Pass `langCode` to pick one.
- `fuzzy_fallback` — nothing matched the words as typed, and these results came from similar words instead. Offer them as "did you mean", never as matches.
- `corrected` — public search only: the query was corrected and these are the results of `correctedQuery`. Show the corrected query and offer a search as written.
- `semantic_unavailable` — matching by meaning was asked for and could not run. An empty list here does not mean nothing was close in meaning; report it as a service that did not answer.
- `fuzzy_timed_out` — matching on similar words was asked for and ran out of the time the search allows. The list is whatever the exact-word matching produced, often nothing. Read it as "approximate matching did not run", never as "no close match exists".
- `infix_timed_out` — the same, for matching on part of a word.

## Finding a document by meaning or past a typo

Two kinds of matching sit behind the exact-word search, both settings in the `fileContentSearch.search` section.

`enableFuzzyStage` is **on** by default. It runs only when the words as typed matched nothing at all, and then looks for words similar to them — a query with one letter wrong finds the document instead of answering an empty list. It can never shrink or reorder a result that already has matches, which is why it is on. Results it produced carry `fuzzy_fallback`: say that the match is approximate rather than presenting it as exact.

This matching is the slowest thing a search here does, and the more document text the instance holds the likelier it is to run out of the time it is given. It is allowed to give up: the answer stays `200` and carries `fuzzy_timed_out`. Two things follow for a misspelt query. Searching each word on its own is both faster and likelier to answer, because one wrong word no longer decides the whole query. And on the public search, leave correction on — it replaces the typo before any matching runs, so it costs nothing like this does; `correct=false` gives that up.

`enableSemanticStage` is **off** by default. It matches on meaning, so a query sharing no words with the document can still find it. Three things gate it, and all three have to hold:

- `capability.embeddingAvailable` has to be true. Where it is false the stage cannot run at all, and the instance is not one where this can be offered.
- The setting has to be on. `capability.semanticStageEnabled` reports it, and `embeddingAvailable: true` with `semanticStageEnabled: false` means the instance could match by meaning and is not doing it — a different answer from "not available here".
- Documents indexed before the setting was turned on need one `AdminFileContentController_rebuild` with `{ "scope": "vectors" }`. Until that call finishes, the stage runs and finds nothing on them, which looks exactly like "nothing is close in meaning". Send it once after enabling, and read its answer as the number of fragments it processed.

With the stage on, meaning matches and exact matches come back merged in one list of files. `rank` is then computed differently and must not be compared with a `rank` from a search that ran without it — compare positions within one response, never numbers across two.

Turning either setting on or off is a change to the `fileContentSearch` section like any other: read it, then send it whole.

## Why a document you attached is not found

First check that the document has an entry at all. **No entry** means no reader ever looked at the file, and the usual cause is the owner section being absent from `ownerTables` — see the section above. An entry that exists tells a different story.

Check its entry in `GET /files/content-index` before concluding the search is at fault. Each entry carries `owners` and `ownersTotal` in the same shape as a search result, so you can open the referencing record and check the attribute value itself. Each entry also carries a `status`, and several of them mean the text was never obtained:

- `pending` — not processed yet, or the format is not enabled in settings.
- `done` — searchable. With `truncated: true` only the first part of a long document is.
- `unsupported` — the format is not enabled for this instance.
- `no_extractor` — this instance has no reader for that format.
- `too_large`, `encrypted`, `corrupt`, `type_mismatch`, `archive_rejected` — properties of the document itself. Retrying changes nothing; these are answers.
- `no_text_layer` — pages, but no text in them: a scan. Retrying changes nothing, recognition can.
- `failed` — worth one rebuild.

A `tsConfig` of `simple` means the document's language has no word-form matching here: only the exact word will match, not its other forms.

`lowConfidence: true` on an entry means the text was obtained but came out questionable — garbled encoding, run-together words. The document is searchable and ranks below clean ones. List only those entries with `lowConfidence=true`. Say so when you offer it; do not quote it as if it read cleanly.

## Making a scan readable one document or a whole slice

A document sitting at `no_text_layer` is almost always a scan: it has pages and no text in them. `AdminFileContentController_patch` takes `ocrRequested: true` for a single index entry and queues that one document for character recognition.

One document at a time is the point. Recognition costs on the order of a second per page, so turning it on for a whole corpus is days of work, while one document a human actually needs is seconds. Read `capability.ocrAvailable` first — where recognition is unavailable the call answers `400` rather than accepting work it cannot do.

`capability.ocrAvailable` only says recognition runs here. Check `capability.ocrLanguages` as well: it lists the language codes this instance can recognise, and a document written in a language outside that list comes back as text that reads as nonsense rather than as a failure. Such an entry is usually marked `lowConfidence: true` and is worse than no text at all, because it is searchable and wrong. Where the language is not covered, say so instead of queueing the document.

Recognition is much slower than ordinary reading and runs apart from it, so the rest of the corpus keeps processing meanwhile. Re-read the entry to see the outcome instead of sending the call again.

When every scan on the instance has to be read — after recognition first becomes available, say — `AdminFileContentController_rebuild` with `{ "scope": "ocr" }` asks for the whole slice at once, and queues each entry in it for recognition the way the single-entry call queues one. It takes only the documents sitting at `no_text_layer` and skips the ones excluded from search. Its answer counts the entries it actually queued, and only those entries carry the recognition request; where it queues nothing the slice stays as it was. It answers `400` in the same case the single-entry call does, when `capability.ocrAvailable` is not true. Prefer the single entry while a human is waiting on one document: the slice is charged a second per page over every scan in it.

Sending `{ "scope": "ocr" }` a second time does not ask for the same scans twice while the first request is still outstanding. A scan leaves the slice for as long as recognition has been asked for it and has not finished, so a repeat sent during a run accepts nothing it accepted before. This matters because the slice keeps a scan at `no_text_layer` until recognition finishes and finds text, and because `processing.rebuild.remaining` reaches `0` long before recognition has worked through the queue: the run looks finished when it is not. Wait and re-read the entries rather than sending the call again.

Once recognition has finished on a scan and still found no text, that scan is back in the slice. This is what makes the scope usable after the instance gains a language it could not read before, or after its reader is upgraded: send `{ "scope": "ocr" }` again and every such scan is asked for once more, without a call per document. Do not send it while the previous run is still working — you would only be waiting on the same answer. To ask again for one document on its own, send the single-entry `ocrRequested: true` for the entry you want.

A zero in the answer means nothing was taken, and nothing in the slice was changed. Recognition also needs processing enabled, the instance's recognition setting on, and space left in the index, so `{ "scope": "ocr" }` answers `201` with zero accepted while `processing.enabled` is false, `fileContentSearch.ocr.enabled` is false, or `storage.overBudget` is true. Check all three before reading a zero as "there was nothing left to recognise": clear the condition and the same call takes the slice.

The single-entry call is subject to the same conditions, and the status code alone does not tell you whether it accepted anything: while `processing.enabled` or `fileContentSearch.ocr.enabled` is false it still answers `200`, and nothing is queued. Read `ocrRequested` on the entry it returns — `true` when the request was accepted, `false` when one of those conditions refused it. A refused request leaves the entry as it was, so nothing is lost: it stays in the `ocr` slice, and once the condition is cleared `{ "scope": "ocr" }` takes it along with the rest, with no need to repeat the single-entry call document by document.

The recognition setting is **off on a new instance**, and that is the condition worth checking first. `capability.ocrAvailable` can be true — the instance is able to recognise — while `fileContentSearch.ocr.enabled` is false, and then both calls answer success and queue nothing at all. The status does not carry that setting; read the `fileContentSearch` section of general settings for it. Turn it on by sending that section whole, the way any setting is changed, and the next request queues normally.

## Attaching a document does not index it instantly

A file becomes searchable a while after the attribute value referencing it is saved — longer on a large instance. Re-read the index entry to confirm rather than attaching the file a second time; a second attachment creates a second reference, not a second attempt.

Clearing the attribute value removes the reference, and a file nothing references stops being searchable.

## Fixing a wrong language without reprocessing

`AdminFileContentController_patch` takes `langCode`, `isExcluded` and `ocrRequested` for one index entry.

Changing `langCode` sets `langSource` to `manual` and rebuilds the matching data from the text already held — the document is not read again, and a later reprocessing will not overwrite the correction. Use it when a detected language is wrong, which happens most on short documents and on documents mixing two languages.

`isExcluded: true` takes one document out of the search, leaving the file and its references alone. Use it for a document that should not be searchable by everyone who can search.

`isExcluded: false` puts an excluded document back, but not instantly: exclusion discards what was read from it, so the document is read again. The reply already shows `status: pending`, and the document becomes searchable when its entry reaches `done`. If processing is switched off at that moment, nothing reads it and the entry stays `pending`; once processing is on again, `AdminFileContentController_rebuild` with `{ "scope": "missing" }` picks it up.

Both need `files.contentIndex.manage`. If `language.allowManualOverride` is off, the language change answers `403`.

## Reading coverage before promising a search works

`AdminFileContentController_getStatus` answers what the instance can do and how much of the corpus is actually searchable.

```jsonc
{
  "capability": {
    "tariffAllows": true, "extractorAvailable": true, "extractorReason": "ok",
    "ocrAvailable": true, "ocrLanguages": ["en", "ru"],
    "formats": ["pdf", "txt", "md", "html", "docx", "odt", "epub", "rtf"],
    "embeddingAvailable": false, "semanticStageEnabled": false, "fuzzyStageEnabled": true
  },
  "processing": { "enabled": true, "queuePaused": false, "pending": 0, "rebuild": null },
  "coverage": { "files": 2, "done": 1, "failed": 0, "truncated": 0, "lowConfidence": 0, "noExtractor": 0, "unsupported": 1, "corrupt": 0, "excluded": 0 },
  "storage": { "indexBytes": 311296, "budgetBytes": 536870912, "overBudget": false },
  "languages": [{ "code": "en", "tsConfig": "english", "files": 1 }]
}
```

`coverage` counts only files that a record in a section **this admin can reach** references — exactly the rows `GET /files/content-index` lists for the same filter. Two admins can see different coverage, and neither is wrong. `done` means searchable now, so it leaves out manually excluded documents; its listing is `status=done&excluded=false`, where `excluded=false` is a filter and not the absence of one.

`embeddingAvailable` says whether matching by meaning can answer on this instance at the moment of the call. `semanticStageEnabled` and `fuzzyStageEnabled` say whether the search is using it and whether typo tolerance is on — available and in use are different answers, and only the second pair tells them apart.

`formats` is what the reader on this instance can actually read, as opposed to `fileContentSearch.formats`, which is what the instance was configured to accept. A format allowed in settings and absent from this list produces entries at `no_extractor` rather than text, so compare the two before promising that a format will be searchable. An empty `formats` means no reader answered, not a reader that reads nothing.

`tariffAllows` and `extractorAvailable` are separate on purpose and must be reported separately to a human: not on your plan and no reader available on this instance need different answers.

`extractorReason` says why reading is unavailable, and the three causes need three different answers — `extractorAvailable: false` alone sends every one of them to the same wrong place:

- `ok` — reading works.
- `not_configured` — this instance was never told where the reader is. A human with access to the instance configuration fixes it.
- `unauthorized` — the reader answered and refused the call. A shared credential does not match on the two sides; also configuration, but a different field.
- `unreachable` — nothing answered, or the reader failed. Operational, and nothing a tenant can do.

The answer also carries a `vocabulary` section about the word list behind query correction — see `mcp/docs/api/search-query-correction#is-the-word-list-up-to-date`.

Report the reason you were given rather than "unavailable". An unfamiliar value means a newer instance than you know about: say it verbatim instead of guessing. `languages` is what the documents here are actually written in — use it to offer a language choice that cannot be empty.

`ocrLanguages` is the separate answer for character recognition: the language codes this instance can recognise in a scan. It is not the same list as `languages`, which is what the already-indexed documents are written in, and it is not implied by `ocrAvailable`. A locale the instance serves may still be absent from it.

Two fields here explain a corpus that has quietly stopped growing while nothing reports an error:

- `storage.overBudget: true` — the index has filled the space allowed it. New documents are no longer accepted and stay at `pending`; everything already indexed stays searchable and nothing is deleted. No amount of reprocessing moves a document out of this. Space has to be freed, or the allowance raised.
- `processing.queuePaused: true` — processing is held on the instance itself. This is **not** the tenant's `enabled` setting and toggling that setting will not release it. Report it and stop; turning `enabled` off and on again only changes the tenant's own switch.

## Reprocessing a slice of the corpus

`AdminFileContentController_rebuild` takes `{ "scope": … }` and answers how many documents it accepted for reprocessing.

- `missing` — never processed, including files attached before processing was enabled and
  documents put back into the search while processing was off, plus every
  document a retry can still finish: failures, and documents whose format had no reader when they
  were first read. Use it after a reader becomes available on the instance — it is the bulk path
  back for that slice, and `all` is not needed for it. A document waiting for recognition is not
  in this slice — `ocr` is the scope for those, and no other scope recognises one.
- `failed` — only failures. Document properties such as encrypted or unsupported are not retried.
- `stale` — processed by an older reader than this instance now has.
- `all` — everything.
- `ocr` — every scan not currently waiting on a recognition request, excluded documents aside:
  scans never asked for, and scans whose last recognition finished and still found no text. A
  scan with a request outstanding is left alone, so a repeat sent mid-run accepts nothing it
  accepted before. The only scope that recognises anything: the others read a scan again and
  leave it exactly where it was. Needs `capability.ocrAvailable`, and answers `400` without it.
- `vectors` — fragments of already-read documents that have no meaning data yet. The one scope
  that reads nothing and queues nothing: it works through the text already held and answers when
  it is done, so its number is fragments processed rather than documents accepted, and
  `processing.rebuild` says nothing about it. One call handles a bounded slice; send it again
  while it keeps answering a non-zero number. Needed once after `enableSemanticStage` is turned
  on, and pointless where `capability.embeddingAvailable` is false — it answers `0`.
- `one` — a single document; `storageKey` is then required, and omitting it answers `400`.

`vocabulary` is **not** a scope here. Sending it answers `400` listing the scopes above. Rebuilding the word list behind query correction is its own operation, `AdminFileContentController_rebuildVocabulary`, which takes no body — see `mcp/docs/api/search-query-correction#is-the-word-list-up-to-date`.

The answer is an acceptance, not a result. Follow it in `processing.rebuild` of the status: `total` is how many documents the last rebuild accepted, `remaining` how many still wait, and `startedAt` when it began. `remaining: 0` means that run is finished. `remaining` can include other documents waiting at the same time, so it never exceeds `total`. The field is `null` when no rebuild ran in the last day. A rebuild that accepts nothing does not replace a run whose documents are still waiting, paused processing included: the status keeps that run's `total` and `startedAt`. Once nothing is waiting, the same call shows `total: 0`. Poll every few seconds, not in a tight loop, and do not start another rebuild while `remaining` is above zero.

## Common mistakes

- **Expecting results before enabling processing.** Off by default, and off after an upgrade.
- **Expecting existing attachments to appear on their own after enabling.** Run one `missing` rebuild.
- **Granting `files.create` to fix a `403`.** Uploading and reading text are separate permissions.
- **Rendering `snippet.text` as markup.** It is document text with control-character marks.
- **Hiding `queryLanguage`.** A silent language choice is how a working search gets called broken.
- **Reading an empty list without reading `warnings`.**
- **Enabling matching by meaning and searching straight away.** Existing documents need one `vectors` rebuild first, or the stage finds nothing on them.
- **Presenting a `fuzzy_fallback` result as an exact match.** It came from a similar word, not the one typed.
- **Enabling the order or form-submission section and expecting older records.** Those need one `missing` rebuild.
- **Retrying an encrypted, corrupt or unsupported document.** The status is the answer.
- **Reaching for `all` to recover documents that had no reader.** One `missing` rebuild takes them.
- **Rebuilding a scan with any scope but `ocr`.** It comes back exactly as it went in.
- **Rebuilding to clear `overBudget`.** Nothing reprocesses out of a full index.
- **Turning recognition on for the whole instance** to read one scan. Ask for the one entry.
- **Reading a recognition request as accepted while the setting is off.** Both calls answer success.
- **Treating `truncated` as success.** Only the first part of a long document matches.
- **Re-attaching a file that has not appeared yet.** That is a second reference, not a retry.
- **Paging past `offset + limit` of 200.** Narrow the query instead.

→ `mcp/docs/api/files-and-uploads#referencing-a-file-from-an-attribute` · `mcp/docs/api/index-attributes#what-an-index-attribute-is`
