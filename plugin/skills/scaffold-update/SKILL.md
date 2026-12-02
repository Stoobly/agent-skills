---
name: scaffold-update
description: Navigates and modifies an existing Stoobly scaffold. Use when the user wants to add a fixture, add assets to the public folder, add or edit a lifecycle hook, add a rewrite/match/filter rule, add a custom container, or asks where something lives in their scaffold. Also use to upgrade or refresh a scaffold after a stoobly-agent upgrade, add a service to an existing app, change a service's hostname/port/upstream settings, add a workflow to a service, delete a service, change setting or intercept rules, and to keep `.stoobly/scaffold.yml` in sync with those changes.
---

# Scaffold Update

You are helping the user find and edit files in an existing Stoobly scaffold. Do not use this skill to create a scaffold (use `scaffold-create`) or to change one recorded response (use `request-update`).

## Inputs

- `app-dir-path` (optional) — scaffold app root from the `stoobly` router or the user. When set, use it; do not re-run `stoobly-agent scaffold describe` just to rediscover it.
- `context-dir-path` (optional) — the active context from the router. Used for `--context-dir-path` scoping and as the directory for commands other than `scaffold ...`. `scaffold.yml` lives in the app, not here.

## Step 1: Locate the scaffold

Use `app-dir-path` and `context-dir-path` from Inputs when provided. Otherwise resolve with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1 (do not restate those validity rules here); also keep `context_dir_path` from that output. Scaffold files live under `<app-dir-path>/.stoobly/services/`. If there is no valid scaffold, stop and suggest `scaffold-create`. Do not read `.config.yml` directly (the one exception is the `scaffold.services` edit named under Step 3).

If the app has two or more contexts (`app_config.scaffold.context_dir_paths` from `describe`, resolved against `app_dir_path`), confirm the context before any command-driven change (anything under **Command-driven** below, or anything that touches `scaffold.yml` or a `scaffold.services` list). Ask which one, listing the options, with the likeliest context pre-selected as the default: the one from Inputs, the one the user named, or the one containing the current directory. Being inside a context doesn't show that a new service belongs to it, so ask even then; when adding a service, also offer attaching it to more than one context (`--context-dir-path` can be repeated). Skip the question only if the user's request already names the context. File-level edits under `.stoobly/services/<SERVICE>/` don't need a context. Keep the chosen path as `context_dir_path` for the rest of the skill.

Also check whether `<app_dir_path>/.stoobly/scaffold.yml` exists (the file `stoobly-agent scaffold apply` reads by default). If it does, read it: it is the declarative record of scaffold commands (`app`, `service`, `workflow`, `setting`, `intercept`, …). Keep it in sync with any command-driven change (see Step 3).

## Step 2: Pick the service and workflow

Use this step for file-level work (and whenever a command needs a service or workflow name). A service is at `.stoobly/services/<SERVICE>`; its workflow is at `.stoobly/services/<SERVICE>/<WORKFLOW>/`. List the directories to see what exists. If the service or workflow isn't clear from the request, ask. If the change applies to more than one workflow (e.g. `mock` and `test`), ask whether to apply it to all of them — except for fixtures, where the body always goes under `record` and other workflows get `fixtures.yml` entries that reference it (see **Fixtures** under Step 3).

Not every workflow has every file:

- `fixtures.yml` and `public/` exist in `mock`, `test`, and `record` workflows (and custom workflows created from those templates, e.g. a `ci` workflow). `develop` has `init` and `lifecycle_hooks.py` but no fixtures or public folder. Older scaffolds may lack `fixtures.yml` / `public/` under `record`; if they are missing, create them to match the mock workflow layout (or recreate/upgrade the record workflow) before editing.
- `docker-compose.yml` exists only with the Docker runtime. With the local runtime, skip it and don't offer custom containers. The local runtime instead has a `run` script per workflow.
- `init` sits directly in the workflow directory (not in a `bin/` folder), in both runtimes.
- `fixtures.yml`, `public/` and `lifecycle_hooks.py` are wired in automatically, but scoped to the service's origin (its hostname, scheme and port). They don't apply to requests for other hosts. If the user wants a fixture for a different host, it belongs in that host's service (check with `stoobly-agent scaffold service list`).

## Step 3: Make the change

Follow **either** File-level **or** Command-driven below — not both. Show the user the diff, added lines, or command output (including any `scaffold.yml` change) before moving on.

**Where commands run.** Run `scaffold ...` commands from `app_dir_path` (or pass `--app-dir-path <app_dir_path>`); `scaffold.yml` is `<app_dir_path>/.stoobly/scaffold.yml`. Run every other command (e.g. `request list`, `request response show`) from `context_dir_path`. Pass `--context-dir-path <context_dir_path>` on `service create` and `workflow up` / `down` only when `context_dir_path` differs from `app_dir_path`: in a single-context app it would write a `services` list into the app root's config on `service create`, and `workflow create` / `workflow copy` then default to only those services.

- **Steps appended to `scaffold.yml`** (`scaffold service create`, `workflow create`, `setting ... set`, `intercept ...` without `--apply`): the step is written to the app's `scaffold.yml`. A declared `service create` step stores `--context-dir-path` as typed, and `scaffold apply` resolves a relative value against `<app_dir_path>/.stoobly`, so a relative path points at the wrong directory. When declaring a service for a non-root context, pass `--context-dir-path` as an absolute path (the same form `scaffold.yml` examples use); it is machine-specific, so mention that to the user. If they want a portable `scaffold.yml`, run `service create ... --apply` with `--app-dir-path` and `--context-dir-path` instead.
- **`scaffold apply`**: run it bare from `app_dir_path`. It reads the app's `.stoobly/scaffold.yml` and accepts neither `--app-dir-path` nor `--context-dir-path` (its only options are `--dry-run` and `--format`, plus an optional file path).
- **Commands that act immediately** (`--apply`, `service list`, `service show`, `workflow up/down`): pass `--app-dir-path <app_dir_path>`. On `service create --apply`, also pass `--context-dir-path <context_dir_path>` when the condition above holds, so the new service is attached to that context. Do the same on `workflow up` / `down`: without it, run from the app dir, the workflow brings up every service and uses the app root as its context instead of the chosen context's services and data.
- **Commands that edit `scaffold.yml` themselves** (`service update`, `service delete`, `workflow copy`): they sync the app's `scaffold.yml`. In a multi-context app they do not touch the context's `.stoobly/.config.yml` `scaffold.services`, so after a rename or delete, fix the old name there and tell the user. That entry is the one sanctioned direct edit of a `.config.yml`, because no CLI command renames or removes a context service. Touch nothing else in the file.

### File-level

All paths are relative to `.stoobly/services/<SERVICE>/<WORKFLOW>/`. Edit only non-hidden files. Dot-prefixed files (e.g. `.docker-compose.yml`, `.docker-compose.base.yml`) are scaffold-maintained and are overwritten by scaffold create/apply. Never modify core services `entrypoint`, `gateway`, or `stoobly_ui`.

| Task | File |
|---|---|
| Add a fixture for a URL | Body under `record/fixtures/`; entry in `record/fixtures.yml` and other workflows' `fixtures.yml` (see **Fixtures**) |
| Add static assets / mock files | `public/` |
| Add a lifecycle hook | `lifecycle_hooks.py` |
| Add a custom container (Docker runtime) | `docker-compose.yml` |
| Add custom run logic (local runtime) | `run` (runs after `init`) |

#### Fixtures

`fixtures.yml` maps `METHOD` -> path regex -> `headers`, `path` (response body file), `status_code`, and optional `scenario_keys`. Use a plain map (not a `- GET:` list). The generated file is all comments.

**Canonical body location:** always create the response body file under the **record** workflow's `fixtures/` folder (`.stoobly/services/<SERVICE>/record/fixtures/`). Other workflows reference that same file from their own `fixtures.yml` — do not copy the body into each workflow.

```yaml
# record/fixtures.yml — body lives next to this file
GET:
    /users/\d+:
        headers: {}
        path: ./fixtures/user-1.json
        status_code: 200
        # Optional: limit this fixture to specific scenarios
        # scenario_keys:
        #   - <SCENARIO-KEY-OR-ID>
```

```yaml
# mock/fixtures.yml or test/fixtures.yml — same entry, path points at record
GET:
    /users/\d+:
        headers: {}
        path: ../record/fixtures/user-1.json
        status_code: 200
```

- The pattern must fully match the request path, so write `\d+` for digits. The generated template and some docs show `d+` without the backslash, which only matches a literal `d`; don't copy that.
- A relative `path` resolves against the directory containing that workflow's `fixtures.yml`.
- An entry without a `path` is ignored.
- Optional `scenario_keys` is a list of scenario keys or scenario IDs. Omit it or leave it empty for a global fixture (matches any active scenario). When set, the fixture matches only if the active `scenario_key` equals a listed value (full key or parsed scenario id, with or without hyphens).
- If a `fixtures.yml` already has entries, add to them rather than rewriting the file.

**To add a fixture:**

1. Ensure `record/fixtures.yml` and `record/fixtures/` exist (create them to match the mock layout if the scaffold is older).
2. Write the response body only (not headers or status) to `record/fixtures/<name>`. For an existing request: find its key with `stoobly-agent request list --search "<path>"`, then `stoobly-agent request response show <REQUEST-KEY>`.
3. Add the entry in `record/fixtures.yml` with `path: ./fixtures/<name>` and the status/headers worth keeping.
4. Add the same entry in every other workflow that should serve it (`mock`, `test`, and custom workflows from those templates) with `path: ../record/fixtures/<name>`. If which workflows need it is unclear, ask — default to `mock` and `test` when present.

How fixtures apply depends on the workflow:

- **`mock` / `test`**: fixtures and `public/` are tried only when no recorded response matches.
- **`record`**: fixtures and `public/` are matched before the request goes upstream. On a match, the fixture is served (mock lifecycle hooks run; the request is not recorded). Use this to skip recording known static responses or to stub APIs that are not ready yet.

#### Public folder

The file's relative path is the request path (`public/users/1.json` serves `GET /users/1` and `/users/1.json`). Content-Type comes from the extension and status defaults to 200. Same workflow availability and match behavior as `fixtures.yml` above.

#### Lifecycle hooks

Add a Python function named for the event, with the matching context type, to `lifecycle_hooks.py`:

```python
from stoobly_agent.app.proxy.mock.context import MockContext

def handle_before_mock(context: MockContext):
    pass
```

Common events: `handle_before_request`, `handle_before_response`, `handle_before_record`, `handle_after_record`, `handle_before_mock`, `handle_after_mock`, `handle_before_test`, `handle_after_test`. Use `RecordContext` for record, `MockContext` for mock, `TestContext` for test, and `InterceptContext` (`from stoobly_agent.app.proxy.context import InterceptContext`) for the generic request/response events; follow the type hint already used in the generated file. In `record` mode, a fixture/`public` match runs `handle_before_mock` / `handle_after_mock` with `MockContext` instead of the record upload hooks. The context has no `.request` or `.response`; reach them through `context.flow.request` and `context.flow.response`. The function name must match the event exactly or the hook is never called, and its return value is ignored. Keep any hooks already in the file.

#### Custom containers (Docker runtime only)

Services in `docker-compose.yml` need `profiles: [<WORKFLOW>]` and either `app.ingress` (referenced by hostname) or `app.egress` (talks to other service containers) under `networks`.

#### Custom run (local runtime only)

Edit the workflow `run` script for logic that should run after `init`. Do not put rewrite/match/filter or intercept commands here — those belong under **Command-driven** (**Setting** / **Intercept**).

### Command-driven

Prefer running each command **without** `--apply` so `scaffold.yml` is updated, then apply it: `stoobly-agent scaffold apply` from `app_dir_path` (see **Where commands run**; "apply it as above" below means this). Get exact flags from `stoobly-agent opencli show scaffold` (do not guess). If there is no `scaffold.yml`, run with `--apply` for the immediate effect and mention the user can capture the setup in one (see `scaffold-create`). Do not hand-edit the INIT block in `build/*/init`.

#### App

- **Upgrade or refresh after a `stoobly-agent` upgrade:** apply it as above. Without a file, re-run `scaffold app create` and `scaffold service create` with the original options (and `--apply`). Keep the same `plugin` values. Regenerates scaffold-maintained (dot-prefixed) files; leaves fixtures, hooks, `public/`, and other user files in place. If apply rejects a renamed option key (e.g. `env` → `env_name` on `service create`), fix the key, then apply again.

#### Service

- **Add:** `stoobly-agent scaffold service create <SERVICE> ...`. Ask for name, hostname, port, and scheme (plus upstream only when it differs) before running; get exact flags from `stoobly-agent opencli show scaffold`. Prefer without `--apply` so a `service create` step is appended to `scaffold.yml`, then apply it as above. Without a `scaffold.yml`, run with `--apply`. For bootstrapping a new app (not just adding a service), use `scaffold-create`.
- **Change hostname, port, scheme, upstream, priority, or detached/OpenAPI:** `stoobly-agent scaffold service update <SERVICE> ...`. Syncs into that service's `service create` step in `scaffold.yml`. Restart the workflow for upstream/redirect changes to take effect. Do not run `scaffold workflow rewrite`; it is deprecated and does nothing.
- **Rename:** `stoobly-agent scaffold service update <SERVICE> --name <NEW-NAME>`. Change `service_name` on the `service create` step, and replace the old name in every `service:` list. Do not apply before the rename; applying first would create a second service.
- **Delete:** `stoobly-agent scaffold service list`, then `stoobly-agent scaffold service delete <SERVICE>`. Remove the service's `service create` step and drop it from every `service:` list; drop any workflow step whose list is then empty.

**Deleting a service is destructive.** It removes the whole `.stoobly/services/<SERVICE>/` directory, including the user's own `fixtures.yml`, `public/`, `lifecycle_hooks.py` and `init` edits, and it cannot be undone except through version control. Before running it, list what is in that directory, tell the user what will be lost, and get explicit confirmation. Suggest committing first. Never delete a core service (`build`, `entrypoint`, `gateway`, `stoobly_ui`).

#### Workflow

- **Add a workflow** (e.g. `develop`, or a custom one like `ci`): `stoobly-agent scaffold workflow create <NAME> --template <develop|mock|record|test> --service <SERVICE>`, then apply it as above. Without `--apply`, the command appends the step to `scaffold.yml`. For a pre-defined workflow, adding it to the `workflow` list on the `service create` step also works.
- **Clone a workflow:** `stoobly-agent scaffold workflow copy <WORKFLOW> <NEW-NAME> --service <SERVICE>`, then sync/`apply` as needed.

#### Setting

- **Rewrite, match, or filter rules:** `stoobly-agent scaffold setting rewrite set …`, `scaffold setting match set …`, or `scaffold setting filter set …`, then apply it as above. Do not edit `init` by hand. Without `--apply`, the command appends the step. Optional `--workflow` limits which workflows are updated.

#### Intercept

- **Set options / enable / disable:** `stoobly-agent scaffold intercept set …`, `scaffold intercept enable`, or `scaffold intercept disable`, then apply it as above. Without `--apply`, the command appends the step. Keep `enable` after `set` / setting rules.

## Step 4: Verify

Do not send live requests, start a workflow, or run `stoobly-agent intercept enable`. Verify with a static analysis via `scaffold-explain`:

1. Invoke the `scaffold-explain` skill (in Claude Code, the Skill tool or `/scaffold-explain`).
2. Pass `app-dir-path`, `context-dir-path`, and the change just made as the target (service, workflow, URL/path, fixture, rule, or hook).
3. Use **Static** mode — walk the decision chain against the files so the edit is wired as intended, without requiring a running workflow.

## Step 5: Surface next steps

Only include items that apply:

> **Next steps:**
> - Exercise it with a live request or E2E run once the workflow is up — use `e2e-test-run` for mock/test suites, or `triage` if something fails at runtime.
> - Commit the edited files (and `.stoobly/scaffold.yml` when a command-driven change updated it).
> - Wrong body on one recorded request → `request-update`. More scaffold questions → `scaffold-explain`.
