# Users and user groups

Users are the customers of a site. Groups collect them and carry the permissions that decide what the Content API will serve.

This is where "the site returns 403" is usually resolved, and it is almost never solved by creating anything.

→ `mcp/docs/api/baseline-data#user-groups-and-the-guest-group` · `mcp/docs/api/admins-and-permissions`

## Users groups and admins are three things

- **Users** — customers. They sign in through the Content API, place orders, submit forms.
- **User groups** — collections of users carrying Content API permissions.
- **Admins** — the accounts that operate the admin panel and the Admin API. A different entity with a different permission model.

Confusing the last two is common and consequential: granting an admin permission does not open a Content API route, and granting a group permission does not let anyone into the admin panel.

## The guest group

A group with identifier `guest`, normally id 1, is provisioned with the instance. Nearly every Content API permission is attached to it, and what an unauthenticated visitor may do is decided by its rules. The few left unattached, such as `GET /api/content/system/api-stat`, answer `403` until granted.

Its identifier is **not unique**, so creating a second group called `guest` succeeds and produces a group that nothing points at. Adjust the rules on the existing group; never create one.

An unauthenticated Content API request is checked against the group whose identifier is `guest`, whatever its id. Read that id from the group list rather than assuming 1: it differs on an instance where the group was once removed and created again.

The identifier of this group cannot be changed. `AdminUserGroupsController_update` answers `400` when the body sends a different `identifier` for it; its title, other fields and rules stay editable.

A second group for signed-in customers, with identifier `user`, exists on fully provisioned instances and is absent on minimal ones. Check for it.

## Permissions are per route and already exist

A permission record is provisioned for nearly every Content API path, each with a section and a set of rules.

So the workflow when a route is refused is:

1. Identify the exact path the site called.
2. Find the existing permission record for it.
3. Adjust its rules for the group in question.

Step 2 can come up empty. A project does not gain the records for addresses added after it was created until its instance is updated, so a path can have no record anywhere: the refusal names the route, the group list has no row for it, and there is nothing to attach yet. `mcp/docs/api/content-api-permission-rules#give-a-group-a-route-it-does-not-have-yet` covers that case.

A permission path is unique per group, so creating one that already exists fails. A create is the right move only when no record carries the path at all.

## A group can skip every permission check

A group carries `skipPermissions`. While it is `true`, members of that group reach Content API routes without the per-route check: a path that no permission record links to the group still answers `200`, and detaching the record changes nothing. Set on the `guest` group, it opens those routes to anyone holding the application token.

`AdminUserGroupsController_update` — `PUT /api/admin/user-groups/{id}` — sets it, and `AdminUserGroupsController_findOne` returns it:

```json
{ "skipPermissions": false }
```

Read the field before concluding that a permission record is wrong: a route that answers `200` with nothing linked to the group is this field, and no edit to the record will close it.

Both directions reach the Content API at once — no flush and no wait.

## Read limits are a rule not a missing permission

A site showing the same small number of items for every listing is hitting a read restriction on the group, not running out of content — and that restriction is how every content route is provisioned. Check it before investigating anything else; lifting it is a rules change on the existing record, never a new one.

→ `mcp/docs/api/content-api-permission-rules#a-restricted-read-caps-the-list-at-ten`

## Diagnosing a Content API refusal

| Symptom | Usual cause |
|---|---|
| **Every** route answers `401` naming the app token | The token is missing, empty, unknown here, past its lifetime, or sent as a bearer instead of in `x-app-token` |
| A permission error naming the route | The route is not granted to the group |
| Every listing returns the same small count | A read restriction on the group |
| Works signed in, fails signed out | The rule is on the signed-in group, not on `guest` |
| Works for one language only | Not permissions — content exists in one locale |
| A listing read with `POST` is refused | The **add** rule opens it, not a read rule |
| A route answers `200` with nothing linked to the group | The group carries `skipPermissions` |

The refusal names the rule and the record to fix — `requires the "addRule" rule to be enabled on the permission (permissionId: 36) linked to the user group`. Which flag opens which method is in `mcp/docs/api/content-api-permission-rules#the-five-rules-and-what-each-one-opens`.

Rule out the first row before changing any rules: the status tells the two apart — `401` is the token and no permission change touches it, `403` is the rules.

→ `mcp/docs/api/content-api-reads#public-reads-use-the-x-app-token-header`

## Working with users

User records carry attribute values from a user attribute set, like any other entity — two levels, locale-keyed. That is what audience rules on blocks compare against.

Treat user data as personal data. Do not copy it into conversations, reports or examples; when you need to show that a user exists, show an identifier rather than their details.

→ `mcp/docs/api/block-types#audience-filtering`

## Find a user by their login

`AdminUsersController_findOneByIdentifier` — `GET /users/identifier/{identifier}` — takes a login and answers with that user's `id` and `identifier` and nothing else. The match is **exact**; a login no user carries answers `404`.

Reach for it when an order, a submission or a row hands you a login and you need the id. The neighbouring quick search matches on containment instead, so `alex` also returns `alexandra` — taking the first result of that one is how an agent writes to the wrong person's account.

A login is usually an email address, so the path segment carries `@` and a dot. Send it exactly as it was given rather than trimming it into something that looks like a marker.

## The isLogin field is what a user signs in with

One attribute of a sign-in form carries the flag isLogin. Its value is not an ordinary profile field: it is the credential the person signs in with. Writing it in the user card moves the credential too, so the displayed value and the working one never drift apart. You do not name a form when you do it — the form of the user's own sign-in provider is used.

Submissions follow the new login. Those the user sent, those sent about the user, and the list of users a form is bound to are all moved to the new value in the same write, so there is nothing to rewrite by hand afterwards: filtering submissions by the new login finds the old ones too, and a form bound to the user keeps accepting submissions for them.

A value counts as a change only when it differs from what the profile already holds under that marker. The card sends `formData` back whole on every save, so an edit that leaves the field alone is never refused, whatever state the account is in.

A real change answers `400` and writes nothing when:

- the value is blank;
- it is already taken by another user, **including removed ones and users of a different sign-in provider**;
- the body carries the marker under several locales with different values;
- the account came from a social network, where the credential belongs to the network.

Nothing is written on refusal — neither the profile nor group membership changes, even when the same call also sends `groupIds`. Retry with a corrected value rather than splitting the call in two.

Under an email sign-in provider, taken ignores case: an address already on another account blocks every spelling of itself, so `ANN@your-instance.example` is refused while `ann@your-instance.example` exists elsewhere. The provider you are writing under decides that, not the provider of the account already holding the value — under a phone provider the comparison is exact, and a case variant of an address an email account holds is accepted there as a new login. The user's own account never counts as taken, so respelling their address in a different case is a change like any other and succeeds. The same rule governs registration and the account page a visitor uses.

→ `mcp/docs/api/content-api-sign-in-and-cart#an-email-login-is-unique-regardless-of-case`

The value is stored exactly as sent. Alone among the form's fields it is not escaped, so `&` and `<` survive and the person signs in with the characters you wrote.

## Create a group

Legitimate, and worth doing deliberately. A new group starts with no permissions, so nothing works for its members until you grant the routes they need — one existing permission record at a time.

Before creating one, check whether an existing group already expresses the distinction you need. Groups multiply easily and are tedious to consolidate.

## Give a group a template

A group can carry a template, the same way a page or a product does, so a storefront can render something per group — a members area, a badge, a welcome block.

Group templates have their own template type, `user_group`. Find its id with the general types listing and create the template with it like any other template. Then set it on the group:

```text
PUT /user-groups/{id}   { "templateId": 12 }
```

- Only a template of type `user_group` is accepted. A page, product or block template, an id that does not exist, `0` or a non-integer answers `400`.
- `"templateId": null` removes the template; leaving the key out keeps the current one.
- Admin reads of a group return `templateId`. Content API reads of a group return `templateIdentifier` — the template's identifier, or `null` when the group has none.
- Deleting the template removes it from every group that used it; the groups themselves stay.

## Put a user into a group

Membership is written on the user, not on the group. There is no add-member call on a group; use `AdminUsersController_update` — `PUT /api/admin/users/{id}` — with `groupIds`.

The field is a **full replacement**, not an addition. Send every group the user should end up in, including the ones they already have.

- `groupIds: [1, 4]` — the user ends up in exactly groups 1 and 4.
- `groupIds: []` — every membership is removed.
- field omitted entirely — membership is left as it is.

Reading a user answers membership under a different name: `groups`, a list of group ids, with no `groupIds` in the answer. The write accepts `groups` too, with the same full-replacement meaning, so sending a read user back changes nothing. Write `groupIds` in new code, and read `groups`.

`authProviderId` is required in the body and must be the provider the user actually signed up through; anything else answers 404. An id in `groupIds` that no group carries answers 400 and writes nothing at all, so a rejected call never leaves a half-applied set.

```json
{
  "authProviderId": 1,
  "langCode": "en_US",
  "isActive": true,
  "groupIds": [1, 4]
}
```

The same call also writes `formData` and `notificationData` from whatever the body carries, so omitting them replaces them with empty values. Read the user first and send those fields back unchanged unless you mean to change them.

## A sign-in provider with users cannot be deleted

`AdminUsersAuthProviderController_remove` — `DELETE /users-auth-providers/{id}` — answers `400 Provider has users. It cannot be deleted.` for as long as one user is still attached to it, whatever state that user is in. Nothing is detached and nothing is removed; there is no flag that cascades and no order of calls that gets around it.

So deleting a provider means dealing with its users first, and deleting people to tidy up a configuration is almost never what was wanted. Say that the provider has users and let the human decide. An id no provider has answers `404 Provider not found`.

## What a sign-in provider create or update refuses

`AdminUsersAuthProviderController_createProvider` and `AdminUsersAuthProviderController_updateProvider` check the whole body before anything is saved, and answer `400` with nothing written when:

- a numeric setting is not a whole number in its range: `accessTokenTtlSec` and `refreshTokenTtlMc` 1 to 31536000, `systemCodeTlsSec` 1 to 86400, `systemCodeLength` 4 to 32, `deleteNoneActiveUsersAfterDays` 1 to 3650. Leave a setting out to get its default;
- `formId` or `userGroupId` names no existing form or group;
- `identifier` is already used by another provider. This holds for simultaneous calls too: of several creates with one identifier, exactly one succeeds.

A create without `userGroupId` puts new users of the provider into the guest group. On an instance with no guest group it answers `400` asking for `userGroupId`: pass the id of an existing group.

If the default group of a provider is deleted later, every sign-up through that provider answers `400` and creates no user. Update the provider with an existing `userGroupId` to restore sign-up.

## Where social network sign-in is configured

Providers for Google, Apple, VK and the other supported networks are created here as well, with `type: "oauth"`, but their settings, the catalog that lists what each network requires, and the refusals they produce have their own document.

→ `mcp/docs/api/social-sign-in`

## Common mistakes

- **Creating a permission that already exists.** Adjust the existing record.
- **Creating a second `guest` group.** Succeeds silently, achieves nothing.
- **Granting an admin permission to fix a Content API 403.** Different model.
- **Rewriting group rules over a `403` on every route.** Check the token header first.
- **Sending only the groups you want to add.** `groupIds` replaces the set.
- **Updating a user without echoing back its form data.** It is overwritten, and that includes the sign-in field.
- **Missing a read restriction** and investigating the data instead.
- **Putting user details into a report.** Personal data stays in the instance.
- **Backdating a group or a sign-in provider.** `createdDate` and `updatedDate` in a group create or update body, or in a sign-in provider create body, are ignored; the creation date is set by the platform and does not change.

→ `mcp/docs/api/content-api-permission-rules` · `mcp/docs/api/verification-recipes#permissions`
