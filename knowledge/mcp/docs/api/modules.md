# Modules

A module is a section of the admin panel — catalogue, orders, forms, users — and the thing general types and attribute set types attach to so entities appear in the right place.

A fixed set is provisioned. Mutating them is permanently confirm-gated, and almost every task that seems to need it does not.

→ `mcp/docs/api/baseline-data#modules` · `mcp/docs/api/general-types`

## The modules you will find

`settings`, `forms`, `catalog`, `content`, `admins`, `blocks`, `journal`, `menu`, `users`, `payments`, `events`, `orders`, `workflows`, `collections`, `discounts`, `import-data`, `subscriptions`, `filters`, `file-search`, `interface-modules`

`interface-modules` is the section that holds interface modules — saved, simplified copies of other sections. The modules themselves are not in this listing.

→ `mcp/docs/api/interface-modules#what-an-interface-module-is-and-what-it-is-not`

Read them rather than trusting the list:

```text
cms_api_search { "query": "modules", "method": "get" }
```

## Address them by identifier

The identifier is the stable handle. Ids are local to the instance, and while these particular ones tend to be stable, nothing guarantees it.

Each identifier belongs to one module. Creating a module, or renaming one, with an identifier another module already holds — a provisioned section such as `catalog` included — answers `400 There is already a module with that marker`. Saving a module with the identifier it already has is not a conflict. An identifier starts with a letter and continues with letters, digits, `_` or `-`; anything else answers `400`, and so does a create call without a non-empty `title`.

## Why mutations are gated

Modules are the wiring the admin panel hangs off. General types attach to them; attribute set types attach to them; visibility of whole sections follows from them.

A change here does not break one entity, it changes what an operator can see and reach. That is why every mutation needs a confirm token at every allow level, and why the right response to "the module configuration needs changing" is usually to ask why.

→ `mcp/docs/server/allow-levels#paths-that-are-always-confirm-gated`

## Module visibility

A module can be hidden, which removes its section from the admin panel without deleting anything. Content of that kind still exists and is still reachable through the API.

So "the orders section is missing" may be visibility rather than data, and hiding a module is a reversible way to simplify a panel — unlike deleting anything inside it.

The menu also sorts sections into groups, and a group can be hidden as well. Moving a section between groups goes only through its position call.

→ `mcp/docs/api/module-groups`

## Modules and permissions

What an admin can do inside a module is governed by permission keys, not by the module record. Hiding a module does not remove rights, and granting rights does not reveal a hidden module.

Diagnose the two separately.

→ `mcp/docs/api/admins-and-permissions`

## Which permission keys the container calls need

Deploying a custom module, suspending or resuming its container, and reading its state or logs each require a permission key. Holding the keys that let you read or edit the module record is not enough: a missing key answers `403 Forbidden resource` before anything is deployed, stopped or read.

| Call | Key |
|---|---|
| Deploy a custom module | `settings.modules.upload` |
| Suspend or resume its container | `settings.modules.switching` |
| Read module records with their settings (`GET /modules`, `GET /modules/{name}`), container state or container logs | `settings.modules.get` |

`settings.modules.get` is one of the newer keys, so an admin provisioned before it existed may not hold it and sees `403` on these reads. Without it, `GET /modules/menu/all` still lists every module — identifier, type, titles, visibility, position and group — but never its `config`; that list is enough to find a module's `id` or `identifier`. Ask for the grant when you need the settings, state or logs.

→ `mcp/docs/api/admins-and-permissions#a-key-can-exist-without-any-admin-holding-it`

## When a task really involves modules

Rarely. The legitimate cases are inspection — reading which modules exist, to resolve a general type's placement or explain why a section is absent — and, occasionally, visibility changes an operator explicitly asks for.

Creating a module is not how a new content kind is introduced; general types and attribute sets are.

## If you think you need to change one

1. Say what you believe the change achieves.
2. Read the module and show the human its current state.
3. Dry run and show the target.
4. Wait for explicit agreement, then confirm.

If the goal is "make this content appear in the admin panel", the answer is almost certainly a general type or an attribute set type, not a module.

## What a custom module needs before it deploys

Besides the provisioned panel sections, an instance can run a **custom** module: a container image the platform pulls and runs for the project. Creating the record and running the container are two separate calls, and creating the record starts nothing.

The record is created with `type` of `custom` and carries a free-form `config` object. The deploy call takes **no request body** — it reads that stored `config`. Exactly one option is required: `config.docker.image`, the image reference including its tag. Everything else is optional: `config.docker.host`, `config.docker.user` and `config.docker.pass` for an image in a private registry, and `config.env` — an **array** of `{ "name": …, "value": … }` pairs — for environment variables.

```json
{
  "identifier": "agenda_sync",
  "localizeInfos": { "en_US": { "title": "Agenda sync" } },
  "type": "custom",
  "config": {
    "docker": { "image": "registry.your-instance.example/org/app:1.0.0" },
    "env": [{ "name": "TARGET_URL", "value": "https://your-instance.example/feed" }]
  }
}
```

Any other key in `config` is accepted, stored and read back — and ignored when the module runs. A top-level `image`, a `command`, a `port`, a `repository` or a `git` object do nothing: the platform pulls a prebuilt image and does not build from source. Processor and memory limits are not taken from `config` either; they come from the instance settings.

The create call validates none of this, so a wrong shape surfaces only at deploy: `400 Missing required options to deploy: config.docker.image`. The fix is to put the image under `config.docker.image` — as an object, not a string — and deploy again. Deploying a module that already runs replaces its container with the current `config`, so there is no separate update call to reach for.

The deploy call answers with the identifier of the asynchronous task that creates the container, not with the container itself. Read the module state afterwards to see what happened.

## Why a registry password reads back as three stars

A private-registry password lives under `config.docker.pass`, and reads never return it. Every response that hands you a stored module — the module list, a read by identifier, and the module a reorder call answers with — carries `***` in that field whenever a password is stored. `config.docker.host`, `config.docker.user`, `config.docker.image` and `config.env` come back unchanged.

So `***` is a marker, not a value: never carry it into a registry login, and never read it as a wrong password.

Sending it back is how you keep the stored password. On an update, `config.docker.pass` of `***` leaves the stored password as it is rather than overwriting it, so reading a module and writing its whole `config` object back cannot destroy the credential. On a create there is nothing to keep, so the field is dropped and the module ends up with no password.

Leaving `config.docker.pass` out of a `config.docker` object you send keeps the stored password too — the rule is that a field you do not send is a field you do not change. So stripping `***` before a write is as safe as sending it back. The merge covers the `docker` object you send: a `config` that carries no `docker` key at all replaces the whole object, and the registry settings go with it.

Any other value replaces the password — to change it, send the new one. To clear it, send an empty string. Deploy always uses the real stored password, whatever a read shows.

One asymmetry: the create call echoes the `config` it was just sent, so a password submitted in clear text appears in that one response. The masking covers responses that come from storage.

## What the container status values mean

A container state read answers `status` and `actionRunning`. While an operation is in flight, `actionRunning` is `true` and `status` is that operation: `deploying`, `suspending`, `unsuspending` or `deleting`. Otherwise `status` describes the container:

- `Not found` — no container exists for this module. **This is what a freshly created custom module reports**; it means "not deployed yet", not an error. Deploy is what creates the container.
- `Not ready` — starting up. Read again; a container that stays `Not ready` long enough is reported as `Failed`.
- `Running latest version` — running the image from the current `config`.
- `Running old version` — running an older image. Deploy again to roll it forward.
- `Suspended` — stopped by a suspend call, and resumable.
- `Failed` — the last operation did not succeed. Read the container log before deploying again.

A state read needs a reachable container platform, so on an instance where it is unavailable this read answers 5xx while the record itself still reads back normally.

## Why a module cannot run on a schedule

There is no schedule, interval or cron option — not in `config`, not on any module call. A `schedule` key in `config` is one of the ignored keys above: it is stored, echoed back, and does nothing. Deploy starts a long-running container and leaves it running; the platform only starts, suspends, resumes and deletes it.

So recurring work belongs inside the image: the container schedules itself and stays up between runs. Scheduled events are not an alternative — an event's actions send notifications and cannot refresh content.

A flow is, though, and it needs no module at all: the instance's own flow engine ticks on an interval and can call any Admin API operation. Read that before building a container for work a flow of three nodes would do.

→ `mcp/docs/api/workflows#build-a-schedule-no-endpoint-offers`

## What a container log read returns

A container log read answers with an object, not a bare list: `lines` holds the log rows, `total` is how many rows came back, and `streams` is how many log streams the read covered.

A module running in several replicas produces one stream per replica. `lines` carries the rows of every stream, merged and sorted by time, oldest first — so a single read is the whole picture, not one replica's view.

`total` and `streams` are what make an empty result readable. `streams` of zero means nothing matched the module's container at all; `streams` above zero with `total` of zero means the stream exists and had no rows in the window you asked for. Check both before concluding that a line you are looking for was never written — widen the window or fix the module identifier instead.

Two refusals here belong to the read and not to the module. A bound that is not a date, or a start later than the end, answers `400` naming the field, and nothing is fetched. When the log store cannot be reached the answer is `502 Log storage is currently unavailable` — a statement about the store, carrying nothing about the module and nothing that narrowing the window will change. Report it and stop; a tight retry loop is the wrong response to either.

## Common mistakes

- **Reusing an identifier.** Another module's identifier, a provisioned one included, answers `400`; choose a new one.
- **Changing module wiring to fix a missing entity.** Look at the general type instead.
- **Confusing visibility with permissions.** Two independent mechanisms.
- **Treating the gate as a formality.** It exists because these changes are wide.
- **Asking for a month of container logs in one call.** The window is capped at seven days.
- **Reading modules, their state or logs without `settings.modules.get`.** Use `GET /modules/menu/all` when you only need ids and identifiers.
- **Expecting a created custom module to be running.** Creating the record starts nothing; deploy does.
- **Putting the image anywhere but `config.docker.image`.** Other keys are stored and ignored.
- **Looking for a schedule option.** There is none; the container schedules itself.
- **Reading `***` as a registry password.** It is a marker for a stored one; send it back to keep it.
- **Expecting an omitted `config.docker.pass` to clear the password.** It keeps it; an empty string clears it.
