# AI Gateway

The platform's own facility for calling language models: provider accounts that hold credentials and limits, and jobs that run asynchronously.

Do not confuse it with the MCP server you are talking to. This is a feature of the platform that an operator configures; the MCP server is how you reach the Admin API.

→ `mcp/docs/api/ui-component-configs#the-constructor-agent-and-its-result` · `mcp/docs/api/settings` · `mcp/docs/server/getting-started`

## Provider accounts

An account holds the connection to one model provider: its credential, which models are allowed, which is the default, and its limits.

Accounts are addressed by a stable marker. **No accounts are provisioned**, so an instance may have none, and the feature then does nothing rather than failing loudly.

`AdminAiSettingsController_listRouters` and `AdminAiSettingsController_getRouter` read them; `AdminAiSettingsController_getRouterUsage` reports what an account has consumed against its limits.

## Who may create change or delete an account

Writing an account needs one of three permissions, one per operation:

- `settings.aiAccounts.create` — `AdminAiSettingsController_createRouter`
- `settings.aiAccounts.update` — `AdminAiSettingsController_updateRouter`
- `settings.aiAccounts.delete` — `AdminAiSettingsController_deleteRouter`

Without it the write answers `403`. Reading accounts, usage, allowed models and the model catalog needs no permission, so any admin can see which accounts exist and pick a model.

Admins who could already change general settings were given these keys when they appeared; others must ask for them.

→ `mcp/docs/api/admins-and-permissions#asking-for-a-grant`

## Never expose an account credential

An account's configuration contains a provider API key. Two rules, the same as for payment accounts:

- Do not print account configuration into a conversation, a report, a commit or a ticket. To show an account exists, show its marker and its provider.
- Do not create or change an account unless a human supplies the credential in that moment and asks you to.

A read returns `apiKey` masked — a few characters at each end, stars between — and `hasApiKey` saying whether one is set. The masked value is not the key: never send it back.

On update, omit `apiKey` to keep the stored key, send a string to replace it, and send `null` only to delete it.

→ `mcp/docs/api/payments#never-read-or-write-credentials-casually`

## Where the content of an AI job goes

The provider of an account is reached with the operator's own provider credential. A job sends the content it needs, such as the text to translate or rewrite, out of the instance to that provider account, which passes it on to the selected model.

What happens to that content next is set by the provider and by the model's own vendor, not by the instance. Some vendors keep prompts or train on them, on free and paid models alike. The operator controls this in the privacy settings of the provider account.

An account without `apiKey` sends nothing to any model: a job against it ends `failed`.

Before you put personal or confidential data into a job, ask the human whether their provider privacy settings and the model's terms allow it. That is their decision, not yours.

## Jobs are asynchronous

Work is submitted as a job and completed later. The submission answers `201` with `jobId` and `status`, usually `queued`.

Poll `AdminAiGatewayController_getJob` until `status` is terminal — `completed`, `failed` or `cancelled` — then read `output`. `error` is set only on `failed`. Do not treat the submission response as the answer, and do not submit again because the first call returned quickly.

`AdminAiGatewayController_cancelJob` stops a job that is still running. Cancelling one that already completed or failed answers `409`.

A job belongs to the admin who submitted it. Reading or cancelling it from another admin account answers `404`, the same as a job id that does not exist, so poll with the account that submitted.

## Keys for generating a workflow function

Generating code for a function node — `AdminAiGatewayController_generateWorkflowFunction` — needs `workflows.update`. Reading the generation history of a node — `AdminAiGatewayController_getNodeHistory` — needs `workflows.get`. Without the key the call answers `403` with `code: PERMISSION_DENIED` naming it, and no job is submitted.

## Submitting twice is the expensive mistake

Each job consumes tokens against the account's limits. A duplicate submission costs real money and produces a second result nobody asked for.

Agent submissions accept an optional `idempotencyKey`. A second submission with the same key returns the existing job instead of starting another, so send one whenever a retry is possible.

If a job seems stuck, read it by id. If it is still running, wait.

## Limits on an account

| Field | Bounds | Meaning |
|---|---|---|
| `tokenLimit` | integer ≥ 0, or `null` | Tokens the account may spend; `null` is no limit |
| `costLimitUsd` | number ≥ 0, or `null` | US dollars the account may spend; 10 when omitted on create, `null` is no limit |
| `agentRunTimeoutSec` | integer 1 to 2147483 | Seconds one agent run may take; 300 by default; `null` is refused with `400` |
| `agentRunCostLimitUsd` | number 0 to 999999, or `null` | US dollars one agent run may spend; `null` is no limit |

`resetTokenUsage: true` and `resetCostUsage: true` on update start the matching counter again from zero. There is no limit on the number of steps or tokens in one run apart from these.

## Refused with 429 because the account limit is used up

Once consumed tokens or cost reach `tokenLimit` or `costLimitUsd`, every new submission against that account answers `429` and no job is created. `isExhausted: true` in the usage read says the same thing in advance.

That refusal is a configuration state, not a fault. Report the account and its usage to the human; raising or resetting the limit is their decision.

## Project settings for AI calls and job texts

Two general settings, written with the general settings update, apply to the whole project:

| Key | Range | Unset |
|---|---|---|
| `user.aiCallLimit.calls` | 1 to 100000 calls per window | 300 |
| `user.aiCallLimit.windowMinutes` | 1 to 10080 minutes | 60 |
| `user.aiJobRetention.textHours` | 1 to 8760 hours | 24 |

`0`, `null` or a value out of range answers `400` and nothing is written. There is no "unlimited" and no "keep forever". Lowering `textHours` clears older texts for good at the next hourly pass.

## Refused with 429 because the project call limit is reached

Apart from the account limits, the project has a cap on AI calls per time window: every agent job submission and every AI agent run counts once. A repeat with the same `idempotencyKey` does not count. Over the cap the call answers `429` with `retryAfterSec`, and no job is created.

The cap is `user.aiCallLimit`, 300 calls per 60 minutes unless set. Wait `retryAfterSec` before trying again, and do not loop. Raising the cap is the operator's decision: `mcp/docs/api/ai-gateway#project-settings-for-ai-calls-and-job-texts`.

## Job texts are cleared after the retention period

Once a job has finished (`completed`, `failed` or `cancelled`), its request and answer texts are kept for `user.aiJobRetention.textHours` hours after its last change (24 unless set). After that, reading the job returns its status, model, token and cost figures, but no prompt, input or result. A node's generation history still lists the job.

Collect a result as soon as the job finishes. A job still `queued` or `running` keeps its input.

## A completed job with an empty result ran out of budget

When one agent run reaches `agentRunTimeoutSec` or `agentRunCostLimitUsd`, the job still ends `completed`, not `failed`. Its `output` carries `warningCode: "exhausted"` and no usable result. The spend is counted all the same.

The cost ceiling is checked between model rounds, so a run can pass it by the cost of one round.

Tell the human the run was cut short and by which limit. Do not resubmit the same request unchanged — it will stop at the same point. Narrow the request, or ask for a higher per-run limit.

## Choosing a model

An account declares `allowedModels` and a `defaultModel`. A job uses the model in the request, otherwise the default, otherwise the first allowed one.

A model outside a non-empty allowed list is not refused at submission: the job is accepted and then ends `failed` with the reason in `error`. Read `AdminAiSettingsController_getRouterModels` before naming a model, and prefer the default — the allowed list is how an operator controls cost.

An unknown account marker behaves the same way: accepted, then `failed`.

## Configuration is an operator decision

Which provider, which models, what limits, and whether the feature is enabled at all are all operator choices with a budget attached. An agent's role here is to read the configuration and use it, not to expand it.

If a task needs a model that is not allowed, or a limit that is not there, say so and stop.

## Common mistakes

- **Confusing this with the MCP server.** Different things entirely.
- **Printing an account credential, or sending back the masked one.** Never.
- **Treating a submission as a result.** Poll the job.
- **Re-submitting a slow job.** Send an `idempotencyKey`, and read the job by id.
- **Reading `completed` as success.** Check `warningCode` first.
- **Retrying a `429`.** The account is out of budget; nothing changes until a human acts.
- **Assuming the feature is configured.** No accounts are provisioned.
- **Sending personal data without asking.** The content leaves the instance for the operator's provider account.
