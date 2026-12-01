# BP-DIRECT-CONNECT-RESUME-20261201-v1：直连续跑（查 t_8ae426a9 阻塞并完成剩余步骤）

- `auto_run: true`
- `budget_tokens: 40000`
- `executor: cc-python`
- `risk: normal`
- `output: reports/RPT-DIRECT-CONNECT-20261201.md`

## 任务

你是执行者，必须写出报告，不要审查这张卡。

背景：`BP-DIRECT-CONNECT-20261201-v1` 的卡 t_8ae426a9（22:44 建，估算 12000）在阻塞列；Tailscale 已装、用户已在浏览器登录（设备 desktop-umadhav 已注册进 tailnet），但设备显示离线、Muse 侧试连未通；原卡的报告未落仓库。桌面端点不进卡详情，只能靠你查。

## 步骤

1. 查 t_8ae426a9：kanban show 全文（状态、block 原因、评论）、releases 记录、worker 日志尾部。判断它卡在哪一步：等登录 / 派单失败残留 / worker 报错。
2. 查本机 Tailscale：服务是否运行、`tailscale status` 输出、是否已连上（Logged in / Running）。没连上就启动服务并 `tailscale up`（用户已登录过，不要再触发新的浏览器登录；若提示未登录，把 URL 写进报告停下）。
3. 完成原蓝图剩余步骤：OpenSSH Server 启用（自动启动、只放私网）、Muse 公钥加进 authorized_keys（公钥原文见原蓝图文件）、8642 监听与鉴权只读确认。
4. 原卡处理：若 t_8ae426a9 是 released 残留挡住，先备份 state 再清残留让它能收尾；若它已无剩余工作，在卡上留评论说明被本卡接管后归档。不要重复安装已装好的东西。
5. 报告写齐：原卡阻塞原因、本机 tailnet IPv4 与 MagicDNS 名、sshd 状态、公钥是否已加、8642 情况、实测词元。

## 产出文件

- `reports/RPT-DIRECT-CONNECT-20261201.md`

## 文件域

- 读：kanban 卡 t_8ae426a9、worker 日志、`.state/blueprint_flow.json`、本机 Tailscale/sshd 状态、原蓝图 `blueprints/BP-DIRECT-CONNECT-20261201-v1.md`
- 写：本机 Tailscale/OpenSSH 配置、authorized_keys、state（备份后）、`reports/RPT-DIRECT-CONNECT-20261201.md`

红线：不开公网端口、不改 Clash 代理/节点、不碰 SenMuse 与 acc1、账号密码/令牌不经聊天和报告。报告只报一次，超预算停下如实报。
