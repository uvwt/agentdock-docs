# Configuration reference

Desktop users should normally change settings in the AgentDock app. This page is mainly for headless Linux, Docker, automation, and advanced configuration.

## Configuration surfaces

| Environment | Recommended place |
| --- | --- |
| macOS / Windows | AgentDock app and Advanced Settings |
| Linux service | Protected service environment file |
| Docker | Compose `.env`, `environment`, or secrets |
| Foreground process | Environment variables and supported CLI flags |

CLI flags override the matching environment variables they expose.

Default paths are:

```text
~/.agentdock  AgentDock state
~/AgentDock   Default working directory
```

## Core runtime

| Setting | Environment variable | CLI flag | Default |
| --- | --- | --- | --- |
| Listen address | `AGENTDOCK_HOST` | `--host` | `127.0.0.1` |
| Port | `AGENTDOCK_PORT` | `--port` | `8765` |
| Log level | `AGENTDOCK_LOG_LEVEL` | `--log-level` | `info` |
| Chat cards | `AGENTDOCK_MCP_APPS_MODE` | `--mcp-apps-mode` | `full` |
| stdio transport | `AGENTDOCK_STDIO` | `--stdio` | `false` |
| State directory | `AGENTDOCK_HOME` | — | `~/.agentdock` |
| Working directory | `AGENTDOCK_DEFAULT_DIR` | — | `~/AgentDock` |
| Command environment map | `AGENTDOCK_COMMAND_ENV_FROM_ENV_JSON` | — | empty |
| Trusted proxy CIDRs | `AGENTDOCK_TRUSTED_PROXY_CIDRS` | — | empty |

Chat-card mode accepts `full`, `compact`, or `off`. `AGENTDOCK_COMMAND_ENV_FROM_ENV_JSON` explicitly maps child-process variable names to host environment variable names for `exec_command`; AgentDock does not inherit an interactive login shell environment automatically.

## Authentication

Bearer Token:

```text
AGENTDOCK_AUTH_TOKEN=<random-secret>
```

OAuth settings:

| Variable | Purpose |
| --- | --- |
| `AGENTDOCK_OAUTH_ENABLED` | Enable OAuth |
| `AGENTDOCK_SERVER_URL` | Public HTTPS origin, without `/mcp` |
| `AGENTDOCK_OAUTH_PASSWORD` | Password used on the authorization page |
| `AGENTDOCK_OAUTH_TOKEN_SECRET` | Signing secret for OAuth state and tokens |
| `AGENTDOCK_OAUTH_ACCESS_TOKEN_TTL` | Optional access-token lifetime |

A non-loopback listener must use Bearer Token or OAuth. Public access should use HTTPS; see [Public access](../operations/public-access.md).

## Browser

| Variable | CLI flag | Purpose |
| --- | --- | --- |
| `AGENTDOCK_BROWSER_ENABLED` | `--browser-enabled` | Enable browser tools |
| `AGENTDOCK_BROWSER_EXECUTABLE_PATH` | `--browser-executable-path` | Use a specific Chrome, Chromium, or Edge executable |
| `AGENTDOCK_BROWSER_CDP_URL` | `--browser-cdp-url` | Connect to a configured CDP endpoint |
| `AGENTDOCK_BROWSER_REUSE_EXISTING_CDP` | `--browser-reuse-existing-cdp` | Prefer a reusable local CDP browser |

See [Use the browser](../guides/browser-control.md) for normal setup and usage.

## Coding Agents

| Variable | Purpose |
| --- | --- |
| `AGENTDOCK_ACP_ENABLED` | Enable Coding Agent tools |
| `AGENTDOCK_ACP_PROFILES_JSON` | Configure available Coding Agent profiles |
| `AGENTDOCK_ACP_DEFAULT_PROFILE` | Choose the default profile |
| `AGENTDOCK_ACP_MAX_CONCURRENT_PROMPTS` | Limit concurrent prompts |
| `AGENTDOCK_ACP_INTERACTION_TIMEOUT_MS` | Set the interaction timeout |

Desktop users should configure Coding Agents in the AgentDock UI. Headless deployments can use these variables. See [Use local Coding Agents](../guides/coding-agents.md).

## Other settings

Common CLI subcommands for installed deployments:

- `agentdock version [--json]` — print version information.
- `agentdock update [--check]` — check for or install updates.
- `agentdock service <status|start|stop|restart|autostart>` — manage the background service.
- `agentdock tunnel <status|start|stop|restart|regenerate|configure|autostart>` — manage Cloudflare Tunnel state.
- `agentdock component <status|install|update|uninstall> cloudflared` — manage the optional `cloudflared` component.
- `agentdock nexus pair` / `agentdock nexus status` — pair with NexusDock or check pairing status.

For commands that operate on an installed deployment (`service`, `tunnel`, `component`, `nexus`, and `uninstall`), the runtime config directory is resolved in this order: `--runtime-root <dir>`, then `AGENTDOCK_RUNTIME_ROOT`, then the platform default (`/etc/agentdock` on Linux, `~/Library/Application Support/AgentDock` on macOS, `%LOCALAPPDATA%\AgentDock` on Windows). Standard installations use the platform default; custom paths and multiple instances need an explicit override. On Linux, `nexus pair` and `nexus status` also read the service's `AGENTDOCK_HOME` from the runtime service definition unless `--agentdock-home` or `AGENTDOCK_HOME` is provided.

Installation scripts and the CLI have different jobs and versioned options:

- Unix `install.sh` installs and repairs the deployment. `sh install.sh --uninstall` removes the program, service, and runtime configuration (the macOS CLI removes runtime configuration on any uninstall) while keeping user state and the default working directory; add `--purge-config` on Linux to remove runtime configuration such as `agentdock.env`, or `--purge-data` to also delete user state and the default working directory. `--reconfigure` is available in the current `main` script and not in the v1.2.0 release script: it asks for NexusDock and Tunnel settings again, needs a fresh pairing code to replace the node identity, keeps the identity with `--nexus none`, and disables the Tunnel with `--tunnel none`. Check `sh install.sh --help` for the options your script supports. Windows does not use these Unix flags; use the Setup, Control Panel, or Start-menu uninstaller.
- `agentdock uninstall` is for explicit or advanced layouts and takes `--install-root <dir>` plus related flags and `--purge-config` or `--purge-data`. `agentdock uninstall --purge` is a current-`main` CLI convenience (not in v1.2.0) that performs the same full removal as `--purge-data` and reads recorded install paths. Check `agentdock uninstall --help` for your binary. The `--purge` lookup checks the executable's directory and ancestors plus the platform default install root; on the standard Linux layout the recorded install state is under `/etc/agentdock`, so the lookup can stop and require explicit paths. If it does, use the installer uninstall command instead of deleting files by hand. `--purge-data` and `--purge` are irreversible; back up state and working directories first.

`agentdock install ...` subcommands and their flags are installer-engine internals used by the scripts, not routine user commands.

NexusDock pairing is stored as a paired device identity rather than a normal runtime environment variable. See [Connect AgentDock](../operations/nexusdock-connect.md).

Managed Skill and dynamic MCP credentials are configured through their own environment-management interfaces instead of global AgentDock variables.

Project rules use `AGENTS.md`; they are not runtime environment settings.
