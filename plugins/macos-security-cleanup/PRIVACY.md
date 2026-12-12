# Privacy / 隐私说明

macos-security-cleanup is a skill: instructions that tell Claude which commands to suggest during the audit. It has no server, no connectors and no network requests, and it collects, stores and sends nothing.

macos-security-cleanup 只是一个技能，用来告诉 Claude 审计时建议哪些命令。它没有服务器、没有 connector、不发任何网络请求，也不收集、保存或发送任何数据。

## What the audit reads / 审计会读取什么

You run every command yourself on your Mac and choose what output to paste into your Claude conversation. That output can include:

所有命令都由你自己在 Mac 上运行，贴不贴输出到 Claude 对话里由你决定。输出里可能包括：

- your macOS username and home folder paths 你的 macOS 用户名和家目录路径
- names of installed apps, background jobs, certificates and listening ports 已安装应用、后台任务、证书和监听端口的名称
- names of configuration profiles, which can reveal your employer or MDM 配置描述文件的名称（可能暴露所在公司或 MDM 信息）
- app paths in the firewall allow list 防火墙放行列表里的应用路径
- SSH public-key fingerprints and their comments, which are often email addresses SSH 公钥指纹及其注释（注释常常是邮箱地址）
- the permissions and owner of credential files such as `~/.netrc`, never their contents `~/.netrc` 等凭据文件的权限和所有者，从不读取内容
- which apps hold privacy permissions such as Full Disk Access, Accessibility, camera and microphone 哪些应用拥有完全磁盘访问、辅助功能、摄像头、麦克风等隐私权限
- network settings: DNS servers, proxy settings, `/etc/hosts` entries and VPN names 网络设置：DNS 服务器、代理设置、`/etc/hosts` 条目和 VPN 名称

The skill is written so that it does not ask you to print passwords, tokens, private keys, environment variables or keychain secrets. Claude can still make mistakes, so read each command before you run it and don't paste output you'd rather keep private.

本技能在设计上不会让你输出密码、token、私钥、环境变量或钥匙串里的机密。但 Claude 仍可能出错，请在运行前看一遍每条命令，不想公开的输出就不要贴。

## Where it goes / 数据去向

Output you paste stays in your Claude conversation and is handled under your Claude account's terms and privacy settings. The plugin keeps no copy.

你贴出的内容只留在你的 Claude 对话里，按你的 Claude 账号条款和隐私设置处理。插件本身不保留任何副本。

## Contact / 联系

Questions: open an issue in the zhangwei/roy-plugins repository on GitHub. Issues are public, so don't paste audit output or personal details in them.

有问题请在 GitHub 的 zhangwei/roy-plugins 仓库提 issue。issue 是公开的，请不要贴审计输出或个人信息。
