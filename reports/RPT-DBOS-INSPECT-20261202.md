# RPT-DBOS-INSPECT-20261202 — 巡检系统 DBOS 引入前基线巡检报告（前置基线，非最终改造交付）

- 蓝图: BP-DBOS-INSPECT-20261202-v1
- 执行器: cc-python（kanban 任务 t_c6d40c3a，上游采集 t_003936de）
- 报告时间: 2026-12-02 19:21 初稿、19:33 修订（Asia/Shanghai）
- 原始数据: `reports/RPT-DBOS-INSPECT-20261202-raw/`（15 个编号文件，00_INDEX 有索引与关键事实摘要）
- 检查对象: `C:/Users/admin/AppData/Local/hermes/scripts/hermes-wf` 巡检链路（inspect_tick.py / auto_release.py / blueprint_dispatch.py / patrol_watchdog.py）+ hermes-wf 看板 + 放行台账
- 采集性质: 全程只读，未改任何被检对象；config.env 中 TOKEN/KEY/SECRET 值已脱敏（14 号文件）

---

## 1. 执行摘要

**结论：巡检链路当前健康可运行，四类历史故障均有可核对证据；DBOS 改造尚未启动，本数据即为改造前基线。**

- dbos 3.7.0 已装于 hermes Python venv（Python 3.14.7 / pip 26.2.1），但 `dbos_inspect.sqlite` 尚未创建（hermes-wf 目录无任何 *.sqlite）——DBOS 持久化改造未启动（01/00 号文件）。
- cron `7d225dc62bec` 存活，every 3m 调度、实际约 4 分钟一轮（受执行时长影响），已完成 168 次，last_status=ok，最近输出 2026-12-02_18-56-40.md（03 号文件）。
- 巡检轮次持续报 `anomalies=1 kinds=['state_conflict']`：12-01 21:01 起 checked=51/anomalies=1，连续稳定；该 1 条即长期状态矛盾（见 §3 P2）。（11/05 号文件）
- 四个脚本 `py_compile` 全部 rc=0（13 号文件）。
- 外部依赖瞬时状态良好：SenMuse acc2/acc3/acc4 19:00:49 全部 state=ready；repo-flow 18:44 与 19:00 两次快进成功、无未推送提交。但当天 10:30–13:48 有多次 git fetch 失败（代理 127.0.0.1 连接失败 / TLS unexpected eof），网络层不稳定证据确凿（04/05 号文件）。
- 蓝图元数据 5 个字段核验：`auto_run=true, budget_tokens=200000, executor=cc-python, risk=normal, output=reports/RPT-DBOS-INSPECT-20261202.md`，与本报告路径一致。

## 2. 逐项检查结果（含证据引用）

### C01 Python 环境 / dbos 安装 — ✅ 符合预期
- Python 3.14.7，pip 26.2.1；`pip show dbos` → Version 3.7.0，Location 在 hermes venv `installs/fbe9d9204499c638/environments/79855aec.../site-packages`，依赖 click/croniter/psycopg/sqlalchemy 等齐全（01 号文件）。
- dbos 尚无任何运行痕迹：hermes-wf 目录无 *.sqlite。判断：DBOS 改造是纯前置状态，无残留需要清理。

### C02 脚本指纹与备份 — ✅ 记录在案
- 当前指纹（02 号文件）：inspect_tick.py 34203B / mtime 12-01 21:24 / md5 b0edc007…；blueprint_dispatch.py 与 auto_release.py 同 mtime 12-02 11:23；patrol_watchdog.py 12-02 17:31（当日刚改过，与 watchdog 两份 .bak 时间吻合）；config.env 12-01 22:07。
- 备份文件大量堆积（auto_release 6 份、inspect_tick 13 份、config.env 8 份等，02 号文件）。判断：回滚能力充足，但也说明改造频繁，DBOS 改造时应沿用同款时间戳 .bak 纪律。

### C03 cron 任务 7d225dc62bec — ✅ 健康
- 配置：every 3m，no_agent=true 直接跑 `hermes-wf/inspect_tick.py`，enabled=true，completed=168（03 号文件）。
- 最近 15 次输出时间间隔约 4 分钟（3m 调度 + 执行耗时），最后一次失败为 12-01 21:44「Gateway shutdown 杀掉子进程」，failure_streak 已归零。
- 注意：dispatch lateness 曾达 59.9s（仍在 on_time 容差内）。DBOS 改造若拉长单轮耗时，需重估调度间隔。

### C04/C05（含 C11 异常/告警证据）巡检日志与事件流 — ⚠️ 有存量异常
- C11 编号说明：C11（异常/告警证据，对应 11 号文件）在蓝图中无独立检查对象，其内容即本节巡检日志/事件流与 C06 watchdog 告警，故并入本节呈现，不再单列。
- inspect.log 共 561 行，命中异常关键词 237 行，绝大部分是 `anomalies=1 kinds=['state_conflict']` 的重复轮次记录（11 号文件）。
- inspect_events.jsonl 全量 40 条，去重后 5 种 kind（05 号文件）：
  - state_conflict ×12：共三张卡——t_c05654e2（5 次，blocked 但无 block_kind 且无 BLOCKED comment）、t_03ac4e57（6 次，子卡 done 但父卡未 done（依赖倒挂））、t_a8eefbdf（1 次，blocked 但无 block_kind，该卡后已 done、矛盾消失）。前两张多轮重复触发，属存量数据脏，巡检本身行为正确。
  - repo_fetch_failed ×17：其中 12 条为「工作区脏（?? reports/RPT-*.md 未跟踪文件）跳过拉取」——这是保护性跳过、非真故障；另 5 条为真网络故障（127.0.0.1 代理连接失败），集中在 12-02 10:30:26–13:48:42（05 号文件 first_seen 实测）。
  - senmuse_not_ready ×9：TimeoutError 为主，wake 后 recheck 恢复 ready；acc2 曾报 start_failed「此数据目录已有 API 服务运行」（12-02 13:48）。
  - missing_output ×1 / estimate_retry_exhausted ×1：各一次，均已发生且无新增。
- 最新一轮（19:00:29）checked=51 anomalies=1，与摘要一致（04 号文件末尾）。

### C06 patrol_watchdog — ⚠️ 触发过熔断，当前正常
- watchdog_state.json：restarts 时间戳 3 个（16:47/16:52/16:57），随后 17:02、17:22、17:27 三次触发「restart cap reached (3/hour)」保护（06 号文件）。
- STUCK_MIN=15：16:27–17:27 期间 round_age 一度累积到 34.6min，proc_alive=False 持续为 False——网关重启并不能让 proc_alive 变 True，这个探测口径本身存疑（见 §3 P3）。
- 17:31 patrol_watchdog.py 改版后，18 点以来全部 status=completed，round_age 正常收敛。

### C07/C10 状态文件与放行台账 — ✅ 位置确认，⚠️ 台账有历史异常痕迹
- hermes-wf 根目录无 .state/.json；真实状态载体两处：放行台账 `D:/Hermes环境准备/AI漫剧制作-sync/.state/blueprint_flow.json`（mtime 19:00:49，24816B），运行状态 `logs/dispatch_state.json`（07/12 号文件）。
- 台账 processed 40 条：recorded_no_meta_no_exec 14 / recorded_auto_run_false 1 / card_created_blocked 25（10 号文件）。
- **releases 22 条全部无 status 字段**（状态分布统计为 `{'?': 22}`，脚本只能按 `released:true` 计）。历史异常痕迹直接写在条目里：
  - t_36bab528：派发命令 120s 超时进程被杀在写 releases 前，靠「补记幂等」修复——即"放行失败不回滚"的实际形态。
  - t_5cda6a29 / t_d5f38d20：auto_release 派单同步 timeout=120 杀 worker 链，卡面收尾状态未回写（假 running），事后人工归档止重试。
  - t_35cf3677 / t_5cda6a29：dispatch_exit=127（`dispatch_claude.sh: No such file or directory`），released 标记已写但派单根本没成功。
  - t_99582aa7：dispatch_exit=1，靠归档止重试。
- 判断：这正是蓝图要 DBOS 解决的核心痛点——「写 releases」与「派单」不是原子操作，崩溃窗口真实发生过 ≥4 次。

### C08 看板状态 — ✅ 快照一致
- tasks 89 条：done 50 / archived 38 / blocked 1（08 号文件）。blocked 卡 t_c9cfa146（wb-proxy，2026-11-20 创建）即"worker 迭代用完卡 blocked 无人续跑"的存量实例，task_runs #120 记录其 cc-python 失败 exit=1（12 号文件）。

### C09 inspect_tick.py 结构 — ✅ 结构清晰，改造面已定位
- 20 个顶层函数（09 号文件函数清单列 21 项，其中 add 为嵌套函数），主链：check_all（五项确定性检查）→ repo_flow_scan → auto_release_hook → senmuse_watch；运行锁 _run_lock_acquire；入口 main/_main_impl（09 号文件）。
- DBOS 改造的切入点基本可映射到：auto_release_hook（放行事务）、repo_flow_scan（fetch/ff/push）、main 主循环。
- 注意到代码注释里自带 `inspect_state.json` / `state.json` 字样但 hermes-wf 目录并无该文件（07 号文件）——状态快照相关代码路径当前是空转的。

### C12 派单/worker/执行记录 — ⚠️ 三类历史故障证据齐备
- dispatch.log 全文：多次「上一轮派单仍在进行（持锁未释放）→ 本轮跳过」，最近一次 2026-11-29 21:35:45–21:36:30 连续 4 轮（12 号文件）；12-02 18:45 还有一次「派单前复核状态为 running 跳过」，1 分钟后重派成功——复核机制在工作。
- task_runs 表（实际表名 task_runs，非 runs，上游已修正）最近 20 条：无当前 status=running 挂起记录；#125/#123/#121/#120 有 blocked 级失败记录；#126/#124 出现过「包装器 WF_REPO 与报告仓库错配误判零产出 → 手工 complete」的误判事故。
- dispatch_state.json 为 `{"recent": {}, "fail": {}}`（空）——熔断计数当前无累积。
- workers 最近 8 个输出文件 mtime 全部在 12-01 22:57 之后，链路活跃。

### C13 开关与编译 — ✅ 与蓝图预期一致
- AUTO_RELEASE_ENABLED=True（真放行已开，用户 11-27 批准）、MODEL_TRIGGER_ENABLED=False、STUCK_MIN=15、WF_WORKER_TIMEOUT=1800（14 号文件为 config.env 全文，敏感值已脱敏）。
- 四脚本 py_compile 全部 rc=0（13 号文件）。

### C14 config.env — ✅ 已脱敏留档
- 值得注意的现役参数：WF_MAX_CONCURRENT=4、WF_MAX_PER_AGENT=1、WF_COOLDOWN_SECONDS=300、WF_FAIL_FUSE=3、WF_REQUIRE_COMMIT=1（HEAD 未动即判未交付，防假 done）、多板 WF_BOARD_REPOS 含 auto-loop 板指向本仓库。

## 3. 发现的问题与风险分级

分级：P1 = 会直接导致故障/数据损坏；P2 = 持续产生噪音或依赖人工兜底；P3 = 观察项，改造时应一并考虑。

- **P1 — 放行动作非原子（DBOS 改造的核心动机，已多次实际触发）**
  证据：台账 t_36bab528（派发 120s 超时被杀在写 releases 前，靠补记幂等）、t_35cf3677/t_5cda6a29（released 已写但 dispatch_exit=127）、t_d5f38d20（timeout=120 杀 worker 链、卡面状态未回写）。每次都靠人工补记/归档止重试兜底。10 号文件。
- **P1 — 网络层不稳定：代理 127.0.0.1 间歇性连接失败 + TLS unexpected eof**
  证据：12-02 10:30–13:48 共 5 次真网络故障 fetch 失败（另有 12 次工作区脏保护性跳过，合计 17 条 repo_fetch_failed，05 号文件）。DBOS 引入若依赖远端 Postgres/网络资源会放大此风险；建议 DBOS 存储用本地 sqlite（蓝图已定"零新服务"方向，与此一致）。
- **P2 — 存量看板状态矛盾长期无人清理**：t_c05654e2（blocked 无 block_kind）、t_03ac4e57（依赖倒挂）自 11-28 起每轮重复报 anomalies（05/11 号文件）；t_c9cfa146 blocked 12 天无人续跑（08/12 号文件）。巡检行为正确，但告警疲劳已经形成——连续 weeks 的 same-kind 事件会让真异常被淹没。
- **P2 — releases 条目缺 status 字段**：22 条全部统计为 '?'（10 号文件头），台账自描述能力弱，回滚/对账只能靠 note 文本。DBOS 化时 schema 应补 status+outcome。
- **P2 — auto_release 同步派单 timeout=120 与 worker 墙钟 1800s 不匹配**：历史上已两次造成"杀 worker 链、状态未回写"（t_d5f38d20 note）。现役 dispatch_mode=detached 缓解了此问题，但代码路径仍在。
- **P3 — watchdog 的 proc_alive 恒为 False**：即使 gateway 重启成功（rc=0）探测值仍是 False（06 号文件 14-22 行），探测口径与实际进程模型不符；STUCK 判定实际靠 round_age。
- **P3 — 工作区脏导致 repo-flow 频繁保护性跳过**：`?? reports/RPT-*.md` 未跟踪文件触发 12 次 repo_fetch_failed（05 号文件）。这是设计行为（不 reset 不覆盖），但意味着巡检报告产出本身会阻塞 git 流，DBOS 改造的工作区约定需明确报告文件何时入库。

## 4. 建议与后续动作

1. **DBOS 改造按"本地 sqlite + 单进程"落地**（对应 P1/P1）：dbos 3.7.0 已装齐，无新服务依赖；`dbos_inspect.sqlite` 建议放 hermes-wf 目录并与现有时间戳 .bak 纪律一致先备份四个脚本。改造切入点：auto_release_hook 的 unblock+dispatch+写 releases 三步包成 DBOS 工作流（一次提交），main 主循环幂等可重入。
2. **改造前先清 P2 存量**：处理 t_c05654e2 / t_03ac4e57 / t_c9cfa146 三张卡（补 block_kind / 修依赖 / 决定续跑或归档），否则 DBOS 上线后第一轮巡检仍会报满屏旧矛盾，无法区分新旧问题。建议另开子卡处理。
3. **台账 schema 升级随 DBOS 一并做**：releases 条目补 `status`（dispatched/dispatch_failed/completed）与 `outcome`，消除 '?' 统计；崩溃窗口由 DBOS 事务兜底后，"补记幂等"这类人工操作应退役。
4. **网络韧性**：git fetch 失败已有 anomaly 通道兜底且恢复后自动快进（18:44 恢复），无需专项改造；但 DBOS 任何外部调用都要沿用 SENMUSE_STATUS_TIMEOUT=5s 这类短超时模式，避免单轮被网络拖死（SENMUSE_WAKE_TIMEOUT 注释里已记录过 120s×3 拖到十几分钟的教训）。
5. **watchdog proc_alive 探测口径修正**（P3，可放低优先级）：当前实际靠 round_age 判 STUCK，proc_alive 字段建议改为基于 worker_pid 存活检测或直接移除。
6. **验证方式（改造完成后）**：`python inspect_tick.py --dry-run` 全绿无异常写入；手动 kill 巡检进程在 releases 写入中途，重启后 DBOS 应自动续跑/回滚而非需要人工补记；`dbos_inspect.sqlite` 存在且有 workflow 记录。

## 5. 覆盖范围声明

- 本报告全部结论可追溯至 `reports/RPT-DBOS-INSPECT-20261202-raw/` 对应编号文件；未做任何写操作验证（写路径属 DBOS 改造下游任务）。
- 定位声明：本报告仅为 DBOS 改造前基线巡检，不构成蓝图「产出」条款要求的最终改造交付；蓝图步骤 1–5（装 dbos / 备份四脚本 / 拆分 workflow+steps / 三项回归测试 / py_compile 复验）均未执行，属下游改造任务，由协调者另开卡执行。
- 未覆盖：inspect_events.jsonl 中 state_conflict 的看板侧上下文未逐一展开（卡内容需读 hermes-wf kanban.db，属清理任务的范畴）；SenMuse 三实例的深度健康检查仅基于巡检自身的 status 轮询结果。
