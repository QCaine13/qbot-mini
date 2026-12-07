# qbot-mini

**新一代轻量、持久化、可演进的个人 AI Agent（基于 `pi-durable` 与 PES 架构）**

`qbot-mini` 是一个面向个人全天候使用、支持断点续跑与多端协同的开源 Agent 架构设计及参考实现规划。它融合了三条主线：

1. **`@earendil-works/pi-durable` 持久化运行时**：以单文件 SQLite（WAL 模式）为唯一事实源，将对话、步骤快照、子任务与结构化文档持久化，关掉客户端或进程崩溃后无缝续跑。
2. **PES（Planning–Execute–Summarize）解耦编排范式**：吸收 *ReWOO*、*LLMCompiler*、*Plan-and-Act*、*LoongFlow* 与 *Context Engineering* 等最新研究与工业实践，将「全局 DAG 规划」「隔离并行执行」「溯因总结与自适应重规划」彻底分层。
3. **生产级安全护城河**：从真实常驻多端 Agent 生产实践中提炼出控制流完整性（CFI）、`replay=safe|never` 副作用至多一次语义、前缀级人类审批（HITL）与密钥零落地原则。

---

## 为什么做 qbot-mini？

现有的个人 Agent 往往落在两个极端：

| 维度 | 传统 CLI ReAct Agent | 重型分布式服务平台 | `qbot-mini` |
|---|---|---|---|
| **持久性与崩溃恢复** | 进程退出即丢状态，长任务中断需重来 | 需要外部数据库集群与多服务运维 | **单文件 SQLite WAL + `pi-durable` 检查点**，零外部依赖崩溃续跑 |
| **编排与上下文效率** | 单循环逐步交替，长任务严重 Context Rot 与 Token 浪费 | 通常为固定 Workflow 或高复杂自研状态机 | **Macro-PES + Bounded Micro-ReAct + Fast-Path**，无依赖子任务并发 + 产物外置 |
| **提示缓存（KV-Cache）** | 频繁重写 todo 或动态改工具导致缓存失效 | 需专门工程优化 | **KV-Cache 优先布局**，静态前缀 + 置顶记忆后置 + 增量摘要 |
| **安全与控制流完整** | 外部网页/邮件内容直接混入控制流，易遭间接注入 | 完善但配置复杂 | **Plan-Then-Execute CFI** + `replay=never` (`unknown`) + 前缀级 HITL |
| **多端协同与打断** | 绑定单一 TTY 终端 | 支持多端但部署门槛高 | **单机 Daemon + 游标同步协议**，支持多端续聊与盘中 `steer` 纠偏 |

---

## 架构总览

```mermaid
flowchart TB
    subgraph Clients["客户端层 (CLI / TUI / Web UI / Mobile / Webhook)"]
        CLI["CLI / TUI"]
        Web["Local Web UI"]
        Hooks["Cron / Webhook 触发器"]
    end

    subgraph Control["控制面: qbot-mini Daemon (pi-durable + PES)"]
        API["本地 HTTP + WS/SSE (seq 游标重放)"]
        Triage["Intent Triage (Fast-Path vs. Full PES)"]
        Orch["pes.orchestrator (defineTask 状态机)"]
        Policy["Policy & HITL Gate (CFI + replay=never)"]
        CtxMem["Context & Memory Manager (Offload / Compaction / FTS5)"]
    end

    subgraph Exec["执行面: 隔离并发执行"]
        Workers["pes.step_worker (子对话隔离 / Bounded Micro-ReAct)"]
        Tools["本地工具 / MCP / 可选沙箱节点 (Seatbelt / Landlock / Docker)"]
    end

    subgraph Persist["持久化面: 零外部依赖"]
        SQLite[("SQLite WAL (conversations / tasks / docs / approvals / memory)")]
        Artifacts[("Artifacts Store (内容寻址大文件与交付物)")]
    end

    CLI & Web & Hooks --> API
    API --> Triage
    Triage -->|复杂任务| Orch
    Triage -->|简单问答| API
    Orch --> Policy
    Orch --> CtxMem
    Orch -->|DAG 并行派工| Workers
    Workers --> Policy
    Policy --> Tools
    Orch & CtxMem & Policy --> SQLite
    Tools & CtxMem --> Artifacts
```

---

## 核心设计亮点

- **Triage Fast-Path + Macro-PES + Micro-ReAct**：简单问答免除规划开销直接直连回答；复杂任务生成强 Schema 的 `PlanDag`，无依赖子任务并发执行；单个子任务内允许有界探索（Micro-ReAct），绝不把数万 Token 的原始报错倒回主上下文。
- **基于 `pi-durable` 原语的状态机**：用 `defineDoc("pes.plan")` 与 `defineDoc("pes.budget")` 管理版本化计划与熔断预算；用 `defineTask` 驱动每一步 Checkpoint；用子对话实现上下文隔离，用 `steer` 实现盘中纠偏。
- **Abductive Summarize（溯因总结）与进化记忆**：借鉴 *LoongFlow* 的 PES 反思机制，Summarize 阶段不仅输出人类可读结果，还提炼结构化的 `lessons`（失败根因与有效策略）写回长期记忆。
- **控制流完整性与副作用保护**：遵循 *CaMeL / Plan-Then-Execute* 原则隔离不可信外部数据；`replay: "never"` 工具在崩溃或租约到期时进入 `unknown` 状态，宁可坦诚询问人类也不盲目重复扣费或删改数据。

---

## 设计文档导航

| 文档 | 内容摘要 |
|---|---|
| [总览架构](docs/architecture.md) | 设计目标、四层架构、端到端请求生命周期、Monorepo 包划分与模型分层（Model Tiering） |
| [PES 持久化引擎](docs/pes-runtime.md) | `pi-durable` 原语映射、`PlanDag` / `StepEvidence` Zod Schema、状态机、Fast-Path、盘中 `steer` 与熔断 |
| [安全、CFI 与审批](docs/safety-and-approvals.md) | 不可信通道隔离、工具 `replay=safe\|never` 恢复矩阵、前缀级 HITL 审批、密钥与工作区沙箱 |
| [上下文与长期记忆](docs/context-and-memory.md) | KV-Cache 静态前缀、双形态 Offloading、Pre-Rot 持久化压缩、SQLite FTS5 与溯因 `lessons` |
| [存储与通信协议](docs/storage-and-protocol.md) | SQLite WAL 表结构、多端 `seq` 游标同步、可选远端节点契约与 PES 可观测指标 |
| [演进路线图](docs/roadmap.md) | M0–M4 分阶段实施计划与端到端验证方案 |

### 架构决策记录（ADR）

- [ADR 0001：采用 TypeScript + `pi-durable` + SQLite WAL 作为核心底座](docs/adr/0001-pi-durable-typescript-core.md)
- [ADR 0002：采用 Macro-PES + Bounded Micro-ReAct + Triage Fast-Path 混合编排](docs/adr/0002-macro-pes-micro-react.md)
- [ADR 0003：从第一天强制执行 CFI 与 `replay=never` (`unknown`) 语义](docs/adr/0003-control-flow-integrity-and-replay.md)

---

## 里程碑状态

- **M0（当前）**：完成详细架构设计、核心协议与 Schema 规范、ADR 决策与开源仓库初始化。
- **M1**：搭建 pnpm TypeScript Monorepo，集成 `@earendil-works/pi-durable` + SQLite WAL，打通 Fast-Path CLI 与崩溃续跑。
- **M2**：实现完整 PES DAG 编排器、`pes.step_worker` 隔离执行、Artifacts Offloading 与 HITL 审批门控。
- **M3**：落地 FTS5 长期记忆、溯因 `lessons`、Cron 日程、Skills / MCP 扩展与本地 Web UI（可视化 DAG 与审批卡）。
- **M4**：可选远端沙箱节点（Docker / Firecracker / Seatbelt）与 PES vs. ReAct 自动化基准评测集。

---

## 参考资料与学术基础

- **ReWOO** (`arXiv:2305.18323`): *Decoupling Reasoning from Observations for Efficient Augmented Language Models*
- **LLMCompiler** (`arXiv:2312.04511`): *An LLM Compiler for Parallel Function Calling*
- **ADaPT** (`arXiv:2311.05772`): *As-Needed Decomposition and Planning with Language Models*
- **Plan-and-Act** (`arXiv:2503.09572`, ICML 2025): *Improving Planning of Agents for Long-Horizon Tasks*
- **CaMeL** (`arXiv:2503.18813`): *Defeating Prompt Injections by Design*
- **LoongFlow** (`arXiv:2512.24077`): *Directed Evolutionary Search via a Cognitive Plan-Execute-Summarize Paradigm*
- **Engineering References**: Anthropic *Building Effective Agents*, Manus *Context Engineering for AI Agents*, and [`earendil-works/pi`](https://github.com/earendil-works/pi) (`@earendil-works/pi-durable`)

---

## License

[MIT](LICENSE) © 2026 Xiaoqian Zhang
