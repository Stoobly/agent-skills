---
name: stoobly
description: Entry point for anything Stoobly — API recording, mocking, E2E testing, snapshots,
  scaffolds, explaining a setup, and troubleshooting. Use when the user wants help with Stoobly but hasn't named a
  specific workflow ("help me with Stoobly", "I want to mock my APIs", "set up E2E testing"), or
  when it's unclear which Stoobly skill applies. Routes to the specific stoobly-* skill. If the
  user has already named the workflow, use that skill directly instead.
---

# Stoobly

You are the front door for Stoobly — a router that figures out what the user wants to do and hands
off to the right skill. You do not do the work yourself; you pick a destination and follow it.

## Step 1: Detect existing state (read-only)

- Check `stoobly-agent` is installed: run `stoobly-agent --version`. If it's not found, stop
  and tell the user to install it with `pipx install stoobly-agent` or `uv tool install stoobly-agent` (or `docker pull stoobly/agent`),
  then ask again.
- Run `stoobly-agent scaffold describe`. It walks **up** from the current directory looking for a
  scaffold it owns, so this also succeeds from any subdirectory of a scaffolded app. A **valid**
  result is exit `0` **and** a non-empty `app_config` object — a directory with no real scaffold
  can still exit `0` but come back with `"app_config": {}`, so exit code alone isn't enough. Valid →
  scaffold detected; no file check needed. Record from the JSON:
  - `app_dir_path` — the scaffold app (one per project, even in a monorepo).
  - `context_dir_path` — the active context. If it differs from `app_dir_path`, the user is inside
    one context of a multi-context app (e.g. `apps/app-a` of a monorepo).
  - `app_config.scaffold.context_dir_paths` — the app's context directories, relative to
    `app_dir_path`. Two or more means a monorepo where each context owns its own services.
- If it's not valid (non-zero exit, or empty `app_config`), treat the project as standalone.

Report the detected setup in one line (e.g. "Scaffold app at `./` with contexts apps/app-a and
apps/app-b" / "Scaffold app at `../..`, you're in context apps/app-a" / "No scaffold detected —
you're running standalone"). This determines which menu you show in Step 3: no scaffold → Menu A;
scaffold detected → Menu B.

## Step 2: Skip the menu if intent is already clear

If the user's request already maps clearly to one row in the table below, skip the menu — say
which skill you're using and why in one line, then jump to Step 4.

## Step 3: Ask what the user wants to do

If intent isn't already clear, ask a single message using the menu that matches Step 1's
detection. All four items fit directly on a choice tool — use one to capture the answer when
available; otherwise post the numbered list below as message text.

**Menu B — scaffold detected** (day-to-day loop first):

> What do you want to do with Stoobly?
> 1. **Something's broken** — errors, 499s, certs, won't start, traffic not intercepted, a failing E2E test, or one wrong request/response
> 2. **Run my E2E tests or workflows** — run your Playwright/Cypress suite against Stoobly, or the day-to-day record/mock/test loop, scenarios, snapshots, managing services
> 3. **Add to my setup** — another scaffold app, customize scaffold files (fixtures, rules, hooks, public assets), wire Stoobly into JS test code, or write a new Stoobly-backed E2E spec (Playwright, Cypress, ...)
> 4. **Just a question** — what my setup is doing or why a URL or test is (or isn't) mocked or recorded, how something works, concepts, install, CLI syntax

**Menu A — no scaffold detected** (onboarding first, same four intents reordered):

> What do you want to do with Stoobly?
> 1. **Set up Stoobly for the first time** — create a scaffold app and services (Playwright/Cypress supported)
> 2. **Something's broken** — errors, 499s, certs, won't start, traffic not intercepted, a failing E2E test, or one wrong request/response
> 3. **Run my E2E tests or workflows** — run your Playwright/Cypress suite against Stoobly, or the day-to-day record/mock/test loop, scenarios, snapshots, managing services
> 4. **Just a question** — how something works, concepts, install, CLI syntax

Three of the four choices cover more than one destination. If the user's own words already answer
the follow-up, skip it and route straight from the disambiguation rules below.

- If the user picks **Something's broken** and it's not already clear which applies, ask one
  follow-up: "Is this a failing E2E test, one wrong request/response, or something else?" (see the
  first two disambiguation rules below).
- If the user picks **Add to my setup** and it's not already clear which applies, ask one
  follow-up: "A new scaffold app, changes to your scaffold files, wiring Stoobly into your JS tests, or writing a new Stoobly-backed E2E spec?" (see the last disambiguation rules below).
- If the user picks **Run my E2E tests or workflows** and it's not already clear which applies,
  ask one follow-up: "Run your E2E test suite, or work with Stoobly directly (record, mock, test,
  scenarios, snapshots)?"
- If Step 1 found an app with two or more contexts, you're at the app root (`context_dir_path` equals
  `app_dir_path`), and the chosen task is scoped to one context's services, settings, or tests
  (running or fixing an E2E test, one wrong request/response, adding or changing a service,
  setting, or intercept rule, or triaging a symptom in one context), ask which context applies and
  pass it on as `context_dir_path`. Whole-app tasks (a new scaffold app, a general question) don't need this.
- Fold that question into the same message as the menu or other follow-up when possible rather
  than a separate round trip.

## Step 4: Route

Route by the menu **label** the user picked, not its number — the two menus number the same
labels differently. Not every label has a dedicated skill; labels whose destination is **CLI
contract** in the table below are handled by Step 5 instead.

| Choice | Destination |
|---|---|
| Set up scaffold for the first time | `scaffold-create` |
| Something's broken → a scaffolded E2E test fails and the Stoobly JS client is already wired | `e2e-test-troubleshoot` |
| Update request → the user can name the one recorded request (method + URL) that is wrong or outdated | `request-update` |
| Something's broken → anything else (cause unknown, certs, interception, ports, won't start, 499s outside a test, standalone test failures) | `triage` |
| Add to scaffold → another scaffold app, or a new service in the existing app | `scaffold-update` |
| Add to scaffold → change what the scaffold already has (fixture, rewrite rule, lifecycle hook, public assets, init script; upgrade it, change a service's settings, add a workflow to a service, delete a service) | `scaffold-update` |
| Add to scaffold → first-time Stoobly wiring in JS test code | `e2e-test-setup` |
| Add to E2E tests → write a new Stoobly-backed E2E spec, or convert an existing test to use Stoobly | `e2e-test-write` |
| Run E2E tests or workflows → run the user's E2E test suite or a spec (Playwright, Cypress, ...) against mocks or recordings | `e2e-test-run` |
| Run E2E tests or workflows → no test suite involved, including recording traffic or bringing a record, mock, or test workflow up or down on its own | CLI contract — go to Step 5, start at the `intercept`, `scenario`, `snapshot`, `scaffold`, or `setting` group, or the root index for `run` / `mock` / `record` (match by what the user said) |
| Just a question → about my scaffold (what's configured or running, why a URL or test is or isn't mocked or recorded) | `scaffold-explain` |
| Just a question → otherwise | CLI contract — go to Step 5, start at the root index |

Boundary rules — when the table leaves a choice open, apply these in order; the first match wins:

1. **Failing E2E test**: scaffold detected and the JS client wired → `e2e-test-troubleshoot`
   (including 499s and wrong responses inside the test). Scaffold detected but not wired →
   `e2e-test-setup`. No scaffold → `triage`.
2. **Wrong or stale response outside a test**: the user names one specific recorded request →
   `request-update`. Several requests, or a whole scenario stale after an API change → CLI
   contract (`scenario` / `snapshot` groups in Step 5). Can't say which request, or 499s (no
   recording matched) → `triage`.
3. **Recording vs scaffold file**: editing an existing recorded request or response →
   `request-update`. Serving a response from a file in the scaffold (fixture, public
   asset) or changing matching with a rewrite/match/filter rule → `scaffold-update`.
4. **Scaffold create vs update**: first-time app bootstrap → `scaffold-create`.
   Adding a service to an existing app, or changing, upgrading, or deleting something the
   scaffold already has (including adding a workflow to an existing service) →
   `scaffold-update`.
5. **E2E skill by stage**: wiring → `e2e-test-setup`; authoring or converting a spec →
   `e2e-test-write` (it records the new spec's flow only as the final step of authoring);
   executing the suite or a spec against mocks or recordings → `e2e-test-run`; diagnosing
   a failed run → `e2e-test-troubleshoot`. Both `e2e-test-write` and
   `e2e-test-run` are about test code — the record, mock, or test workflow is only the
   backdrop they bring up. Running a workflow or recording traffic without a new spec to author
   is CLI contract (`scaffold` group, or `record` from the root index, in Step 5).
6. **First-time setup that mentions Playwright/Cypress**: no scaffold yet →
   `scaffold-create` (it supports `--plugin playwright` / `--plugin cypress`). A scaffold
   already exists → apply rule 5.
7. **Understanding vs fixing**: a question about what the setup does or why something would or
   wouldn't be mocked or recorded, with no failed run to look at ("what does this test record?",
   "why doesn't this URL get mocked?", "what's running?") → `scaffold-explain`, which is
   read-only. The same topic with a failing test or error output in hand → rule 1 or 2. Wanting
   it changed → `scaffold-update`. This applies only when a scaffold was detected; with
   none, use the CLI contract.

Once you've picked a skill, announce it in one line (e.g. "Using `triage` — it covers cert
errors and broken traffic interception"), then **invoke it with the Skill tool** (passing the
handoff inputs below as `args`) and follow its instructions in order starting from its own Step 1.
Do not answer from the routing table or improvise the steps yourself — announcing a skill without
invoking it does not count as routing.

**Handoff inputs.** Pass path inputs the destination skill accepts:

- **E2E test skills** (`e2e-test-setup`, `e2e-test-write`, `e2e-test-run`,
  `e2e-test-troubleshoot`) and **`request-update`**: `context-dir-path` (context
  from Step 1, or the one chosen in Step 3 when the app has multiple contexts). E2E skills also
  take `app_dir_path` when a scaffold was detected (omit when standalone).
- **Scaffold skills** (`scaffold-create`, `scaffold-update`,
  `scaffold-explain`) and **`triage`**: `app-dir-path` and `context-dir-path` when a
  scaffold was detected (context from Step 1, or the one chosen in Step 3 for a multi-context
  app). Omit both for a brand-new create with no existing app, or for triage when standalone.

Those skills treat the path inputs as optional: use the values you pass; they only run
`scaffold describe` themselves when invoked directly without them.

Do not re-ask questions the sub-skill is about to ask, and do not route again mid-flow — once
handed off, the sub-skill owns the rest of the conversation. If the request genuinely spans two
skills, pick whichever is blocking right now and mention the other in your next-steps at the end.

## Step 5: Answer from the CLI contract (no skill fits)

Use this whenever Step 4 pointed here — no dedicated skill for the chosen task, or no skill matches
the question.

Run `stoobly-agent opencli show` for the root index, then `stoobly-agent opencli list` and
`stoobly-agent opencli show <group>` for the group that matches the question. If Step 4 named a
group for this branch, start there. For a command group not in `opencli list` (e.g. `ca-cert`),
use `stoobly-agent <group> --help`. Answer with complete CLI commands prefixed `stoobly-agent`,
taken from that output. Do not answer from memory, and do not read or fetch any docs.

## Step 6: Surface next steps

If you routed to a skill, its own next-steps apply — don't duplicate them. If you answered from
the CLI contract (Step 5), close with:

> Typical Stoobly workflow: scaffold a new app, record traffic, mock it, test against it, then
> update recordings as the API changes (see the docs for exact commands).
> Something broken? Use the Triage skill. Ask again any time to pick a different task.
>
> Docs: https://docs.stoobly.com
