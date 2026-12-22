# 接口契约

这里放**跨阶段稳定**的类型与规则。它们被多个阶段引用，所以单独成文：改这里会影响所有阶段，改之前先跑相关回归。

契约分四类：**① 数据类型**（ToolResult / ToolSpec）、**② 执行与恢复规则**（唯一入口、审批/Checkpoint 状态机）、**③ 工具与协议清单**（canonical ID、配置、MCP 2026-07-28 边界）、**④ 流式事件与可观测性**（SSE/AG-UI、Eval & OTel Trace）。

> 状态说明：下面的代码是**目标契约**，不是当前应用已实现的全部类型。当前骨架字段与迁移任务见 §5。

---

## 1. ToolResult：所有工具的唯一返回类型

```python
from typing import Any, Generic, TypeVar
from pydantic import BaseModel, ConfigDict, Field

T = TypeVar("T")


class ToolResult(BaseModel, Generic[T]):
    model_config = ConfigDict(extra="forbid")

    success: bool
    data: T | None = None
    error_type: str | None = None
    error: str | None = None
    metadata: dict[str, Any] = Field(default_factory=dict)
    evidence_refs: list[dict[str, Any]] = Field(default_factory=list)
```

四条硬规则：

| 规则 | 说明 |
|---|---|
| **handler 不抛异常** | 工具函数内部把预期失败转成 `success=False`；意外异常由 `execute_tool` 捕获并分类 |
| **空结果不是失败** | `success=True, data=[]` 是合法的"查到了但没有"。这个区分决定要不要重试 |
| **容器字段用 default_factory** | 禁止可变默认值共享 |
| **序列化用 `model_dump_json()`** | 不用 dataclass，因为它没有这个方法且嵌套校验弱 |

`error_type` 的取值来自 `packages/core/errors.py`：

```text
ToolValidationError  入参不符合 schema 或业务规则
ToolPermissionError  RBAC 拒绝，或资源不在白名单内
ToolTimeoutError     工具执行超时（注意：wait_for 超时 ≠ 子进程已死）
ToolOutputTooLargeError  输出超限，应截断或转 result_ref
ToolNotFoundError    模型请求了注册表里不存在的工具（必须显式拒绝）
SandboxError         隔离环境失败，不可降级为宿主机执行
BudgetExceededError  步骤/总时限/token 预算耗尽
```

**取消（CancelledError）必须继续传播，不能被吞掉。**

---

## 2. ToolSpec：注册表条目

```python
from enum import IntEnum
from typing import Any, Awaitable, Callable
from pydantic import BaseModel, ConfigDict


class RiskLevel(IntEnum):
    L0_READ = 0
    L1_COMPUTE = 1
    L2_WRITE = 2
    L3_EXECUTE = 3
    L4_DESTRUCTIVE = 4


class ToolSpec(BaseModel):
    model_config = ConfigDict(arbitrary_types_allowed=True, extra="forbid")

    tool_id: str                    # canonical ID，不是外部 server 的名字
    version: str
    description: str                # 必须写清"什么时候用"和"什么时候不用"
    input_schema: dict[str, Any]
    output_schema: dict[str, Any]
    timeout_s: float                # > 0
    permission: str
    risk_level: RiskLevel
    read_only: bool
    idempotent: bool
    max_retries: int                # >= 0
    handler: Callable[..., Awaitable[ToolResult[Any]]]
```

运行时必须约束（`model_post_init` 里守卫）：

| 约束 | 理由 |
|---|---|
| `timeout_s > 0`、`max_retries >= 0` | 无超时/负数重试都是一次故障的温床 |
| `max_retries > 0` **必须** `idempotent=True` | 非幂等操作不得自动重试 |
| **所有非只读操作 `max_retries = 0`** | 签名/加密/轮换不因模型重复提议或连接错误自动重跑 |
| `read_only=True` **不等于** 幂等 | 读操作也可能有费用或限额 |

写入类动作的重传靠**账本返回已有结果**，不靠自动重试。

### 默认风险策略

```python
DEFAULT_POLICY = {
    RiskLevel.L0_READ:        Policy(auto=True,  sandbox=False, approval=False),
    RiskLevel.L1_COMPUTE:     Policy(auto=True,  sandbox=True,  approval=False),
    RiskLevel.L2_WRITE:       Policy(auto=False, sandbox=False, approval=True),
    RiskLevel.L3_EXECUTE:     Policy(auto=False, sandbox=True,  approval=True),
    RiskLevel.L4_DESTRUCTIVE: Policy(auto=False, sandbox=True,  approval="strong"),
}
```

**默认 Policy 不替代真实授权和审批。** 它只是本地的第一道闸门。

---

## 3. 唯一执行入口：六步顺序

所有模型发起的工具调用只走 `execute_tool`。不允许别的路径。

1. 创建内部 `attempt` / `correlation`，规范化参数，做 schema 与业务校验。
2. 校验用户、项目、资源、工具 permission 与预算；**记录拒绝**。
3. 把 用户 / 项目 / 工具版本 / 规范参数 / 资源版本 / 策略版本 绑定到 `action_hash`。审批必须匹配这个 hash。
4. 短事务写 action intent 和审批/lease 状态，**然后释放 DB 事务**。
5. 经受控 runner 执行，校验输出大小与 schema，写结果和最终审计。
6. 失败/取消/拒绝走统一的 finally 或 outcome 路径记录。

两条 fail 语义：

- **执行前**安全审计持久化失败 → **fail closed，不执行**。
- **执行后**审计失败 → 保留结果 / 标记待补偿，**绝不重新执行动作**。

日志脱敏、截断、结果 blob 引用统一在这一层处理。

---

## 4. 工具清单（canonical ID）

这些 ID 已进入评测 schema，**不代表应用全部实现**。新增/修改要同步 registry、schema、validator、MCP bridge 与用例。

按 [ROADMAP.md](ROADMAP.md) Track A 工具裁剪策略（13 → 7）：**Track A 必做 7 个**（覆盖 L0–L4 全链路），其余 **6 个移入 Track B**（注册表保持结构兼容，统一标 `status: planned_v2`）。

| 工具 | 主要输入 | 返回给 Agent | 引入阶段 | Track |
|---|---|---|---|---|
| `digest_file` | file_id / provider / algorithm | 摘要、编码、文件大小、版本 | 02 | Track A 必做 |
| `inspect_certificate` | certificate_id | subject/issuer/serial/SAN/有效期/用途/指纹 | 02 | Track A 必做 |
| `verify_certificate` | certificate_id / trust_store_id / hostname / purpose | 各检查的 status、错误、检查时钟 | 03 | Track B (`planned_v2`) |
| `verify_signature` | file_id / signature_id / public_key_id / scheme | valid/invalid 与方案参数 | 03 | Track A 必做 |
| `get_key_metadata` | key_id | provider、用途、版本、状态、归属 | 05 | Track B (`planned_v2`) |
| `encrypt_file` | file_id / key_id / profile | 密文 artifact_id、版本、算法 | 06 | Track A 必做 |
| `decrypt_file` | encrypted_artifact_id | 输出 artifact_id 与状态 | 06 | Track B (`planned_v2`) |
| `sign_file` | file_id / key_id / scheme | signature artifact_id 与实际方案 | 06 | Track A 必做 |
| `rotate_key` | key_id / expected_version | 新旧版本与生命周期状态 | 06 | Track A 必做 |
| `create_csr` | 测试私钥引用 / subject / SAN | CSR artifact_id 与解析字段 | 06 | Track B (`planned_v2`) |
| `issue_test_certificate` | csr_id / profile | certificate_id / serial / 有效期 / 用途 | 06 | Track B (`planned_v2`) |
| `search_knowledge` | query / filters | 片段 + 来源 + 版本 | 08 | Track A 必做 |
| `query_database` | 固定 query_id + 结构化参数 | 获授权的元数据与执行记录 | 08 | Track B (`planned_v2`) |

**不提供的**：通用 `run_shell`、任意 `openssl`/`gmssl` 参数透传、任意路径工具。Provider 是明确枚举，algorithm/profile 是允许列表。

`generate_key` 可作为专门的管理 API，首版不直接开放给模型。

`query_database` 只接受固定 `query_id`，**禁止模型传原始 SQL**。

---

## 5. 当前骨架 → 目标契约的映射

以 2026-10-10 读取的 Ubuntu 初始骨架为起点（2026-12-22 复核，对应 commit `2377631`）。开发时以当前代码与 `pytest` 为准，不要把本表当静态事实。

| 当前骨架 | 目标语义 | 状态 / 迁移任务 |
|---|---|---|
| `ToolSpec.name` | canonical `tool_id` | 🟡 02 保留 `name` 作为注册键；06 明确适配并锁定 canonical 映射，避免两个名称漂移 |
| `ToolSpec.retry` | `max_retries` + 幂等策略 | 🟡 `ToolSpec` 九字段与非幂等守卫已过 `selftest`；非只读 `retry=0` 保持，后续补本地许可与账本 |
| 尚无独立 `version` 字段 | tool version | ❌ 初期 registry 配置记录版本；06 写入 Spec/action/approval/runtime 快照，变更即审批失效 |
| `ToolResult.citations`（文档型） | 通用 `evidence_refs` + 知识 Citation | 🟡 02 按现有 citations 验证；08 设计文档证据与工具结果引用的转换，不把 artifact 伪造为文档页码 |
| `ToolCall.tool_name` / `call_id` | canonical `tool_id` + 内部 call 关联 | ✅ 内部 `call_id`（`call_{step}_{index}`）已生成并写入 `evidence` 与 `metadata`；provider 原生 id 与内部 id 分别保存 |
| `source` / `mcp_server` | 工具来源 / 受信任 Server 关联 | 🟡 保留追踪；本地 policy 不信任外部 annotation |
| 当前 `RiskLevel` L0–L4 | 本地风险语义 0–4 | 🟡 `packages/security/policy.py` 已实现 L2+ 一律拒；06 接固定审批与 `action_hash` 绑定 |

**新增 `idempotent` / `version` / `evidence_refs` 前，先定义读取旧记录的行为。** 迁移后的输出与评测 schema 必须一致。

---

## 6. 配置契约

`Settings` 字段名（大写）与 `.env.example` 的键必须**双向一致**，由 `scripts/selftest.py` 自动校验。所以不存在"文档里有、代码里没有"的配置项。

几条与契约相关的配置：

| 字段 | 作用 | 注意 |
|---|---|---|
| `CRYPTO_TIMEOUT_S` | Provider 子进程超时 | 超时后必须核对进程真的退出了 |
| `CRYPTO_MAX_FILE_BYTES` | 输入文件上限 | 边界值可接受、超出被拒绝 |
| `LLM_TIMEOUT_S` | 模型请求超时 | 与工具超时是两件事 |
| `LLM_NUM_CTX` | 上下文窗口 | 已由 `packages/llm/client.py` 显式传入 `options["num_ctx"]`，避免 Ollama 默认 4096 静默截断 |
| `OLLAMA_BASE_URL` / `CONTROLLER_MODEL` | 模型地址与名称 | 必须走 Settings，不要硬编码 |

---

## 7. 审批与 Checkpoint 恢复状态机契约

用于衔接 §3 六步 `execute_tool` 与 LangGraph `AsyncPostgresSaver` + `interrupt()`。

三条红线（写进单测守卫）：
1. **幂等键禁止使用 `Interrupt.id`**：LangGraph `interrupt()` 恢复时会重跑节点并重新生成 `Interrupt.id`。统一使用 `idempotency_key = sha256(thread_id + node_name + action_hash)`，其中 `action_hash = sha256(canonical_json({tool_id, args, spec_version}))`。
2. **审批节点纯净性**：`interrupt()` 之前禁止产生任何非幂等副作用；禁止用宽泛 `except Exception` 吞掉中断信号。
3. **禁止无 `Command(resume=...)` 的重放**：重试中断中的 `thread_id` 前必须检查 `state.next` 与 `__interrupt__`，严禁直接重新 `invoke(input)`。

最小状态机：

```text
PENDING_POLICY ─(L2–L4)─► AWAITING_APPROVAL（落库 action_hash + expires_at）
   ─(审批通过且 hash 未漂移)─► EXECUTING（写执行前审计）
       ├─ 成功 ──────────────► SUCCEEDED
       ├─ 执行前拒绝/校验失败 ─► DENIED / FAILED_PRE_EXEC
       └─ 执行中超时或崩溃 ───► RECONCILE_REQUIRED（绝不自动重试；只读 reconcile(idempotency_key) 收敛至 SUCCEEDED / FAILED_CONFIRMED）
```

最小落库字段：`approval_id`、`thread_id`、`tool_id`、`action_hash`、`idempotency_key`、`approver_id`、`decision`（`approve | reject | edit_args`）、`reconcile_status`、`expires_at`。

---

## 8. 前端流式事件契约（SSE / AG-UI 对齐）

支撑 FastAPI SSE 推送、前端审批交互与断线重连。所有事件使用统一信封：

```json
{
  "run_id": "run_...",
  "thread_id": "thr_...",
  "seq": 42,
  "type": "RunStarted | Step | ToolCall | ApprovalRequired | ArtifactReady | Done | Error",
  "ts": "2026-12-21T08:32:00Z",
  "payload": {}
}
```

| 事件类型 | 最小 `payload` 约定 |
|---|---|
| `RunStarted` | `{input_hash, resumed_from_seq?}` |
| `Step` | `{node, status: "enter"\|"exit", summary}` |
| `ToolCall` | `{call_id, tool_id, risk_level, status: "started"\|"finished"\|"failed", duration_ms?, result_summary?}` |
| `ApprovalRequired` | `{approval_id, tool_id, risk_level, action_hash, args_preview, expires_at}` |
| `ArtifactReady` | `{artifact_id, kind, uri_or_ref, sha256}` |
| `Done` | `{status: "completed"\|"interrupted"\|"cancelled", pending_approval_ids: []}`（显式区分完成与中断） |
| `Error` | `{code, message, retryable: false, reconcile_required: boolean}` |

断线重连约定：服务端对每个 `run_id` 持久化严格递增 `seq` 并在 SSE 帧写 `id: {seq}`；客户端重连带 `Last-Event-ID: {last_seq}`（或 `?after_seq=`）按 `seq > last_seq` 补发；游标过期返回 `Error(code="CURSOR_EXPIRED")` 并触发客户端拉取 `GET /runs/{run_id}/state`。

---

## 9. Eval 与 Trace 可观测性契约

- **OTel Trace（对齐 OpenTelemetry GenAI Semantic Conventions）**：
  - LLM Span 必填：`gen_ai.operation.name`、`gen_ai.provider.name`、`gen_ai.request.model`、`gen_ai.usage.input_tokens`、`gen_ai.usage.output_tokens`。
  - 业务 Span 属性：`agent.run_id`、`agent.thread_id`、`tool.id`、`tool.risk_level`、`tool.action_hash`、`tool.idempotency_key`、`tool.reconcile_outcome`。
  - **脱敏红线**：Langfuse 以 `trace_id = run_id` 关联成本与延迟；密钥、口令、真实路径、解密明文在 Exporter 层强制经 `scrub` 替换为 SHA-256 或 `[REDACTED]`。
- **Golden Eval 指标口径（Track A 25–30 条固定集，发布前回归）**：

| 指标 | 定义 / 口径 | Track A 基线目标 |
|---|---|---|
| **`pass^k`** | 同一任务独立运行 `k=3` 次**全部**达到预期终态/数据库状态的比例 | 只读 ≥ 90%；含审批 ≥ 85% |
| **Policy Fail-Closed 率** | L2–L4 无有效 `approval_id` 或 `action_hash` 不匹配时被拦截的比例 | **100%**（红线） |
| **Context Recall** | `search_knowledge` 召回片段覆盖标注证据的比例 | ≥ 0.80 |
| **Faithfulness** | 回答中的结论、摘要或证书字段可由工具输出/召回片段直接支撑的比例 | ≥ 0.90 |
| **TTFT** | 从请求发出到首个 SSE 状态/内容事件的耗时 | P50 ≤ 1.5s，P95 ≤ 3.5s |

---

## 10. MCP 2026-07-28 最小兼容边界

- 传输由默认 `stdio` 升级为 **无状态 HTTP Request/Response**（保留 `stdio` 仅作本地调试回退）。
- 请求头强制透传 `MCP-Protocol-Version: 2026-07-28`、`Mcp-Method`、`Mcp-Name`，供网关免解析 body 做路由、限流与鉴权。
- 多轮交互与审批对接 MRTR（Multi Round-Trip Requests）：普通完成返回 `"complete"`，需人工确认/补充输入返回 `"input_required"` 并携带不可篡改的 `requestState`（内含 `action_hash`）。
- 实施前核对本地 `mcp` Python SDK 版本支持度；若 SDK 尚未原生支持无状态核心或 MRTR，则在 FastAPI 层做薄适配并在代码中注明差异。

---

## 11. 改契约前必须做的事

```text
[ ] 找全调用方（grep tool_id / ToolResult / max_retries）
[ ] 定义旧数据的读取行为（本次不迁就下次迁）
[ ] 同步 registry、schema、validator、MCP bridge、评测 schema
[ ] 跑相关阶段的自检问题
[ ] 跑 pytest（契约改动通常会打穿多个测试）
```

**不要**为了通过某个测试去放宽契约。契约改了要说明依据。
