# BP-PATROL-ESTIMATE-RETRY-20261201-v1：巡检估算失败自动重试（自愈）

- `auto_run: true`
- `budget_tokens: 40000`
- `executor: cc-python`
- `risk: normal`
- `output: reports/RPT-PATROL-ESTIMATE-RETRY-20261201.md`

## 任务

你是执行者，必须写出报告，不要审查这张卡。

给巡检的蓝图估算环节加自动重试，消除「估算失败一次就永久 stopped、必须人工清条目」的卡死：

1. 先备份要改的文件（带时间戳），读 blueprint_dispatch 的估算与 processed 状态逻辑，定位 `stopped_estimate_error` / `stopped_estimate_no_number` 的写入与跳过判断。
2. 改动（只改重试逻辑，不改估算解析、不改放行门禁）：
   - processed 条目处于 stopped_estimate_* 时，后续轮次允许重新估算，最多重试 3 次（条目里记 retry_count）；
   - 重试成功走原有建卡流程；3 次仍失败保持 stopped 并写一条 anomaly 走现有异常通道；
   - 已有 stopped 条目（包括 BP-EP03-SCRIPT-20261201-v1 若在其中）按新逻辑在下一轮自动重试，不要手动清。
3. 验证：py_compile 通过；手动跑 2 轮巡检，确认原有检查 checked 数不变、无新报错、正常蓝图建卡不受影响；若有现成的 stopped 条目，报它重试后的结果（建卡卡号或仍失败原文）。

## 产出文件

- `reports/RPT-PATROL-ESTIMATE-RETRY-20261201.md`：改动点（文件+行号+前后原文）、备份路径、验证结果、实测词元。

## 文件域

- 读：巡检脚本目录下 blueprint_dispatch 与 inspect_tick 相关段落、`.state/blueprint_flow.json`
- 写：上述脚本（备份后改）、`reports/RPT-PATROL-ESTIMATE-RETRY-20261201.md`

报告只报一次，超预算停下如实报。红线：不改估算解析规则、不改放行判断、不碰 acc1、不提交生成任务、令牌不贴值。
