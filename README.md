# nesly for Claude Code

Deploy applications to [nesly](https://nesly.net) without leaving
Claude Code. One install brings:

- **MCP tools** — deploy, diagnose, logs, env, addons, domains,
  rollback, usage — backed by the `nesly` CLI's credentials.
- **Skills** — **setup** (install, sign-in), **deploy** (already-live
  check, preview first, the wait/diagnose/repair loop),
  **debug** skill (diagnose first, then traffic failures / request-id
  logs), and **rollback** skill (list revisions → instant restore →
  verify; optional bisect).

## Install

```
# prerequisite: the CLI
curl -fsSL https://nesly.net/install.sh | sh   # Windows PowerShell: curl.exe -fsSL https://nesly.net/install.ps1 | Out-String | iex
nesly login

# the plugin (inside Claude Code)
/plugin marketplace add neslyhq/claude-plugin
/plugin install nesly@nesly
```

Headless (CI, a server): `nesly token create agent` once, then set
`NESLY_TOKEN=nesly_pat_...` in the environment.

## Docs

- Agent contract: https://nesly.net/docs/agents/
- One-page briefing: https://nesly.net/llms.txt

This repository is published from the platform monorepo; open issues
here, changes land via the platform release process.
