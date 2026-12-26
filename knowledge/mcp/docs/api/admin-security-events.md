# Admin security events in the journal

Refused administrator sign-ins, password resets, e-mail confirmations and a sign-out of everyone leave entries in the instance journal. They read like any other journal entry, but the administrator named on them does not always mean the author.

Read this when investigating attempts on an administrator account, or before telling a human who tried to sign in.

→ `mcp/docs/api/journal#reading-the-journal` · `mcp/docs/api/admin-sign-in`

## Finding refused admin sign-ins

Ask `JournalController_list` for the `AUTH` module. It needs `journal.get`, like every journal read:

```text
GET /journal?moduleName=AUTH&result=FAILURE&from=2026-01-01T00:00:00.000Z&to=2026-01-02T00:00:00.000Z
```

`journalingEvent` says what happened, `result` and `error` say how it ended, and `delta` holds one field, `ipAddress`, the address the request came from.

## Which security events are recorded

| `journalingEvent` | Written when |
|---|---|
| `adminSignInFailed` | a password or a second-factor code was refused at sign-in |
| `adminPasswordResetRequested` | a reset code was requested for an address an administrator has |
| `adminPasswordResetCodeRejected` | a reset code was checked and refused |
| `adminPasswordChanged` | a new password was submitted with a reset code, accepted or not |
| `adminEmailConfirmed` | a code for a new e-mail address was submitted, accepted or not |
| `adminAllSessionsRevoked` | someone signed every administrator out, or was refused with `403` |

`result` is the outcome of the change itself. A reset that answered `503` because the second-factor message could not be sent has still changed the password, and its entry says `SUCCESS`. Do not ask the human to repeat that reset.

These entries belong to the main project. A listing read with `x-environment` set to another environment does not contain them.

## The admin on a refused sign-in is the target

These calls are made without a session, so the entry names the account the attempt was made **against**. An `adminSignInFailed` entry for an administrator does not mean that administrator typed the password. Compare `ipAddress` with the addresses in their session traffic before drawing a conclusion.

`admin: null` means the attempt matched no single account. The text that was typed is not in the entry, so an unknown login cannot be recovered from it.

`adminAllSessionsRevoked` is the exception: that call needs a session, and its `admin` is the one who made it.

## What is missing from these entries

- **Successful sign-ins.** They are in the session traffic listing, not here.
- **Attempts answered `429`.** Once a limit is reached, further attempts add no entries, so the number of entries is not the number of attempts.
- **Malformed calls answered `400` for a missing or mistyped field.**
- **Reset requests for an address no administrator has.**

→ `mcp/docs/api/journal#reading-the-session-traffic-listing` · `mcp/docs/api/admin-sign-in#resetting-a-forgotten-admin-password`
