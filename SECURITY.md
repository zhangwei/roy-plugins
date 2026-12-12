# Security policy / 安全策略

## Reporting a vulnerability / 报告漏洞

Report security problems privately through GitHub's private vulnerability reporting:
https://github.com/zhangwei/roy-plugins/security/advisories/new

Don't open a public issue for security problems, and don't include audit output or personal details in a report unless it is needed to reproduce the problem.

请通过 GitHub 的私密漏洞报告提交安全问题（链接见上）。不要为安全问题开公开 issue；除非复现需要，报告里不要附审计输出或个人信息。

Examples of what to report / 适合报告的问题：

- a skill instruction that could lead Claude to print secrets, such as tokens, passwords or private keys 可能让 Claude 输出机密（token、密码、私钥）的技能说明
- a suggested command that deletes data or weakens security instead of being reversible 会删除数据或削弱安全性、且无法撤销的建议命令
- anything that makes Claude run commands itself or get around a permission prompt 任何会让 Claude 自己运行命令或绕过权限提示的内容

## Response / 响应

Reports are acknowledged within 7 days. Fixes ship as a new plugin version, and the report is credited unless you ask otherwise.

收到报告后 7 天内回复。修复会作为插件新版本发布；除非你另有要求，会在修复说明中致谢。

## Supported versions / 支持的版本

Only the latest version of each plugin in this repository receives fixes.

只有本仓库中每个插件的最新版本会获得修复。
