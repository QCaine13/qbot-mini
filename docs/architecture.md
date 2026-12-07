# 总览架构（Architecture）

> 本文档定义 `qbot-mini` 的系统定位、核心边界、四层架构、端到端请求生命周期、代码包划分与模型分层策略。

---

## 1. 设计目标与非目标（Goals & Non-Goals）

### 设计目标
1. **单机优先、零外部运维**：单个 Daemon 进程 + 单个 SQLite WAL 文件 + 本地内容寻址 `artifacts/` 目录即可运行于 macOS、Linux 笔记本或轻量 VPS，无需 PostgreSQL 集群、Redis 或 Temporal 服务。
2. **持久性与崩溃可恢复**：任何对话回合、规划节点、工具调用与上下文压缩都在状态边界先落盘；进程被杀、笔记本休眠或网络中断后重启，精准从最后一个检查点续跑。
3. **高信噪比的长程编排**：通过 **Macro-PES（DAG 并行规划–执行–总结）+ Bounded Micro-ReAct** 避免单循环 ReAct 的上下文腐烂（Context Rot）与串行高延迟。
4. **默认安全的控制流**：架构级隔离可信指令与不可信外部数据（CFI），副作用工具显式标记 `replay: "never"` 与人类审批门控（HITL），密钥永不落盘。
5. **多端接入与无缝续接**：通过带单调事件游标（`seq`）的本地 HTTP + WebSocket/SSE 接口，CLI、Web UI、移动端与定时任务共享同一份对话与执行状态。

### 非目标（Non-Goals）
- 不在核心进程中内置重型企业多租户权限系统或分布式数据库分片（可通过替换 `pi-durable` 的 `Storage` 适配器向云端扩展，但默认以个人本地部署为一等公民）。
- 不以“完全免人工确认的全自动黑盒”作为卖点；所有不可逆副作用必须受策略与审批约束。
- 不将模型提供商的服务端 Session（如某些 Responses API 会话）当作身份或长期记忆载体；身份、记忆与上下文完全由 `qbot-mini` 自主掌控。

---

## 2. 四层系统架构

```mermaid
flowchart TB
    subgraph Clients["1. 客户端层 (Clients & Triggers)"]
        CLI["CLI / TUI"]
        WebUI["Local Web UI (DAG / Approvals / Artifacts)"]
        Mobile["Mobile / Remote Client"]
        Triggers["Cron / Webhook / File Watcher"]
    end

    subgraph Control["2. 控制面 (qbot-mini Daemon)"]
        Gateway["API Gateway (HTTP REST + WS/SSE, request_id 去重, seq 游标)"]
        Harness["@earendil-works/pi-durable Harness (Conversation / Task / Doc)"]
        Triage["Intent Triage (Fast-Path vs. PES)"]
        PES["PES Orchestrator (Planner / Dispatcher / Summarizer / Replan Router)"]
        Policy["Policy & Approval Gate (CFI + replay=safe|never + Prefix Rules)"]
        CtxMem["Context & Memory Manager (KV-Cache Layout / Offload / Compaction / FTS5)"]
    end

    subgraph Exec["3. 执行面 (Execution Plane)"]
        Direct["Deterministic Runners (零 LLM 确定性脚本/工具)"]
        Workers["pes.step_worker (隔离并发子对话, Bounded Micro-ReAct)"]
        MCP["MCP Servers (stdio / HTTP)"]
        Sandbox["Optional Execution Nodes (Local Seatbelt/Landlock / Docker / E2B)"]
    end

    subgraph Persist["4. 持久化面 (Persistence Plane)"]
        DB[("SQLite WAL (单一事实源)")]
        ArtStore[("Content-Addressed Artifacts (artifacts/<sha256>)")]
        Keychain[("OS Keychain / Env Secrets (零落盘)")]
    end

    CLI & WebUI & Mobile & Triggers --> Gateway
    Gateway --> Harness
    Harness --> Triage
    Triage -->|Fast-Path| Harness
    Triage -->|Full PES| PES
    PES --> Policy
    PES --> CtxMem
    PES -->|并行分派| Direct & Workers
    Workers --> Policy
    Policy --> MCP & Sandbox
    Harness & PES & Policy & CtxMem --> DB
    CtxMem & Exec --> ArtStore
    Policy -.->|运行时注入, 不落盘| Keychain
```

### 各层职责边界
1. **客户端层**：无状态展示与交互壳，负责渲染流式文字、实时 DAG 进度树、交互式审批卡（`Allow Once / Allow Prefix / Deny`）与长文档交付台。所有客户端均可随时断线重连。
2. **控制面（Daemon）**：系统唯一状态权威。`pi-durable` 负责持久化的对话、任务与文档原语；PES 编排器负责结构化任务拆解与跨轮状态流转；Policy Gate 在每一步工具派发前做静态与动态安全校验。
3. **执行面**：可水平解耦的执行单元。简单确定性步骤直接由工具跑完（省去一次 LLM 调用）；复杂探索子任务派生隔离的子对话 Worker；可选的本地沙箱或远端节点通过租约心跳模型接入。
4. **持久化面**：SQLite WAL 保存结构化元数据和状态机检查点；大体积工具产物与交付文件走内容寻址目录，避免数据库膨胀。

---

## 3. 端到端请求生命周期

```mermaid
sequenceDiagram
    actor User as 用户 / 触发器
    participant GW as API Gateway
    participant Triage as Intent Triage
    participant Orch as pes.orchestrator
    participant Policy as Policy & HITL Gate
    participant Worker as pes.step_worker (子对话)
    participant Sum as pes.summarizer
    participant Mem as Context & Memory

    User->>GW: 提交请求 (request_id, prompt)
    GW->>GW: 幂等去重 + 写入 durable submission
    GW->>Triage: 评估复杂度与风险

    alt 简单单步问答 (Fast-Path)
        Triage->>Mem: 组装 KV-Cache 稳定前缀 + 检索记忆
        Triage-->>User: 单次 pi.generation 流式输出 (无 Planner 开销)
    else 复杂多步 / 多工具 / 高风险任务 (Full PES)
        Triage->>Orch: 启动持久化任务 pes.orchestrator
        Orch->>Mem: 读取可信上下文与历史 lessons
        Orch->>Orch: Planner 生成强 Schema PlanDag (v1) 并落盘

        loop 按 DAG 拓扑逐批调度可执行节点
            Orch->>Policy: 校验节点所需能力与 CFI 污点标记
            alt 命中 ask 规则或 CFI 升级边
                Policy-->>User: 挂起并推送 HITL 审批卡 (零线程等待)
                User-->>Policy: 批准 / 拒绝 / 盘中 steer 纠偏
            end
            par 并发执行所有无依赖就绪节点
                Orch->>Worker: 派发节点 (隔离上下文 + max_local_turns)
                Worker->>Worker: Bounded Micro-ReAct + 大结果自动 Offload
                Worker-->>Orch: 返回精炼 StepEvidence (<= 2K tokens)
            end
            Orch->>Orch: 局部评估: CONTINUE / REVISE / INSERT / ABORT
        end

        Orch->>Sum: 汇总全部 StepEvidence + 原始目标
        Sum-->>User: 输出最终回答与结构化交付物
        Sum->>Mem: 异步提炼 abductive lessons 与用户记忆
    end
```

---

## 4. 建议的 Monorepo 包划分

```text
qbot-mini/
├── packages/
│   ├── core/          # @qbot-mini/core: pi-durable 封装、SqliteStorage、事件游标、Daemon 生命周期
│   ├── pes/           # @qbot-mini/pes: Triage、PlanDag Schema、Orchestrator、Worker、Summarizer、熔断器
│   ├── policy/        # @qbot-mini/policy: CFI 污点追踪、replay=safe|never 判定、前缀审批、密钥脱敏
│   ├── memory/        # @qbot-mini/memory: KV-Cache 提示组装、Artifact Offload、Pre-Rot 压缩、FTS5 & lessons
│   ├── tools/         # @qbot-mini/tools: 内置工具 (fs/shell/http/web/artifact/schedule) 与 MCP 桥接
│   ├── server/        # @qbot-mini/server: 本地 HTTP REST + WebSocket/SSE 网关、可选远端节点接入
│   └── cli/           # @qbot-mini/cli: 开发者与日常终端交互界面 (含 TUI 审批与 DAG 视图)
└── apps/
    └── web/           # 轻量本地 Web UI (对话、DAG 实时可视化、审批中心、制品展示台、记忆管理)
```

---

## 5. 模型分层策略（Model Tiering）

结合 *Plan-and-Act*、*ReWOO* 与工业界 PES 落地经验，不同角色对模型的智力密度、延迟和成本敏感度截然不同。`qbot-mini` 通过 `@earendil-works/pi-ai` 为不同 PES 角色独立配置模型档位：

| 角色 | 职责特征 | 推荐模型档位 | 关键约束 |
|---|---|---|---|
| **Intent Triage** | 判断走 Fast-Path 还是进入 PES | 极速轻量模型 / 规则前置 | 延迟 < 300ms，支持简单正则/工具意图直判 |
| **Planner / Replanner** | 全局拆解、依赖建图、失败重规划 | **强推理前沿模型**（如高阶推理档位） | 严格 JSON Schema / Structured Output，低频调用 |
| **Step Worker** | 单个隔离节点内的工具调用与信息提取 | **高性价比中/小模型** | 低成本、高并发、配合静态工具前缀吃满 KV-Cache |
| **Summarizer / Compactor** | 证据聚合、交付物生成、Pre-Rot 压缩、溯因总结 | 中高阶均衡模型 | 严格忠实于 `StepEvidence` 与引用指针，严禁无依据脑补 |

> **退化兼容**：当用户只配置了单个 API Key（例如仅配置一个通用模型）时，所有角色自动回落到该默认模型，保证零配置门槛即可启动；同时在高级设置中支持按角色独立覆写提供商、模型 ID 与思考强度（`effort`）。
