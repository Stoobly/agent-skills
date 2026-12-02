---
name: scaffold-create
description: Bootstraps a new Stoobly scaffold app and services. Use when the user
  wants to get started with Stoobly, create a scaffold app, add services, or run
  their first workflow.
---

# Scaffold Create

You are helping the user bootstrap a Stoobly scaffold application.

## Inputs

- `app-dir-path` (optional) — scaffold app root from the `stoobly` router or the user. When set, use it; do not re-run `stoobly-agent scaffold describe` just to rediscover it.
- `context-dir-path` (optional) — the active context from the router, when a scaffold already exists. It is the context a new service is attached to. Leave unset for a brand-new scaffold.

## Step 1: Detect existing state

Use `app-dir-path` and `context-dir-path` from Inputs when provided. Otherwise resolve with `stoobly-agent scaffold describe` per the `stoobly` skill Step 1 (do not restate those validity rules here); also keep `context_dir_path` from that output. Do not read `.config.yml` directly.

- If a scaffold is available, report the current config (app name, runtime, proxy mode). Then ask: "You already have a scaffold app. Do you want to add more services, or start fresh?" If they want to add services, hand off to `scaffold-update` (Service → Add), passing `app-dir-path` and `context-dir-path`. If they want to start fresh, continue here.
- If not (inputs absent and describe invalid), proceed to Step 2.

## Step 2: Look up current command syntax

Run `stoobly-agent opencli show scaffold` and use its `create`, `apply`, `app create`, and `service create` contracts for current command syntax.

## Step 3: Ask the user these questions (ask all at once, in a single message)

1. **App name**: What do you want to call this scaffold app? (e.g., `my-app`)
2. **Runtime**: Local (faster, no Docker required) or Docker (recommended for teams and CI/CD)?
3. **Proxy mode**: Forward proxy (your app/tests explicitly use `http://localhost:8080` as a proxy) or Reverse proxy (traffic routed transparently by hostname — better for browser-based apps)?
4. **E2E testing**: Are you setting up E2E tests? If so, which framework — Playwright, Cypress, both, or neither?
5. **Services**: List the backend service(s) you want to mock. For each, provide:
   - A short name (e.g., `api`, `payments-service`)
   - The hostname of the real service (e.g., `api.example.com` or `localhost`)
   - The port (e.g., `3000`, `443`)
   - The scheme (`http` or `https`)

## Step 4: Run scaffold commands with `--apply`

Do **not** hand-edit `.stoobly/scaffold.yml`. Drive bootstrap with CLI commands from Step 2, always passing `--apply` so each command takes effect immediately. Get exact flags from `stoobly-agent opencli show scaffold` (do not guess). For later service / workflow / setting / intercept changes on an existing scaffold, hand off to `scaffold-update` (**Command-driven**).

Run the commands below from `<app_dir_path>` (the current directory for a brand-new scaffold). When the app already exists, pass `--app-dir-path <app_dir_path>`, and on `service create` also pass `--context-dir-path <context_dir_path>` so the service is attached to that context, but only when `context_dir_path` differs from `app_dir_path` (otherwise it narrows the app's default services). Because every command uses `--apply`, nothing is written to `scaffold.yml` here.

1. If `<app_dir_path>/.stoobly/scaffold.yml` already exists and the user chose to start fresh, delete it first (after confirmation).
2. Show the planned commands (from the user's Step 3 answers) and ask: "Ready to run these? (yes / let me review first)"
3. Once confirmed, run in order:
   - `stoobly-agent scaffold app create … --apply` with `app_name`, `runtime`, `proxy_mode`, and any `plugin` values (Playwright / Cypress) from Step 3.
   - For each service: `stoobly-agent scaffold service create <SERVICE> … --apply` with hostname, port, and scheme (plus upstream only when it differs).
4. After each command, report success or failure. If any command fails, stop and show the full error output before asking how to proceed.

Tell the user they can capture or re-run this setup later with `stoobly-agent scaffold apply` once `.stoobly/scaffold.yml` exists in the app (or by re-running the same create commands).

## Step 5: Surface next steps

After all commands succeed, tell the user:

- How to route traffic through the proxy (proxy env vars for forward proxy, or hostname setup for reverse proxy)
- If recording HTTPS, remind them the CA cert was installed (or how to install it manually if skipped)
- Offer to immediately start the record workflow

End with:

> **Next steps:**
> - Now that your Stoobly scaffold is created, you can now run workflows! See [How to Run a Workflow](https://docs.stoobly.com/guides/how-to-integrate-e2e-testing/how-to-run-a-workflow)
> - Or to further customize a workflow, see [Customizing a Workflow](https://docs.stoobly.com/guides/how-to-integrate-e2e-testing/how-to-scaffold-an-app/customizing-a-workflow)
>
> Docs: https://docs.stoobly.com/faq/scaffold
> 
> Runtime comparison: https://docs.stoobly.com/faq/scaffold/runtime
