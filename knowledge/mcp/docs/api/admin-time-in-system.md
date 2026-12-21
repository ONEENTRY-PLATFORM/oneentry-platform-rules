# Admin time in the system per day

How long each admin spent signed in to the instance, summed per calendar day. One call answers it; adding up the session traffic listing yourself gives a different and usually larger number.

Read this when someone asks how many hours an admin worked in the panel, or why a session's duration stopped growing.

→ `mcp/docs/api/journal#reading-the-session-traffic-listing` · `mcp/docs/api/journal#what-closes-a-session-record`

## Reading hours per admin per day

`AdminJournalTrafficController_getDaily` — `GET /journal/traffic/daily` — answers `{ "items": [...], "total": <number> }` with one item per day and admin: `date` (`YYYY-MM-DD`), `adminId`, `login`, `email`, `durationMs` and `sessions`, the number of sessions that touched that day. `total` is the number of items, and there is no paging. Items come back by day, then by login.

It is gated on `journal.get`, like the session traffic listing. Without the key the call answers `403`; with no token, `401`.

```text
GET /journal/traffic/daily?from=2026-01-05T00:00:00.000Z&to=2026-01-11T23:59:59.999Z&timezone=Europe/Berlin
```

`login` and `email` are `null` for an admin that no longer exists; use `adminId` then.

## What counts as time in the system

A session counts from sign-in to sign-out, and never past the expiry of its token. A session nobody signed out of stops counting when its token expires, even if its record shows `loggedOutAt: null` or is closed later by a new sign-in. Idle time inside a session whose token is still valid counts in full: the figure is time signed in, not time spent acting.

A refresh extends the token, so the session keeps counting across it. Each session is clipped to the requested window and split at midnight of the requested time zone, and the parts are added up per admin and day.

Do not rebuild this figure from `GET /journal/traffic`: that listing is paged, it covers sessions rather than days, and a session crossing midnight belongs to two days.

## Which window and time zone the report uses

The window works like the session traffic listing: with no `from` and no `to` it covers the last 24 hours, so the answer usually holds two partial days. A `from` later than the `to`, or a span wider than 31 days, answers `400`. `adminId` narrows the report to one admin.

`timezone` decides where a day starts. It defaults to `UTC`. Send the IANA zone name of the person reading the report, such as `Europe/Berlin` or `Asia/Dubai`, so the days match their calendar. A UTC offset such as `+04:00` or `UTC+4`, an unknown name, or a short zone abbreviation such as `CET` or `EET` answers `400`; send the region name instead. `UTC` and `GMT` are accepted.

## Common mistakes

- **Summing the session listing.** Use the daily report; it caps expired sessions and splits days.
- **Leaving out `timezone`.** Days then start at midnight UTC, not on the reader's calendar.
- **Sending `CET` or `+01:00`.** Both answer `400`; send `Europe/Paris` or another region name.
- **Reading `durationMs` as active work.** It is time signed in with a valid token.

→ `mcp/docs/api/journal#reading-the-session-traffic-listing` · `mcp/docs/api/admins-and-permissions#permissions-are-dotted-keys`
