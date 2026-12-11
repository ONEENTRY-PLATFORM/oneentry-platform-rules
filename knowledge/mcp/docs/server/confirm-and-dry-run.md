# Dry runs and confirmations

How to preview a mutation before it happens, and how the confirmation gate on deletes and protected paths works. Read this before your first write of a session.

The short version: pass `dryRun: true` and read the `target` it returns. If the operation is gated, the server either asks the human itself or hands you a `confirm` token to repeat the call with — which of the two is its decision, not yours.

→ `mcp/docs/server/cms-api-call` · `mcp/docs/server/allow-levels`

## Always dry run a mutation first

```json
{ "opId": "AdminPagesController_update", "path": { "id": 42 },
  "body": { "localizeInfos": { "en_US": { "title": "About us" } } },
  "dryRun": true }
```

The response tells you three things:

```json
{ "dryRun": true,
  "request": { "method": "PUT", "url": "https://your-instance.example/api/admin/pages/42",
               "body": "{\"localizeInfos\":…" },
  "policy": { "allow": "write", "risk": "write", "decision": "would be sent" },
  "target": { "id": 42, "localizeInfos": { "en_US": { "title": "About" } } } }
```

`request` is the call as it would actually go out, after path substitution and query building. `policy` is the decision the server reached. `target` is the **current state of what you are about to change**.

The body preview is cut at 2000 characters. That is a display limit only — the real call sends the whole body.

## Reading the dry run target

`target` is fetched with the sibling `GET` on the same path, so it is the live object, not something remembered. It is the most valuable part of the response: it is how you catch an id that points at a different entity than you assumed, a field you are about to overwrite, or a delete aimed at the wrong row.

Large targets are summarised rather than dumped:

```json
{ "_summary": { "kind": "list", "count": 214, "ids": [1, 2, 3, "…"],
                "hint": "Summarised: read the target in full with a separate GET if you need it." } }
```

`kind` is `list`, `object` or `value`. For an object too large to show, you get its keys and its identifying field. If the summary is not enough to decide, read the entity in full with a separate call before proceeding.

When the operation has no sibling `GET` — a create, for instance — there is no target to show, and its absence is not an error.

## When a confirmation is required

Two cases, both independent of the allow level:

- **Deletes**, at `--allow=destructive`. The reason reads `DELETE /menus/{id} is irreversible.`
- **Any mutation on a permanently gated path** — the list is in `mcp/docs/server/allow-levels#paths-that-are-always-confirm-gated`, and `cms_guide` prints it. The reason reads `/admins is on the permanently confirm-gated list; it always needs an explicit confirm token.`

Everything else at a sufficient allow level runs on the first call.

## Which channel the confirmation comes through

The server picks one per session, from what the connected MCP client can do. Nothing you pass changes it:

| Channel | When | What you do |
|---|---|---|
| the human, directly | the client declared the `elicitation` capability, in either mode | send the call; the server prompts the human itself |
| a confirm token | local mode, client without that capability | dry run, show the `target`, repeat the call with `confirm` |
| none | remote mode, client without that capability | the gated operation is refused outright |

With no channel the refusal is explicit, and nothing was sent:

```text
No request was sent: in remote mode this operation needs a confirmation from the
human, and this client cannot show one (it does not support MCP elicitation).
A confirmation the agent could supply itself would not protect anything. Use a
client that supports elicitation, or do it in the OneEntry admin panel.
```

Report that to the human as it stands. There is no argument, token or retry that gets past it.

## When the server asks the human directly

On that channel the whole token dance disappears. Send the gated call normally and the server shows the human a prompt of its own, carrying the reason it is gated, the method and URL, the body you are sending and the target's current state — the last two excerpted when long. It waits five minutes.

- Confirmed → the call goes out and you get the ordinary response.
- Declined → `Not confirmed: the human chose "decline". No request was sent. Do not retry unless the human asks for it again.`
- Answered without ticking the box → `Not confirmed: the human did not tick the confirmation.`
- The prompt could not be shown or was not answered in time → `Not confirmed: asking the human failed — …`

Every refusal there is final. The agent cannot answer the prompt, and a `confirm` token passed alongside is ignored — the human is asked anyway. `cms_upload_file` works the same way, and says `Nothing was read and nothing was sent.`

A dry run on this channel returns the plan with no token in it:

```json
{ "dryRun": true, "needsConfirm": true, "confirmation": "human",
  "reason": "/modules/{id} is on the permanently confirm-gated list; it always needs an explicit confirm token.",
  "request": { "method": "DELETE", "url": "…/api/admin/modules/7" },
  "policy": { "allow": "destructive", "risk": "destructive", "decision": "needs human confirmation" },
  "target": { "id": 7, "identifier": "legacy-module" },
  "next": "Sending this call without dryRun asks the human directly to confirm it. No token is involved." }
```

Say what you are about to change before you send it anyway. The prompt is the human's last look at the operation, not their first.

## What a needs confirm response looks like

On the token channel, a gated call answers with the token instead of a result:

```json
{ "needsConfirm": true,
  "reason": "DELETE /menus/{id} is irreversible.",
  "request": { "method": "DELETE", "url": "…/api/admin/menus/12" },
  "target": { "id": 12, "identifier": "main-menu" },
  "confirm": "8f3c1a90b7d24e5f6a0b1c2d",
  "expiresInSeconds": 300,
  "next": "Show the target to the human. Then repeat this exact call with the confirm token added." }
```

Note the ordering: for a gated operation this response comes back **even when you asked for `dryRun: true`**. The confirmation branch takes precedence, and the payload contains everything a dry run would have told you anyway.

## Confirm tokens

Issued on the token channel only. Where the server can ask the human, there is no token to hold.

- 24 hexadecimal characters.
- Valid for **five minutes**, single use. Using it consumes it, whether or not the call then succeeds.
- Bound to a hash of the operation id **and the exact arguments**. Change the id, a path parameter, a query value or one byte of the body and the token no longer matches.
- Held in memory, per session. In remote mode a token issued to one session is meaningless to another.

To use one, repeat the identical call with `confirm` added:

```json
{ "opId": "AdminMenusController_remove", "path": { "id": 12 },
  "confirm": "8f3c1a90b7d24e5f6a0b1c2d" }
```

If the token is rejected:

```text
Confirm token is expired, already used, or does not match these arguments.
Re-run with dryRun: true to get a fresh one.
```

That is the whole remedy — request a new one. Do not attempt to reconstruct or reuse a token.

## Show the target to the human

The gate exists so a person can see what is about to change. Getting a token and immediately spending it in the next tool call defeats it entirely.

The expected shape of a gated turn:

1. Call with `dryRun: true`; receive `needsConfirm`, the target, and the token if the channel is tokens.
2. Tell the human, in your own words, what will change — quoting the identifying fields from `target`.
3. Wait for them to agree **in this conversation**.
4. Repeat the call: with `confirm` on the token channel, as it stands where the server prompts the human itself.

If they do not answer within five minutes, the token expires, or the prompt does, and you start again. That is the intended cost.

Step 2 is not optional on the channel where the server prompts. Its own prompt is a dialog box, not a conversation: it cannot answer a question, and a human who has not been told what the call does is being asked to approve a method and a URL.

## Mistakes that waste a token

- Changing anything between the dry run and the confirmed call. Even reordering keys in the body changes the hash.
- Retrying a failed confirmed call with the same token — it was consumed on the first attempt.
- Assuming a dry run on a gated path is "just a preview". On the token channel it mints a real token; treat the response as the confirmation prompt it is.
- Asking for a token where the server prompts the human. None is issued, `confirm` is ignored, and the turn is spent on a call that was going to ask anyway.
- Running a dry run for every operation in a batch and then spending all the tokens at once. Confirm one change at a time, with the human's answer between them.
