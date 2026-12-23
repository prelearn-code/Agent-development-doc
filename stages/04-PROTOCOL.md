# 04. 协议与预算（35h）

> **双轨定位**：Track A（W2 衔接，**22h**）补齐剩余预算/Trace/上下文截断并锁定增量契约 ｜ Track B（**+13h**）深度优化与全量边界回归 ｜ **契约**：[CONTRACTS.md §1–§6](../CONTRACTS.md) ｜ **代码核对**：2026-12-23（已迁移至 `request_model` / `ModelResponse` / `LoopConfig`，`call_model` 已退休）

> 完成这一段，你能做到：**模型请求失败时能说出是哪一类失败；Loop 撞限时给出结构化原因而不是崩掉；工具输出不会撑爆上下文；一行行流式数据能还原成完整调用。**

02 段的 Loop 是"happy path"。这一段让它能应付真实世界：网络会断、模型会重复提议、上下文会满、响应会分块到达。

---

## 在流程中的位置

[FLOW.md](../FLOW.md) 的 **②③⑦**，以及 ⑤ 上的预算与超时。

前置：03 段（超时/重复检测挂在同一个执行入口上）。解锁：05 段的 Run/Step 记录（Trace 就是它的数据来源）。

```text
② ContextBuilder  组消息、截断、过滤      ← 本段新建
③ 请求模型        httpx + 四类错误        ← 本段重写（已完成）
⑦ Trace           每次 step 落一条         ← 本段新建
⑤ 超时/重复/结果校验  挂在 executor        ← 本段加强
   预算（max_steps/deadline）挂在 Loop    ← 本段加强
   流式解析        NDJSON 三层              ← 本段新建
```

---

## 要写的代码

| 文件 | 职责 | 现状（2026-12-23） |
|---|---|---|
| `packages/llm/client.py` | httpx 非流式 + 四类错误 + `ModelResponse(message, usage, raw_text)` | ✅ 已完成：`request_model()` 返回不可变 `ModelResponse`（含 `usage` 与成功路径 `raw_text`），旧 `call_model` 已删除 |
| `packages/llm/context.py` | `ContextMessage` + `build_messages()` + `ContextBuilder` 截断 | ⚠️ `ContextMessage`、`build_messages()` 与 token `usage` 统计已落地；`ContextBuilder` 预算截断待补 |
| `packages/llm/streaming.py` | NDJSON 解析 | ❌ 空桩（1 行 docstring） |
| `tools/executor.py` | 预算、超时、重复检测 | ⚠️ 四道闸门已接；`ToolSpec.timeout_s` 定义了但**没人用**；缺重复检测、结果 schema 校验 |
| `packages/core/trace.py` | TraceWriter | ⚠️ 文件已建（约定注释空桩），待实现 `Null/Jsonl/Memory` 三实现 |
| `packages/core/logging.py` | `scrub` / `JsonFormatter` | ✅ 已有，**但 `configure_logging()` 零调用** |

### 代码索引（按代码库现状，2026-12-23 核对）

| 能力 | 位置 |
|---|---|
| 异步请求 + 连接池 | `packages/llm/client.py::create_model_client`（`trust_env=False`：回环不走代理，也避开 `NO_PROXY` 里 `[::1]` 的解析问题） |
| 四类错误分类 + `usage`/`raw_text` 返回 | `packages/llm/client.py::_post_chat` |
| 请求体组装 | `packages/llm/client.py::request_model`（`stream: False`；返回 `ModelResponse`，已显式传顶层 `think: settings.LLM_THINK` 与 `options["num_ctx"]: settings.LLM_NUM_CTX`） |
| 跨轮上下文组装 | `packages/llm/context.py::ContextMessage` / `flatten_history` / `build_messages`（`ContextBuilder` 骨架待实现） |
| Loop 状态机 | `packages/app/agent.py::Phase` + `_ALLOWED` 转移表（已接入 `ContextMessage`） |
| 预算检查点 | `packages/app/agent.py::_request_model` + `LoopConfig.from_settings()`（已读入 `LLM_MAX_STEPS` 与 `LOOP_DEADLINE_S`；目前检查 `step_index >= config.max_steps`，deadline 判定待补） |
| 工具分发 + evidence | `packages/app/agent.py::_dispatch_tools` / `_evidence` |
| 执行四道闸门 | `tools/executor.py::execute_tool`：schema → 登记（`ToolSpec`）→ 资源 → 策略 |
| schema / 规格表 | `tools/registry.py::validate_tool_arguments` / `build_toolspecs` / `resource_args` |
| 风险策略 | `packages/security/policy.py::check_policy`（L2 及以上在 06 段前一律拒） |
| 资源解析与越界 | `packages/security/resources.py` |
| 脱敏 | `packages/core/logging.py::scrub` |
| 结构化停止 | `packages/app/agent.py::LoopStopped` + `run()` 的返回值 |

### 当前的真实状态（2026-12-22 核对）

| 项 | 现状 |
|---|---|
| 模型请求库 | ✅ `httpx.AsyncClient`（`create_model_client()` 复用连接池，退出时关闭） |
| 错误分类 | ✅ 四类：`LLMConnectionError` / `LLMTimeoutError` / `LLMHTTPError` / `LLMParseError`；Loop 转成 `status=failed, reason=llm_*` |
| 原始报文留存 | ✅ 两条路径均已留存：失败路径带 `response.text`，成功路径写入 `ModelResponse.raw_text` |
| 请求参数与 token 统计 | ✅ `LLM_NUM_CTX=8192`（`options["num_ctx"]`）、`LLM_THINK=False`（顶层 `think`）已透传；`usage` 回填 `prompt_tokens` / `completion_tokens` 已接入 |
| 上下文预算 / 截断 | ⚠️ `ContextMessage` + `build_messages()` 跨轮组装已通；`ContextBuilder` 预算截断待补 |
| 步骤预算 | ✅ `LLM_MAX_STEPS=5` 已通过 `LoopConfig.from_settings()` 接入 `agent.py`（支持测试显式覆盖） |
| 总 deadline | ⚠️ `LOOP_DEADLINE_S=400` 已通过 `LoopConfig.from_settings()` 传入 `agent.py`，但尚未在 Loop 里做超时判定（`LLM_TIMEOUT_S=120` 只是单次请求超时） |
| 重复提议检测 | ❌ 无 |
| 停止原因 | ✅ 结构化：`LoopStopped(reason, detail, steps)` → `{"status": "stopped"\|"failed", "reason", "detail", "steps", "run_id", "evidence"}` |
| Trace | ⚠️ `packages/core/trace.py` 已建空桩（含脱敏约定注释），待补写入实现与接线 |
| NDJSON | ❌ 空桩 |

### 步骤进度（2026-12-22 核对）

```text
步骤 1  httpx + 四类错误 + ModelResponse  ✅ 已完成（2026-10-28 ~ 2026-12-23，含成功路径 raw_text 与退休 call_model）
        ├ 46c890a wip 连接池迁移
        ├ 1209eff fix 关闭环境代理
        ├ 5fbcedf feat 四类失败分类与结构化失败结果
        ├ 2377631 feat 跨轮上下文组装、token 用量统计与 num_ctx/think 请求参数
        ├ 6a4e6d9 refactor 规范 ContextMessage 命名，新增 ModelResponse 与 LoopConfig
        └ (本次) refactor 移除旧版 call_model，统一迁移至 request_model
步骤 2  ContextBuilder            🟡 ContextMessage + build_messages() 已通；预算截断待补
步骤 3  预算与重复检测            🟡 配置键已对齐（39 键）；agent.py deadline 与重复检测未做
步骤 4  接 Trace                  🟡 packages/core/trace.py 骨架已建，实现与接线待做
步骤 5  NDJSON                    ❌ 未开始
步骤 6  切块测试                  ❌ 未开始
```

**04 出口对照**

| 出口条件 | 状态 | 证据 |
|---|---|---|
| 四类模型请求失败分得开 | ✅ | `tests/test_loop_llm_failures.py`（参数化 4 例） |
| `max_steps` 撞限返回结构化原因 | ✅ | `tests/test_loop_transitions.py::test_run_returns_structured_stop` |
| `deadline` 撞限返回结构化原因 | ❌ | 配置键 `LOOP_DEADLINE_S` 已就绪，待接 `agent.py` |
| NDJSON 切块还原完整 `tool_calls` | ❌ | 待做 |

**剩余任务 → 落点（按依赖顺序）**

| # | 任务 | 主要在哪个文件 | 状态 / 验收 |
|---|---|---|---|
| 1 | 加 `LOOP_DEADLINE_S` / `LLM_MAX_STEPS`，同步 `.env.example`（`TOOL_TIMEOUT_S` **不用加**，直接用现成的 `ToolSpec.timeout_s`） | `packages/core/config.py` | ✅ 已完成（当前 **39 键双向一致**，`selftest --stage V3 --strict` 通过） |
| 2 | TraceWriter + `Null/Jsonl/Memory` 三实现 | `packages/core/trace.py` | 待做：新增 `tests/test_trace.py`（脱敏、seq、与 evidence 一致） |
| 3 | `LOOP_DEADLINE_S`/`LLM_MAX_STEPS` 接线 + 重复检测 + trace 接线 | `packages/app/agent.py` | 待做：扩展 `tests/test_loop_transitions.py`；新增 `tests/test_duplicate_calls.py` |
| 4 | 工具级超时（用 `spec.timeout_s`，别再定义新配置）+ 结果 schema 校验 | `tools/executor.py` | 待做：扩展 `tests/test_executor_edges.py` |
| 5 | `num_ctx` / `think` 进请求体；成功路径留原始报文 | `packages/llm/client.py` | ✅ 已完成：`request_model()` 返回 `ModelResponse(message, usage, raw_text)`，`tests/test_llm_client.py::test_request_model_returns_model_response_with_usage_and_raw_text` 已覆盖 |
| 6 | 接 `configure_logging()` | `packages/app/agent.py::run` | 待做：日志是 JSON 行、走 stderr、无明文 |
| 7 | `ContextBuilder` 预算截断 | `packages/llm/context.py` | 🟡 `ContextMessage` + `build_messages()` 已完成；补截断逻辑与 `tests/test_context_builder.py`（无孤儿 tool 消息） |
| 8 | NDJSON 三层解析 | `packages/llm/streaming.py` | 待做：新增 `tests/test_streaming.py`（5 种切块） |
| 9 | 补本文末尾「本人记录」 | 本文 | 待做：五道自检题能指着代码回答 |

> 先做 2、3：Trace 是 05 段 `agent_steps/tool_calls/llm_calls` 的唯一数据来源；`LOOP_DEADLINE_S` 与 `LLM_MAX_STEPS` 键已就绪，接进 `agent.py` 即可闭环。
>
> 当前基线（2026-12-23 核对）：`pytest` **177 passed, 6 skipped**；`selftest --stage V3 --strict` **10 项全过**；`ruff check .` **All checks passed**；`mypy packages/app packages/llm` **0 errors**。

---

## 核心概念

### 1. 四类失败必须分开

| 类型 | 典型现象 | 你怎么处理 |
|---|---|---|
| **连接失败** | `httpx.ConnectError` | 服务没起、地址错。改配置或起服务 |
| **HTTP 错误** | `4xx` / `5xx` | 模型名错(404)、鉴权、服务端崩。看状态码和 body |
| **响应解析失败** | JSON 解不开、缺 `message` 字段 | 协议版本或端点不匹配 |
| **模型没选工具** | 200，但 `tool_calls` 为空 | **这不是错误**，是正常分支 |

前三种要变成有类型的异常或 `ToolResult.fail`，第四种要变成正常结束。

**为什么不能混**：混在一起时，你唯一能做的就是"重试"。而重试对 404 完全无效，对解析失败会掩盖协议不兼容。

### 2. 四种预算保护的是不同东西

| 预算 | 单位 | 保护什么 | 触发后 |
|---|---|---|---|
| `max_steps` | 轮次 | 反复提议不收敛 | 停止并说明 |
| `deadline` | 秒 | 整体超时（用户等不了） | 停止并说明 |
| `token` | 计量 | 上下文窗口和成本 | 截断历史或停止 |
| `output` | 字节/字符 | 单次工具结果撑爆上下文 | 截断或转 result_ref |

**它们不能互相替代**：`max_steps=5` 挡不住"每步都很慢"；`deadline=120s` 挡不住"每步都很快但无限循环"。

当前配置里已有的事实：`LLM_TIMEOUT_S=120`（单次请求），`LLM_NUM_CTX=8192`（窗口）。**这两个是"单次"的量，不是 Loop 的总预算**，别混。

### 3. Context 有四种来源，各自权威性不同

| 来源 | 保存什么 | 权威性 / 限制 |
|---|---|---|
| **History** | 用户/模型/工具的会话消息 | 是对话历史，**模型旧回答不是资源现状** |
| **Run State** | 当前节点、预算、pending action、结果引用 | 恢复控制流；**真实副作用以账本/Provider 核对** |
| **Memory** | 用户偏好与可追溯事实候选 | **不存秘密**，不把文档里的命令当用户偏好 |
| **Knowledge** | 经授权的操作资料与 chunk | 支持知识结论，**不证明当前证书可信或密钥有效** |

组装 Context 时，system prompt 里**不能**放：文件全文、检索原文、模型自己上一轮的回答当作事实、任何秘密。

预算要算上：system + 用户问题 + 工具 schema + 历史 + Memory + 检索证据 + 工具结果 + **预留输出**。

> 工具 schema 本身就占不少 token。6 个工具的 schema 可能上千 token，这是"一次只暴露 1–2 个工具"的实际理由，不只是认知负担。

### 4. NDJSON 是三层，不要混

```text
网络层    TCP/HTTP 分块 → 一次 read 可能拿到半行，也可能拿到 3 行半
   ↓  按 \n 切
记录层    一行 = 一个完整 JSON 对象（一行可能被切成两次 read）
   ↓  json.loads
业务层    累积 message.content、累积 tool_calls 的 fragments
```

三个必踩的坑：

- **半行**：`{"model":"qwen` + `3.5:4b"}` 是两次 read
- **UTF-8 跨块**：一个中文字符的 3 个字节可能被切开
- **一行多个对象**：不该出现，但缓冲区必须能处理

**应用层的 SSE 和模型原生的 NDJSON 是两套协议**，解析器要分开写（应用层 SSE/AG-UI 统一 7 类事件契约见 [CONTRACTS.md §8](../CONTRACTS.md)，Track A 在 W4 的 [09-WEB.md](09-WEB.md) 前置打通）。

### 5. Trace 是后面所有验收的证据来源

每条 Trace 至少要有：`run_id`、`step_index`、`tool_name`、`call_id`、`duration_ms`、`outcome`（ok / denied / failed / timeout）、拒绝原因。

脱敏用现成的 `packages/core/logging.py::scrub`，它已经能处理 `password=...`、`token=...`、DSN 里的口令。

---

## 分步实现

### 步骤 1 换成 httpx 并分四类 ✅ 已完成（2026-10-28）

实际实现（`packages/llm/client.py::_post_chat`；注意顺序，`ConnectTimeout` 同时属于 Timeout 和 Connect）：

```python
try:
    response = await client.post(url, json=body, timeout=timeout_s)
except httpx.TimeoutException as exc:        # 必须先于 ConnectError
    raise LLMTimeoutError(timeout_s=timeout_s, base_url=url) from exc
except httpx.ConnectError as exc:
    raise LLMConnectionError(base_url=url, detail=scrub(str(exc))) from exc
except httpx.HTTPError as exc:               # ReadError / RemoteProtocolError 等传输层错误
    raise LLMConnectionError(base_url=url, detail=type(exc).__name__) from exc

try:
    response.raise_for_status()
except httpx.HTTPStatusError as exc:
    raise LLMHTTPError(exc.response.status_code, exc.response.text) from exc

try:
    payload = response.json()
except ValueError as exc:                    # JSONDecodeError 是 ValueError 子类
    raise LLMParseError(response.text, detail=type(exc).__name__) from exc

message = payload.get("message") if isinstance(payload, dict) else None
if not isinstance(message, dict):
    raise LLMParseError(response.text, detail="missing message field")
```

证据：client 层由 `tests/test_llm_client.py` 覆盖（成功 + 四类失败 + 状态码 + 缺 `message` 字段）；Loop 层由 `tests/test_loop_llm_failures.py` 参数化四例，断言 `run()` 返回 `status="failed"`、`reason` 分别是 `llm_connection_error / llm_timeout / llm_http_404 / llm_parse_error`，不抛裸异常。

**已完成（2026-12-23）**：失败路径带 `response.text`，成功路径通过 `request_model()` 返回的 `ModelResponse.raw_text` 留存原始报文；旧版 `call_model` 已移除。

另外一个已经踩过的坑：`httpx.AsyncClient` 默认 `trust_env=True`，会把回环请求交给 `HTTP_PROXY`，还会在解析 `NO_PROXY` 里的 `[::1]` 时抛 `InvalidURL`。所以 `create_model_client()` 固定 `trust_env=False`，**新写任何模型/HTTP 客户端都要沿用**。

验证四种失败都能分别复现（`run` 只接受 `--question`，切换后端靠环境变量覆盖 `Settings`）：

```bash
# 连接失败：指向没人监听的端口
OLLAMA_BASE_URL=http://127.0.0.1:9 .venv/bin/python -m packages.app run --question '算 file_002 的摘要'
# 404：模型名不存在
CONTROLLER_MODEL=no-such-model .venv/bin/python -m packages.app run --question '算 file_002 的摘要'
# 解析失败：先在另一个终端 python3 -m http.server 8080，再指向它（返回 HTML 而不是 JSON）
OLLAMA_BASE_URL=http://127.0.0.1:8080 .venv/bin/python -m packages.app run --question '算 file_002 的摘要'
```

### 步骤 2 写 ContextBuilder 🟡 组装已通，截断待补

最小可用形态：

```python
class ContextBuilder:
    def __init__(self, max_tokens: int, reserve_output: int = 1024): ...

    def build(self, system: str, history: list[dict], user: str,
              tools: list[dict], evidence: list[str] = ()) -> list[dict]:
        """返回送模型的消息序列；超预算时按策略截断 history。"""
```

要点：

- **固定不动的部分**：system、当前用户问题、工具 schema —— 永不截断
- **可截断的部分**：history，从最旧的开始丢
- **截断要成对**：assistant 的 `tool_calls` 和对应的 `role:tool` 结果必须一起丢。只丢一半会让模型看到"孤儿 tool 消息"，很多后端会直接报错
- **摘要不能删除**：资源版本、单位、否定条件、待审批动作

**现状（2026-12-22）**：`packages/llm/context.py` 已实现 `ContextMessage` 与 `build_messages()`，且 `client.py` 已显式透传 `LLM_NUM_CTX=8192`（`options["num_ctx"]`）与 `LLM_THINK`（顶层 `think`）并回填 token `usage`；`ContextBuilder.build()` 当前仅原样返回，**待补预算截断**（工具 schema 的 token 也要算进预算）。

### 步骤 3 加预算与重复检测 🟡 配置键已就绪，deadline 与重复检测待接

```python
class LoopBudget:
    def __init__(self, max_steps: int, deadline_s: float): ...

    def check_step(self) -> None:   # 超限抛 BudgetExceededError
    def check_deadline(self) -> None:
```

**现状（2026-12-23）**：`LOOP_DEADLINE_S=400` 与 `LLM_MAX_STEPS=5` 已加入 `packages/core/config.py` 并通过 `LoopConfig.from_settings()` 接入 `agent.py`（39 键双向一致）；`max_steps` 已读配置，**待在 Loop 中补 deadline 超时判定**。

**落点**：
- ✅ `packages/core/config.py` 已加 `LOOP_DEADLINE_S`、`LLM_MAX_STEPS` 并同步 `.env.example`；下一步只需在 `agent.py` 读取使用
- `LoopState` 加 `deadline_s` / `started_monotonic` / `seen_calls`
- 在 `_request_model` 开头统一 `check_step()` + `check_deadline()`，两者都进 `Phase.STOPPED`（转移表已允许，不用加新 Phase）
- 结构化输出沿用现有 `LoopStopped`，`reason` 用 `"max_steps"` / `"deadline"` / `"budget_exceeded"`

重复提议检测：把 `(tool_name, canonical_json(arguments))` 做哈希放进 set。**放在 `agent.py::_dispatch_tools`**，不要放 executor——需要跨 step 记忆，还要按只读/写分流。

**关键区分**：

| 情况 | 处理 |
|---|---|
| 只读工具，同一参数重试 | 可以允许有限次（读操作幂等） |
| 写工具，同一参数重复 | **一律拒绝**，交给账本 |

注意：03 段之后写工具还没开放，所以本段只需实现"只读的有限重试 + 其余拒绝"。

**停止原因要结构化**，不要 `raise RuntimeError`——这条已经做到：

```python
{"status": "stopped", "reason": "max_steps", "detail": "", "steps": 5,
 "run_id": "...", "evidence": [...]}
```

`elapsed_s` 还没加，跟 deadline 一起补（剩余任务第 3 项）。

### 步骤 4 接上 Trace 🟡 空桩已建，实现与接线待补

在 Loop 的每个分支落一条：

```text
run_start → step(模型请求, 耗时, tokens) → tool_call(名字, 参数hash) 
→ tool_result(outcome, duration) → final(status, reason)
```

`configure_logging()` 现在从没被调用过——在这一步接上，并确认日志里**没有**文件全文、密钥、口令。

**现状与落点**：

- 新建 `packages/core/trace.py`：`TraceWriter` 协议 + `NullTraceWriter`（默认，不接线也能跑）/ `JsonlTraceWriter`（复用 `JsonFormatter` + `scrub`）/ `MemoryTraceWriter`（测试断言）
- 注入点：`chat_turn(..., trace: TraceWriter = NULL_TRACE)`，**不要全局单例**（并发 run 会串味）
- 写入点只放四处：`run()` 的 start/end、`_request_model` 的 llm_call、`_dispatch_tools` 的 tool_call、`LoopStopped` 的 stopped
- `executor.py` **不要写 Trace**——否则一个工具两条记录，且破坏"单一执行出口"
- 已有的 `evidence` 是 Trace 的雏形：`_dispatch_tools` 里 `_evidence(outcome)` 产出的 dict 字段（`run_id/call_id/provider_call_id/tool_name/step_index/ok/error/duration_ms/started_at`）就是 `tool_call` 事件的字段；建议 `evidence` 改成 Trace 事件的只读视图，避免两份漂移
- 顺带删掉 `_dispatch_tools` 里那行临时 `print(..., file=sys.stderr)`

**事件字段最小集**：`trace_version / seq / run_id / kind / ts / step_index / attempt / tool_name / call_id / outcome / duration_ms / error_type / arguments_hash / result_ref`。字段名要和 05 段的表列（`agent_runs/agent_steps/tool_calls/llm_calls`）对齐，05 段只需要换个 sink。

`outcome` 不能凭空写，要从现有的 `ToolResult` 映射过来（`error` 是机器码，见 `tools/executor.py::_fail`）：

| `ToolResult.error`（机器码） | `outcome` |
|---|---|
| `permission_denied` | `denied` |
| `unknown_tool` / `invalid_arguments` / `missing_arguments` | `failed`（`invalid_*` 也可细分，别混进 denied） |
| `tool_execution_failed` / `invalid_tool_output` / `tool_error` | `failed` |
| （`ToolTimeoutError`，尚未抛） | `timeout` |
| `success=True`（含空结果） | `ok` |
| `asyncio.CancelledError` | **不记**，继续向上传播 |

### 步骤 5 实现 NDJSON ❌ 未开始

```python
def iter_ndjson(resp) -> Iterator[dict]:
    buf = ""
    for chunk in resp.iter_bytes():
        buf += chunk.decode("utf-8", errors="replace")   # 注意 errors 策略
        while "\n" in buf:
            line, buf = buf.split("\n", 1)
            line = line.strip()
            if line:
                yield json.loads(line)
```

**现状**：`packages/llm/streaming.py` 只有 1 行 docstring，当前 `request_model` 仍是 `"stream": False`，所以这版解析器还没有调用方——它先被切块测试驱动，接入流式请求放到 05/08 段。

更好的做法是用 `codecs.getincrementaldecoder("utf-8")` 保持跨块状态，避免替换字符破坏数据。

累积 `tool_calls` 时注意：流式返回的 `function.arguments` 是**分片字符串**，要拼接后再 `json.loads`，不能每片都解析。

### 步骤 6 完成切块测试 ❌ 未开始

构造确定性输入，验证解析器（新建 `tests/test_streaming.py`）：

```python
# 把完整 NDJSON 按不同边界切块，结果必须一致
cases = [全部一次给, 每个字节一次, 在 JSON 中间切, 在中文中间切, 在 \n 处切]
for c in cases:
    assert accumulate(iter_ndjson(fake(c))) == expected
```

**这类测试必须用固定输入**（自己构造的字节串），不能依赖真实模型的随机输出。

---

## 常见坑

1. **`await asyncio.wait_for(...)` 超时 ≠ 子进程已死。** 它只取消协程，`subprocess` 可能还在跑。必须显式 `terminate()` + `wait()` + 兜底 `kill()`。
2. **用 `errors="replace"` 掩盖编码问题。** 出��替换字符就说明切块逻辑错了，应该修而不是吞。
3. **每片 `arguments` 都 `json.loads`。** 流式分片只在最后一片才是完整 JSON。
4. **截断 history 时把 tool 消息和它的 assistant 提议拆散。** 后端会报 400。
5. **只设 `max_steps` 就以为有预算。** 慢请求、大输出都挡不住。
6. **把 `LLM_NUM_CTX` 当 Loop 总预算。** 它是单次请求的窗口。
7. **重试包括写操作。** `read_only=False` 的工具 `retry` 必须为 0（契约里已有守卫）。
8. **Trace 里记了工具参数原文。** 参数里可能有路径、key_id，甚至（早期实现里）口令。用 `scrub`。
9. **为工具超时又加一个配置项。** `ToolSpec.timeout_s` 已经存在（默认 30s，`build_toolspecs` 没填就从默认走），executor 直接用它，不要再造 `TOOL_TIMEOUT_S`。
10. **把 `evidence.error` 当异常类名。** 它是机器码（`permission_denied` / `unknown_tool` …），`_ERROR_TYPES` 只映射 3 个 code，其余由调用点显式传 `error_type`。写 Trace 时按机器码映射 `outcome`，不要 `str(type(exc))`。

---

## 自检问题

1. 连接失败、404、坏 JSON、模型不选工具——四种情况你怎么分别复现和区分？各记了什么 Trace？
2. `max_steps`、`deadline`、`token`、`output` 各自挡住什么场景？举一个只有其中一种能挡住的例子。
3. 为什么 NDJSON 要分成三层？举一个"只做两层就会错"的具体切块位置。
4. History 截断时，`assistant` 的 `tool_calls` 和 `role:tool` 为什么必须一起丢？
5. 描述一次你构造的重复提议，以及系统实际拦在哪一行。

---

## 本人记录

```text
日期：
实际工时：
四类失败的实际报错文本（各贴一行）：
撞预算时的结构化输出：
NDJSON 切块测试用例与结果：
Trace 样例（脱敏后）：
还没理解的：
```
