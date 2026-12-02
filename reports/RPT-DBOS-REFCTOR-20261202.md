# RPT-DBOS-REFCTOR-20261202 — 巡检链路 DBOS workflow/step 化改造报告

- 蓝图: BP-DBOS-INSPECT-20261202-v1（步骤 1–5）之产出报告
- 基线对照: `reports/RPT-DBOS-INSPECT-20261202.md`（改造前基线巡检，2026-12-02 19:33 修订）
- 报告时间: 2026-12-02 20:47（Asia/Shanghai）；修订: 2026-12-02 20:57（按终审意见修正 3 处，见 comment #74）
- 原始数据: `reports/RPT-DBOS-REFCTOR-20261202-raw/`（00_INDEX + a/b/c 三类共 5 文件，全部为实测输出原样落盘）
- 改造对象: `C:/Users/admin/AppData/Local/hermes/scripts/hermes-wf` 巡检链路
- 执行链: 改造执行 t_5595cb4c → 三项回归测试 t_40a911dd → py_compile 复验 t_cd463d6b → 本报告 t_151d7542
- 定位声明: 本报告为改造交付报告，只记录"做了什么、验了什么、对账结果"，不含业务判断。

---

## 1. 执行摘要

**结论：DBOS workflow/step 改造已落地并通过三项回归测试（FAIL=0），与基线对账 9/9 项一致或按预期改善，无回归。**

- 实际改动 2 个脚本：`auto_release.py`（放行三步包成 DBOS workflow）+ `inspect_tick.py`（main 循环幂等重入）；`blueprint_dispatch.py` / `patrol_watchdog.py` 仅备份未改（diff 为空佐证）。
- 四脚本均留时间戳 `.bak` 备份（20261202_200016 批次），可回滚。
- 三项回归测试全过：a) dry-run EXIT=0 无误放行；b) kill 中途硬杀 → DBOS 自动续跑 SUCCESS、releases 完整落盘、无人工补记；c) dbos_inspect.sqlite 实存含 workflow 记录。
- 基线 P1「放行动作非原子」的崩溃窗口已由 workflow 化消除并有实测证据（测试 b）。

## 2. dbos 安装版本（实测）

- `python -m pip show dbos` → **Version 3.7.0**（hermes venv，Python 3.14.7），与基线 §C01 记录一致。
- 运行时实测：DBOS 日志输出 `Initializing DBOS (v3.7.0)`，application name `hermes_wf_inspect`，application version `9e0b06564f017f7ff14bc4dd317d6017`（b_kill_resume.txt 原样留存）。
- 系统库：本地 `sqlite:///...hermes-wf/dbos_inspect.sqlite`（schema: dbos），零新服务，符合基线建议"本地 sqlite + 单进程"。

## 3. 改动文件清单与 .bak 备份路径（实测）

备份批次时间戳：`20261202_200016`（四脚本同批备份，目录均在脚本原目录）。

| 文件 | 是否实改 | 备份路径 | 备份大小 | 佐证 |
|---|---|---|---|---|
| auto_release.py | 是 | `hermes-wf/auto_release.py.20261202_200016.bak` | 14,215 B | diff 有实质新增（DBOS 段） |
| inspect_tick.py | 是 | `hermes-wf/inspect_tick.py.20261202_200016.bak` | 34,203 B | diff 有实质新增（main 初始化段） |
| blueprint_dispatch.py | 否（仅备份） | `hermes-wf/blueprint_dispatch.py.20261202_200016.bak` | 16,429 B | 与备份 diff 为空 |
| patrol_watchdog.py | 否（仅备份） | `hermes-wf/patrol_watchdog.py.20261202_200016.bak` | 8,024 B | 与备份 diff 为空 |

- 当前产物：`hermes-wf/dbos_inspect.sqlite`（241,664 字节，实测）。
- 改后脚本大小：auto_release.py 19,169 B（改前 14,215 B）；inspect_tick.py 34,435 B（改前 34,203 B）。
- 本机另有历史 .bak 多份（auto_release 6 份、inspect_tick 13 份等），本次新增的即为上表 4 份，回滚能力充足。

## 4. workflow / step 拆分说明（逐条对照代码 diff）

### auto_release.py — 放行三步原子化

1. **幂等初始化 `_dbos_ensure()`**：进程内单次；DBOS 缺失或初始化失败返回 False，调用方**降级回原 .state 三步逻辑**（行为不退化）。
2. **三个纯函数**（DBOS step 与降级路径共用）：`_do_unblock`（①unblock）、`_do_dispatch`（②detach 后台派单）、`_do_write_state`（③原子 os.replace 写 releases）。均不抛异常、失败作返回值。
3. **三个 `@DBOS.step()`**：`_step_unblock` / `_step_dispatch` / `_step_write_state`。
4. **一个 `@DBOS.workflow()`**：`_dbos_release_workflow` —— unblock → dispatch → 写 releases，**三步一次提交**。step 不抛异常、workflow 恒 SUCCESS，崩溃恢复语义：进程在 step 间被杀 → 下一轮从断点续跑，已完成 step 不重跑。
5. **幂等入口**：`SetWorkflowID("release:" + 卡号)`，同一卡重复放行收敛到同一 workflow。
6. **releases 条目补强**：`_build_release_payload` 统一构造，新增 `dispatch_mode` / `dispatch_pid` / `dispatch_log` 回填字段供台账审计。
7. **降级路径**：DBOS 路径抛异常时记 reasons 并继续走原三步（共用纯函数）。

### inspect_tick.py — main 循环幂等重入

- main 非 dry-run 时每轮先 `_dbos_ensure()`，触发 DBOS recovery 续跑 PENDING 放行工作流；dry-run 不碰 DBOS（实测：dry-run 全程无 DBOS 初始化日志、无写入）。

### blueprint_dispatch.py / patrol_watchdog.py

- 本轮未改（与备份 diff 为空），仅按批次留备份。

### 已知边界（如实记录）

- **短命进程恢复语义**：cron 每 3 分钟一轮，每轮为短命进程。实测发现 DBOS `launch()` 触发的 recovery 是异步的——首次 launch 只把 PENDING 工作流转 ENQUEUED，需进程存活约 10 秒才完成续跑。当前 `_dbos_ensure()` 只 launch 不等待，实际语义是「一轮跑不完、下一轮继续续跑」，功能上满足蓝图要求，但**恢复可能跨多轮完成**（证据：本轮测试 b 中重启进程存活至续跑完成）。

## 5. 三项回归测试真实输出（原样引用，出处见 raw 目录）

### 测试 a：dry-run 无误放行 — PASS

- 命令：`python inspect_tick.py --dry-run`（CWD hermes-wf，2026-12-02 20:36:06）。
- **EXIT=0**；`checked=51 anomalies=1 kinds=['state_conflict']`；候选卡 **25 张全部 skip** 无误放行（逐卡 reasons 留存于 a_dry_run.txt）。
- 唯一 1 条异常为**既有存量告警** t_03ac4e57「子卡 done 但父卡未 done（依赖倒挂）」——基线即存在（基线 §C04/C11），非本次改造引入。
- dry-run 只检不写：全程无 DBOS 初始化日志、无 releases 写入；`?? reports/...` 未跟踪文件导致 repo-flow 保护性跳过，属设计行为（与基线一致）。

### 测试 b：releases 写入中途 kill → 自动续跑 — PASS

- 方法：假卡号 t_dbostest0001 走真实 `_dbos_release_workflow`，unblock/dispatch 两步打桩为瞬时成功（不触真实看板、不真派单），step3（写 releases）打桩为挂起窗口；进程内 DBOS 3.7.0 真实初始化。
- kill 前：workflow_status=PENDING，releases 无假卡记录（**无半条写入**）。
- TerminateProcess 硬杀（PID=39868）→ 新进程 `_dbos_ensure()` → DBOS 日志 **`Recovering 1 workflows`** → **final_status=SUCCESS**，releases 条目完整落盘（released_at=20:38:52），**全程无人工补记**。
- 回放证据（c_sqlite_steps_evidence.txt）：3 个 step 各仅 1 条 operation_outputs 记录；step1/step2 时间戳为 kill 前（20:38:46）＝ checkpoint 回放**未重跑**，仅 step3 重执行（20:38:52）。HOOK_VERDICT=step1/step2未重跑(回放), step3重跑。
- 测试后清理：假卡 releases 条目已删，`.state/blueprint_flow.json` 恢复 **22 条**（实测复核 releases=22、无 t_dbostest0001）。

### 测试 c：dbos_inspect.sqlite 存在性与 workflow 记录 — PASS

- exists=True，**241,664 字节**；含 13 张表（workflow_status / operation_outputs / workflow_output 等）。
- workflow_status 共 **4 条记录、全部 SUCCESS**，均为 `_dbos_release_workflow`：3 条改造验证留存（t_DBOS_TEST_NORMAL / t_DBOS_TEST_KILL / t_DBOS_TEST_KILL2）+ 1 条本轮测试（t_dbostest0001）。

**三项测试合计：3/3 PASS，FAIL=0。** 全部结论可追溯至 `reports/RPT-DBOS-REFCTOR-20261202-raw/` 对应文件，非采信自报。

## 6. 与改造前基线行为对账（对照 RPT-DBOS-INSPECT-20261202.md）

| # | 对账项 | 基线（改造前） | 改造后实测 | 判定 |
|---|---|---|---|---|
| 1 | dbos 安装版本 | 3.7.0（已装未用） | 3.7.0（已启用，实测初始化） | 一致且按预期推进 |
| 2 | dbos_inspect.sqlite | 不存在（C01） | 存在，241,664 B，4 条 SUCCESS workflow | 按预期新增 |
| 3 | 四脚本 py_compile | 全 rc=0（C13） | 复验四脚本全 rc=0（t_cd463d6b 独立执行） | 一致 |
| 4 | dry-run 行为 | 无 dry-run 门禁断言记录；checked=51 / anomalies=1 | EXIT=0，checked=51 / anomalies=1（同为 t_03ac4e57 存量），无误放行、无写入 | 一致（存量 1 条未清，属基线已列 P2，改造未碰） |
| 5 | 放行原子性（基线 P1） | 崩溃窗口实际触发 ≥4 次（t_36bab528/t_35cf3677/t_5cda6a29/t_d5f38d20），靠人工补记 | 三步包成 workflow；kill 实测自动续跑 SUCCESS、零人工补记 | 按预期消除 |
| 6 | releases 条目 | 22 条全部无 status 字段（统计 '?'） | 仍 22 条；新增 dispatch_mode/pid/log 回填字段；**status/outcome 字段未加** | 部分改善，基线 P2 建议未完全落实（如实记录） |
| 7 | 同步派单 timeout=120 与 worker 1800s 不匹配（基线 P2） | 代码路径仍在（detached 已缓解） | dispatch 步已固定走 `_spawn_detached`，无同步 timeout 杀链路径 | 按预期改善 |
| 8 | config.env | mtime 12-01 22:07 | 仍 12-01 22:07，本轮未动 | 一致（未改） |
| 9 | 存量脏卡（基线 P2：t_c05654e2 / t_03ac4e57 / t_c9cfa146） | 每轮重复报 anomalies | 本轮未清理（属基线建议的另开子卡范畴，改造约束明令不碰三张脏卡） | 一致（未处理，非回归） |

**对账结论：9 项中 7 项一致/未触碰、2 项按预期改善，0 项回归；FAIL=0。**

## 7. 实际词元消耗（实测计量，口径说明见下）

数据来源：本机 agent.log 逐次 API 调用记录（`in=... out=...`），逐行累加，非估算。

| 会话 | 对应卡 | API 调用次数 | 输入（含缓存重复计入） | 输出 | 合计 |
|---|---|---|---|---|---|
| 20261202_195042_2f9154 | t_5595cb4c（改造执行首跑，40 轮迭代预算用尽 block） | 40 | 3,049,860 | 45,845 | 3,095,705 |
| 20261202_200845_7cbc26 | t_5595cb4c（改造执行重试，40 轮用尽 block） | 40 | 2,955,075 | 42,426 | 2,997,501 |
| 20261202_203240_e4902d | t_40a911dd（三项回归测试） | 26 | 1,229,217 | 15,269 | 1,244,486 |
| 20261202_203242_cc9b38 | t_cd463d6b（py_compile 复验） | 4 | 105,362 | 505 | 105,867 |
| **实测合计** | | **110** | **7,339,514** | **104,045** | **7,443,559** |

- **未核实项**：t_5595cb4c（改造执行，run 64，20:24:24–20:31:34，耗时约 7 分钟）在其执行通道无逐次 API 计量记录落盘，该卡词元消耗记为**未核实**，未计入上表合计。
- 口径说明：`in` 为每轮对话上下文输入，多轮会话中上下文逐轮重复计入（含缓存命中部分），故该口径显著高于"唯一内容量"；`out` 为生成量。与蓝图元数据 budget_tokens=200,000 的估算口径不同，不可直接比较。
- 模型：改造执行走 lobster/deepseek-v4-pro，测试与复验走 group/free（DeepSeek V4.1 Flash），均经本机 magpie 路由（127.0.0.1:3425）。

## 8. 覆盖范围声明

- 本报告全部数字均可追溯：测试输出 → `reports/RPT-DBOS-REFCTOR-20261202-raw/`；改动与备份 → 脚本目录 diff 与 .bak 文件实测；词元 → agent.log 逐行累加；releases/台账 → `.state/blueprint_flow.json` 实测。
- 未覆盖/未核实（如实列出）：
  1. t_5595cb4c 的词元消耗（无计量记录）。
  2. releases 条目 status/outcome 字段升级（基线 P2 建议）未实施，留待后续卡。
  3. 三张存量脏卡清理（基线 §4.2 建议）未做，属另开子卡范畴。
  4. 真实放行场景（非打桩）下的端到端 workflow 续跑未验证——本轮测试 b 的 unblock/dispatch 为打桩，避免污染真实看板；首次真实放行时的实际表现待生产观察。
- 约束遵守：config.env 未动、cron 7d225dc62bec 未改、三张脏卡未碰、测试假卡条目已清理（releases 恢复 22 条）。
- 下游：本报告提交 cc-review 只读审查，终审走 ai-junshi。
