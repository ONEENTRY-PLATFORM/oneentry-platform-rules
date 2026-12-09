# Form data retention

A form can keep its submissions forever, which is the default, or for a set number of days. Once a term is set, the instance deletes the form's submissions older than the term once a day, together with the replies under them and the files attached to them. The deletion cannot be undone.

Read this before you set `dataRetentionDays` on a form, or when submissions of a form disappear on their own.

→ `mcp/docs/api/forms-and-form-data` · `mcp/docs/api/form-submissions` · `mcp/docs/api/journal` · `mcp/docs/api/environment-transfer`

## How to set a retention term on a form

Send `dataRetentionDays` in the body of `AdminFormsController_update` (`PUT /forms/{id}`) or `AdminFormsController_create` (`POST /forms`):

- `null` keeps submissions forever, as a form does when the field was never set;
- an integer from `1` to `3650` is the term in days.

```json
{ "dataRetentionDays": 90 }
```

Any other value, such as `0`, `3651`, `2.5` or the string `"30"`, answers `400` and the stored term does not change. Read the form back with `AdminFormsController_findOne` (`GET /forms/{id}`): the admin read returns `dataRetentionDays`, with `null` for forever. The Content API does not return the field.

## Which permissions a retention term needs

Changing the field needs `forms.update`, like any other form setting. Setting a number, or changing it, also needs `forms.data.delete`, because a term deletes submissions. Without that key the update answers `403` and nothing is saved. Sending back the number the form already has is not a change and needs only `forms.update`. Setting `null` needs only `forms.update`: forever deletes nothing. Restoring a form version that changes the term needs `forms.data.delete` too, and answers `403` without it.

## How many submissions a term will delete

Before you save a term, ask how much it will remove:

```http
GET /forms/{id}/data-retention/preview?days=90
```

`AdminFormsController_previewDataRetention` answers `{ "count": 12 }`. That is the number the next daily cleanup deletes if the form keeps this term: the submissions older than `days` plus every reply under them. It deletes nothing itself. It needs `forms.get` and `forms.update`. `days` outside `1` to `3650` answers `400`. Show this number to the person who asked for the term, and save only after they confirm: the deletion is permanent.

## What the daily cleanup deletes

Once a day the instance checks every form that has a term, in every environment on its own. For each one it deletes:

- the submissions whose submission time is older than the term;
- every reply and comment below them, whatever their own age;
- the files a visitor uploaded through the Content API and attached to those submissions as file values, unless another record of the instance still references the same file. The space they took is freed. A link merely written into a text field, and a file an admin uploaded, are never deleted.

The age counts from the submission time, and editing a submission resets it. A form with no term is never touched. Submissions of an order form are never deleted by a term, and the preview answers `0` for such a form.

## How to tell that a cleanup removed submissions

Each change of the term, by an update or by a version restore, is a journal record with `journalingEvent` `formDataRetentionChanged`, action `UPDATE`, the admin who made it, and the old and new value. Each cleanup that deleted something from a form is a journal record with `journalingEvent` `formDataRetentionCleanup`, action `DELETE`, no admin, the term, and the number of submissions and files deleted. A run that found nothing to delete writes no record.

## Does a retention term travel with the form

Yes. An environment transfer carries `dataRetentionDays` with the form, so the target environment starts cleaning by the same term. A form version keeps the term too, and restoring the version restores it.
