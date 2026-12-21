# Barcode and QR code fields

An attribute of type `barcode` holds a QR code or a barcode as data: the text to encode and which kind of code it is. The instance stores and returns that data; it does not produce an image. A site draws the code itself, with any QR or barcode library, at the size and colour it needs.

Read this before writing a `barcode` value or rendering one on a site.

→ `mcp/docs/api/attribute-types` · `mcp/docs/api/attribute-sets`

## What a barcode value looks like

The value is an object with exactly two keys, under the attribute key `barcode_id<id>` like any other attribute value:

```json
{ "attributesSets": { "en_US": { "barcode_id1": {
    "value": "https://your-instance.example/p/1",
    "format": "qr" } } } }
```

`value` is the text to encode. `format` is the kind of code. A bare string, a list, an extra key or a missing `format` is refused with `400`, and the message names the locale, the attribute key and the expected form. `""`, `null` and an omitted value mean the field is empty — that is how a value is cleared.

## Which kinds of code are accepted

| `format` | What `value` must be |
|---|---|
| `qr` | any non-empty text up to 2048 characters, a link or plain text |
| `code128` | printable ASCII only — Latin letters, digits, spaces and symbols — up to 80 characters |
| `ean13` | exactly 13 digits, the last one a valid EAN check digit |
| `ean8` | exactly 8 digits, the last one a valid EAN check digit |

A code that cannot be drawn as the declared kind is refused with `400` on write: an EAN with a wrong check digit, a wrong number of digits, or non-ASCII text in Code 128. The message says what to change, and for a wrong check digit it states the digit expected. Compute the check digit before writing rather than sending twelve digits.

## Where the value is checked

The check runs on every entity write that carries `attributesSets` — creating and updating — on the system operation that updates attribute values in place, on filling one attribute's value across records, and on `POST /api/content/form-data`. As with the date and list checks, it only sees attribute keys built the canonical way; a value under any other key is stored as sent.

→ `mcp/docs/api/attribute-types#the-shape-checks-only-see-canonically-named-keys`

## How a site reads and draws it

The public read returns the value as the same object, next to the attribute type:

```json
{ "type": "barcode",
  "value": { "value": "4006381333931", "format": "ean13" } }
```

Pass `value` and `format` to a renderer. Search and filters see the encoded text itself, so a list can be filtered by the code.

## Before you rely on it

1. Is the value the two-key object, not the bare text?
2. Does `format` match what the site's renderer will draw?
3. For EAN, is the last digit the correct check digit?

→ `mcp/docs/api/verification-recipes#the-general-pattern`
