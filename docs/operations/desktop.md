# Desktop advanced settings

For normal installation, use the [macOS](../getting-started/macos.md) or [Windows](../getting-started/windows.md) guide. This page covers settings and maintenance after installation.

## Common settings

The desktop apps already manage most configuration for you. Use **Public Access** and **Advanced Settings** to change:

- local port and log level;
- the optional `cloudflared` component and temporary or fixed public access;
- NexusDock pairing;
- browser connection mode;
- local Coding Agent;
- chat card display mode;
- start at login.

Prefer the app's update and log actions instead of editing service files by hand. For public addresses, see [Public access](./public-access.md). For browser setup, see [Use the browser](../guides/browser-control.md).

## macOS

To install the command-line runtime for automation:

```bash
curl -fL https://download.nexusdock.co/latest/install.sh \
  -o /tmp/agentdock-install.sh
sh /tmp/agentdock-install.sh --register-service
```

Without `--register-service`, the script installs the CLI runtime only. The default CLI binary is `~/.local/bin/agentdock`; if `~/.local/bin` is not in `PATH`, call that path directly. Runtime configuration defaults to `~/Library/Application Support/AgentDock`, and user data defaults to:

```text
~/.agentdock  AgentDock state
~/AgentDock   Default working directory
```

Common overrides include `AGENTDOCK_INSTALL_DIR=<path>` and `AGENTDOCK_RUNTIME_ROOT=<path>`. CLI subcommands such as `service`, `tunnel`, and `nexus` accept `--runtime-root <dir>` for custom runtime configurations.

For screen, keyboard, or mouse automation, grant the required permissions under **System Settings → Privacy & Security** only to the app that actually runs AgentDock.

The graphical app can update AgentDock directly. Command-line installations can use:

```bash
~/.local/bin/agentdock update --check
~/.local/bin/agentdock update
```

The graphical app configures connections in **Connections** and **Settings → Advanced connection**. For command-line installations, change NexusDock or Tunnel settings with an installer script that supports `--reconfigure` (available in the current `main` script; the v1.2.0 release script rejects it as an unknown option—check `sh /tmp/agentdock-install.sh --help` after downloading). A plain rerun keeps the current settings and does not re-pair; `--reconfigure` keeps user data, pairing again requires a fresh one-time code and replaces the node identity, `--nexus none` skips pairing and keeps the existing identity, and `--tunnel none` disables the Tunnel. See [Linux and servers](./linux.md) for the shared Unix script behavior and version checks.

To uninstall a command-line installation while keeping user data:

```bash
sh /tmp/agentdock-install.sh --uninstall
```

This removes the command-line runtime, registered background service, runtime configuration, and logs; `~/.agentdock` and `~/AgentDock` stay. Use `--purge-data` only if you also want to delete those state and working directories; back them up first because the removal is irreversible. See [Linux and servers](./linux.md) for the flag differences.

## Windows

For automated or headless installation, use the PowerShell installer:

```powershell
$script = Join-Path $env:TEMP 'install-agentdock.ps1'
Invoke-WebRequest `
  https://download.nexusdock.co/latest/install.ps1 `
  -OutFile $script
powershell -ExecutionPolicy Bypass -File $script -RegisterStartup
```

The default installation and runtime location is `%LOCALAPPDATA%\AgentDock`, and user state and the default working directory are `%USERPROFILE%\.agentdock` and `%USERPROFILE%\AgentDock`. Use the AgentDock Control Panel for normal updates, settings changes, and connection changes. The Windows installer and PowerShell script do not provide the Unix `--reconfigure` flow or Unix `--uninstall` flags; do not run `install.sh` on Windows.

When WSL is installed, file and command tools can target a Linux distribution with `runtime=wsl`. WSL file operations require `python3` in the selected distribution.

To uninstall, use **Settings → Apps → Installed apps** or **Uninstall AgentDock** from the Start menu. The uninstaller removes the program, service, and runtime configuration, and asks whether preserved AgentDock data should also be removed. Back up `%USERPROFILE%\.agentdock` and `%USERPROFILE%\AgentDock` first if you might need them.
