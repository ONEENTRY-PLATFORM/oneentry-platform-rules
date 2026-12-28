# Attribute sets

An attribute set is the schema attached to an entity: which custom fields it has, of which types, with which markers. You cannot write attribute values correctly without reading the set first.

This is where most failed payloads on this API come from, so read it before your first item or page write.

→ `mcp/docs/server/payload-conventions#attributessets-is-two-levels-deep` · `mcp/docs/api/attribute-types`

## What a set is

A named collection of attributes, belonging to an **attribute set type** that says what kind of entity it can be attached to — items, pages, blocks, forms, orders, users, groups, events, admins, discounts.

An entity references a set by `attributeSetId`. Every attribute in that set is a field the entity can carry.

## Read the set before building a payload

```text
cms_api_search { "query": "attributes sets", "mutating": false }
```

From the set you need three things per attribute: its **type** (`string`, `integer`, `image`, `list`, …), its numeric **id**, and its **marker**. The first two build the payload key; the marker is how the attribute is identified in the admin panel and in Content API responses.

The fastest way to see a correct shape is to read an existing entity of the same kind and copy the structure of its attribute object.

## The value key is type and id

Inside `attributesSets` the key is the attribute's type followed by `_id` and its numeric id:

```json
{ "attributesSets": { "en_US": { "string_id42": "SKU-1", "integer_id43": 7 } } }
```

`string_id42` is the attribute of type `string` with id 42. You cannot construct these from markers, and you cannot guess the ids — they come from the set.

## Reading one value by its attribute marker

There is one route that addresses a value by marker instead, and it is the only way to read a value without holding the set. `AdminSystemController_getOneAttributeValue` — `GET /system/attribute-value/{type}/{id}/{marker}`:

```json
{ "marker": "price", "attributeType": "float", "value": "12.0" }
```

`marker` is the attribute's **identifier inside the set** — not the `<type>_id<id>` key and not a position in the schema. The route resolves it against whatever set the record itself carries, which is why the caller does not need to know that set. `langCode` is a query parameter and falls back to `en_US` when omitted.

`type` is a closed list: `items`, `pages`, `blocks`, `forms`, `events`, `templates`, `admins`. Any other value answers `400`. Users, orders, discounts and template previews are not reachable this way — read those entities whole.

Two answers look alike and mean different things:

- `value: null` beside a real `attributeType` — the attribute is in the set and holds nothing for that locale.
- `value: null` beside `attributeType: null` — the record carries **no attribute set at all**. Nothing is missing and nothing is wrong.

An id no record has answers `404`, and so does a marker that neither the record's current set carries nor any stored value in the record sits under. That `404` is what protects you from a typo in the marker, and it is absent in the second case above: on a record with no set, *every* marker answers `200` with both fields `null`, invented ones included. Do not read one of those as "this attribute is empty".

The value comes back in the shape its type uses, not flattened to a string: a number stays a number, and a date, a list entry and an image are objects here.

Being authenticated is not enough. Reading a value of `admins` requires `admins.get` and reading a value of `pages` requires `pages.get`; the other sections answer to any authenticated admin. The requirement is not published in the catalog, so the local pre-check has nothing to compare and the call goes out — a `403` here means the key, not the marker.

There are marker-addressed **writes** under `/system` as well, one for a single record and one for several. They are the counterpart of this read and not of an ordinary entity update: they name the set explicitly and take values as a locale-keyed list of marker, type and value. Read their shape with `cms_api_describe` before using one, and reach for the entity's own update when you are changing more than an attribute.

Both writes require the update permission of the section named in `type` — the same key as an ordinary update of that entity: `catalog.items.update`, `pages.update`, `blocks.update`, `forms.update`, `events.update`, `settings.templates.update`, `settings.templatePreview.update`, `admins.update`. The multi-record write carries a `type` per item and is refused whole, changing nothing, when any one of them is not permitted.

Everything else in this document still holds. `attributesSets` on the entity itself is never keyed by marker, and no amount of marker support on these routes changes that.

## A value left from a set the record no longer uses

Pointing an entity at a different `attributeSetId` starts its attributes afresh. Attribute ids restart in every set, so `string_id12` of the previous set and `string_id12` of the new one are unrelated attributes; the update therefore does not carry values across. Each locale in the body is decided on its own:

| the locale in your `attributesSets` | what is stored for it |
|---|---|
| every value in it equals what the record already held | nothing — the locale is emptied |
| at least one value differs, or a key is new | the locale exactly as you sent it |
| the whole field is left out | nothing, in every locale |

So the plain "read, change the set, send it back" update clears the values, and that is intended. To fill the new set in the same call, send only its own attribute keys: a locale with one new value and the rest echoed is stored whole, echoes included. If the new values happen to equal the old ones exactly, that locale is emptied; send them again in a second update, when the set no longer changes.

An admin whose field rules restrict an attribute of the current set cannot move a record that holds a value of it to another set: the update answers `403` and nothing is stored.

A record changed to another set earlier may still hold values from the previous one, and reads may keep returning them under its markers. The admin panel shows only the current set, so such a value can be live on a storefront and absent from the panel.

The marker-addressed read reaches it: a marker the current set does not carry answers `200` with the value still stored for it. The counterpart clears it — `AdminSystemController_clearOneAttributeValue`, `DELETE /system/attribute-value/{type}/{id}/{marker}`, answering `true`:

```text
GET    /system/attribute-value/pages/113/body?langCode=en_US  → 200, the stored value
DELETE /system/attribute-value/pages/113/body?langCode=en_US  → 200, true
GET    /system/attribute-value/pages/113/body?langCode=en_US  → 404
```

The `DELETE` is a content change, so it asks for the section's **update** permission — `pages.update` for the example above, `admins.update` on an admin — and never a delete permission: the value goes, the record stays.

One `<type>_id<id>` key can belong to a live attribute of the current set and to a different marker of a previous one. A key the current set claims is live content: the previous set's marker answers `404` for it and the `DELETE` refuses it. Change that value through the current set's own marker instead, and read the current set before concluding a value is a leftover.

## Two levels always

The outer key is a locale code, the inner key is the attribute key. Both levels are required, on every write, for every attribute — including ones whose value is not really language-dependent.

A single-level map is the trap worth memorising: it is **accepted**, the call answers 201, and the attributes are stored empty. Nothing warns you. Read the entity back by id after every write that touches attributes.

→ `mcp/operating-rules#attribute-values-are-two-level-and-locale-keyed`

## attributeSetId and the set type id

Two different numbers:

- **`attributeSetId`** — which set the entity uses. Read it from an existing entity of the same kind, or from the sets listing.
- **the set type id** — which audience the set belongs to. It is instance data with no fixed value, and there is no lookup you can hardcode against.

Both differ between instances. Resolve them against the instance you are connected to, every time.

## Attribute set types are provisioned

The set types themselves — for items, pages, blocks, forms, users, groups, orders, events, admins, discounts, and a system one — come with the instance. Their names are **not unique**, so creating a duplicate succeeds silently and leaves an ambiguous type that resolution by name will then pick arbitrarily.

Resolve by name and use what is there. Never create a set type.

→ `mcp/docs/api/baseline-data#attribute-set-types-and-field-types`

## Create a set or an attribute

Creating a *set* is a normal operation: it is customer data, not baseline data. Creating an *attribute inside a set* is normal too, and it is how new fields appear on an entity kind.

Before you do either:

- Check whether a suitable set already exists. Entities of one kind usually share one set, and a second set fragments the content model in a way that is awkward to undo.
- Choose the attribute type from the closed list; there is no way to add a type.
- Pick a marker that reads well in the admin panel — humans see it. The set's `identifier` is required, starts with a letter and holds only letters, digits, `_`, `.` and `-`; anything else answers `400`, and a marker another set already has answers `409`.
- Send `typeId` as the integer id of an existing set type. Any other value answers `400`.
- Give every attribute an `identifier`. It is the marker; a definition without one answers `400` and names the attribute. It starts with a letter and holds only letters, digits, `_` and `-` (no dot), and no two attributes of one set may share it. A malformed or repeated attribute marker answers `400`.

Updating a set re-checks only the markers the update changes or adds. A set stored with markers outside these rules can still be saved with those markers left as they are.
- Key it `attribute<id>` inside `schema`, never by its marker — next section.

Dry run first, and read the set back to confirm the attribute's id before writing any values against it.

## The schema key is attribute and the id

Inside `schema`, each attribute sits under `attribute` followed by its numeric `id`. The marker goes in `identifier`, never in the key:

```json
{ "attribute1": { "id": 1, "type": "string", "identifier": "page_title",
  "position": 1, "isVisible": true, "localizeInfos": { "en_US": { "title": "Page title" } } } }
```

A schema keyed by marker is accepted on create and update, and answers success. The admin panel then cannot open any attribute of that set: the attribute's page lands on the not-found page. Content API reads are unaffected, so only the admin panel shows the damage.

Give every attribute an integer `id` unique within the set, key it `attribute<id>`, and after the write read the set back and confirm each key matches its `id`. An `id` that is not a positive integer, or that two attributes share, answers `400`.

An attribute sent without an `id` is accepted and gets one: a new attribute the next free number, one already in the set the number it had. The key you sent is kept as it was, so it may no longer match. Take the assigned ids from the set you read back, before you write any values.

## An attribute definition is locale keyed too

The locale level is not only for values. Inside a set, an attribute's own localized fields are maps keyed by locale code first:

```json
{
  "type": "string",
  "identifier": "first_name",
  "localizeInfos": { "en_US": { "title": "First name" } },
  "validators": { "en_US": {
    "requiredValidator": { "strict": true },
    "stringInspectionValidator": { "stringMin": "3", "stringMax": "20" } } },
  "additionalFields": { "en_US": [
    { "marker": "placeholder", "type": "string", "value": "Your name" } ] }
}
```

The bounds are **strings**, not numbers, and an unset one is `""` rather than absent. `listTitles` and `additionalFields` are locale-first too — `additionalFields` a list per locale, each entry carrying its own `marker`. What sits **inside** a list option is not: an option's extra value is flat.

→ `mcp/docs/api/list-options-and-extra-values`

Written one level flat — `"validators": { "requiredValidator": { "strict": true } }` — creating or updating the set answers `400`, and the message names the attribute and the field. The same check covers `localizeInfos`, `listTitles` and `additionalFields`.

A plain string, number or boolean where one of these fields or `initialValue` expects an object is refused the same way, and so is a `position` that is not an integer. An integer sent as a string, such as `"3"`, is accepted.

→ `mcp/docs/api/silent-no-ops`

## The validator name comes from a fixed list

A validator name is not free text. Creating or updating a set with a name outside the list answers `400`, and the message names the attribute, the locale and the name it did not recognise, then lists the ones it accepts. That response is where to read the list — no read operation returns it.

```text
requiredValidator         trimValidator             stringInspectionValidator
urlInspectionValidator    emailInspectionValidator  checkForNumberValidator
roundingNumberValidator   booleanValidator          comparisonValidator
regExpValidator           fieldMaskValidator        checkForAGivenList
defaultValueValidator     sizeInPixelsValidator     checkingFilesValidator
minMaxDateValidator       valueValidator            checkForLettersValidator
```

Two are easy to get wrong by analogy: it is `emailInspectionValidator`, not `emailValidator`, and `checkForAGivenList` carries no `Validator` suffix.

Accepted is not the same as enforced. `sizeInPixelsValidator`, `checkingFilesValidator`, `minMaxDateValidator`, `valueValidator` and `checkForLettersValidator` are stored for the admin panel to read, and no submission is rejected because of them. The rest are checked when a value is submitted. So setting one of those five and reporting the field as validated is wrong — confirm by submitting a value that should fail.

The name check follows the locale key. A `validators` map written flat, with no locale level, is refused for being flat before any name in it is looked at, so fix the shape first and the name check then applies.

A set that already holds an unrecognised name keeps it, and nothing re-checks it until the set is written again. That write is where it surfaces: it answers `400` until the name is corrected, and the field is enforced by nothing up to that point.

## Validator values are checked too

Besides the name, three validators are checked for shape when a set is created or updated; a bad value answers `400` naming the attribute, the locale and the validator, and nothing is stored.

- `requiredValidator` and `trimValidator` take `true`, `false` or an object. A string or number is refused.
- `regExpValidator` takes an object `{ "patternValue": "<pattern>", "invert": false, "flags": [] }`. `patternValue` must be a string that compiles as a regular expression with those flags, `invert` a boolean, `flags` an array of strings. A bare string such as `"("`, an array, or a pattern like `(a+)+$` (an unbounded repeat inside a group that is itself repeated, which can hang a consumer that runs it) is refused.
- `fieldMaskValidator` takes an object whose `maskValue`, when present, is a string.

The other validators are not checked for shape. A set that already holds a value of this kind keeps it and is still served; it answers `400` the next time that schema is written, until the value is corrected.

## When a required rule is on and when it is off

`requiredValidator` is on as soon as the key is present under the locale, whatever value it carries: `true`, `{}`, `{ "strict": true }` and `{ "customErrorText": "Required field!" }` all make the field required. Submitting the form without that marker, or with an empty value for it, answers `400` and names the marker.

The one value that turns the rule off is `{ "strict": false }`:

```json
{ "validators": { "en_US": { "requiredValidator": { "strict": false } } } }
```

It is stored and returned by the public form read exactly like the four above, so seeing the rule in a read is not enough to know the field is enforced — read `strict` as well. Write it only on a field you mean to leave optional: the admin panel and the public read still present the field as required, and a blank value is accepted.

→ `mcp/docs/api/forms-and-form-data#the-order-the-errors-arrive-in`

## Two reads two answers

An attribute set can be read two ways, and they do not show the same thing:

| read | shows |
|---|---|
| the set **by id** | the raw stored schema — exactly what you sent, including a flat map |
| the set's attributes **by marker**, and a form **by marker** | the projection a site and an SDK receive, resolved for one locale |

The projection resolves each localized field for the requested locale. A flat `validators` map has nothing under that locale, so it comes back as `{}` — while `type`, `position` and `identifier`, which are not locale-scoped, come through unchanged. An attribute that looks fully populated in the raw read can therefore arrive at a site with no validators at all.

**That asymmetry is the trap.** Reading the set by id after writing shows your own flat map back to you and looks like success. It is the projection that decides whether the site sees anything.

So verify a validator through the read the consumer uses — the form by marker, or the set's attributes by marker — and check that `validators` is non-empty there. If it is empty while the raw read is full, the shape is flat: rewrite it under the locale key rather than concluding that validators are unsupported.

→ `mcp/docs/server/payload-conventions#verify-with-the-read-your-consumer-uses` · `mcp/docs/api/silent-no-ops`

## Which langCode the attribute reads accept

The reads of a set's attributes by marker, one attribute or all of them, take an optional `langCode` query parameter. Omitted, it means `en_US`. Sent, it must be a language that is active on the instance; anything else answers `400`. An empty `langCode=`, or a value that is not shaped like a language code, fails the format check, and the message reads `langCode must match /^[a-zA-Z_]{2,5}$/ regular expression`. A well-formed code that is unknown or not active on the instance gets a message that lists the active codes. The match is case sensitive.

The read returns that one language and nothing else. An attribute with no translation for it comes back with `localizeInfos: {}`, `validators: {}`, `listTitles: []`, `additionalFields: {}` and `initialValue: null`. No other language is substituted. A list that shows no options in a language needs its options written under that locale key.

The public list of sets and the public read of a set by marker accept `langCode` under the same rule, but the body does not change with it: their schema carries every language as a locale-keyed map.

```text
GET .../attributes-sets/form/attributes?langCode=xx_XX   → 400, lists the active codes
GET .../attributes-sets/form/attributes?langCode=de_DE   → 200, listTitles [] where untranslated
GET .../attributes-sets/form/attributes                  → 200, en_US
```

## Values outlive the attribute you removed

Dropping an attribute from a set clears the values entities held under its key, but not at the instant the call returns: the cleanup runs behind the write. For a short window a read can still show the removed key.

That window is what to plan for:

- do not build an update from a read taken immediately after removing an attribute — a read-modify-write can send the stale key straight back;
- when you build an update from any read, compare the keys you are about to send against the current set and drop the ones it no longer defines. This is worth doing regardless: it also protects against a set edited by someone else between your read and your write.

→ `mcp/docs/api/bulk-content-migration#read-back-every-object-you-wrote`

## Changing an attribute afterwards

Changing an attribute's **type** after values exist is the one change to treat as dangerous. Existing values were stored in the shape the old type implied, and there is no automatic conversion.

If a human asks for it, say what will happen to the existing values and let them decide. Adding a new attribute and migrating deliberately is almost always the better route.

`isInSearchVocabulary: false` on a `string`, `text` or `textWithHeader` attribute keeps its values out of public search query correction, and so does `isVisible: false`. Mind the leading `is` — a key spelled `inSearchVocabulary` is stored in the schema like any unknown key and has no effect at all. See `mcp/docs/api/search-query-correction#tuning-correction-for-a-project`.

## Reorder attributes without replacing the schema

`AdminAttributesSetsController_updateSchema` (`PUT /api/admin/attributes-sets/{id}/schema`) only changes the order of the attributes a set already has. It needs `settings.attributes.changePositions`.

Name every attribute of the set, under its schema key or as `attribute<id>`, and change nothing but `position`. Other fields may be sent unchanged or left out. Only the positions are written:

```json
{ "attribute1": { "position": 2 }, "attribute2": { "position": 1 } }
```

Any other body answers `400` and writes nothing, whatever permissions the caller holds: an attribute added or left out, any other field changed, or an empty object for a set that has attributes. To add, change or remove attributes, send the whole `schema` to `AdminAttributesSetsController_update` (`PUT /api/admin/attributes-sets/{id}`).

The route also answers `404` for an unknown set and `400` when the body is not an object of attribute objects or a `position` is not an integer.

## Copying values from one locale into another

`AdminAttributesSetsController_copyValues` — `POST /attributes-sets/{id}/copy-values` — fills one or more locales from another, for named attributes, across the records that use the set **and that the caller may change**. It needs `settings.attributesSets.update`. Use it instead of walking the records yourself.

The caller's own rights decide which records are written; the rest are skipped without an error, and `updated` counts only what was written:

- records of a section are written only with that section's update permission (`catalog.items.update`, `pages.update`, `blocks.update`, `forms.update`, `users.update` and so on);
- with a record scope on the section (`catalog.scope`, `pages.scope`, …), only records inside it are written;
- a `read` or `hidden` field rule on `attributesSets` or `localizeInfos` of the section leaves that part of each record as it was;
- an attribute in `attributeIdentifiers` that the caller may only read or not see answers `403` with `code: FIELD_DENIED` and `fields` naming it, and nothing is written.

So an `updated` lower than you expected is not a failure: read a skipped record, check the caller's permissions, and run the copy under an admin that may change it.

```json
{ "sourceLang": "en_US",
  "targetLangs": ["de_DE"],
  "attributeIdentifiers": ["title"],
  "overwriteMode": "skip_non_empty" }
```

All four fields are required. `overwriteMode` is `force` — replace whatever is in the target — or `skip_non_empty`, which writes only where the target is empty. `localizeInfoKeys` is optional and narrows which keys of the locale entry travel; omit it, or send an empty array, and all of them do.

`attributeIdentifiers` holds the markers from the set's schema, so read the set first. Every refusal here is a `400` or a `404` that names what was wrong: `sourceLang must not be included in targetLangs`, `Unknown attribute identifiers: <list>`, an empty `targetLangs` or `attributeIdentifiers`, an `overwriteMode` outside the two values, and `Attributes set <id> not found`.

## A copy can finish in the call or carry on after it

The same operation answers in two shapes, and which one you get depends on how many records use the set — never assume the first:

```json
{ "mode": "sync", "updated": 1 }
{ "mode": "queued", "jobId": "attributes-sets:copy-values:12:1712945600000" }
```

`sync` is done: `updated` is how many records were written, and reading one back confirms it immediately. `queued` is **not** done — the answer is only that the work was accepted, and `updated` is not in it.

For a `queued` answer, poll `AdminAttributesSetsController_getCopyValuesStatus` — `GET /attributes-sets/copy-values/status/{jobId}` — under the same key. It answers the job's state and progress, and the count once there is one. A `jobId` it does not recognise answers `404 Job <jobId> not found`, which is also what an id gets once the instance no longer keeps it — so poll from the time you receive it rather than much later.

Report a `queued` copy as started, not as finished, until the status says otherwise.

## Checklist before writing values

1. Read the set and note each attribute's type, id and marker.
2. Read the active locale codes.
3. Build `attributesSets` as locale → `<type>_id<id>` → value.
4. Dry run.
5. Send, then **read the entity back by id** and confirm the values are present.

→ `mcp/docs/api/items` · `mcp/docs/api/pages`
