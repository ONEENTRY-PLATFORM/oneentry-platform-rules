# Referral program: invite a friend by e-mail

How a signed-in site user invites a friend by e-mail address, how the invitation e-mail is configured, and how the inviter is rewarded with an existing bonus or personal discount.

Read it before switching the program on, before building an "invite a friend" form on a site, or before explaining why an inviter got no reward.

→ `mcp/docs/api/discounts#bonuses-and-personal-discounts` · `mcp/docs/api/events`

## Switch the program on

The program is part of the discount settings. Send the whole object in `PUT /api/admin/discounts/settings`; `null` clears it.

```json
{
  "referralProgram": {
    "enabled": true,
    "discountId": 12,
    "accrualTrigger": "SIGN_UP",
    "dailyInviteLimit": 5,
    "userGroupId": null
  }
}
```

`GET /api/admin/discounts/settings` returns it as `referralProgram`, or `null` when it was never set.

## Which discount can be the reward

`discountId` is required while `enabled` is `true`, and it must point at one of two kinds of discount:

- a `BONUS` whose `discountValue` has `discountType: FIXED_AMOUNT` and a positive `value`. The inviter is credited that amount once per friend, and the usual bonus accrual event fires;
- a `PERSONAL_DISCOUNT`. Then `userGroupId` is required and must be one of that discount's `userGroups`: the inviter is added to that group, and the personal discount applies to them like to any member.

Anything else answers `400`: a `DISCOUNT`, a percentage bonus, a missing discount, or a group outside the discount's groups. A reward discount outside its start and end dates grants nothing.

## Who may choose the reward group

Saving the settings needs `discounts.update`. Because the reward adds users to a group, putting a new or different `userGroupId` into `referralProgram` also needs `userGroups.update`. Without it the call answers `403` and nothing is saved. Sending back the group that is already saved, or `null` (a bonus reward, or the program cleared), needs `discounts.update` only, so such an administrator can still change the trigger, the limit or switch the program off.

## When the inviter is rewarded

`accrualTrigger` takes three values:

- `INVITE` — as soon as the invitation is sent;
- `SIGN_UP` — when a user registers with the invited address as the login or as the notification e-mail;
- `FIRST_ORDER` — when an order of the friend, already registered through the invitation, is paid.

Each friend rewards the inviter once, whatever happens afterwards. The settings in force at the moment of the reward apply; switching the program off stops further rewards.

## When an order of the friend counts as paid

An order counts as paid when its payment status becomes the status that its order storage maps to `payment.paid` in the payment status map (`PUT /api/admin/payments/status-maps`). That happens when the payment provider reports the payment as completed (for a split payment, when every stage is paid), or when an administrator sets that payment status by hand on an order paid through a custom payment account.

- Placing an order rewards nothing; neither does any status change while the order is unpaid. An order cancelled before payment earns nothing, and a later paid order of the same friend still rewards.
- A refund, or any status change after the reward, does not take it back.
- A storage whose payment status map has no `payment.paid` entry has no paid status, so its orders never trigger a `FIRST_ORDER` reward.

## Invite a friend from a site

`POST /api/content/discounts/referral/invitations` with the visitor's user token:

```json
{ "email": "me@example.com", "friendEmail": "friend@example.com" }
```

`email` must be an address of the signed-in user. The answer is the invitation with `status: SENT`. Addresses are compared without regard to case.

## Why an invitation is refused

- `401` — no user token. A guest cannot invite.
- `400` — the program is off; `email` belongs to no registered user; `email` belongs to another user; the friend's address is the visitor's own.
- `409` — the friend is already registered, or the address was already invited by anyone. One address can be invited once.
- `429` — the visitor reached `dailyInviteLimit` invitations in the last 24 hours. `null` means no limit; the accepted range is 1 to 1000.

## Configure the invitation e-mail

Create an event with `moduleId: 15` and `discountEventType: "referral_invitation"`. Its e-mail goes to the friend's address; the event sends e-mail only, whatever other channels are ticked.

Placeholders: `{{ friendEmail }}`, `{{ discountTitle }}` (the reward discount), `{{ user.attribute_marker }}` for the inviter's fields, and the event's own attributes. The message uses the inviter's language. Without such an event the invitation is still recorded and rewarded, but no e-mail goes out; check the event's e-mail log to see what was sent.

## Read the invitations and their status

- `GET /api/content/discounts/referral/invitations` — the signed-in visitor's own invitations;
- `GET /api/admin/discounts/referral/invitations` — every invitation; needs the `discounts.get` permission.

Both take `limit`, `offset` and `status`, and answer `{ "items": [...], "total": n }`. `status` is `SENT`, `REGISTERED` (the friend signed up) or `BONUS_ACCRUED` (the reward was granted). `friendUserId` is filled once the friend registers.

## Common mistakes

- Building the invite form for guests. The call needs the visitor's user token.
- Choosing a percentage bonus as the reward. There is no order amount to take a percentage of; use a fixed amount.
- Expecting a second reward when a second inviter asks for the same friend. The second invitation is refused with `409`.
- Expecting `FIRST_ORDER` to fire when the order is placed. It fires on payment; map `payment.paid` for the storage the friend orders from.
- Setting a personal-discount reward as an administrator without `userGroups.update`. The call answers `403`; ask an administrator who can edit user groups.

→ `mcp/docs/api/discounts#bonuses-and-personal-discounts` · `mcp/docs/api/events#checking-whether-an-event-actually-sent-mail` · `mcp/docs/api/order-statuses#the-payment-axis-is-managed-for-you`
