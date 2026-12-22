# Crypto Agent 一页纸总索引（INDEX）

> 更新日期：`2026-12-22`（commit `2377631`） ｜ 目标窗口：**Track A 10 周暑期实习闭环 V1（`2026-12-21 → 2027-03-01`）**

## 1. 快速导航

| 入口 | 用途 |
| :--- | :--- |
| [ROADMAP.md](ROADMAP.md) | Track A（10 周 / 185h）与 Track B（450h）双轨排期、工时唯一真相源 |
| [CONTRACTS.md](CONTRACTS.md) | 跨阶段冻结契约（类型 / 六步执行 / 审批恢复 / SSE / Eval / MCP） |
| [FLOW.md](FLOW.md) | 十二个环节全流程地图、三层信任边界与代码实现快照 |
| [README.md](README.md) | 文档入口、`01`–`10` ↔ `V0`–`V6` 编号对照与检查命令 |
| [ENVIRONMENT.md](ENVIRONMENT.md) / [TROUBLESHOOT.md](TROUBLESHOOT.md) | 换机复现环境与排错手册 |
| [代码库门面](../Agent-development-code/README.md) | 对外招聘/开源 README（架构图、Quickstart、模块状态） |

## 2. Track A 当前周看板（W1：12/21–12/27）

- **当前定位**：基线 `175 passed, 6 skipped`、`selftest --stage V3 --strict` 10/10 通过、39 配置键双向一致（含 `LOOP_DEADLINE_S` / `LLM_MAX_STEPS`）；`04` 步骤 1 配置键已就绪。
- **本周焦点（W1–W2 衔接）**：补齐 `04` 剩余（`TraceWriter`、`LOOP_DEADLINE_S`/`LLM_MAX_STEPS` 与重复检测接线、`ContextBuilder` 预算截断、`streaming.py`）并起 Postgres + FastAPI 骨架。
- **下一里程碑**：W3 接入 LangGraph `AsyncPostgresSaver` → W4 前置 `09-WEB` SSE 流式与审批界面 → W5–W6 高风险写工具 `interrupt()` + `action_hash` + `RECONCILE` 对账。
- **冻结原则**：W1–W10 契约每双周最多调整一次；非核心新点子统一记入 Track B，不打断本周切片。

## 3. 契约冻结点（见 [CONTRACTS.md](CONTRACTS.md)）

| 契约模块 | 核心红线 | 章节 |
| :--- | :--- | :--- |
| 单一执行闸口 | 所有工具调用只走 `tools/executor.py`；执行前审计失败即 fail-closed；非只读 `max_retries = 0` | §1–§3 |
| 审批与恢复状态机 | 幂等键禁用 `Interrupt.id`，用 `sha256(thread_id + node + action_hash)`；崩溃落 `RECONCILE_REQUIRED` 不重跑 | §7 |
| 前端流式事件 | SSE/AG-UI 统一信封 + 7 类事件 + `Last-Event-ID` 游标补发 / `CURSOR_EXPIRED` 降级 | §8 |
| 可观测与 MCP | OTel `gen_ai.*` + 脱敏上报 Langfuse；无状态 HTTP MCP（`2026-07-28` 路由头 + MRTR `input_required`） | §9–§10 |

## 4. Eval 实测看板（W9 回归回填）

| 指标 | 口径 | Track A 目标 | 当前实测 |
| :--- | :--- | :--- | :--- |
| **`pass^k`（`k=3`）** | 连续 3 次运行全部达到预期终态与账本状态 | 只读 ≥ 90% / 审批 ≥ 85% | `<TODO: W9>` |
| **Policy Fail-Closed** | L2–L4 未授权或 `action_hash` 不匹配拦截率 | **100%**（红线） | `<TODO: W9>` |
| **Secret Leakage** | 路径/密钥/口令泄露至上下文或日志次数 | **0**（红线） | `<TODO: W9>` |
| **Context Recall / Faithfulness** | 检索证据覆盖率 / 回答结论可溯源比例 | ≥ 0.80 / ≥ 0.90 | `<TODO: W9>` |
| **TTFT（P50 / P95）** | 首包 SSE 状态或内容事件延迟 | ≤ 1.5s / ≤ 3.5s | `<TODO: W9>` |

## 5. 面试前 10 分钟自检命令

```bash
cd /home/zsw/work/agent_development/Agent-development-code
.venv/bin/python scripts/selftest.py --stage V3 --strict
.venv/bin/python -m pytest -q
```
