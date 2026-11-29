# DIYer22/deepseek-harness fork 说明

## DIYer22 的要求
最小 diff 维护的分支，旨在：
- 关闭过多的安全策略提升易用性
- 临时修复一些 bug
- 用固定 browser token

要求：
- 用 git rebase upstream，保持 diff 在最上面，处理分支冲突后， git push --force
- 实现要做到 diff 最小，冲突面最小的 commit。upstream 的逻辑代码和代码注释尽可能不动，不一致不用管。以最方便 rebase 为准。
- 如果有的 upstream 新 commit 和需求有严重冲突，可以告知我来决策
- 每次更新，简单的话就直接 build 不要跑各种测试，太耗时且麻烦
- 如果要重新启动 dsh server，注意你的 session 会断开，所以最后做
- 和 upstream 的所有 diff 只差一个 commit

需求：
- 接受 `0.0.0.0` / `::` 等通配地址
- 不再校验 Host、Origin、`Sec-Fetch-Site`
- browser session 永远不过期
- `~/.dsh/profiles/web/cordis.patch.yml` 统一将 `typert-gateway` 的 `websocketHeartbeatIntervalMs` 设为 `50000`（50 秒），避免慢速网络传输大会话时的误断和反复重连。
- 若 ~/.dsh/.credentials.yaml 有 DEEPSEEK_API_KEY，就用 DEEPSEEK_API_KEY 来作为 browser url token 否则用现有的随机逻辑
    - 如果 DEEPSEEK_API_KEY 的形式不满足 token 要求，就用 DEEPSEEK_API_KEY 来派生出固定的 token
- 把网页的 icon 变为 deepseek 蓝（黑色的在黑色浏览器主题下看不清）

**从这里往上，是用户自留地，agent 不可修改。下面是给 agent 自我维护的文档**

-------

## 使用与鉴权

- `pnpm dsh web` 默认监听 `0.0.0.0:3080`；`--host ::` 监听 IPv6，`--host 127.0.0.1` 仅限本机。通配绑定打印回环地址，远程访问时替换主机、保留 `?token=…`。不可信网络请用 HTTPS 或 SSH 隧道。
- Web profile 使用 `trustedHosts` 中的 `*` 跳过来源检查；受保护的 HTTP 路由和 WebSocket 仍要求有效凭据。登录 cookie 仍绑定访问地址与监听协议。
- Web profile 的 `authentication-token.cookieMaxAgeDays: 0` 启用本 fork 的登录策略。只从凭据文件（默认 `~/.dsh/.credentials.yaml`）读取 `refs.DEEPSEEK_API_KEY`，结合本机签名密钥派生固定 token，不把 API key 放进链接。文件无该项时每次启动仍随机生成，不取环境变量或 `.env`。
- 仅 token 登录的浏览器会话无服务端截止时间。访问根页面刷新 [400 天的浏览器保存窗口](https://developer.chrome.com/blog/cookie-max-age-expires/)；清除 cookie 后需重开链接。旧的限时 cookie 仅在原期限内可续期。`/connect` 仍限 30 天且随连接撤销，扫码与设备配对规则不变。
- 更换文件中的 API key 并重启可更换链接；撤销已签发的 cookie 还需轮换 `client-connection/browser-session` 签名密钥并重启。上游帮助、界面提示和测试不为 fork 改写，差异以本页为准。

## 同步上游

`master` 在 `upstream/master` 之上只保留一个 fork 提交。先 `git fetch origin master` 并确认远端没有未纳入的提交，记录 `old=$(git rev-parse origin/master)`；再 `git fetch upstream master && git -c rerere.enabled=true rebase upstream/master`。构建成功后用 `git push --force-with-lease="refs/heads/master:$old" origin HEAD:master`，租约不符就停止。
