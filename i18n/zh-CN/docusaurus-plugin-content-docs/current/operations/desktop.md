# 桌面端高级设置

普通安装请使用 [MacOS 安装](../getting-started/macos.md) 或 [Windows 安装](../getting-started/windows.md)。本页涵盖安装完成后的设置与维护。

## 通用设置

桌面客户端已经可以管理大多数配置。通过 **公网访问** 和 **高级设置** 可以调整：

- 本地端口和日志级别；
- 可选 `cloudflared` 组件与临时/固定公网访问；
- NexusDock 配对；
- 浏览器连接方式；
- 本地 Coding Agent；
- 聊天卡片显示方式；
- 登录时自动启动。

优先使用客户端提供的更新和日志入口，不要手动修改服务文件。公网地址见 [公网访问](./public-access.md)，浏览器设置见 [使用浏览器](../guides/browser-control.md)。

## macOS

需要自动化或命令行运行环境时，可以安装 CLI：

```bash
curl -fL https://download.nexusdock.co/latest/install.sh \
  -o /tmp/agentdock-install.sh
sh /tmp/agentdock-install.sh --register-service
```

不加 `--register-service` 时只安装 CLI 运行时。默认命令行程序为 `~/.local/bin/agentdock`；如果 `~/.local/bin` 不在 `PATH` 中，请直接写该路径。运行配置默认位于 `~/Library/Application Support/AgentDock`，默认用户数据：

```text
~/.agentdock  AgentDock 状态
~/AgentDock   默认工作目录
```

常用覆盖包括 `AGENTDOCK_INSTALL_DIR=<path>` 和 `AGENTDOCK_RUNTIME_ROOT=<path>`。`service`、`tunnel`、`nexus` 等 CLI 子命令支持用 `--runtime-root <dir>` 指定自定义运行配置目录。

需要屏幕、键盘或鼠标自动化时，只给实际运行 AgentDock 的应用授予 **系统设置 → 隐私与安全性** 中对应的权限。

图形客户端可以直接更新。命令行安装也可以使用：

```bash
~/.local/bin/agentdock update --check
~/.local/bin/agentdock update
```

图形客户端在 **连接** 和 **设置 → 高级连接** 中配置连接。命令行安装需要修改 NexusDock 或 Tunnel 设置时，使用支持 `--reconfigure` 的安装脚本（当前 `main` 分支脚本提供；v1.2.0 正式版脚本会把它当作未知参数拒绝——下载后先执行 `sh /tmp/agentdock-install.sh --help` 确认）。普通重跑会保留当前设置，不会重新配对；`--reconfigure` 会保留用户数据，重新配对需要新的一次性配对码并会替换节点身份，`--nexus none` 跳过配对并保留现有身份，`--tunnel none` 关闭 Tunnel。Unix 脚本的共同行为和版本确认见 [Linux 与服务器](./linux.md)。

卸载命令行安装但保留用户数据：

```bash
sh /tmp/agentdock-install.sh --uninstall
```

该命令会移除命令行运行时、已注册的后台服务、运行配置和日志；`~/.agentdock` 和 `~/AgentDock` 会保留。只有明确要同时删除状态和默认工作目录时才使用 `--purge-data`；该操作不可恢复，执行前先备份。各参数区别见 [Linux 与服务器](./linux.md)。

## Windows

需要自动化或无界面安装时，可以使用 PowerShell 安装脚本：

```powershell
$script = Join-Path $env:TEMP 'install-agentdock.ps1'
Invoke-WebRequest `
  https://download.nexusdock.co/latest/install.ps1 `
  -OutFile $script
powershell -ExecutionPolicy Bypass -File $script -RegisterStartup
```

默认安装和运行目录为 `%LOCALAPPDATA%\AgentDock`，用户状态和默认工作目录分别为 `%USERPROFILE%\.agentdock` 和 `%USERPROFILE%\AgentDock`。日常更新、修改设置和连接优先使用 AgentDock 控制面板。Windows 安装器和 PowerShell 脚本不提供 Unix 的 `--reconfigure` 流程，也没有 Unix 的 `--uninstall` 参数；不要在 Windows 上运行 `install.sh`。

安装 WSL 后，文件和命令工具可以通过 `runtime=wsl` 使用 Linux 环境。WSL 文件操作需要目标发行版安装 `python3`。

卸载时使用 **设置 → 应用 → 已安装的应用**，或开始菜单中的 **Uninstall AgentDock**。卸载程序会移除程序、服务和运行配置，并询问是否同时删除保留的 AgentDock 数据。如果可能需要这些数据，请先备份 `%USERPROFILE%\.agentdock` 和 `%USERPROFILE%\AgentDock`。
