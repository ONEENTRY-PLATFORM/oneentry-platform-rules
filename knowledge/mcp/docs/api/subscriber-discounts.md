# Newsletter subscriber discounts

How to give a discount to customers who subscribed to a newsletter, what counts as a subscription, and how to read a user's subscriptions.

Read it before adding a `SUBSCRIBED` condition or before telling a customer why a subscriber discount does not apply.

→ `mcp/docs/api/discounts#conditions-decide-what-a-discount-applies-to` · `mcp/docs/api/forms-and-form-data`

## What counts as a newsletter subscription

A newsletter is a form of type `data`; the discount condition names it by its marker. A submission of that form is a subscription of one user:

- a submission sent by a signed-in user belongs to that user;
- a guest submission belongs to a user when it carries exactly one e-mail address and that user has proven owning the address. A guest submission with two different addresses belongs to nobody. A reply to another submission and a rating are never matched by address.

A user proves an address in one of two ways:

- by entering a code that was e-mailed to the address, on activation or on a code sign-in. This holds only when the code goes out by e-mail alone: if the event that sends the code also runs a workflow, the code proves no address;
- by signing in through an OAuth provider that reports the address as verified. A provider that sends no such flag proves nothing.

A guest submission sent before the proof becomes the user's at the moment of the proof. A sign-up without a code check, a login, or an address typed into the profile proves nothing.

Unsubscribing means deleting the submission. A deleted or banned submission is not a subscription.

## Add a discount for subscribers

Add a condition of type `SUBSCRIBED` to the discount:

```json
{
  "conditionType": "SUBSCRIBED",
  "entityIds": [{ "id": "newsletter", "isNested": false }],
  "value": { "minDays": 7 }
}
```

- `entityIds` lists form markers; a subscription to any of them matches.
- `value` is optional. `minDays` is a whole number of days, `0` or more, counted from the subscription date.
- A marker that is not a `data` form, or a `minDays` that is negative or not a whole number, answers `400`.
- The condition works in product prices and in order totals. A guest never matches it, and an unsubscribe stops it on the next price read.

## List the newsletters a user is subscribed to

`AdminUsersController_findNewsletterSubscriptions` (`GET /api/admin/users/{id}/newsletter-subscriptions`) needs the `users.get` permission and answers an array of `{formIdentifier, localizeInfos, subscribedAt}`; an unknown user answers `404`.

`subscribedAt` is when the submission was sent. Editing the submission does not move it, so a `minDays` condition keeps applying after an edit.

## Where to go next

→ `mcp/docs/api/discounts#stacking` · `mcp/docs/api/form-submissions` · `mcp/docs/api/social-sign-in`
