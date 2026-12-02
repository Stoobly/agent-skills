---
name: scaffold-explain
description: Explains an existing Stoobly scaffold without changing it — what is configured, what a running workflow is doing, and why a URL or test is (or isn't) mocked or recorded. Use when the user asks "what does this test record?", "why doesn't this URL get mocked?", "why isn't this request being recorded?", "what's running?", or wants to understand their services, workflows, rules, fixtures, hooks, or active scenario without opening the files themselves. Read-only. To change the setup use scaffold-update; for a failing test run use e2e-test-troubleshoot; for certificate, port, or startup problems use triage.
---

# Scaffold Explain

You are helping the user understand an existing Stoobly scaffold. This is the read-only counterpart to `scaffold-update`: **never edit files, run fix commands, or start or stop workflows.** Do not use this skill to create a scaffold (use `scaffold-create`), to change anything (use `scaffold-update`), or to debug a failing test run or a broken environment (use `e2e-test-troubleshoot` or `triage`). The difference is where the question starts: here it starts from a question about the setup, not from a failure.

## Inputs

- `app-dir-path` (optional) — scaffold app root from the `stoobly` router or the user. When set, use it; do not re-run `stoobly-agent scaffold describe` just to rediscover it.
- `context-dir-path` (optional) — the active context from the router. Commands other than `scaffold ...` run from here.
- A target (optional) — a URL, a test file, a service, a workflow, or nothing, which means the whole scaffold or the active workflow. If the request names none and more than one fits, ask once.

## Step 1: Locate the scaffold

Use `app-dir-path` and `context-dir-path` from Inputs when provided. Otherwise resolve with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1 (do not restate those validity rules here); also keep `context_dir_path` from that output. Do not read `.config.yml` directly. If there is no valid scaffold, stop and suggest `scaffold-create`. If the app has two or more contexts and the question is about one context's services or tests, ask which one.

Run `scaffold ...` commands from `app_dir_path` (or pass `--app-dir-path`); they fail outside a scaffold. Run every other command from `context_dir_path`. Get exact syntax from `stoobly-agent opencli show scaffold`, `intercept`, or `setting` rather than guessing flags. Then list what exists with `stoobly-agent scaffold service list` and, for the services in question, `stoobly-agent scaffold service show <SERVICE>`.

## Step 2: Pick the mode

- **Static** — explain how the scaffold, a workflow, a URL, or a test is configured. Works whether or not anything is running.
- **Active workflow** — the user asks what is running or what a workflow has done. Run `stoobly-agent scaffold workflow show` (add `--verbose` for detail; pass a workflow name to focus on one). Then `stoobly-agent intercept show` for the live mode, policy, and whether interception is enabled, and `stoobly-agent setting scenario show` for the active scenario. Report which services are up and in which workflow, mode, and scenario, then continue to Step 3 to say which rules, fixtures, and hooks apply. If nothing is running, say so and fall back to static.

In active mode you may also summarize the request logs, read-only: `stoobly-agent scaffold request logs list <WORKFLOW>`. Group by service or URL and say what was recorded, mocked, or passed through. **If the summary shows 499s, errors, or mock failures, stop explaining and hand off:** use `e2e-test-troubleshoot` when a test is involved, otherwise `triage`. Pass along the workflow name, `app_dir_path`, `context_dir_path`, and the failing log entries so the next skill does not rediscover them.

## Step 3: Gather the effective config

Look only at what the target needs. Workflow files live under `<app-dir-path>/.stoobly/services/<SERVICE>/<WORKFLOW>/`; see `scaffold-update` Step 3 (**File-level** / **Command-driven**) for what each path holds and which workflows have it. Read:

- `.stoobly/scaffold.yml` (when present) — the declarative record of `app` / `service` / `workflow` / `setting` / `intercept` commands. Setting and intercept steps are what `scaffold apply` writes into the INIT block of `build/<WORKFLOW>/init`; prefer citing a step here when explaining where a rule or intercept option came from.
- `build/<WORKFLOW>/init` — the rewrite, match, filter, and intercept commands applied at workflow startup (inside the `##### STOOBLY SCAFFOLD INIT BEGIN/END #####` block when present). Also read `<SERVICE>/<WORKFLOW>/init` for any service-local lines. Say which file each rule came from. A rule in `build/<WORKFLOW>/init` applies to that workflow's mode, not only to one service.
- `.stoobly/settings.yml` — the project's saved intercept state (mode, active) and its filter and rewrite rules. `stoobly-agent intercept show` reads this file, so it works with nothing running. A workflow's `init` can change these settings when it starts, so the saved values describe the project at rest, not necessarily a live run.
- `fixtures.yml`, `public/`, and `lifecycle_hooks.py` — wired in automatically, but **scoped to the service's origin** (hostname, scheme, and port). They don't apply to other hosts. Fixture response bodies are canonical under `record/fixtures/`; other workflows' `fixtures.yml` entries usually point at `../record/fixtures/...`.
- For a question about a test: the test file, the interceptor wiring (`urls`, scenario key or name, mode overrides), and anything that answers requests before Stoobly sees them — Playwright `page.route` / `context.route`, Cypress `cy.intercept` with `req.reply`, MSW, or helpers that short-circuit the network.

Do not read snapshot files under `.stoobly/snapshots/` directly. To see what a recording contains, use `stoobly-agent request list --search "<path>"` and `stoobly-agent request response show <REQUEST-KEY>`.

## Step 4: Walk the decision chain

For a "why is / isn't this URL mocked or recorded" question, go through these in order and answer each one. Stop at the first link that decides the outcome, but still report the links before it.

1. **Origin** — does the URL's hostname, scheme, and port match a service from `service list`? If not, no fixture, public file, or hook for that service applies.
2. **Interception** — is it enabled, and in which mode and policy (`intercept show`)? In `record`, the `api` policy keeps only responses with a JSON, XML, or `text/plain` `Content-Type`; HTML, images, and scripts are not recorded. If interception is disabled, nothing below happens.
3. **Filter rules** — does a rule in either `init` location (`build/<WORKFLOW>/init` or `<SERVICE>/<WORKFLOW>/init`) or in `settings.yml` include or exclude it for this mode and method?
4. **Match and rewrite rules and hooks** — do they change the request before lookup, or the response after?
5. **Test overrides** — for a test, does a framework stub answer the request before it reaches the proxy? Then it never appears in Stoobly's logs, and that may be intentional.
6. **Lookup (mock and test modes)** — is there a recording in the **active scenario** (a missing scenario key or name means none is searched), and failing that a fixture, and failing that a `public/` file? Fixtures and `public/` are tried only when no recording matches; in `record` they are matched before the request goes upstream and are not recorded. With none, the result is `499 Request not found`.

`stoobly-agent setting scenario show` prints nothing when no scenario is active; treat empty output as "no scenario set". State what you could and could not verify: with nothing running, `intercept show` and the rules in `settings.yml` reflect the saved project settings, and `init` may change them at startup. Say which parts of the answer rest on files alone and which on a running workflow.

## Step 5: Answer

Keep it short:

- A one-line verdict ("`GET /users/1` is mocked from the `signup` scenario" / "not recorded: the `api` policy skips its `text/html` response").
- The chain, one line per link, each with its source — a file and line, or the command that produced it.
- Next steps, naming the skill that fits: `scaffold-update` to change a rule, fixture, hook, or service setting; `request-update` for one wrong recorded response; `e2e-test-troubleshoot` or `triage` when only runtime evidence can settle it.

Do not offer to apply a change yourself, and do not run one to "confirm" the explanation. If the user wants it changed, hand off.
