---
name: e2e-test-write
description: Authors Playwright/Cypress (or generic) E2E test specs that use the already-wired
  Stoobly JS client — scenarios and fixtures. As a final step, runs the new spec once to
  capture its flow's traffic with the scaffold record workflow as the backdrop. Use when
  the user wants to write a new E2E test with Stoobly, add a Stoobly-backed spec, record a user
  flow from a test, or convert an existing test to use Stoobly scenarios. Not for recording
  traffic or running a record workflow without a test spec (stoobly-agent CLI), mock/test suite
  runs (e2e-test-run), first-time interceptor wiring (e2e-test-setup), or
  debugging a failing wired suite (e2e-test-troubleshoot). Requires an existing scaffold.
---

# E2E Test Write

You are helping the user **write E2E test specs** that use the Stoobly JavaScript client (`stoobly`), then, as the final step, record traffic for the new/changed flow by running that spec. The **record** workflow is only the environment the spec runs against; if the user just wants to record traffic or bring a record workflow up or down without a test spec, this skill doesn't apply. This skill **writes test code** after showing the proposed files/diffs and getting confirmation — it does not just explain the docs.

Do **not** run mock or test workflows here. After a successful record capture, hand off to `e2e-test-run` for day-to-day mock / contract test execution.

If no scaffold is detected, stop and suggest `scaffold-create`. If the interceptor is not wired yet, use the E2E Test Setup skill instead. If a wired test is failing under mock/test, use the E2E Test Troubleshoot skill instead.

Client API source of truth: the [stoobly-js README](https://github.com/Stoobly/stoobly-js/blob/master/README.md) (Integrating with Playwright / Cypress / Recording requests) and package exports (`stoobly`, `stoobly/constants`, `stoobly/types`).

Handoffs:

- No scaffold → `scaffold-create`
- No interceptor wiring → `e2e-test-setup`
- Stoobly fixture / `public/` stub needed for a service URL → `scaffold-update` (create it in that service’s workflow — do not invent `fixtures.yml` / `public/` edits here)
- After recording succeeds → `e2e-test-run` (mock or test)
- Record run failed / empty logs → `e2e-test-troubleshoot`

## Inputs

- `context-dir-path` (optional) — scaffold context path from the `stoobly` router or the user. When set, use it; do not re-run `stoobly-agent scaffold describe` just to rediscover it.
- `app_dir_path` (optional) — scaffold app root from the same handoff. When missing alongside `context-dir-path`, resolve both with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1.

## Step 1: Confirm wiring exists

1. Check `package.json` for the `stoobly` dependency.
2. Detect the E2E framework (`@playwright/test`, `cypress`, or other).
3. Find existing Stoobly wiring:
   - **Playwright** — a fixture that exports `test` (e.g. `**/fixtures/stoobly.{ts,js}`) and calls `playwrightInterceptor`
   - **Cypress** — support file (e.g. `cypress/support/e2e.{ts,js}`) that calls `cypressInterceptor` and `enable()` in `beforeEach`
   - **Other** — `stoobly.interceptor(...)` enabled in the runner's per-test setup hook

If wiring is missing or incomplete, stop and use `e2e-test-setup`. Do not recreate fixtures here unless a tiny import-path fix is required for the new spec.

## Step 2: Resolve scaffold paths

Use `context-dir-path` / `app_dir_path` from Inputs when provided. Otherwise resolve with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1 (do not restate those validity rules here). Keep both paths for later record / verify steps. This skill assumes a scaffold exists — if there is no valid scaffold, stop and suggest `scaffold-create`.

If Inputs did not supply `context-dir-path` and describe shows two or more `context_dir_paths`, infer from the user's prompt (named app/context, cwd matching a path, etc.). If unclear, **ask which one to use** — list options from `context_dir_paths` resolved against `app_dir_path`.

Do **not** create or reconfigure the Stoobly client / interceptor here — that belongs to `e2e-test-setup` (including which services/`urls` to record). Specs in this skill reuse the existing wiring.

## Step 3: Clarify the flow to cover

Ask only what the user's request left open:

1. **User flow and assertions** — which UI path, and what should pass/fail?
2. **App URL / route** under test (`page.goto` / `cy.visit` target).
3. **Scenario strategy** — prefer defaults unless the user asks otherwise:
   - Per-test scenario from the test title path via `withScenarioNameFromTest()` (README pattern)
   - Or a shared `scenarioKey` / `scenarioName` when several tests should share one recording
4. **Recording** — this skill always captures with `STOOBLY_INTERCEPT_MODE=record`. Prefer env-driven mode in the test (`mock` when unset for later day-to-day runs). Only hardcode a mode in the test for an explicit one-off.
5. **Stoobly fixtures** — if the flow needs a stubbed response (API not ready yet, or a known static response that should not be recorded), do **not** edit scaffold `fixtures.yml` / `public/` in this skill. Hand off to `scaffold-update` so the fixture is created in the **respective service** (the one whose hostname/scheme/port matches the URL — check with `stoobly-agent scaffold service list`). That skill puts the body under the service's **record** `fixtures/` folder and updates other workflows' `fixtures.yml` to reference it. Resume this skill after the fixture exists (or run scaffold-update first if the stub is a prerequisite for a meaningful record).

## Step 4: Write the spec

Show the **full proposed file contents** (new files) or diffs (edits), then ask "Ready to write these? (yes / let me review first)" before writing anything.

Match the repo's language (TS vs JS), test directory layout, and existing style (describe nesting, locators, helpers).

### Shared rules (all frameworks)

- Interception must be **enabled before** any network call that should receive `X-Stoobly-*` headers.
- URL patterns and Stoobly object construction already live on the shared interceptor from setup — do not recreate `new Stoobly()` / interceptor constructors or reconfigure `urls` in every test unless the user needs a narrower set for one spec (`enable({ urls: [{ pattern }] })`).
- Import overrides from `stoobly/constants`: `InterceptMode`, `RecordPolicy`, `RecordOrder`, `RecordStrategy`, `MockPolicy`, `TestPolicy`.
- Fluent setters (`withScenarioName`, `withInterceptModeRecord`, …) apply to later requests **without** re-calling `enable()` while interception is active. Use `withDefaultSettings()` to clear fluent overrides back to constructor defaults.
- Prefer `enable()` / `disable()` — do not use deprecated `apply()` / `clear()` in new code.
- Assert **user-visible behavior** (UI, navigation, status). Do not assert Stoobly headers unless writing a library-integration test.

### Playwright

```ts
import { test, expect } from '../fixtures/stoobly'; // adjust relative path

test('checkout shows confirmation', async ({ page, stooblyInterceptor }) => {
  // Fixture should already: withContext/withPage, withScenarioNameFromTest, withTestTitle, enable()
  // Override only when needed:
  // stooblyInterceptor.withScenarioName('checkout-happy-path');

  await page.goto('/checkout');
  await expect(page.getByRole('heading', { name: /confirmation/i })).toBeVisible();
});
```

Rules:

- Specs **must** import `test` / `expect` from the Stoobly fixture, not `@playwright/test`.
- Prefer the fixture's auto-enable path (`{ auto: true }` from setup). If the fixture only exposes the interceptor, enable in `beforeEach` as in the README:

```ts
test.beforeEach(async ({ page, context, stooblyInterceptor }, testInfo) => {
  await stooblyInterceptor
    .withContext(context) // or .withPage(page) for single-page only
    .withScenarioNameFromTest(testInfo)
    .withTestTitle(testInfo.title)
    .enable();
});
```

- Use `withContext(context)` when the flow opens new pages, extensions, or service workers; `withPage(page)` alone misses those.
- If the test uses `context.request` / `APIRequestContext`, after `enable()` copy headers: `await context.setExtraHTTPHeaders((stooblyInterceptor as any).headers)`.
- Playwright does not auto-detect titles — pass `testInfo` into `withScenarioNameFromTest` / `withTestTitle` when the fixture does not.

### Cypress

Prefer extending the existing support-file wiring from setup. If the support file already `enable()`s in `beforeEach`, the spec is ordinary Cypress — do **not** construct a new `Stoobly` / `cypressInterceptor` in the spec:

```js
describe('Checkout', () => {
  it('shows confirmation', () => {
    cy.visit('/checkout');
    cy.contains('h1', /confirmation/i).should('be.visible');
  });
});
```

When the support file does not set the scenario, only add fluent overrides in `beforeEach` against the shared interceptor (still created in setup):

```js
describe('Checkout', () => {
  beforeEach(function () {
    // Support file owns construction; specs only override scenario when needed
    interceptor.withScenarioNameFromTest().enable();
  });

  it('shows confirmation', () => {
    cy.visit('/checkout');
    cy.contains('h1', /confirmation/i).should('be.visible');
  });
});
```

Rules:

- Use `function ()` for `beforeEach`, not an arrow.
- Never issue synchronous `XMLHttpRequest` with the interceptor on — it hangs Cypress.
- Cypress can derive the current test title; `withScenarioNameFromTest()` builds the scenario from `Cypress.currentTest.titlePath`.
- A module-scoped interceptor instance can **preserve** fluent setting changes across tests — call `withDefaultSettings()` when you need isolation.
- Missing or incomplete support-file wiring → stop and use `e2e-test-setup`.

### Other frameworks (generic `interceptor()`)

Assume setup already constructed `stoobly.interceptor({ … })` with mode, record options, and `urls`. Specs only enable / override:

```js
// per-test setup (shared interceptor from setup):
interceptor.withTestTitle(currentTestName).enable();
// teardown if the process is reused across tests:
interceptor.disable();
```

If that shared interceptor does not exist yet, stop and use `e2e-test-setup`.

## Step 5: Optional per-test overrides

Only when the user needs them:

| Goal | API |
| --- | --- |
| Named scenario (not title-derived) | `withScenarioName('…')` or `withScenarioKey('…')` |
| Reset fluent overrides | `withDefaultSettings()` |
| Stop interception mid-test | `disable()` (re-`enable()` if needed later) |
| Narrow URLs for one test | `enable({ urls: [{ pattern }] })` — replaces the active URL set |

Record defaults when capturing (match setup / README): `RecordPolicy.All`, `RecordOrder.Overwrite`, `RecordStrategy.Full`.

**Overwrite footgun:** with `RecordOrder.Overwrite`, overwrite headers are sent only on the **first** matching request per URL pattern until `enable()` runs again. Re-enable between intentional overwrite batches.

## Step 6: Record the flow

Do not treat the work as done without a successful **record** capture. Use `app_dir_path` / `context_dir_path` from Step 2.

Do **not** bring up mock or test workflows here, and do not re-run in mock/test mode — that is `e2e-test-run`.

From `context_dir_path`, bring up the record workflow and run the new test with `STOOBLY_INTERCEPT_MODE=record`:

```bash
cd <context_dir_path>

stoobly-agent scaffold workflow up record --detached --app-dir-path <app_dir_path>
# CI / non-interactive: also --ca-certs-install-confirm y --hostname-install-confirm y

STOOBLY_INTERCEPT_MODE=record <test-command>
RESULT=$?

stoobly-agent scaffold workflow down record --app-dir-path <app_dir_path>
exit $RESULT
```

If `package.json` already has a combined record script (e.g. `test:record`), prefer that.

### Footguns

- Without `--detached`, Docker `up` attaches to logs and never reaches the tests.
- `&&` alone skips teardown on failure; bare `;` lets `down` mask a test failure — use `RESULT=$?`.
- Same `--app-dir-path` on `up` and `down`.
- Windows: use `cross-env STOOBLY_INTERCEPT_MODE=record` instead of a bare env prefix.

## Step 7: Verify

Confirm interception after the record run. Expected requests are those the CUT issues that match interceptor `urls` **and** are not fulfilled/aborted by a framework override in the test (Playwright `page.route` / `context.route` + `fulfill`/`abort`, Cypress `cy.intercept` stubs / `req.reply`, MSW, or similar — those never reach Stoobly).

From `app_dir_path`, run `stoobly-agent scaffold request logs list record` — expected requests should appear.

Do not treat a missing overridden URL as a record failure. If a record run that should have hit the interceptor `urls` (non-overridden traffic) left the logs empty (cert / proxy / URL pattern / `enable()` lifecycle / unexpected framework stub), hand off to `e2e-test-troubleshoot`.

## Step 8: Surface next steps

Only include items that apply. Prefer handing off to run after a good record:

> **Next steps:**
> - Keep importing `test` from the Stoobly fixture (Playwright) so interception stays active.
> - **Next: use the E2E Test Run skill** to execute the suite in mock (day-to-day) or test (contract/diff) mode — do not mock/test from this skill.
> - Bring record workflow down to snapshot recordings. Commit them into Git when the scenario looks good.
> - Need a Stoobly `fixtures.yml` / `public/` stub for a service URL → Scaffold Update skill (in that service). Wrong mock body for one recorded request → Request Update skill. Failing mock/test run → E2E Test Troubleshoot skill.
