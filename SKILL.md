---
name: vibefeed-muse
description: 按 VibeFeed App 的一次性邀请，在主人授权的 Muse 云电脑上安装插件并配置唯一的定时 hook。
---

# 连接 VibeFeed

按同版本的 [安装说明](README.md) 操作。本文是操作指引，实际可用的 hook 工具和权限由 Muse 环境决定。

- 只向 GitHub 请求公开的固定版本文件。个人 HTTPS 地址和最后一行邀请码不得发给 GitHub。拒绝跳转，先核对 App 提供的 SHA-256，匹配后才执行安装器。
- 邀请码只通过安装器的保密标准输入传入。不回显、不保存、不读密钥。
- 复用或配置唯一的 `vibefeed` hook。首次启用前试跑，正式启用后按安装输出执行 `enable`，等待自动回执。不要手动运行 `tick`。
- 只报告实际完成的步骤。缺少工具、权限或 App 确认时，说明尚待完成的事项，不宣称已连接。
