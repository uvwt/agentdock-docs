# Linux 与服务器

普通 Linux 安装先看 [Linux 安装](../getting-started/linux.md)。本页包含日常命令、服务器部署和服务管理。

## 安装

公开安装脚本会自动识别架构，并可自动注册 systemd 或 OpenRC：

```bash
curl -fsSL https://download.nexusdock.co/latest/install.sh \
  -o /tmp/install-agentdock.sh
sudo sh /tmp/install-agentdock.sh
```

Alpine 等最小系统需要先安装 Bash、CA 证书以及 curl 或 wget。

默认系统安装：

```text
Program          /opt/agentdock/bin/agentdock
CLI link         /usr/local/bin/agentdock
Runtime config   /etc/agentdock
User state       /srv/agentdock/.agentdock
Default workdir  /srv/agentdock/AgentDock
Service user     agentdock
Listen address   [IP]:8765
```

下面的命令假设使用本页的默认安装、通过 `sudo` 获取 root 权限，并且 `agentdock` 可以从 `/usr/local/bin/agentdock` 解析。如果 `agentdock` 不在 `PATH` 中，请改用 `/opt/agentdock/bin/agentdock`。自定义运行配置目录请加 `--runtime-root <dir>`（或设置 `AGENTDOCK_RUNTIME_ROOT`）；自定义状态目录请在支持该参数的命令加 `--agentdock-home <dir>`。

## 日常命令

### 查询状态与健康

```bash
sudo systemctl status agentdock --no-pager
curl -fsS http://[IP]:8765/healthz
sudo agentdock service status
agentdock version
```

OpenRC 使用 `sudo rc-service agentdock status`。正常响应会包含 `"ok": true`。

### 启动、停止或重启

```bash
sudo systemctl restart agentdock
sudo agentdock service restart
```

按需使用 `start`、`stop` 或 `restart`。OpenRC 使用 `sudo rc-service agentdock restart`。`agentdock service` 会通过已安装的服务管理器操作，并使用默认运行配置目录。

### 检查并安装更新

```bash
sudo agentdock update --check
sudo agentdock update
```

第二条命令会安装更新。任务、Skill、配置和工作目录都会保留，并自动重启托管的服务。日常更新不需要运行安装脚本。

### 配对 NexusDock 或查询状态

```bash
sudo agentdock nexus pair --endpoint https://mcp.nexusdock.co --code '<pairing-code>'
sudo agentdock nexus status
```

自托管 NexusDock 请把 `https://mcp.nexusdock.co` 替换为你的 NexusDock HTTPS 地址。在标准 Linux 服务安装中，`sudo agentdock nexus pair` 会自动解析服务对应的 `AGENTDOCK_HOME`，保持服务用户对 `nexus/device.json` 的访问权限，并在保存凭据后重启 systemd/OpenRC 服务；如果只想保存身份而不立即重启，可附加 `--no-restart`。见 [连接 AgentDock](./nexusdock-connect.md)。

### 查询或重启 Cloudflare Tunnel

```bash
sudo agentdock tunnel status
sudo agentdock tunnel restart
sudo agentdock tunnel regenerate
```

`tunnel regenerate` 会替换临时 `trycloudflare.com` 地址；之后更新 MCP 客户端，并在提示时重新完成 OAuth 授权。已有 Bearer Token 和 OAuth 凭据会保留。自定义运行配置目录需要加 `--runtime-root <dir>`。

### 修改连接设置

如果已安装的 Linux 机器需要重新选择 NexusDock 或 Cloudflare Tunnel，但不想卸载或清空用户数据，请使用支持 `--reconfigure` 的安装脚本。对已完成配置的安装普通重跑脚本会保留当前设置，不会重新询问。

`--reconfigure` 位于当前 `main` 分支的安装脚本中；v1.2.0 正式版脚本不包含该参数。使用前先下载并检查脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/uvwt/agentdock/main/scripts/install/install.sh \
  -o /tmp/install-agentdock.sh
sh /tmp/install-agentdock.sh --help
sudo sh /tmp/install-agentdock.sh --reconfigure
```

如果 `--help` 中没有列出 `--reconfigure`，说明该脚本不支持交互式重配。v1.2.0 正式版脚本会把 `--reconfigure` 当作未知参数拒绝；请使用其 `--help` 中列出的显式连接参数，或获取支持 `--reconfigure` 的脚本。

运行 `--reconfigure` 时：

- 会重新询问 NexusDock 与 Cloudflare Tunnel 设置，并保留安装配置和用户数据；
- 重新配对需要新的一次性配对码并会替换本地节点身份；如果中断，请重跑 `--reconfigure`，原配对码已被使用时需要重新生成；
- `--nexus none` 跳过配对并保留当前身份；`--tunnel none` 关闭 Tunnel；
- 显式参数优先；设置 `AGENTDOCK_NONINTERACTIVE=true` 时，未指定的设置会沿用当前值且不提问；
- 不能与 `--uninstall`、`--purge-config` 或 `--purge-data` 同时使用。

自定义安装需要传入与安装时相同的路径和服务覆盖参数，确保操作的是正确实例。

### 卸载

移除程序和系统服务，同时保留用户数据：

```bash
sudo sh /tmp/install-agentdock.sh --uninstall
```

该命令会删除程序、CLI 链接和服务，但保留 `/etc/agentdock` 下的运行配置以及 `/srv/agentdock` 下的用户状态和默认工作目录。加上 `--purge-config` 可同时删除 `agentdock.env` 等运行配置文件（包括 Bearer Token 和 Tunnel 设置），但保留用户状态和默认工作目录：

```bash
sudo sh /tmp/install-agentdock.sh --uninstall --purge-config
```

如需连同运行配置、程序、用户状态和默认工作目录一起删除，请使用 `--purge-data`：

```bash
sudo sh /tmp/install-agentdock.sh --uninstall --purge-data
```

`--purge-data` 不可恢复。执行前先备份 `/srv/agentdock/.agentdock` 和 `/srv/agentdock/AgentDock` 中需要的内容；备份可能包含凭据和配对身份，请妥善保护。不要把彻底清空当作普通卸载的一部分。

可选的 CLI 卸载命令面向高级布局：`agentdock uninstall` 需要显式传入 `--install-root` 等参数，而 `agentdock uninstall --purge`（仅当前 `main` 的 CLI 提供，v1.2.0 没有）是同等的彻底清理便捷入口，会从落盘的安装状态读取路径。请用 `agentdock uninstall --help` 确认当前二进制支持的参数。在标准 Linux 分离目录布局中，安装状态位于 `/etc/agentdock`，而 `--purge` 的自动发现只检查可执行文件所在目录及其祖先目录和默认安装根目录；因此它可能停下来并要求显式传路径。遇到这种情况请使用上面的安装脚本卸载命令，不要手删文件或绕过校验。

## 服务与日志

systemd：

```bash
sudo journalctl -u agentdock -f
```

OpenRC：

```sh
sudo rc-service agentdock status
sudo rc-service agentdock restart
```

如果自行维护服务，建议让 AgentDock 只监听 loopback，并使用独立的低权限账号运行。环境配置放在受保护的服务环境文件中，不要直接写进 unit 命令行。

## 公网服务器

远程使用时，建议让 AgentDock 保持监听 `[IP]`，再通过可信反向代理或 Cloudflare Tunnel 提供 HTTPS。不要把明文 `/mcp` 直接暴露到公网。

临时地址和固定域名见 [公网访问](./public-access.md)，认证设置见 [配置参考](../reference/configuration.md)。更新或修改连接后服务异常时，查看 [故障排查](./troubleshooting.md)。
