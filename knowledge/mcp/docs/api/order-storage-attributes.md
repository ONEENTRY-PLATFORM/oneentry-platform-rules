# Order storage attribute values

An order storage can carry attribute values of its own: data that describes the storage, kept apart from the fields each order fills in. Read this before writing attribute values on a storage, or when a storage seems to ignore the set you sent.

→ `mcp/docs/api/orders` · `mcp/docs/api/attribute-sets` · `mcp/operating-rules#attribute-values-are-two-level-and-locale-keyed`

## Two set fields on a storage mean different things

- `storageAttributeSetId` is the storage's own set. It must be a set of the orders type, `forOrders`.
- `attributeSetId` is the set of the order form bound to the storage. It is read-only: a write ignores it, and it never selects the storage's own set.

Reading `attributeSetId` from a storage and writing values for that set is the usual mistake. Those are the form's fields, which every order fills in; the storage's own values belong to `storageAttributeSetId`.

## Write the values of a storage

Send `storageAttributeSetId` and `attributesSets` on `POST /api/admin/orders-storage` or `PUT /api/admin/orders-storage/{id}`. The values are two-level and keyed by locale, like on any other record, and use the value keys of the set in `storageAttributeSetId`.

- A set of any other type, or an id that does not exist, answers `400` and stores nothing.
- `storageAttributeSetId: null` removes the set together with its values.
- Values sent while the storage has no set of its own are not kept.

Confirm a write by reading `GET /api/admin/orders-storage/{id}`: it returns both fields.

## Read the values from the Content API

`GET /api/content/orders-storage` and `GET /api/content/orders-storage/marker/{marker}` return the storage's values as `attributeValues`, keyed by locale and then by attribute marker, next to `storageAttributeSetId`. Both reads need a signed-in user.

A value you just wrote can take a few seconds to appear there. Read again rather than repeating the write.
