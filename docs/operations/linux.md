# Linux and servers

For a normal Linux installation, start with [Install on Linux](../getting-started/linux.md). This page covers everyday commands, server settings, and service management.

## Install

The public installer detects the architecture and can register systemd or OpenRC automatically:

```bash
curl -fsSL https://download.nexusdock.co/latest/install.sh \
  -o /tmp/install-agentdock.sh
sudo sh /tmp/install-agentdock.sh
```

On Alpine or another minimal system, install Bash, CA certificates, and curl or wget first.

Default system installation:

```text
Program          /opt/agentdock/bin/agentdock
CLI link         /usr/local/bin/agentdock
Runtime config   /etc/agentdock
User state       /srv/agentdock/.agentdock
Default workdir  /srv/agentdock/AgentDock
Service user     agentdock
Listen address   [IP]:8765
```

The commands below assume this default installation, `sudo` for root, and `agentdock` resolved from `/usr/local/bin/agentdock`. If `agentdock` is not in `PATH`, use `/opt/agentdock/bin/agentdock` instead. For a custom runtime config directory, add `--runtime-root <dir>` (or set `AGENTDOCK_RUNTIME_ROOT`); for a custom state directory, add `--agentdock-home <dir>` where the subcommand accepts it.

## Everyday commands

### Check status and health

```bash
sudo systemctl status agentdock --no-pager
curl -fsS http://[IP]:8765/healthz
sudo agentdock service status
agentdock version
```

On OpenRC, use `sudo rc-service agentdock status`. A healthy response contains `"ok": true`.

### Start, stop, or restart

```bash
sudo systemctl restart agentdock
sudo agentdock service restart
```

Use `start`, `stop`, or `restart` as needed. On OpenRC, use `sudo rc-service agentdock restart`. `agentdock service` uses the installed service manager and the default runtime config directory.

### Check and install updates

```bash
sudo agentdock update --check
sudo agentdock update
```

The second command installs the update. Tasks, Skills, configuration, and working directories are preserved, and the managed service is restarted. Routine updates do not need the installer.

### Pair with NexusDock or check status

```bash
sudo agentdock nexus pair --endpoint https://mcp.nexusdock.co --code '<pairing-code>'
sudo agentdock nexus status
```

For self-hosted NexusDock, replace `https://mcp.nexusdock.co` with your NexusDock HTTPS origin. On a standard Linux service installation, `sudo agentdock nexus pair` resolves the service's `AGENTDOCK_HOME`, keeps service-user access to `nexus/device.json`, and restarts the systemd/OpenRC service after saving credentials; add `--no-restart` to save the identity without restarting. See [Connect AgentDock](./nexusdock-connect.md).

### Check or restart Cloudflare Tunnel

```bash
sudo agentdock tunnel status
sudo agentdock tunnel restart
sudo agentdock tunnel regenerate
```

`tunnel regenerate` replaces a temporary `trycloudflare.com` URL; update the MCP client and authorize OAuth again if prompted. Existing Bearer Token and OAuth credentials are preserved. Custom runtime config directories need `--runtime-root <dir>`.

### Change the connection

To revisit NexusDock or Cloudflare Tunnel choices on an installed Linux machine without uninstalling or clearing user data, use an installer script that supports `--reconfigure`. A plain rerun of an already-configured installation keeps the current settings and does not ask again.

`--reconfigure` is in the current `main` installer; the v1.2.0 release script does not include it. Download and check the script before use:

```bash
curl -fsSL https://raw.githubusercontent.com/uvwt/agentdock/main/scripts/install/install.sh \
  -o /tmp/install-agentdock.sh
sh /tmp/install-agentdock.sh --help
sudo sh /tmp/install-agentdock.sh --reconfigure
```

If `--reconfigure` is not listed in `--help`, that script cannot reconfigure interactively. The v1.2.0 release script rejects `--reconfigure` as an unknown option; use its explicit connection options (listed in its `--help`) or obtain a script that supports `--reconfigure`.

When `--reconfigure` runs:

- it asks for NexusDock and Cloudflare Tunnel settings again and keeps install configuration and user data;
- pairing again uses a fresh one-time code and replaces the local node identity; after an interruption, rerun `--reconfigure` and request a new code if the previous one was consumed;
- `--nexus none` skips pairing and keeps the current identity; `--tunnel none` disables the Tunnel;
- explicit options take precedence; with `AGENTDOCK_NONINTERACTIVE=true`, unspecified settings are kept without prompts;
- it cannot be combined with `--uninstall`, `--purge-config`, or `--purge-data`.

For custom installations, pass the same path and service overrides used at install time so the right instance is updated.

### Uninstall

Remove the program and service while keeping user data:

```bash
sudo sh /tmp/install-agentdock.sh --uninstall
```

This removes the program, CLI link, and service, and keeps `/etc/agentdock` runtime configuration plus the user state and default working directory under `/srv/agentdock`. Add `--purge-config` to also remove runtime configuration files such as `agentdock.env` (including the Bearer Token and Tunnel settings) while keeping user state and the default working directory:

```bash
sudo sh /tmp/install-agentdock.sh --uninstall --purge-config
```

To also delete runtime configuration, program, user state, and default working directory, use `--purge-data`:

```bash
sudo sh /tmp/install-agentdock.sh --uninstall --purge-data
```

`--purge-data` is irreversible. Back up what you need from `/srv/agentdock/.agentdock` and `/srv/agentdock/AgentDock` before running it; backups can contain credentials and pairing identity, so protect them. Do not treat a full purge as part of a normal uninstall.

The optional CLI uninstall commands target advanced layouts: `agentdock uninstall` takes explicit `--install-root` and related flags, while `agentdock uninstall --purge` (current `main` CLI only; not in v1.2.0) is a convenience for the same full removal that reads paths from recorded install state. Check `agentdock uninstall --help` for the flags your binary supports. On the standard split Linux layout, install state is under `/etc/agentdock`, while `--purge` discovery only checks the executable's directory and ancestors plus the default install root; it may stop and ask for explicit paths. If that happens, use the installer uninstall command above; do not hand-delete files or bypass the checks.

## Service and logs

For systemd:

```bash
sudo journalctl -u agentdock -f
```

For OpenRC:

```sh
sudo rc-service agentdock status
sudo rc-service agentdock restart
```

If you manage the service yourself, keep AgentDock bound to loopback and run it under a dedicated low-privilege account. Put environment values in a protected service environment file rather than in the unit command line.

## Public servers

For remote use, keep AgentDock on `[IP]` and provide HTTPS through a trusted reverse proxy or Cloudflare Tunnel. Do not expose plaintext `/mcp` directly to the Internet.

See [Public access](./public-access.md) for temporary and fixed Cloudflare addresses, and [Configuration](../reference/configuration.md) for authentication settings. For errors after an update or a connection change, see [Troubleshooting](./troubleshooting.md).
