---
name: e2e-test-run
description: Runs the user's E2E test suite (or a focused spec) against Stoobly mocks or
  recordings — executes the Playwright/Cypress test code, bringing up the mock or test
  workflow (or a standalone agent) as the backdrop, setting STOOBLY_INTERCEPT_MODE, then
  tearing down and checking request logs. Use when the user wants to run their E2E tests with
  Stoobly, run test:mock / test:e2e npm scripts, or execute E2E tests through the Stoobly
  proxy. Not for running a mock or test workflow without a test suite (stoobly-agent CLI),
  recording traffic (e2e-test-write), first-time wiring (e2e-test-setup),
  authoring specs (e2e-test-write), or debugging a failed run
  (e2e-test-troubleshoot).
---

# E2E Test Run

You are helping the user **run** their already-wired E2E test code through Stoobly. The **mock** or **test** workflow is only the environment the tests run against; if the user just wants a workflow up or down without running tests, this skill doesn't apply. Prefer existing npm scripts when present. Execute commands yourself; do not only print them.

Do **not** record traffic in this skill. Capturing or overwriting recordings belongs to `e2e-test-write`.

Handoffs:

- No interceptor wiring → `e2e-test-setup`
- Need a new / converted spec, or need to **record** traffic → `e2e-test-write`
- Run failed or mocks wrong → `e2e-test-troubleshoot` (scaffold) or `triage` (standalone)

## Inputs

- `context-dir-path` (optional) — scaffold context path from the `stoobly` router or the user. When set, use it; do not re-run `stoobly-agent scaffold describe` just to rediscover it.
- `app_dir_path` (optional) — scaffold app root from the same handoff. When missing alongside `context-dir-path`, resolve both with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1 (or treat as **standalone** if describe is invalid).

## Step 1: Detect setup

- **Scaffold** — use `app_dir_path` / `context_dir_path` from Inputs (or the resolve fallback). Note whether `package.json` lives at the app root or elsewhere (monorepo → you will need `--app-dir-path` / `--context-dir-path` on workflow commands).
- **Standalone** — no scaffold workflow; use `stoobly-agent run` / `intercept set` instead.

Also confirm wiring exists (`stoobly` in `package.json`, Playwright fixture or Cypress support calling the interceptor). If missing, stop and use setup.

Detect the test command from `package.json` scripts and lockfile (npm / yarn / pnpm): prefer repo scripts like `test:mock`, `test:e2e`, `test`; otherwise `npx playwright test` / `npx cypress run`. Do not use `test:record` or record workflows here — hand those to write.

## Step 2: Choose mode and scope

Ask only what is unclear:

1. **Mode** — default **mock** for day-to-day. Use **test** when the user wants the scaffold `test` workflow (contract/diff against recorded mocks). If they ask to **record**, stop and use `e2e-test-write`.
2. **Scope** — full suite vs one file/grep/spec (e.g. `npx playwright test tests/checkout.spec.ts`, `cypress run --spec ...`).
3. **Keep workflow up?** — default: tear down after the run. Leave it up only if the user asks.

Align agent/workflow with the JS client:

| Intent | Scaffold workflow | `STOOBLY_INTERCEPT_MODE` |
| --- | --- | --- |
| Day-to-day mocks | `mock` | unset or `mock` |
| Replay/assert recordings | `test` | `test` (or as the suite expects) |

## Step 3: Run

Show the exact command plan, then execute it.

### Prefer existing npm scripts

If `package.json` already has combined scripts (e.g. `test:mock`, `stoobly:mock:e2e_test`), use those. They should already wrap `up` → tests → `down` with the `RESULT=$?` pattern. Skip `test:record` / record scripts — those belong to write.

### Scaffold — manual / ad hoc

Always pass `--detached` on `workflow up`. Capture the test exit code before `down`:

```bash
cd <context_dir_path>

stoobly-agent scaffold workflow up <workflow> --detached --app-dir-path <app_dir_path>
# CI / non-interactive: also --ca-certs-install-confirm y --hostname-install-confirm y

STOOBLY_INTERCEPT_MODE=<mode> <test-command>   # omit env for default mock; use test when running the test workflow
RESULT=$?

stoobly-agent scaffold workflow down <workflow> --app-dir-path <app_dir_path>
exit $RESULT
```

Footguns:

- Without `--detached`, Docker `up` attaches to logs and never reaches the tests.
- `&&` alone skips teardown on failure; bare `;` lets `down` mask a test failure — use `RESULT=$?`.
- Same `--app-dir-path` on `up` and `down`.
- Windows: use `cross-env STOOBLY_INTERCEPT_MODE=mock` (or `test`) instead of a bare env prefix.

### Standalone — no scaffold

```bash
stoobly-agent run --intercept --intercept-mode <mode>
# or, if already running:
stoobly-agent intercept set --mode <mode>

STOOBLY_INTERCEPT_MODE=<mode> <test-command>
```

Use `<mode>` of `mock` or `test` only. Leave the agent running unless the user wants it stopped.

## Step 4: Confirm interception

After the run (especially if the test failed):

- **Scaffold:** from `app_dir_path` → `stoobly-agent scaffold request logs list <workflow>`
- **Standalone:** `stoobly-agent request logs list`

Report whether expected requests appeared and whether they were mocked/passed through. Do not claim success if logs are empty for traffic that should have matched interceptor `urls`.

Empty logs after a run that should have intercepted → `e2e-test-troubleshoot` (scaffold) or `triage` (standalone). Assertion / selector failures with healthy Stoobly logs → fix the test (or `e2e-test-write`); wrong single response body → `request-update`. Missing recordings for a new flow → `e2e-test-write` to record first.

## Step 5: Surface next steps

Only include items that apply:

> **Next steps:**
> - Day-to-day: mock workflow + default/`mock` mode.
> - Contract/diff runs: test workflow + `STOOBLY_INTERCEPT_MODE=test`.
> - Re-run a single spec anytime with the same up → test → down pattern.
> - Need to capture or overwrite traffic → E2E Test Write. Failures → E2E Test Troubleshoot (scaffold) or Triage (standalone). New specs → E2E Test Write.
