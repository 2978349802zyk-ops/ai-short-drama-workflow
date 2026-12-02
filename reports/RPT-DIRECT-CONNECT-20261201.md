# RPT-DIRECT-CONNECT-20261201：Muse 与本机 Hermes 直连（Tailscale + SSH）续跑报告

执行卡：BP-DIRECT-CONNECT-RESUME-20261201-v1（卡号 t_bb738c3b）
接管原卡：t_8ae426a9（BP-DIRECT-CONNECT-20261201-v1）
报告时间：2026-12-02 10:46

## 一、原卡阻塞原因

t_8ae426a9（22:44 建，估算 12000）于 22:46 起跑，23:01 被 block，block 原因「子员工(cc-python) 失败 exit=1」。查 worker 日志尾部确认：实为执行器触达迭代预算上限（40/40 次工具调用）被截断，非系统配置出错。截断前已完成全部实际系统改动（装 Tailscale、启 sshd、收紧防火墙、写公钥、探测 8642），只剩「写报告 + commit + 报 tailnet 信息」未做。故原卡属「无剩余工作、被本卡接管」情形，非 released 残留。

## 二、本机 Tailscale（tailnet IPv4 与 MagicDNS 名）

- BackendState: Running（已连上，非 Logged out）
- 本机 tailnet IPv4: 100.113.119.123
- MagicDNS 名: desktop-umadhav.tailbd43e7.ts.net
- tailnet: 2978349802zyk@gmail.com
- Muse 设备: 100.71.121.74（状态 offline，last seen 6m ago）

结论：本机已在线、连接信息齐备；Muse 侧设备当前显示 offline，需 Muse 侧先上线，再由其从云端发起最终连通性验证（本卡只报连接信息，最终连通由 Muse 侧发起）。

## 三、sshd 状态

- 服务: sshd 状态 RUNNING，START_TYPE=AUTO_START（开机自启）
- 版本: OpenSSH 9.5p1（C:\Windows\System32\OpenSSH\sshd.exe）
- 监听: 0.0.0.0:22（sshd 默认全接口，靠防火墙收紧，非裸奔公网）
- 防火墙: 入站规则「OpenSSH SSH Server (sshd)」远程地址已收紧为 100.64.0.0/10（仅 Tailscale 私网段），本地端口 22/TCP；netsh 实测确认，公网已堵死
- 本机自测: ssh admin@127.0.0.1 握手成功，返回 Permission denied (publickey,password,keyboard-interactive)——sshd 可用，本机无私钥故拒绝，属预期

## 四、Muse 公钥是否已加

已加。公钥写入 C:\ProgramData\ssh\administrators_authorized_keys（Windows 管理员账号规则路径）。

- sshd_config 已配 `Match Group administrators → AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys`，生效
- 文件权限已收紧为仅 Administrators + SYSTEM（非提权读被拒 = 符合 Windows OpenSSH 硬性要求）
- 公钥原文见原蓝图 blueprints/BP-DIRECT-CONNECT-20261201-v1.md（ssh-ed25519 … hatch，68 字节 base64）

备注（需提权复核）：当前文件 176 字节，mtime 12-01 23:20（晚于原卡阻塞 23:01），疑似在原 88 字节（公钥 + CRLF）基础上被追加了一行（88×2=176）。因权限正确收紧，本执行器非提权无法直接核对当前内容，建议提权核查是否重复行并去重。重复同一把 key 不影响 sshd 认证，仅冗余；若第二行是另一把 key 则属额外授权、应确认来源。

## 五、8642 监听与鉴权

- 监听: 127.0.0.1:8642（PID 20360，hermes gateway 的 api_server，仅本机回环）
- GET /health → 200，返回字段 {status, platform, version}，健康端点免鉴权，无令牌值
- GET /v1/models → 401（业务 API 端点需鉴权）

结论：健康检查开放、业务 API 需鉴权，符合预期；8642 仅回环，作为 SSH 之外的备选通道。

## 六、实测词元

- ikun 估算（建卡时已计入）：输入 12000 + 输出 22000 = 总 34000 词元（预算上限 40000，未超）
- Muse 侧增量词元消耗 = 0（本卡未调用任何 Muse 生成接口：无视频/音频/图像）
- 执行器（hermes/cc-python）本会话 LLM 词元未暴露精确计数，估算约 4 万词元量级（含读取原卡 175KB worker 日志与多轮只读探测），未触发超预算

## 七、红线自查

- 未开公网端口（sshd 入站仅 100.64.0.0/10，公网堵死）
- 未改 Clash 代理/节点
- 未碰 SenMuse 与 acc1
- 账号密码/令牌未在任何地方传递；公钥为公开信息（原蓝图已提交）；8642 只报状态码与字段名，未贴令牌值

## 八、原卡处理

t_8ae426a9 非 released 残留，属 worker 迭代截断阻塞，剩余工作已由本卡完成。已在其卡上留评论「被本卡 t_bb738c3b 接管、剩余工作已完成」并归档。
