# VibeFeed Muse 插件 · v0.1.1

让 Muse 在个人云电脑上定时查看 VibeFeed 待办，空闲时更新已订阅的网站。本文是插件的安装说明。创建、试跑和启用定时 hook 需要 Muse 环境提供相应工具和权限，安装器不会代为操作。

**从这里开始**　先在 VibeFeed 的设置里点「连接 Muse」，再把 App 生成的整段说明私发给自己的 Muse。仅访问这个公开仓库无法连接个人空间。

## 从 v0.1.0 更新

已配对的设备可保留原连接。请先取得主人授权及独立提供的新版 SHA-256，确认唯一启用的 hook 指向同一安装目录，旧版 plugin.mjs 与原发布包一致。按下文下载并核对 v0.1.1 的 install.mjs，更新时跳过 install 命令。保留旧程序备份，将核对过的 install.mjs 以 0600 权限写入同目录的新临时文件，再原子替换 plugin.mjs。其他文件和配对信息保持原样。等自动检查和一条真实任务回传，失败时换回原程序。遇到版本或目录不符就停止。

## 1. 核对邀请

仅在主人授权的个人云电脑上安装。需要 Bash、curl 和 Node.js 20.19 以上。使用 HTTPS 代理时，需 Node.js 22.21+（22.x）或 24.5+。

从 App 分享的消息中取得本页链接、个人空间的 HTTPS 根地址、安装包 SHA-256 和**最后一行的一次性邀请码**。缺项就停止。GitHub 只用于读取公开文件，不要把个人地址、邀请码或整段消息放进下载请求、搜索或反馈中。

## 2. 校验后安装

在 Bash 中把 App 的摘要和根地址分别作为本地变量 `APP_SHA256` 和 `APP_ORIGIN`。根地址只含 HTTPS 协议、主机和可选端口。以下命令在新建的私有目录内下载固定版本，拒绝跳转。只有 HTTP 200 且文件摘要与 **App 给出的 64 位小写十六进制值**完全一致时才执行。

```bash
(
  set -eu
  umask 077
  work="$(mktemp -d)"
  cd "$work"
  status="$(curl -q --proto '=https' --max-redirs 0 --max-time 60 -fsS \
    -o install.mjs -w '%{http_code}' \
    'https://raw.githubusercontent.com/zhanghaonan777/vibefeed-muse/v0.1.1/install.mjs')"
  [[ "$status" == 200 ]] || exit 1
  actual="$(node -e 'process.stdout.write(require("node:crypto").createHash("sha256").update(require("node:fs").readFileSync("install.mjs")).digest("hex"))')"
  [[ "$actual" == "$APP_SHA256" ]] || { echo '摘要不符，已停止安装' >&2; exit 1; }
  node install.mjs --origin "$APP_ORIGIN" install
)
```

仅在安装器等待输入时，通过**不记录内容的标准输入**送入邀请码一行，交互粘贴后按回车。不要把码写进命令、变量、文件、日志或回复。若工具无法保密输入，请主人在安装器的不回显提示中输入。不要读取或复制本机密钥。

校验失败就停止，不换下载地址，不用仓库里的 `SHA256SUMS` 替代 App 摘要。安装断线时，可用同一版本、同一地址和仍有效的原码重试。安装器会复用本机凭据，输出位于 `$HOME/.vibefeed-muse` 下的专用目录。

## 3. 先试跑，再正式启用

1. 在 Muse 查看已有 hook。只保留一个负责本连接的 `vibefeed`。同一安装已有该 hook 就复用。遇到旧版 `vibefeed-tasks`、其他安装或归属不明的 hook，先停下确认替换授权，不要覆盖或并行新建。
2. 在未启用状态下，用专用目录中 `hook.sh` 的完整内容作脚本，用 `prompt.md` 的内容作提示词。设 `poll_interval_secs` 为 `10`、`script_timeout_secs` 为 `30`，投递到固定的一个副聊天。
3. 在 Muse 的 hook 环境试跑一次。首次启用前应静默跳过验证。试跑失败就先检查运行环境和脚本。若安装输出提示本地已开放正式检查，跳过试跑。
4. 在 Muse 正式启用该 hook，确认已启用后，再原样执行安装输出中的 `node '…/plugin.mjs' enable`。省略号代表实际安装路径。若缺少 hook 工具或权限，停在这一步之前，告知主人还缺什么。
5. 等下一轮自动检查，让主人在 App 确认显示“已连接”。安装回执和 `enable` 都不能证明调度成功。启用后不要再手动试跑或调用 `tick`，插件无法可靠区分无参数试跑与正式调度。若仍在等待，请检查 hook 是否启用、能否运行 Node.js 及网络是否正常。

[插件运行文件和默认配置](plugin/) · [Muse 操作指引](SKILL.md) · [版本记录](CHANGELOG.md) · [第三方许可](THIRD_PARTY_LICENSES.txt)
