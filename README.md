# Stoobly agent skills

Skills for [Claude Code](https://claude.com/claude-code) that help you set up, use, and troubleshoot [Stoobly](https://stoobly.com) — API traffic recording, mocking, and testing.

## Install

```
/plugin marketplace add Stoobly/agent-skills
/plugin install stoobly@stoobly
```

Then run `/stoobly`. It asks what you want to do and routes you to the right skill, or to the [Stoobly docs](https://docs.stoobly.com) when no skill fits.

## Skills

Skills are namespaced by the plugin, e.g. `/stoobly:triage`. The entrypoint is `/stoobly`.

| Skill | What it's for |
|---|---|
| `stoobly` | Entry point — asks what you want to do and routes to the right skill. |
| `scaffold-create` | Bootstrap a new Stoobly scaffold app and its backend services. |
| `scaffold-update` | Navigate and modify an existing scaffold — fixtures, public assets, lifecycle hooks, rewrite/match/filter rules, services, workflows, settings, and upgrades. |
| `scaffold-explain` | Read-only explanation of an existing scaffold — what's configured or running, and why a URL or test is or isn't mocked or recorded. |
| `e2e-test-setup` | Wire the Stoobly JS client (npm `stoobly`) into an E2E test suite — Playwright and Cypress have dedicated interceptors; other frameworks use the generic one. |
| `e2e-test-write` | Author a new Playwright/Cypress E2E spec (or convert an existing one) that uses the wired Stoobly client, then run it once to record its traffic. |
| `e2e-test-run` | Run the E2E test suite or a single spec against Stoobly mocks or recordings and check the request logs afterward. |
| `request-update` | Update a single recorded request and/or its response via the CLI and save the change as a request snapshot. |
| `triage` | Diagnose general setup and runtime problems — certificate errors, port conflicts, traffic not being intercepted, 499s, stale responses. |
| `e2e-test-troubleshoot` | Debug a failing Playwright or Cypress test by cross-referencing test logs with Stoobly's workflow request logs. |

The skills need the `stoobly-agent` CLI. See the [installation guide](https://docs.stoobly.com).

## Docs

The plugin bundles the Stoobly docs the skills read, so they work offline. The full documentation is at [docs.stoobly.com](https://docs.stoobly.com).

## License

Apache-2.0 — see [LICENSE](LICENSE).
