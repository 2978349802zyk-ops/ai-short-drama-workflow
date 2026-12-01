# RPT-PATROL-ESTIMATE-RETRY-20261201：巡检估算失败自动重试（自愈）

执行卡：BP-PATROL-ESTIMATE-RETRY-20261201-v1（卡号 t_10139bb4）

## 一、改动点

改动文件：`C:/Users/admin/AppData/Local/hermes/scripts/hermes-wf/blueprint_dispatch.py`

只改重试逻辑，未改估算解析（`_parse_estimate` / `_estimate` 原样未动）、未改放行门禁（`auto_release.py` 未动）。

| 行号 | 改动 | 前后原文 |
|---|---|---|
| 14 | 新增 `import time` | 前：无；后：`import time` |
| 30-36 | 新增重试常量与异常通道路径 | 前：无；后：`RETRY_MAX = 3`、`RETRYABLE_STOPPED = ("stopped_estimate_error", "stopped_estimate_no_number")`、`EVENTS_FILE = .../inspect_logs/inspect_events.jsonl` |
| 247-260 | 新增 `_write_retry_anomaly()` | 写一条 anomaly 到现有通道 `inspect_events.jsonl`（与巡检异常同格式：task_id/kind/detail/first_seen/status） |
| 262-274 | 新增 `_mark_exhausted()` | 重试次数达上限且未写过 anomaly 时写一条并打幂等标记 |
| 277-342 | 重构 `run()` | 见下 |

`run()` 核心逻辑改动（前后对照）：

前（原 293-295 行，永久跳过，估算失败一次即卡死）：

```
if key in st["processed"]:
    summary["skipped"] += 1
    continue
```

后（现 294-317 行，按状态分流，stopped_estimate_* 允许重试）：

```
prev = st["processed"].get(key)
if prev is not None:
    if prev.get("status") not in RETRYABLE_STOPPED:
        summary["skipped"] += 1
        continue
    if dry_run:
        summary["skipped"] += 1
        continue
    rc = int(prev.get("retry_count", 0) or 0)
    if rc >= RETRY_MAX:
        _mark_exhausted(prev)   # 耗尽：写 anomaly 后永久跳过
        st["processed"][key] = prev
        _save_state(st)
        summary["skipped"] += 1
        continue
    prev["retry_count"] = rc + 1
    entry = prev
    meta = entry.get("meta") or {}
    summary["retried"] += 1
else:
    meta = _parse_meta(p)
    entry = {"file": fn, "sha": h[:12], "meta": meta}
```

估算失败分支追加耗尽判定（现 336-342 行）：

```
if err:
    entry["status"] = "stopped_estimate_error"
    entry["error"] = err
    summary["errors"].append(fn + ": " + err)
    _mark_exhausted(entry)          # 新增：retry_count 达 3 立即写 anomaly
elif total is None:
    entry["status"] = "stopped_estimate_no_number"
    _mark_exhausted(entry)          # 新增
```

行为约定：

- `stopped_estimate_error` / `stopped_estimate_no_number` 条目在后续轮次重新估算，条目记 `retry_count`，最多重试 3 次。
- 重试成功（估算出数字且 ≤ budget）走原有 `_create_card` 建卡流程，状态变 `card_created_blocked`。
- 3 次仍失败保持 `stopped_estimate_*`，写一条 `kind=estimate_retry_exhausted` 的 anomaly 走现有异常通道（`inspect_events.jsonl`），之后永久跳过不再重试。
- 非估算失败态（`recorded_*` / `stopped_bad_output` / `stopped_over_budget` / `card_created_blocked` / `stopped_create_error`）跳过行为与改动前完全一致。

## 二、备份路径

- `blueprint_dispatch.py.20261201_225200.bak`（改动前原文件，12906 字节，同目录）

## 三、验证结果

1. 语法：`python -m py_compile blueprint_dispatch.py` → 通过（无输出、退出码 0）。

2. 离线单测（`C:/Users/admin/AppData/Local/hermes/cache/scratch/test_retry.py`，临时目录隔离，monkeypatch 掉 STATE_FILE/BLUEPRINTS_DIR/EVENTS_FILE 与 `_estimate`/`_create_card`，不碰真实 state、不调 ikun、不建卡）三场景全过：

   - 场景A（始终失败）：retry_count 1→2→3；第 3 次重试失败后写 1 条 anomaly；第 4 轮 skip 且不重复写（events 保持 1）。
   - 场景B（重试成功）：status → `card_created_blocked`，card_id 正确，`_create_card` 收到正确参数。
   - 场景C（dry-run）：stopped 条目不重试、retry_count/status 保持原状。

3. 手动跑 2 轮巡检（`python inspect_tick.py --dry-run`，两轮结果一致）：

   - `checked=51` 不变（原有检查项数未受影响）。
   - `[blueprint-dispatch] {"new": 0, "skipped": 33, "cards": [], "errors": [], "retried": 0, "dry_run": true}` 两轮一致，无新报错、正常蓝图建卡流程未被触发（33 个 BP-*.md 均已在 processed 中，无新蓝图）。
   - 两轮各有 1 条 `state_conflict` 异常（`t_03ac4e57` 子卡 done 但父卡未 done）——此为改动前既有异常，与本卡改动无关。
   - 用 dry-run 的原因：当前 `AUTO_RELEASE_ENABLED=true`，非 dry-run 会真放行派单（触碰其它卡与生成任务），故按红线用 dry-run 验证主流程，重试逻辑用离线构造验证。

4. 现成 stopped 条目核查：`.state/blueprint_flow.json` 中无任何 `stopped_estimate_*` 条目（33 个 BP-*.md 全部已处理，状态为 `recorded_*` 或 `card_created_blocked`；任务书提到的 BP-EP03-SCRIPT-20261201-v1 对应条目状态为 `card_created_blocked`，不在 stopped 态）。故本轮无「重试后的建卡卡号 / 仍失败原文」可报，重试效果以离线构造场景A/B 验证为准；下一轮起如有新 stopped 条目将按新逻辑自动重试，无需人工清。

## 四、红线自查

- 未改估算解析规则（`_parse_estimate` / `_estimate` 逐字未动）。
- 未改放行判断（`auto_release.py` 未动，`blueprint_dispatch` 仍「永不放行任何卡」）。
- 未碰 acc1（本次未运行 SenMuse 相关逻辑）。
- 未提交生成任务、未真派单（验证全程 dry-run + 离线 monkeypatch）。
- 令牌未贴值（改动仅引用 `_api_key()` 返回值写入 curl 配置，无打印、无落盘变更）。

## 五、实测词元

本次改动与验证全程未触发任何 ikun 估算调用（无新蓝图、无 stopped 条目；验证用 dry-run 与离线 monkeypatch，均不调模型），故 ikun 词元实测消耗为 0；本卡蓝图估算预算 5800（上限 40000）未动用。
