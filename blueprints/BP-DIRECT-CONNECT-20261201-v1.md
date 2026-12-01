# BP-DIRECT-CONNECT-20261201-v1：Muse 与本机 Hermes 直连（Tailscale + SSH）

- `auto_run: true`
- `budget_tokens: 40000`
- `executor: cc-python`
- `risk: normal`
- `output: reports/RPT-DIRECT-CONNECT-20261201.md`

## 任务

你是执行者，必须写出报告，不要审查这张卡。

目标：让云端 Muse 能通过 Tailscale 私网 SSH 直连本机、运行 hermes 命令和读本地状态，不再靠用户转发。只走 Tailscale 私网，不开任何公网端口。

## 步骤

1. 查本机是否已装 Tailscale（`tailscale status` / 程序文件）；没装就用官方安装包静默安装（winget 或官网安装包），装完运行 `tailscale up`；若需要浏览器登录授权，把登录 URL 原文写进报告并停下等用户点（不要自己输任何账号密码）。
2. 登录成功后报本机 tailnet IPv4（100.x）和 MagicDNS 名。
3. 启用 Windows OpenSSH Server：确认 sshd 服务存在并设为自动启动、正在运行；防火墙只放行 Tailscale 网卡/私网来源（不要对公网开 22）。
4. 把下面这把 Muse 的公钥加进本机 SSH 授权（admin 账号的 authorized_keys，管理员账号按 Windows 规则放 administrators_authorized_keys 并修权限）：
   `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAICm05IalZ9b7EwyY1+by0jNtc9XnpaVuEGz5dvqRq506 hatch`
5. 顺带只读确认 gateway api_server（127.0.0.1:8642）监听状态和是否需要鉴权（只报状态码/字段名，不贴任何令牌值），作为 SSH 之外的备选通道信息。
6. 验证：本机 `ssh -o BatchMode=yes admin@<tailnet IP> "echo ok"` 本地回环先自测 sshd 可用；最终连通性由 Muse 侧从云端发起验证，你只报齐连接信息。

## 产出文件

- `reports/RPT-DIRECT-CONNECT-20261201.md`：Tailscale 安装/登录状态（需用户点的 URL 原文）、tailnet IP 与 MagicDNS 名、sshd 状态、公钥是否已加、8642 监听与鉴权情况、实测词元。

## 文件域

- 读：本机 Tailscale/sshd 状态、gateway 8642 只读探测
- 写：本机 Tailscale 与 OpenSSH 安装配置、authorized_keys、`reports/RPT-DIRECT-CONNECT-20261201.md`

红线：不开公网端口、不改 Clash 代理/节点、不碰 SenMuse 与 acc1、任何账号密码/令牌不经聊天和报告传递（登录授权只给 URL 让用户自己点）。报告只报一次，超预算停下如实报。
