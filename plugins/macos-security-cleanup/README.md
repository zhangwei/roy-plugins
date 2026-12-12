# macos-security-cleanup

A round-by-round macOS cleanup and security audit for Claude. It reviews background items and launchd jobs, other autostart locations, privacy permissions (TCC), root certificates, DNS and FileVault, the firewall allow list, open ports, and leftovers from uninstalled apps. Every command is written to run in the fish shell.

按轮次检查并清理 Mac：后台项与 launchd 任务、其他自启动位置、隐私权限（TCC）、根证书、网络与 FileVault、防火墙放行列表、对外端口、磁盘残留与明文凭据。所有命令都可以直接在 fish 里运行。

## Install

Claude Code:

    claude plugin marketplace add zhangwei/roy-plugins
    claude plugin install macos-security-cleanup@roy-plugins

Claude desktop / web: Plugins → Add marketplace → `zhangwei/roy-plugins`.

## Usage / 用法

Claude gives one block of commands per round. You run them in your own terminal and paste the output back; Claude doesn't run them itself. It then sorts each finding into keep / clean up / ask you.

Claude 每轮给出一段命令，由你在自己的终端里运行，再把输出贴回来；Claude 不会自己运行命令。然后它把每个发现分成保留、清理或问你三类。

Example prompts / 示例：

- "Clean up my Mac" / 「清理一下 Mac」: runs the full audit, round by round. 按轮次做完整审计。
- "Which apps can record my screen or read all my files?" / 「哪些应用能录屏或读取我所有的文件？」: checks privacy permissions (TCC). 检查隐私权限。
- "Is anything in my firewall allow list left over from uninstalled apps?" / 「防火墙放行列表里有没有已卸载应用的残留？」: dry-runs the firewall cleanup. 先只列出、不删除。
- "Check my Mac for risky root certificates and open ports" / 「检查有没有危险的根证书和对外开放的端口」: runs the network and certificate round. 检查网络和证书。

## Testing / 测试

No account or sample data is needed. Install the plugin on a Mac with the fish shell, say "clean up my Mac", and run the first round's commands. Every step is read-only until you agree to a change.

不需要账号或样例数据。在装有 fish 的 Mac 上安装插件，说「清理一下 Mac」，运行第一轮命令即可。在你同意修改之前，每一步都是只读的。

## Troubleshooting / 排错

- **fish says "No matches for wildcard"** / fish 报「No matches for wildcard」: fish aborts a command when a glob matches nothing. Ask Claude to use `ls <dir> | grep -i <name>` instead. fish 在通配符没有匹配时会中止整条命令，请让 Claude 改用 `ls <dir> | grep -i <name>`。
- **`No value at that key path` from plutil** / plutil 报 `No value at that key path`: the plist doesn't set that key. This is normal, not a broken job. 该 plist 没设置这个键，属正常情况。
- **`socketfilterfw: command not found`**: it isn't on PATH. Use `/usr/libexec/ApplicationFirewall/socketfilterfw`. 它不在 PATH 里，请用完整路径。
- **`authorization denied` or `unable to open database` when reading TCC.db** / 读取 TCC.db 时报 `authorization denied` 或 `unable to open database`: give your terminal app Full Disk Access in System Settings → Privacy & Security, then turn it off after the audit. 在「系统设置 → 隐私与安全性」里给终端临时开启「完全磁盘访问权限」，审计完再关掉。
- **`tccutil reset` fails with `OSStatus -10814`** / `tccutil reset` 报 `OSStatus -10814`: the app is already uninstalled. Leave the leftover permission, or reset the whole service. 应用已卸载，残留权限可以不管，或重置整个服务。


## Principles / 原则

- Move files to the Desktop instead of deleting them; delete after a few days. 不直接删除，先移到桌面。
- Always dry-run before any bulk change. 批量操作前先只列出、不删除。
- Steps that need System Settings or Keychain Access are called out for you to do by hand.
- Designed not to print secrets: credential files are only checked for existence and permissions, never opened. 设计上不输出机密：只检查凭据文件是否存在及其权限，不读取内容。

## Privacy / 隐私

The plugin collects and sends nothing. See [Privacy](https://github.com/zhangwei/roy-plugins/blob/main/plugins/macos-security-cleanup/PRIVACY.md) for what the audit reads. 插件不收集、不发送任何数据，详见 [Privacy](https://github.com/zhangwei/roy-plugins/blob/main/plugins/macos-security-cleanup/PRIVACY.md)。

## Support and security / 支持与安全

- Questions and bugs: open an issue in the zhangwei/roy-plugins repository on GitHub. Issues are public, so don't paste audit output or personal details. 问题和 bug：在 GitHub 仓库提 issue；issue 是公开的，请不要贴审计输出或个人信息。
- Security problems: report privately as described in the [security policy](https://github.com/zhangwei/roy-plugins/blob/main/SECURITY.md), not in a public issue. 安全问题：按[安全策略](https://github.com/zhangwei/roy-plugins/blob/main/SECURITY.md)私下报告，不要开公开 issue。

## Disclaimer / 免责声明

Provided as is, without warranty (see the MIT license). The audit suggests commands that change system settings and use `sudo`; review each one before running it, and you run it at your own risk. Not affiliated with or endorsed by Apple; macOS and Mac are trademarks of Apple Inc.

按原样提供，不作任何担保（见 MIT 许可证）。审计会建议修改系统设置和使用 `sudo` 的命令，请在运行前逐条确认，风险自负。本项目与 Apple 无关联，也未获其认可；macOS 和 Mac 是 Apple Inc. 的商标。

## License

MIT
