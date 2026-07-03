# SpxOpenCode Doctor

The SpxOpenCode doctor runs local health checks for the TUI session and sends a
summary notification with pass/fail status, detail messages, and suggested fixes.

## How to open it

Open a SpxOpenCode TUI session and type `/doctor`. The command also accepts the
`/spx-doctor` alias.

## Report sections

| Section | What it checks | Passing result | Failure result |
|---------|----------------|----------------|----------------|
| Providers | Configured AI providers and their models | At least one provider exists, and each provider has one or more active models | No providers are configured, or a provider has no active models |
| Git | Current VCS branch from the active session state | A branch name is available | The session is outside a git repository or no branch can be detected |
| MCP | Configured MCP server statuses | No MCP servers are configured, or all configured servers avoid the failed state | One or more MCP servers report `failed` |
| LSP | Configured language server statuses | No LSP servers are configured, or all configured servers avoid the error state | One or more language servers report `error` |
| Skills | Markdown skills loaded from `spx/skills/` | The directory is empty/missing, or every skill loads cleanly | One or more skill files are invalid |
| Community Plugins | JavaScript community plugins loaded from `.spx/plugins/` | The host is still pending, the directory is empty/missing, or every plugin loads cleanly | One or more plugins are invalid or fail to load |

## What each check does

### Providers

If no providers are configured, the doctor reports `No providers configured.` and
marks the check as failed. Otherwise it creates one report row per provider named
`Provider: <name>`.

For each provider, the doctor counts active and deprecated models, reports the
total number of models, and pings the first model API URL when one is available.
A provider passes when it has at least one active model. A provider fails when it
has zero active models.

### Git

The Git check reads the active branch from TUI VCS state. It passes when a branch
name is present and reports `On branch: <branch>`. It fails when no branch is
detected, which usually means the current project is not inside a git repository
or the repository state could not be read.

### MCP

The MCP check reads configured MCP servers from session state. Having no MCP
servers is treated as OK because MCP is optional. If servers exist, any server
with status `failed` makes the check fail and the report names the failed
servers. If none failed, the doctor reports how many servers are connected out of
the configured total.

### LSP

The LSP check reads configured language servers from session state. Having no LSP
servers is treated as OK because LSP support is optional. If servers exist, any
server with status `error` makes the check fail and the report names those
server IDs. If none failed, the doctor reports the number of running servers.

### Skills

The Skills check loads `.md` files from `spx/skills/`. A missing or empty
directory is OK and reports `No skills installed`. Each skill must have
frontmatter with `id`, `name`, `description`, `version`, and `tags`. Duplicate
skill IDs are invalid. The doctor reports all loaded skill IDs when every file is
valid, or lists the source file and reason for each invalid skill.

### Community Plugins

The Community Plugins check reads the last plugin load result from the plugin
host. If the host has not loaded yet, the check is OK and reports that plugin
loading is pending. If `.spx/plugins/` is empty or missing, the check is also OK.
Each `.js` plugin must default-export a valid SpxPlugin with an `id` string and a
`tui` function. Invalid plugins or import failures make the check fail, and the
doctor includes each file-specific error in the fix hint.

## Latency values

Provider rows include a latency value such as `latency: 142ms`. This number is
the elapsed time for a HEAD request to the first model API URL for that provider.
The request is aborted after three seconds. Failed requests can still appear as
an elapsed time because the doctor measures how long the ping attempt took.
`unreachable` means the provider did not expose an API URL or the latency helper
could not return a number.

Latency is a quick connectivity signal, not a benchmark. A high number suggests
network slowness, provider-side delay, or an unreachable endpoint. Model
generation can still be slower or faster than the doctor ping.

## Fix guide

| Problem | What it means | How to fix it |
|---------|---------------|---------------|
| No providers configured | SpxOpenCode has no provider credentials or provider entries available in session state | Run `opencode auth login`, or add the provider/API key in your provider settings, then restart the session |
| Provider has no active models | The provider exists, but every model is deprecated or inactive | Select an active model for that provider, update the provider configuration, or remove stale model entries |
| Git branch missing | The current project is not being reported as a git repository with a branch | Install Git if it is missing, then open a project inside a repository or run `git init` |
| MCP server failed | At least one configured MCP server reported `failed` | Check the server URL, command, credentials, and config path, then restart the MCP server or the TUI session |
| LSP server errored | One or more language servers reported `error` | Check the language server installation and `opencode.json` LSP configuration, then restart the session |
| Invalid skill file | A file in `spx/skills/` is missing required frontmatter or duplicates another skill ID | Add the required fields, fix malformed frontmatter, or rename the duplicate `id` |
| Invalid community plugin | A `.js` file in `.spx/plugins/` failed to import or did not export a valid SpxPlugin | Fix the import error or export `{ id: string, tui: function }` as the default plugin |

## Example report

```text
SpxOpenCode Doctor Report

✓ Provider: Anthropic: 4 active of 4 models -- latency: 142ms
✓ Git: On branch: main
✓ MCP: 1/1 MCP server(s) connected.
✓ LSP: No LSP servers configured (optional).
✓ Skills: 1 skill(s) loaded: claude-for-legal.
✓ Community Plugins: 2 plugin(s) loaded: timer, notes.

All checks passed.
```

Failed checks include a follow-up fix hint:

```text
✗ MCP: 1 MCP server(s) failed: local-docs
  → Check MCP server configuration and restart.
```
