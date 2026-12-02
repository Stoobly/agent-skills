---
name: e2e-test-setup
description: Wires the Stoobly JavaScript client (npm `stoobly`) into an E2E test
  suite — interceptor setup, scenarios, npm scripts, a docs.stoobly.com sample
  spec, and a mock verification run that expects Stoobly's 499 (unrecorded)
  response. Has dedicated support for Playwright and Cypress today, plus a
  generic interceptor for other frameworks (Puppeteer, WebdriverIO, TestCafe,
  vanilla JS, etc.). Use when the user wants to integrate Stoobly with their E2E
  tests, add Stoobly to Playwright/Cypress/another test framework, set up the JS
  client, use the `stoobly` npm package, or record/mock API traffic from their
  test code. Requires an existing scaffold.
---

# E2E Test Setup

You are helping the user wire the Stoobly JavaScript client library into their E2E test suite. This skill **writes code** into the user's repo (interceptor wiring, npm scripts) after showing exactly what will change and getting confirmation — it does not just explain the docs.

The library has dedicated, framework-tailored interceptors for **Playwright** and **Cypress** today — these are the popular examples covered in detail below, not an exhaustive list. Any other framework (Puppeteer, WebdriverIO, TestCafe, Nightwatch, Selenium, a custom runner, or plain Node/browser code) works through the generic `interceptor()` method; more framework-specific interceptors may be added over time, so re-check `stoobly/package.json`'s exports if a framework the user names isn't listed here.

This skill assumes a scaffold exists — if none is detected, stop and suggest `scaffold-create`. If the test suite is already wired and the user wants a new spec (or to convert an existing one to Stoobly scenarios/mocks), use the E2E Test Write skill instead. If a wired test is failing, use the E2E Test Troubleshoot skill instead — this skill is for first-time interceptor wiring, not writing specs or debugging an existing integration.

## Inputs

- `context-dir-path` (optional) — scaffold context path from the `stoobly` router or the user. When set, use it; do not re-run `stoobly-agent scaffold describe` just to rediscover it.
- `app_dir_path` (optional) — scaffold app root from the same handoff. When missing alongside `context-dir-path`, resolve both with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1.

## Step 1: Install JS client

Infer the package manager from the lockfile (`package-lock.json` → npm, `yarn.lock` → yarn, `pnpm-lock.yaml` → pnpm). If `stoobly` is not already in `package.json`, install it as a dev dependency:

```bash
npm install stoobly --save-dev
# or
yarn add -D stoobly
```

## Step 2: Detect test framework

Read `package.json` to determine:

- **E2E framework**: check `dependencies`/`devDependencies` for `@playwright/test`, `cypress`, and other common runners (`puppeteer`, `webdriverio`, `testcafe`, `nightwatch`, `selenium-webdriver`, etc.). Playwright and Cypress get dedicated wiring (Step 4); anything else uses the generic interceptor.
- **Existing `stoobly` dependency**: already installed? (should be after Step 1)
- **Package manager**: same lockfile inference as Step 1.
- **Module system**: `"type": "module"` (ESM) vs CommonJS.

Also check for a framework config file (`playwright.config.*`, `cypress.config.*`, or equivalent), a `tsconfig.json` (determines whether wiring should be TypeScript or JavaScript), and existing test/support directory layout so new files match it.

Run `node --version` and confirm it's 18 or higher — the library requires it.

If no framework is detected, ask the user which one they're using rather than guessing. If more than one is present, ask which they want wired.

## Step 3: Determine API base URLs

### 1. Resolve scaffold context

Use `context-dir-path` / `app_dir_path` from Inputs when provided. Otherwise resolve with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1 (do not restate those validity rules here). Keep both paths for later verify / npm-script steps. This skill assumes a scaffold exists — if there is no valid scaffold, stop and suggest `scaffold-create`.

If Inputs did not supply `context-dir-path` and describe shows two or more `context_dir_paths`, infer from the user's prompt (named app/context, cwd matching a path, etc.). If unclear, **ask which one to use** — list options from `context_dir_paths` resolved against `app_dir_path`.

Note whether `package.json` lives at `app_dir_path` or elsewhere — this determines whether npm scripts need `--app-dir-path`/`--context-dir-path` in Step 6.

### 2. List services and ask which to record

```bash
stoobly-agent scaffold service list --context-dir-path <context-dir-path>
```

From the output, use `scheme`, `hostname`, and `port` for user-defined services (those with a hostname — skip core services like `build`, `entrypoint`, `gateway`, `stoobly-ui` with no hostname). Build each service's base URL (e.g. `https://api.example.com` when scheme is `https`, hostname is `api.example.com`, port is `443`).

**Ask the user which service(s) they want to record from.** Present the hostname services with their base URLs so they can choose one or more. Do not assume all services — wait for their selection.

The selected service URL(s) become the interceptor `urls` patterns in Step 4 (e.g. `new RegExp('https://api.example.com/.*')` or `{ pattern: ... }`). Prefer patterns that cover the chosen service origin(s).

**Always include the sample verification host** in `urls` (in addition to selected service URLs): `https://docs.stoobly.com` or `new RegExp('https://docs\\.stoobly\\.com/.*')`. Step 4 adds a sample test that visits that page; Step 7 runs it to prove interception.

## Step 4: Write the wiring

Show the **full proposed file contents** (new files) or diffs (edits to existing files) for the following, and ask "Ready to write these? (yes / let me review first)" before writing anything.

Use the dedicated Playwright or Cypress wiring below when one of those applies; otherwise use the generic interceptor further down. Prefer the defaults from the [stoobly-js README](https://github.com/Stoobly/stoobly-js/blob/master/README.md) (Integrating with Playwright / Cypress / Recording requests) — no need to ask:

- **Mode**: `process.env.STOOBLY_INTERCEPT_MODE` (or `Cypress.env('STOOBLY_INTERCEPT_MODE')`), default `'mock'` when unset.
- **Record options** (pass on the interceptor constructor):
  - `policy: RecordPolicy.All`
  - `order: RecordOrder.Overwrite` (library default is `Append`; README examples use `Overwrite`)
  - `strategy: RecordStrategy.Full`
- Import `RecordPolicy`, `RecordOrder`, `RecordStrategy` (and `InterceptMode` if mapping the env string) from `stoobly/constants`.

### Playwright

Write a fixture module (path matching the repo's existing test layout, e.g. `tests/fixtures/stoobly.ts` or `.js`) that exports an extended `test`, following the README fixture pattern:

- Create `stoobly.playwrightInterceptor({ mode, record: { policy, order, strategy }, urls })` once with `urls` from Step 3 and the defaults above.
- `base.extend({ stooblyInterceptor: [async ({ context, page }, use, testInfo) => { ... }, { auto: true }] })`. `auto: true` is required so interception starts before any other fixture makes a network call.
- Inside: chain `.withContext(context)` (or `.withPage(page)` per README), `.withScenarioNameFromTest(testInfo)`, `.withTestTitle(testInfo.title)`, then `await interceptor.enable()`.
- If any tests use `context.request` / Playwright's `APIRequestContext` (scan the suite): after `enable()`, add `await context.setExtraHTTPHeaders((interceptor as any).headers)` with a comment that `context.route()` does not intercept `APIRequestContext` calls, so headers must be copied onto the context explicitly.

Tell the user to import `test` from this fixture module instead of `@playwright/test` in their spec files. Do **not** rewrite the whole suite unasked.

**Also add a sample Playwright spec** (path matching the repo layout, e.g. `tests/stoobly-sample.spec.ts`) that imports `test`/`expect` from the Stoobly fixture and visits docs for verification. With **mock** mode and nothing recorded yet, Stoobly returns **499** and the body `Request not found…` — that is the expected success signal (proxy + interceptor working):

```ts
import { test, expect } from './fixtures/stoobly'; // adjust relative path

test('stoobly sample gets 499 for unrecorded docs.stoobly.com', async ({ page }) => {
  const response = await page.goto('https://docs.stoobly.com');
  expect(response?.status()).toBe(499);
  await expect(page.locator('body')).toContainText(/Request not found/i);
});
```

This file is what Step 7 runs — keep it until verification succeeds; the user can delete it afterward.

### Cypress

Wire into `cypress/support/e2e.js` or `.ts` (create if it doesn't exist, otherwise append), following the README:

- Ensure `cypress.config.*` exposes `env.STOOBLY_INTERCEPT_MODE` from `process.env.STOOBLY_INTERCEPT_MODE`.
- Module-level: construct `stoobly.cypressInterceptor({ mode, record: { policy, order, strategy }, urls })` with the defaults above and `urls` from Step 3 (selected service origins + `docs.stoobly.com`).
- `beforeEach(function () { ... })` — prefer the `function()` form (not an arrow) for Cypress lifecycle consistency.
- Inside: `interceptor.withScenarioNameFromTest().enable()`.
- Comment explaining why `enable()` must run in `beforeEach`: Cypress clears all `cy.intercept`s between tests.
- If the repo has any synchronous `XMLHttpRequest` calls, flag that they'll hang Cypress with the interceptor active and should be converted to async/`cy.request`.
- A module-scoped interceptor instance can **preserve** fluent setting changes across tests — call `withDefaultSettings()` when you need isolation, or recreate via a factory each `beforeEach`.

Example support-file construction (`urls` patterns come from Step 3; include optional rewrite/redaction when needed):

```js
import Stoobly from 'stoobly';
import {
  InterceptMode,
  RecordPolicy,
  RecordOrder,
  RecordStrategy,
  RequestParameter,
} from 'stoobly/constants';

const stoobly = new Stoobly();
const buildInterceptor = () =>
  stoobly.cypressInterceptor({
    mode: Cypress.env('STOOBLY_INTERCEPT_MODE'),
    record: {
      policy: RecordPolicy.All,
      order: RecordOrder.Overwrite,
      strategy: RecordStrategy.Full,
    },
    urls: [{
      pattern: new RegExp('https://api.example.com/.*'), // from Step 3 selected service(s)
      rewriteRules: [{
        parameterRules: [
          {
            name: 'Authorization',
            modes: [InterceptMode.mock, InterceptMode.record], // Optional: limit to specific modes
            value: 'Bearer <TOKEN>', // Redact value
            type: RequestParameter.Header,
          },
        ],
      }],
    }, {
      pattern: new RegExp('https://docs\\.stoobly\\.com/.*'), // always include sample host
    }],
  });

beforeEach(function () {
  // cy.intercept is cleared between tests — enable() must run every beforeEach
  buildInterceptor().withScenarioNameFromTest().enable();
});
```

**Also add a sample Cypress spec** (e.g. `cypress/e2e/stoobly-sample.cy.js` / `.ts`) that visits docs for verification. Same expectation as Playwright: **499** + `Request not found` under mock with no recording (`failOnStatusCode: false` so Cypress does not fail on 499 before the assertion):

```js
describe('Stoobly sample', () => {
  it('gets 499 for unrecorded docs.stoobly.com', () => {
    cy.visit('https://docs.stoobly.com', { failOnStatusCode: false });
    cy.contains(/Request not found/i);
  });
});
```

This file is what Step 7 runs — keep it until verification succeeds; the user can delete it afterward.

### Other frameworks (generic interceptor)

For any framework without a dedicated method — Puppeteer, WebdriverIO, TestCafe, Nightwatch, Selenium, a custom runner, or plain Node/browser code — use `stoobly.interceptor(settings)` as in the README Recording requests section. It patches `fetch`/`XMLHttpRequest` directly rather than hooking into a specific framework's routing layer, so it works anywhere JS requests originate, but you're responsible for calling `enable()`/`disable()` at the right point in that framework's lifecycle (equivalent of Playwright's fixture or Cypress's `beforeEach`) since there's no framework-specific auto-wiring to lean on.

- `const stoobly = new Stoobly()`, then `const interceptor = stoobly.interceptor({ urls, mode, record: { policy, order, strategy } })` with the same defaults and `urls` from Step 3.
- Call `interceptor.enable()` wherever the framework runs setup before each test (its equivalent of `beforeEach`/a fixture/a hook), and `interceptor.disable()` in the matching teardown if the framework reuses the process across tests and you need a clean slate between them.
- Set `withTestTitle()` from whatever the framework exposes as the current test name, if anything.
- **Also add a sample test** that navigates to `https://docs.stoobly.com` and asserts status **499** / body matching `/Request not found/i` (unrecorded mock). Step 7 runs that sample — keep it until verification succeeds.
- Because there's no built-in per-page/per-context scoping, verify network calls actually get intercepted in Step 7 before assuming this works — frameworks that run tests in separate processes/workers (rather than a shared Node process) may need the interceptor set up per worker.

Example construction (`urls` patterns come from Step 3; include optional rewrite/redaction when needed):

```js
import Stoobly from 'stoobly';
import {
  InterceptMode,
  RecordPolicy,
  RecordOrder,
  RecordStrategy,
  RequestParameter,
} from 'stoobly/constants';

const stoobly = new Stoobly();
const interceptor = stoobly.interceptor({
  mode: process.env.STOOBLY_INTERCEPT_MODE,
  record: {
    policy: RecordPolicy.All,
    order: RecordOrder.Overwrite,
    strategy: RecordStrategy.Full,
  },
  urls: [{
    pattern: new RegExp('https://api.example.com/.*'), // from Step 3 selected service(s)
    rewriteRules: [{
      parameterRules: [
        {
          name: 'Authorization',
          modes: [InterceptMode.mock, InterceptMode.record], // Optional: limit to specific modes
          value: 'Bearer <TOKEN>', // Redact value
          type: RequestParameter.Header,
        },
      ],
    }],
  }, {
    pattern: new RegExp('https://docs\\.stoobly\\.com/.*'), // always include sample host
  }],
});

// per-test setup:
interceptor.withTestTitle(currentTestName).enable();
// teardown if the process is reused across tests:
interceptor.disable();
```

### TypeScript

If `tsconfig.json` exists, mention that types are available from `stoobly/types`, and check `compilerOptions.types` includes `"stoobly"`, plus `moduleResolution` and `esModuleInterop` are set (see Troubleshooting doc) — fix if missing.

## Step 5 (optional): Add login support

Ask whether recording requires visiting a login page before tests (common when APIs sit behind auth). If the user declines or the suite already handles auth, skip this step.

**Record mode only.** Interactive login and session persistence run only when `STOOBLY_INTERCEPT_MODE=record` **and** `STOOBLY_E2E_TEST_LOGIN_URL` is set. Mock/test (and any other mode) must skip the login UI **and** must **not** load the persisted session (`storageState` / `cy.session` / equivalent) — auth for those runs comes from recorded mocks, not a saved browser login.

If they want it: in record mode with the login URL set, login must be the **first** thing that runs — before `interceptor.enable()`, other fixtures/hooks, and the test body — so auth exists and login traffic is not recorded. Leave the login URL unset to skip login entirely.

**Headed mode is required** for a fresh login (no saved session yet). Headless will not show the page. Playwright: `--headed`. Cypress: `cypress open` (not headless `cypress run`) for the first login.

### Playwright — use a `setup` project (not an in-fixture flag)

Do **not** gate interactive login with a module-scoped `let loginDone = false` inside an `auto: true` fixture. Playwright parallel workers are separate processes, each with its own flag → every worker pops its own login window.

Instead:

1. Add a dedicated **`setup` project** (e.g. `auth.setup.ts`) that runs once, headed, only when `STOOBLY_INTERCEPT_MODE=record` and `STOOBLY_E2E_TEST_LOGIN_URL` is set.
2. Put that file **inside the same `testDir`** as the other specs (inherited `testDir` silently finds zero files if the setup file lives outside it — symptom: no login screen, no error). Scope it with project-level `testMatch: /auth\.setup\.ts/` so the main project does not also pick it up.
3. Main project: `dependencies: ['setup']`. Apply `use.storageState: '<auth-file-path>'` **only in record mode** (conditional on `STOOBLY_INTERCEPT_MODE === 'record'`). Mock/test must omit `storageState` so they do not load `.auth/…`. Prefer this over hand-rolled `addCookies` / `addInitScript`.
4. In the setup file: gate on record mode + login URL; then `page.goto(loginUrl)`, optionally autofill credentials from env vars, then **`await page.pause()`** (Resume in the Inspector). Do **not**:
   - treat the first `waitForNavigation()` / URL change as "login done" — SSO/IdP flows have intermediate redirects before credentials are entered;
   - wait on stdin (`readline` / "press Enter") — Playwright workers use `stdio: ['ignore', ...]`, so terminal keystrokes never arrive (hang forever).
5. Prefer autofilling username/password from `STOOBLY_E2E_TEST_USERNAME` / `STOOBLY_E2E_TEST_PASSWORD` so the user only finishes remaining steps (submit, MFA, SSO). Login field selectors differ per app — ship **commented-out** fill examples and uncomment/adjust them for the target form; never hardcode credentials in source.
6. Add `// eslint-disable-next-line playwright/no-page-pause` with a short justification (interactive login; not leftover debug).
7. Keep Step 4 `stooblyInterceptor` as enable-only — in record mode, session comes from `storageState`.

```ts
// auth.setup.ts — must live under the project's testDir
import { test as setup } from '@playwright/test';
import fs from 'fs';
import path from 'path';

const authFile = path.join(__dirname, '../.auth/stoobly-user.json');

setup('authenticate', async ({ page }) => {
  const loginUrl = process.env.STOOBLY_E2E_TEST_LOGIN_URL;
  const isRecord = process.env.STOOBLY_INTERCEPT_MODE === 'record';
  // Login + storageState are record-only; mock/test must not load the auth file.
  if (!isRecord || !loginUrl) return;

  fs.mkdirSync(path.dirname(authFile), { recursive: true });
  await page.goto(loginUrl);

  // Optional autofill — uncomment and adjust selectors for your login form.
  // const username = process.env.STOOBLY_E2E_TEST_USERNAME;
  // const password = process.env.STOOBLY_E2E_TEST_PASSWORD;
  // if (username) await page.locator('input[autocomplete="username"]').fill(username);
  // if (password) await page.locator('input[type="password"]').fill(password);
  // await page.getByRole('button', { name: 'Sign in' }).click();

  // Interactive login: finish SSO/MFA/submit if needed, then Resume in Inspector.
  // eslint-disable-next-line playwright/no-page-pause -- intentional; stdin is disconnected in workers
  await page.pause();
  await page.context().storageState({ path: authFile });
});
```

```ts
// playwright.config.* (sketch)
const isRecord = process.env.STOOBLY_INTERCEPT_MODE === 'record';

projects: [
  { name: 'setup', testMatch: /auth\.setup\.ts/ },
  {
    name: 'e2e',
    dependencies: ['setup'],
    testIgnore: /auth\.setup\.ts/,
    // storageState only in record — mock/test must not reuse the persisted session
    use: isRecord ? { storageState: '.auth/stoobly-user.json' } : {},
  },
],
```

Add `.auth/` to `.gitignore`. Show diffs and get confirmation before writing. Example record command: `STOOBLY_E2E_TEST_LOGIN_URL=https://app.example.com/login STOOBLY_E2E_TEST_USERNAME=user@example.com STOOBLY_E2E_TEST_PASSWORD='***' STOOBLY_INTERCEPT_MODE=record npx playwright test --headed`. Delete the auth file to force a fresh headed login/pause. Mock/test runs skip login and omit `storageState`.

### Cypress

Login/`cy.session` must run **before** `enable()`, and **only in record mode** when `STOOBLY_E2E_TEST_LOGIN_URL` is set. Visit, optionally autofill credentials from env vars, then `cy.pause()` (do not treat the first navigation as done — SSO hops). Headed/interactive only for the first login. Prefer `STOOBLY_E2E_TEST_USERNAME` / `STOOBLY_E2E_TEST_PASSWORD` with **commented-out** fill examples (selectors differ per app). Mock/test skip this block entirely — do **not** call `cy.session` or restore a prior login cache.

```js
beforeEach(function () {
  const loginUrl = process.env.STOOBLY_E2E_TEST_LOGIN_URL;
  const mode = Cypress.env('STOOBLY_INTERCEPT_MODE') || process.env.STOOBLY_INTERCEPT_MODE;
  // Login + cy.session are record-only; mock/test must not restore a persisted session.
  if (mode === 'record' && loginUrl) {
    cy.session('stoobly-e2e-login', () => {
      cy.visit(loginUrl);

      // Optional autofill — uncomment and adjust selectors for your login form.
      // const username = Cypress.env('STOOBLY_E2E_TEST_USERNAME') || process.env.STOOBLY_E2E_TEST_USERNAME;
      // const password = Cypress.env('STOOBLY_E2E_TEST_PASSWORD') || process.env.STOOBLY_E2E_TEST_PASSWORD;
      // if (username) cy.get('input[autocomplete="username"]').type(username);
      // if (password) cy.get('input[type="password"]').type(password, { log: false });
      // cy.contains('button', 'Sign in').click();

      cy.pause(); // finish SSO/MFA/submit if needed, then resume — not the first redirect
    });
  }
  interceptor.withScenarioNameFromTest().enable();
});
```

### Other frameworks

Same rules: **record mode only**, headed browser, prefer username/password env vars with commented-out autofill (selectors differ), pause for remaining manual steps (not "first navigation" / not stdin), persist session once for the record run, then `enable()`. Mock/test never open the login UI and never load that persisted session.

## Step 6 (optional): Add npm scripts

Ask whether to add npm scripts that wrap `stoobly-agent scaffold workflow` up/down around the test command. If the user declines or already has equivalent scripts, skip this step and continue to Verify.

If they want them: add `stoobly:<workflow>` / `stoobly:<workflow>:down` script pairs for the workflow(s) the user runs (typically `mock`, and `record` if they'll capture traffic from tests), plus one combined script that brings the workflow up, runs tests, captures the exit code, and tears down regardless of pass/fail:

```json
{
  "scripts": {
    "stoobly:mock": "stoobly-agent scaffold workflow up mock --detached",
    "stoobly:mock:down": "stoobly-agent scaffold workflow down mock",
    "stoobly:mock:e2e_test": "npm run stoobly:mock && npx playwright test; RESULT=$?; npm run stoobly:mock:down; exit $RESULT"
  }
}
```

(Swap `npx playwright test` for the repo's actual test command — `npx cypress run`, `npx testcafe`, or whatever the framework detected in Step 2 uses.)

Apply these footguns:

- **Always pass `--detached`** on `workflow up`. On Docker runtime, `up` attaches to logs and never returns without it, hanging the script before tests ever run; on local runtime it's a no-op. Passing it always keeps one script correct on both runtimes.
- **Capture the exit code before teardown.** Chaining with `&&` alone stops at the first failure and never tears down; chaining with `;` alone lets `down`'s exit code mask a test failure. Use the `RESULT=$?` pattern above so a failing test still fails the npm script (important for CI).
- **Use `cross-env`** for `STOOBLY_INTERCEPT_MODE=record` if the project needs to run on Windows — a bare env-var prefix only works on POSIX shells.
- **Pass `--app-dir-path`/`--context-dir-path`** on both `up` and `down` if Step 3 found `package.json` isn't at the scaffold app root (monorepo), using the same values on both so `down` can find what `up` started.

## Step 7: Verify (mock mode)

Don't assume the wiring works — run the **sample** test from Step 4 (the one that visits `https://docs.stoobly.com` and expects **499** / `Request not found`). Do not use an unrelated app spec for first verification.

**Always verify in mock mode.** Bring up the mock workflow and run the sample with `STOOBLY_INTERCEPT_MODE=mock`. Because nothing is recorded yet, a 499 proves traffic hit Stoobly and the interceptor URLs matched. Do **not** use record mode or the record workflow for this step.

```bash
cd <context_dir_path>

stoobly-agent scaffold workflow up mock --detached --app-dir-path <app_dir_path>
# CI / non-interactive: also --ca-certs-install-confirm y --hostname-install-confirm y

STOOBLY_INTERCEPT_MODE=mock <sample-test-command>
RESULT=$?

stoobly-agent scaffold workflow down mock --app-dir-path <app_dir_path>
# then from app_dir_path:
stoobly-agent scaffold request logs list mock
exit $RESULT
```

Sample test commands (adjust paths):

- Playwright: `STOOBLY_INTERCEPT_MODE=mock npx playwright test tests/stoobly-sample.spec.ts`
- Cypress: `STOOBLY_INTERCEPT_MODE=mock npx cypress run --spec cypress/e2e/stoobly-sample.cy.js`

Success means: the sample assertions passed (499 + `Request not found`) **and** request logs show that 499 for `docs.stoobly.com`. A page that loads the real docs site means interception/proxy/`urls` failed — treat that as verification failure. Do not report success if logs are empty.

If that sample run should have hit the interceptor `urls` but left the logs empty (or returned a live docs page instead of 499), work through these (then re-run steps 1–3). The client only injects `X-Stoobly-*` headers on matching requests — the agent must still see the traffic via the proxy for logs to appear.

1. **Certificate / TLS** — errors like `ERR_CERT_AUTHORITY_INVALID`, `NET::ERR_CERT_*`, `certificate verify failed`, `self signed certificate`, or `UNABLE_TO_VERIFY_LEAF_SIGNATURE` mean the runner rejected Stoobly's MITM CA. Update config or install CA cert:
   - **Playwright** — `use.ignoreHTTPSErrors: true` in `playwright.config.*`
   - **Cypress** — install Stoobly's CA (`stoobly-agent ca-cert install`); if Node-side HTTPS still fails, `NODE_TLS_REJECT_UNAUTHORIZED=0`
   - **Other frameworks** — trust/install the CA, or disable TLS verification in that runner's TLS options (e.g. `NODE_TLS_REJECT_UNAUTHORIZED=0` for Node)
2. **CORS / credentials** — browser errors like `CORS`, `Access-Control-Allow-Origin`, or credentialed cross-origin failures (`withCredentials` / `credentials: 'include'`) can block requests before Stoobly sees them. Check whether the app's client code sends credentials on cross-origin calls; if so, web security may need to be disabled for the test run:
   - **Playwright** — launch with `args: ['--disable-web-security']` (and usually `ignoreHTTPSErrors: true` still for TLS)
   - **Cypress** — `chromeWebSecurity: false` in `cypress.config.*`
3. **Proxy URL** — traffic must go through the Stoobly proxy (`APP_PROXY_PORT` from `describe`, often `http://localhost:8080`). Confirm the framework is pointed at it:
   - **Playwright** — `use.proxy.server` in `playwright.config.*`
   - **Cypress** — `HTTP_PROXY` / `HTTPS_PROXY` (env or `cypress.config.*`)
   - **Other frameworks** — the runner's proxy setting or `HTTP_PROXY` / `HTTPS_PROXY`
4. **URL patterns** — `urls` must include `docs.stoobly.com` for the sample (and the real request URL scheme/host/path for app traffic). Prefer `new RegExp('https://docs\\.stoobly\\.com/.*')` (and similar for APIs) over an exact string if the path varies. Mismatched patterns mean no `X-Stoobly-*` headers and nothing in the agent logs.
5. **`enable()` lifecycle** — interception must start before the request:
   - **Playwright** — fixture with `{ auto: true }`, and specs import `test` from the fixture (not `@playwright/test`); call `withContext(context)` / `withPage(page)` before `enable()`
   - **Cypress** — `enable()` in `beforeEach` (`function ()`, not an arrow) because `cy.intercept` is cleared between tests; avoid synchronous `XMLHttpRequest` (hangs Cypress)
   - **Other frameworks** — `enable()` in that runner's per-test setup hook
6. **Playwright scope gaps** — `withPage` only covers that page; use `withContext` for mid-test pages, extensions, or service workers. `context.request` / `APIRequestContext` bypasses `route()` — after `enable()`, copy headers with `await context.setExtraHTTPHeaders((interceptor as any).headers)`.
7. **Mode** — verify run must use `STOOBLY_INTERCEPT_MODE=mock` and the mock workflow / `--intercept-mode mock`. Record mode would capture live docs instead of returning 499 — wrong for this check. Mock policy must be `all` (scaffold mock default) so unrecorded requests become 499 rather than passing through.
8. **Agent UI URL** — `new Stoobly()` defaults to `http://localhost:4200`. If `APP_UI_PORT` from `describe` differs, pass that origin: `new Stoobly('http://localhost:<APP_UI_PORT>')`.
9. **Confirm headers in the browser** — in DevTools Network, matching requests should show headers such as `X-Stoobly-Proxy-Mode`, `X-Stoobly-Scenario-Name` / `X-Stoobly-Scenario-Key`, and `X-Stoobly-Session-Id`. Missing headers → pattern/`enable()`/`withPage` issue. Headers present but no agent logs → proxy/cert/agent-not-up.

Empty logs before any such test run mean nothing yet. Report the verification result plainly — don't report success unless the logs confirm interception.

## Step 8: Surface next steps

Tell the user what to do next based on what this run configured. Only include items that apply:

> **Next steps:**
> - Import `test` from the Stoobly fixture (Playwright) or keep using the wired Cypress support file — specs that still import from `@playwright/test` will not intercept.
> - After verification, delete the sample `docs.stoobly.com` spec if you don't want it in the suite (and optionally drop that host from interceptor `urls`).
> - Record real app flows: use the E2E Test Write skill (record workflow + `STOOBLY_INTERCEPT_MODE=record`).
> - If Step 5 added login support: interactive login and session persistence apply **only in record mode**. Set `STOOBLY_E2E_TEST_LOGIN_URL` (and optionally `STOOBLY_E2E_TEST_USERNAME` / `STOOBLY_E2E_TEST_PASSWORD` after uncommenting the autofill selectors) and run **headed** with `STOOBLY_INTERCEPT_MODE=record` (e.g. `STOOBLY_E2E_TEST_LOGIN_URL=https://app.example.com/login STOOBLY_E2E_TEST_USERNAME=user@example.com STOOBLY_E2E_TEST_PASSWORD='***' STOOBLY_INTERCEPT_MODE=record npx playwright test --headed`). Resume in the Inspector after signing in — do not wait for the first redirect or press Enter in the terminal. Mock/test skip login and do **not** load `storageState` / `cy.session`. Unset the login URL env var to skip; delete `.auth/stoobly-user.json` (or clear `cy.session`) to force a fresh record-mode login.
> - Confirm proxy + TLS settings stay in the framework config (`use.proxy` / `HTTP_PROXY`+`HTTPS_PROXY`, Playwright `ignoreHTTPSErrors: true`, Stoobly CA for Cypress). If Verify hit CORS with credentialed requests (`withCredentials` / `credentials: 'include'`), keep web security disabled (`--disable-web-security` / `chromeWebSecurity: false`) for those runs only — not for cert errors.
> - After a successful app record run, use the E2E Test Run skill with default/`mock` mode to confirm mocks serve without hitting live APIs.
> - Snapshot recordings into Git when the suite looks good so teammates share the same mocks.
> - To author additional specs against this wiring, use the E2E Test Write skill.
> - To execute the suite in mock or test mode, use the E2E Test Run skill.
> - If a mock run fails later, use the E2E Test Troubleshoot skill.
