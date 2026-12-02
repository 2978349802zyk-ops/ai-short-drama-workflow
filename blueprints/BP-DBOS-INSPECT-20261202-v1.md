# BP-DBOS-INSPECT-20261202-v1 巡检内部引入 DBOS 持久化执行（零新服务）

- `auto_run: true`
- `budget_tokens: 200000`
- `executor: cc-python`
- `risk: normal`
- `output: reports/RPT-DBOS-INSPECT-20261202.md`

## 背景（用户 2026-12-02 18:22 拍板）

巡检 inspect_tick.py 目前靠 .state 文件 + 内存状态记账，出现过三类故障：放行失败后 releases 标记不回滚挡住后续轮次、执行记录挂 running 导致调度器静默跳过、worker 迭代用完卡在 blocked 无人续跑。用户选定引入 DBOS Transact 改造巡检内部：每一步持久化记账、进程被杀后下一轮自动续跑，零新服务（本地 SQLite 文件即可），保留现有 cron 3 分钟触发和 patrol_watchdog 外层兜底。

## 目标

1. inspect_tick.py 的一轮巡检改造成 DBOS workflow：repo 同步、蓝图发现/估算/建卡、auto_release 放行、senmuse_watch、异常判断各为一个 DBOS step，step 结果落盘 SQLite。
2. 幂等：同一蓝图同一轮重复执行不重复建卡、不重复放行、不重复派单；进程中途被杀，下一轮从未完成的 step 继续，不重跑已完成的 step。
3. cron 仍每 3 分钟调一次脚本（不改成常驻服务）；patrol_watchdog.py 不动。
4. 原有行为不变：门禁条件（auto_run/risk/估算≤预算/未放行/实时状态）、台账防重复、异常通道、inspect.log 日志格式尽量保持。

## 步骤

1. 在 hermes 的 Python 环境安装 dbos（pip），记录版本；DBOS 数据库用本地 SQLite 文件，放在 hermes-wf 目录下（如 dbos_inspect.sqlite），不新建服务、不改系统设置。
2. 备份 inspect_tick.py、blueprint_dispatch.py、auto_release.py（带时间戳 .bak），再动手改。
3. 把一轮巡检拆成 workflow + steps；每步用确定性 workflow_id（如轮次时间戳+步骤名）保证幂等；.state 文件逻辑保留为只读兼容或迁移到 DBOS 状态，迁移方式在报告里写明。
4. 回归测试（必须真实跑并把输出贴进报告）：
   - 正常跑一轮，与改造前行为对账（日志、建卡、放行结果一致）。
   - 模拟中途被杀：在某 step 执行中强制结束进程，下一轮确认从断点续跑、不重复建卡/放行。
   - 重复触发同一轮次两次，确认第二次无重复动作。
5. py_compile 通过；cron 任务 7d225dc62bec 不动；watchdog 不动。

## 停下条件

- pip 安装失败或 DBOS 与当前 Python 版本不兼容 → 停下写报告，不硬装其他框架。
- 回归测试任一项不过 → 回滚备份文件，恢复原巡检，报告写明失败点。
- 改造期间若有正在 running 的生产卡（如 EP03 精剪），等其结束再切换，不中途换脚本。
- 不碰 SenMuse 实例、不碰 kanban.db 结构、不改蓝图元数据约定。

## 产出

报告 reports/RPT-DBOS-INSPECT-20261202.md：安装版本、改动文件清单与备份路径、workflow/step 拆分说明、三项回归测试的真实输出、与改造前行为对账结果、实际词元消耗（无计量接口则如实说明估算）。报告推仓库后由 Muse 核对，cc-review 另行审（不在本蓝图内自审）。
