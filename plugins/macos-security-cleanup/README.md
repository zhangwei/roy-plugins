# macos-security-cleanup

A round-by-round macOS cleanup and security audit for Claude. It reviews background items and launchd jobs, other autostart locations, privacy permissions (TCC), root certificates, DNS and FileVault, the firewall allow list, open ports, and leftovers from uninstalled apps. Every command is written to run in the fish shell.

按轮次检查并清理 Mac：后台项与 launchd 任务、其他自启动位置、隐私权限（TCC）、根证书、网络与 FileVault、防火墙放行列表、对外端口、磁盘残留与明文凭据。所有命令都可以直接在 fish 里运行。

## Install

Claude Code:

    claude plugin marketplace add zhangwei/roy-plugins
    claude plugin install macos-security-cleanup@roy-plugins

Claude desktop / web: Plugins → Add marketplace → `zhangwei/roy-plugins`.

## Usage / 用法

Say "clean up my Mac" or "check Mac security" (or 「清理一下 Mac」「检查 Mac 的安全设置」). Claude gives one block of commands per round; paste the output back and it sorts each finding into keep / clean up / ask you.

## Principles / 原则

- Move files to the Desktop instead of deleting them; delete after a few days. 不直接删除，先移到桌面。
- Always dry-run before any bulk change. 批量操作前先只列出、不删除。
- Steps that need System Settings or Keychain Access are called out for you to do by hand.
- Designed not to print secrets: credential files are only checked for existence and permissions, never opened. 设计上不输出机密：只检查凭据文件是否存在及其权限，不读取内容。

## Privacy / 隐私

The plugin collects and sends nothing. See [Privacy](https://github.com/zhangwei/roy-plugins/blob/main/plugins/macos-security-cleanup/PRIVACY.md) for what the audit reads. 插件不收集、不发送任何数据，详见 [Privacy](https://github.com/zhangwei/roy-plugins/blob/main/plugins/macos-security-cleanup/PRIVACY.md)。

## Disclaimer / 免责声明

Provided as is, without warranty (see the MIT license). The audit suggests commands that change system settings and use `sudo`; review each one before running it, and you run it at your own risk. Not affiliated with or endorsed by Apple; macOS and Mac are trademarks of Apple Inc.

按原样提供，不作任何担保（见 MIT 许可证）。审计会建议修改系统设置和使用 `sudo` 的命令，请在运行前逐条确认，风险自负。本项目与 Apple 无关联，也未获其认可；macOS 和 Mac 是 Apple Inc. 的商标。

## License

MIT
