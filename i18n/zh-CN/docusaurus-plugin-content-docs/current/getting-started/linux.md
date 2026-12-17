# Linux 安装

AgentDock 提供 Linux x64 和 ARM64 预编译版本。

下面的默认流程只允许本机访问，适合第一次安装和服务器部署。

## 1. 安装

在终端运行：

```bash
curl -fsSL https://download.nexusdock.co/latest/install.sh \
  -o /tmp/install-agentdock.sh
sudo sh /tmp/install-agentdock.sh
```

安装器会自动选择 systemd 或 OpenRC，创建低权限运行用户，生成 Bearer Token，启动服务并完成健康检查。

## 2. 确认服务正常

systemd：

```bash
sudo systemctl status agentdock --no-pager
curl -fsS http://127.0.0.1:8765/healthz
```

OpenRC：

```sh
sudo rc-service agentdock status
curl -fsS http://127.0.0.1:8765/healthz
```

正常响应中会包含 `"ok": true`。

## 3. 查看 Bearer Token

```bash
sudo awk -F= '/^AGENTDOCK_AUTH_TOKEN=/{print $2}' \
  /etc/agentdock/agentdock.env
```

把 Token 保存到密码管理器。不要把它写进 Git、截图或公开聊天。

## 4. 连接 MCP 客户端

客户端也在这台 Linux 机器上时，填写：

```text
传输方式    Streamable HTTP
地址        http://127.0.0.1:8765/mcp
请求头      Authorization: Bearer <你的 Token>
```

AgentDock 运行在远程服务器上时，可以先从自己的电脑建立 SSH 隧道：

```bash
ssh -L 8765:127.0.0.1:8765 <用户名>@<服务器地址>
```

保持 SSH 会话运行，然后让本地客户端连接 `http://127.0.0.1:8765/mcp`。

:::tip
服务正常、健康检查通过，并且客户端已经填写 MCP 地址和 Token 后，安装就完成了。
:::

## 可选：创建公网地址

上面的默认安装只允许本机访问。之后需要增加 NexusDock 或 Cloudflare Tunnel 连接时，可以带连接参数重新运行安装脚本；对已完成配置的安装，普通重跑会保留当前设置，不会重新询问。

需要交互式修改连接设置时，请使用支持 `--reconfigure` 的安装脚本。先下载当前脚本并检查 `--help`：

```bash
curl -fsSL https://raw.githubusercontent.com/uvwt/agentdock/main/scripts/install/install.sh \
  -o /tmp/install-agentdock.sh
sh /tmp/install-agentdock.sh --help
sudo sh /tmp/install-agentdock.sh --reconfigure
```

`--reconfigure` 位于当前 `main` 分支的安装脚本中，v1.2.0 正式版脚本不包含该参数（会把它当作未知参数拒绝）。如果 `--help` 中没有列出它，请使用该脚本显示的显式连接参数，或获取更新的安装脚本。重配会保留用户数据，并重新询问 NexusDock 与 Tunnel 设置；重新配对需要新的一次性配对码并会替换节点身份，`--nexus none` 跳过配对并保留现有身份，`--tunnel none` 关闭 Tunnel。

安装器会询问是否已有接入 Cloudflare 的域名：

- 没有域名：自动创建临时 `trycloudflare.com` 地址，适合快速使用。
- 已有域名：先按 [公网访问](../operations/public-access.md) 完成 Cloudflare 侧设置，再在安装器提示时填写得到的 HTTPS 公网地址和 Tunnel Token。

安装完成后，终端会显示公网 MCP 地址和连接凭据。临时地址在重启后可能变化；需要新地址时执行 `sudo /opt/agentdock/bin/agentdock tunnel regenerate`（默认自动解析 `/etc/agentdock`，自定义目录可加 `--runtime-root <dir>`），再替换客户端中的旧 MCP URL 并重新完成 OAuth 授权。已有 Bearer Token 和 OAuth 凭据会保留。

公网访问必须保留认证。详细参数和日志位置见 [公网访问](../operations/public-access.md)。

## 更新

先检查，再安装最新版本：

```bash
sudo /opt/agentdock/bin/agentdock update --check
sudo /opt/agentdock/bin/agentdock update
```

任务、Skill、配置和工作目录会保留。只有需要修复安装或调整安装选项时，再重新运行安装器。

## 日常命令

对于本页的默认安装，使用 root 权限运行以下命令；`agentdock` 已链接到 `/usr/local/bin/agentdock`（如果不在 `PATH` 中，请使用 `/opt/agentdock/bin/agentdock`）：

```bash
sudo systemctl status agentdock --no-pager
sudo systemctl restart agentdock
sudo agentdock nexus pair --endpoint https://mcp.nexusdock.co --code '<pairing-code>'
sudo agentdock nexus status
sudo agentdock tunnel status
```

OpenRC 使用 `sudo rc-service agentdock status` 和 `sudo rc-service agentdock restart`。修改连接、保留数据卸载或彻底删除，见 [Linux 与服务器](../operations/linux.md)。

## 按需继续

- 使用浏览器自动化：在宿主机安装 Chrome、Chromium 或 Microsoft Edge 并启用浏览器工具；自动检测不到时可设置 `AGENTDOCK_BROWSER_EXECUTABLE_PATH`。只有希望容器直接包含 Chromium 时才需要 Docker browser 镜像。见 [浏览器自动化](../guides/browser-control.md)。
- Alpine、自定义目录或端口、手动服务管理和卸载：见 [Linux 与服务器](../operations/linux.md)。
- 需要完全手动维护 systemd、反向代理和 OAuth 时：见 [Linux 与服务器](../operations/linux.md)。
- 启动失败：查看 [故障排查](../operations/troubleshooting.md)。
- 需要公网访问：见 [公网访问](../operations/public-access.md)。
