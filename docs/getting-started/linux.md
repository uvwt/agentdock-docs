# Linux installation

AgentDock provides precompiled binaries for Linux x64 and ARM64.

The default flow below allows local access only, suitable for initial setup and server deployments.

## 1. Install

Run in terminal:

```bash
curl -fsSL https://download.nexusdock.co/latest/install.sh \
  -o /tmp/install-agentdock.sh
sudo sh /tmp/install-agentdock.sh
```

The installer automatically detects systemd or OpenRC, creates a low-privilege runtime user, generates a Bearer Token, starts the service, and verifies health.

## 2. Verify service

systemd:

```bash
sudo systemctl status agentdock --no-pager
curl -fsS http://127.0.0.1:8765/healthz
```

OpenRC:

```sh
sudo rc-service agentdock status
curl -fsS http://127.0.0.1:8765/healthz
```

A healthy response contains `"ok": true`.

## 3. View Bearer Token

```bash
sudo awk -F= '/^AGENTDOCK_AUTH_TOKEN=/{print $2}' \
  /etc/agentdock/agentdock.env
```

Save the token in your password manager. Do not include it in Git, screenshots, or public chats.

## 4. Connect MCP client

When the client is on the same Linux machine, enter:

```text
Transport    Streamable HTTP
URL          http://127.0.0.1:8765/mcp
Headers      Authorization: Bearer <your token>
```

When AgentDock runs on a remote server, establish an SSH tunnel from your computer:

```bash
ssh -L 8765:127.0.0.1:8765 <username>@<server-address>
```

Keep the SSH session open, then connect your local client to `http://127.0.0.1:8765/mcp`.

:::tip
**Setup complete:** once the service is running, health checks pass, and the MCP URL and token are added to your client.
:::

## Optional: Create public address

The default installation allows local access only. To add NexusDock or Cloudflare Tunnel connectivity later, run the installer again with connection options; on an already-configured installation, a plain rerun keeps the current settings and does not ask again.

To change connection settings interactively, use an installer script that supports `--reconfigure`. Download the current script and check `--help` first:

```bash
curl -fsSL https://raw.githubusercontent.com/uvwt/agentdock/main/scripts/install/install.sh \
  -o /tmp/install-agentdock.sh
sh /tmp/install-agentdock.sh --help
sudo sh /tmp/install-agentdock.sh --reconfigure
```

`--reconfigure` is available in the current `main` installer, not in the v1.2.0 release script (which rejects it as an unknown option). If your script does not list it in `--help`, use the explicit connection options shown by that script, or obtain a newer installer. Reconfiguring keeps user data and asks for NexusDock and Tunnel settings again; pairing again requires a fresh code and replaces the node identity, `--nexus none` skips pairing and keeps the existing identity, and `--tunnel none` disables the Tunnel.

The installer asks whether you have a Cloudflare-managed domain:

- No domain: automatically creates a temporary `trycloudflare.com` address for quick testing.
- Have a domain: complete the [Public access](../operations/public-access.md), then enter the resulting HTTPS public origin and Tunnel Token when the installer asks.

After installation, the terminal displays the public MCP URL and connection credentials. A temporary address may change after a restart. Generate a new one with `sudo /opt/agentdock/bin/agentdock tunnel regenerate` (default runtime root `/etc/agentdock` is resolved automatically; add `--runtime-root <dir>` for custom deployments), then replace the old MCP URL in the client and authorize OAuth again. Existing Bearer Token and OAuth credentials are preserved.

Public access requires authentication. For detailed parameters and log locations, see [Public access](../operations/public-access.md).

## Update

Check first, then install the latest release:

```bash
sudo /opt/agentdock/bin/agentdock update --check
sudo /opt/agentdock/bin/agentdock update
```

Tasks, Skills, configuration, and working directories are preserved. Rerun the installer only when you need to repair the installation or change installation options.

## Everyday commands

For the default installation from this page, run these as root; `agentdock` is linked at `/usr/local/bin/agentdock` (use `/opt/agentdock/bin/agentdock` if it is not in `PATH`):

```bash
sudo systemctl status agentdock --no-pager
sudo systemctl restart agentdock
sudo agentdock nexus pair --endpoint https://mcp.nexusdock.co --code '<pairing-code>'
sudo agentdock nexus status
sudo agentdock tunnel status
```

OpenRC uses `sudo rc-service agentdock status` and `sudo rc-service agentdock restart`. For changing the connection, keeping data during uninstall, or removing everything, see [Linux and servers](../operations/linux.md).

## Next steps

- For browser automation: install Chrome, Chromium, or Microsoft Edge on the host and enable browser tools; set `AGENTDOCK_BROWSER_EXECUTABLE_PATH` if not detected automatically. Docker browser images are needed only when you want Chromium contained in Docker. See [Browser automation](../guides/browser-control.md).
- For Alpine, custom directories/ports, manual service management, and uninstallation: see [Linux and servers](../operations/linux.md).
- For manual systemd, reverse proxy, and OAuth maintenance: see [Linux and servers](../operations/linux.md).
- If startup fails: see [Troubleshooting](../operations/troubleshooting.md).
- For public access: see [Public access](../operations/public-access.md).
