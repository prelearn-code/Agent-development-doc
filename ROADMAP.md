# 路线图

本项目采用 **“垂直切片 + 双轨交付”** 路线。**每一段都有可运行的证据产出**，没跑过不算完成：

- **Track A（10 周暑期实习全栈闭环 V1，约 185h）**：`2026-12-21 → 2027-03-01`（按 18–22h/周，留 15h 缓冲）。前置 Web 流式交互与审批闭环、升级 MCP 无状态核心、裁剪 RAG 至最小可用切片，10 周内交付可演示、可审计、可评测的端到端安全 Agent。
- **Track B（完整 450h 深造与秋招/论文扩展 V2）**：在 Track A 封版后继续补齐深度 RAG 消融、剩余工具、压测/红队与多租户隔离。

```text
Track A (V1): 01 → 02 → 03 → 04 → 05 → 09(首版前置) → 06 → 07(HTTP MCP) → 08(最小切片) → 10(Eval+Demo)
Track B (V2): 在 V1 基础上补齐 08(深度RAG) + 06/07/09 剩余扩展 + 10(压测/红队/完整交付) = 450h
```

**冻结原则**：Track A 期间（W1–W10）契约每双周最多调整一次；新点子统一记入 Track B backlog，不打断当前周切片。

---

## 一、十段双轨对照（本表为全库工时唯一真相源）

| # | 阶段 | 总工时 | Track A（10 周 / 185h） | Track B（V2 增量，全路径封顶 450h） | 出口（Track A 最小可验证证据） |
|---|---|---:|---:|---:|---|
| 01 | [环境准备](stages/01-ENV.md) | 20h | **10h** | 10h | 新终端定位 `.venv`；Docker Compose + Postgres + FastAPI + `/api/chat` 返回可解析 JSON |
| 02 | [最小 Demo](stages/02-DEMO.md) | 20h | **12h** | 8h | `python -m packages.app run` 跑通 3 个只读工具，结果与独立 openssl/gmssl 对照一致 |
| 03 | [授权层](stages/03-AUTH.md) | 10h | **8h** | 2h | 未知工具、坏参数、越界资源执行前被拒并落拒绝记录；透传 `principal_id` |
| 04 | [协议与预算](stages/04-PROTOCOL.md) | 35h | **22h** | 13h | 四类模型失败分得开；`max_steps`/deadline 撞限结构化返回；固化新契约（审批/SSE/Eval） |
| 05 | [持久化](stages/05-PERSIST.md) | 40h | **20h** | 20h | Postgres + LangGraph `AsyncPostgresSaver` 持久化 `thread_id`，进程重启可恢复 |
| 06 | [审批与写操作](stages/06-APPROVAL.md) | 55h | **28h** | 27h | `interrupt()` + `action_hash` 绑定 + `RECONCILE` 崩溃对账；跑通高风险写工具且零重复副作用 |
| 07 | [MCP](stages/07-MCP.md) | 12h | **16h** | — | MCP `2026-07-28` 无状态 HTTP 最小 Server（`Mcp-Method`/`Mcp-Name` 路由头 + MRTR `input_required`）；结果与直调一致 |
| 08 | [知识能力](stages/08-KNOWLEDGE.md) | 105h | **15h** | 90h | `pgvector` 混合检索基线 + 引用片段回显（10–20 篇安全/规范文档）；深度消融/Rerank 移入 Track B |
| 09 | [前端](stages/09-WEB.md) | 15h | **18h** | — | **W4 前置**：SSE/AG-UI 流式展示 Run/Step/ToolCall + 审批弹窗 + `Last-Event-ID` 断线重连 |
| 10 | [评测与交付](stages/10-DELIVERY.md) | 138h | **36h** | 102h | 25–30 条 Golden Eval（`pass^k`/Fail-Closed/Faithfulness/TTFT）+ OTel/Langfuse Trace + 2min Demo 视频 |

合计：完整路径 **450h**（含 15–25% 余量 520–565h）；Track A 最小全栈闭环 **185h**（含余量 ~200h，对应 10 周；`07`/`09` 在 Track A 略增的 7h 由完整路径余量吸收）。

**前四段（完整 85h / Track A 52h）是“理解 Agent 全流程”的核心。** 05 之后都在同一套机制上叠加持久化、审批、协议、检索与可观测性。

### Track A 10 周垂直切片排期（2026-12-21 → 2027-03-01）

| 周次 | 日期 | 工时 | 核心切片与必交证据 |
|---|---|---:|---|
| W1 | 12/21–12/27 | 18h | `01-ENV` + `02-DEMO`：Postgres + FastAPI 骨架，跑通 3 个只读工具（`digest_file`、`inspect_certificate`、`verify_signature`） |
| W2 | 12/28–01/03 | 18h | `03-AUTH` + `04-PROTOCOL`：六步 `execute_tool`、fail-closed 审计表、锁定 `CONTRACTS.md` 增量契约 |
| W3 | 01/04–01/10 | 20h | `05-PERSIST`：接入 LangGraph `AsyncPostgresSaver`，完成 `thread_id` 持久化与进程重启恢复单测 |
| W4 | 01/11–01/17 | 20h | `09-WEB`（前置）：打通 SSE/AG-UI 事件流（含 `seq` 游标），浏览器实时展示 Run / Step / ToolCall |
| W5 | 01/18–01/24 | 22h | `06-APPROVAL`（上）：接入高风险写工具（`sign_file`、`encrypt_file`/`rotate_key`），跑通 `interrupt()` → 前端审批卡片 → `Command(resume=...)` |
| W6 | 01/25–01/31 | 20h | `06-APPROVAL`（下）：落地 `action_hash` 绑定与 `RECONCILE` 对账，模拟执行中崩溃验证不重跑 |
| W7 | 02/01–02/07 | 16h | `07-MCP`：无状态 HTTP MCP 入口（`MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name`）+ MRTR `input_required` 映射审批 |
| W8 | 02/08–02/14 | 15h | `08-KNOWLEDGE`（最小切片）：`pgvector` 跑通 `search_knowledge` + 引用溯源 |
| W9 | 02/15–02/21 | 18h | `10-DELIVERY`（Eval & Trace）：接入 OTel `gen_ai.*` + Langfuse；25–30 条 Golden 集跑出 `pass^k`/Faithfulness/TTFT 基线 |
| W10 | 02/22–03/01 | 18h | 封版与面试弹药：修复 Eval Top 3 缺陷，录制 2min Demo 视频，更新代码库 README 实测指标看板 |

### Track A 工具裁剪策略（13 → 7）

- **Track A 必做（7 个，覆盖 L0–L4 全链路）**：
  - 只读（L0/L1）：`digest_file`、`inspect_certificate`、`verify_signature`、`search_knowledge`
  - 高风险写（L2–L4）：`sign_file`、`encrypt_file`、`rotate_key`（本地 OpenSSL/GmSSL 或测试 KMS 均可，但审批与 `RECONCILE` 状态机必须真实）
- **移入 Track B（6 个）**：`verify_certificate`、`get_key_metadata`、`decrypt_file`、`create_csr`、`issue_test_certificate`、`query_database`。注册表保持结构兼容，统一标 `status: planned_v2`。

---

## 二、十六个能力目标（跨阶段索引）

目标编号是**能力索引**，不是执行顺序。同一个目标可能在多个阶段分段完成，最后一段补齐才算全表通过。

| 目标 | 能力 | 总工时 | 分配 | 全表完成 |
|---|---|---:|---|---|
| 目标1 | Python 工具工程 | 25h | 02 (20) + 06 (5，AEAD 练习) | 06 |
| 目标2 | 手写 Loop 与协议 | 45h | 04 (35) + 06 (10) | 04 主体，06 收尾 |
| 目标3 | API 与事件 | 30h | 05 (20) + 08 (5，SSE) + 10 (5) | 10 |
| 目标4 | PostgreSQL 与事务 | 30h | 05 (20) + 10 (10) | 10 |
| 目标5 | 基础 RAG 与版本化引用 | 35h | 08 (35) | 08 |
| 目标6 | 混合检索与消融 | 35h | 08 (35) | 08 |
| 目标7 | 执行器、审批与密码业务 | 30h | 03 (10) + 06 (15) + 10 (5) | 10 |
| 目标8 | MCP 互操作 | 20h | 07 (12) + 10 (8) | 10 |
| 目标9 | Graph、State 与恢复 | 30h | 06 (20) + 10 (10) | 10 |
| 目标10 | 可追溯 Memory | 20h | 08 (20) | 08 |
| 目标11 | 小模型与 Router | 15h | 10 (15) | 10 |
| 目标12 | Verifier 与事实绑定 | 15h | 06 (5) + 08 (10) | 08 |
| 目标13 | Eval 与 Scenario Runner | 20h | 10 (20) | 10 |
| 目标14 | 安全与实际边界 | 20h | 10 (20) | 10 |
| 目标15 | 前端 | 30h | 09 (15) + 10 (15) | 10 |
| 目标16 | 部署、监控与恢复 | 15h | 10 (15) | 10 |
| — | 综合验收 | 15h | 10 (15) | 10 |

校验：25+45+30+30+35+35+30+20+30+20+15+15+20+20+30+15+15 = **430**，加 01-ENV 的 20h，总计 **450h**（与上表十段合计严格一致）。

**每个目标真正"毕业"要等到它分配到的最后一段。** 例如目标7 在 03 段只做到"授权判定"，写操作与审批要到 06。

---

## 三、进入下一段的判断

一段做完的标准是**出口那一列能给出证据**，不是"代码写完了"。

| 检查 | 不通过怎么办 |
|---|---|
| 出口描述里的命令真跑过，输出符合预期 | 缩小到一个输入、一个工具、一个预期结果再试 |
| 有失败路径的证据（拒绝/超时/坏输入） | 只测成功路径不算完成 |
| 能用自己的话画出这一段的数据流 | 画不出来说明还没理解，回去重读 [FLOW.md](FLOW.md) 对应环节 |
| 自检问题答得上（不是背答案，是能指着代码说） | 记进该段的「本人记录」，允许留到下一段前补 |

**不要为了赶进度把失败路径留到以后。** 特别是 03（授权）和 06（审批），它们的失败路径就是安全边界本身。

---

## 四、可后置的内容（移入 Track B 或不做）

下列内容**不在 Track A（10 周 V1）要求内**，留到 Track B 或干脆不做（注：无状态 HTTP MCP 已按 `2026-07-28` 规范升入 Track A，不再后置）：

| 内容 | 原因 |
|---|---|
| 三职责 MCP Server（fs/db/domain 分开） | Track A 只做一个 Crypto Server 就够验证协议与鉴权边界 |
| Resource / Prompt 完整专项 | 同上 |
| 27B 模型、完整模型矩阵 | 显存不够，会 offload，延迟不可比 |
| PyTorch / GPU reranker 与深度 RAG 消融 | Track A 用 `pgvector` 混合检索基线，深度消融移入 Track B（90h） |
| 多 Agent 协作 | 不在本阶段范围，单 Agent + 确定性 StateGraph 工具编排可靠性更高 |
| 80 工具压力池 | 选修，用于 Track B Router 实验 |

---

## 五、工时怎么估

- **Track A（暑期实习 V1，18–22h/周）**：基础 **185h**，含余量约 **200h**，对应 **10 周**（`2026-12-21 → 2027-03-01`）。
- **Track B（完整 450h，20–25h/周）**：

| 节点 | 累计基础 | 含余量 | 约周数 |
|---|---:|---:|---:|
| Track A：W1–W2（Demo + 授权 + 协议） | 52h | 56–60h | 2–3 周 |
| Track A：W3–W6（持久化 + Web 前置 + 审批恢复） | 120h | 130–140h | 6 周 |
| Track A：W7–W10（HTTP MCP + 最小 RAG + Eval 封版） | 185h | 195–205h | 10 周 |
| Track B：完成全部 10 段（含深度 RAG / 压测 / 红队） | 450h | 520–565h | 21–29 周 |

前两周用实际耗时校正估算。**估算是参考，不按日期自动宣布通过。**

每周记录四件事：

```text
当前段 + 出口的那一条
一个真实产出（命令/文件/测试）
一个失败或边界（这块最容易漏）
下一步先做哪个
```

延期时优先**缩小切片**（先做一个输入输出），不要删必修项，也不要放宽验收标准。
