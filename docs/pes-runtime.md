# PES 持久化运行时引擎（PES Runtime on `pi-durable`）

> 本文档详细阐述如何将 **PES（Planning–Execute–Summarize）** 范式精确映射到 `@earendil-works/pi-durable` 的核心原语上，给出强类型 Schema、状态机、自适应路由、盘中纠偏（Steer）与熔断机制。

---

## 1. 与 `pi-durable` 原语的精确映射

`@earendil-works/pi-durable` 提供了 `Harness`、`Conversation`、`Submission`、`defineTask`、`defineDoc` 以及 `SqliteStorage`。`qbot-mini` 不另起炉灶重写持久化引擎，而是把 PES 完整构建在它的原语之上：

| `qbot-mini` PES 概念 | 映射的 `pi-durable` 原语 | 持久化与恢复语义 |
|---|---|---|
| **主会话（User Thread）** | Root `Conversation` | 保存用户消息、最终回答、分支与轻量状态摘要；绝不塞入子任务原始工具噪音 |
| **用户发送 / 盘中纠偏** | `Submission`（带唯一 `request_id`） | 入库去重；若当前有活跃 Run，则进入安全纠偏队列 |
| **结构化计划状态** | `defineDoc("pes.plan")` | 版本化 DAG 计划文档，通过 `c.pi.snapshot` / `c.pi.commit` 原子提交修订 |
| **预算与熔断计数器** | `defineDoc("pes.budget")` | 持久化记录 `replan_round`、累计 Token、估算费用与剩余超时 |
| **PES 主编排器** | `defineTask("pes.orchestrator")` | 顶层持久状态机，每个阶段转移写一次检查点，重启从当前阶段无缝恢复 |
| **隔离执行子单元** | `defineTask("pes.step_worker")` + 子 `Conversation` | 每个就绪 DAG 节点派生独立子对话，跑完仅向父任务回传精炼 `StepEvidence` |
| **总结与溯因反思** | `defineTask("pes.summarizer")` | 汇总所有节点证据与局部失败信息，生成最终答复并异步写入进化经验 `lessons` |
| **崩溃安全压缩** | `defineTask("pes.compactor")` | 上下文到达 Pre-Rot 阈值时异步执行分块摘要，崩溃不丢失已压缩片段 |

---

## 2. 核心数据结构（TypeScript / Zod Schema）

所有进入编排层的计划与回执必须通过强类型校验，拒绝自由文本清单：

```ts
import { z } from "zod";

export const ReplayPolicySchema = z.enum(["safe", "never"]);
export const TaintLevelSchema = z.enum(["trusted", "untrusted"]);

export const PlanNodeSchema = z.object({
  id: z.string().regex(/^[a-z0-9_-]{2,32}$/),
  title: z.string().min(2).max(120),
  goal: z.string().min(4).max(1000),
  dependsOn: z.array(z.string()).default([]),

  /** 执行模式: deterministic 直接调单个工具(无LLM开销); worker 启动隔离微循环 */
  mode: z.enum(["deterministic", "worker"]),
  toolHint: z.string().optional(),
  allowedTools: z.array(z.string()).min(1),
  maxLocalTurns: z.number().int().min(1).max(12).default(5),
  timeoutMs: z.number().int().min(1000).max(600_000).default(90_000),

  /** CFI 契约: 标记节点产出的结果是否污染控制流 */
  producesUntrustedData: z.boolean().default(false),
  expectedOutputContract: z.string().max(400),

  status: z.enum([
    "pending",
    "awaiting_approval",
    "running",
    "succeeded",
    "failed",
    "unknown",      // replay=never 在崩溃或租约过期后的诚实未知态
    "cancelled",
  ]),
});

export const PlanDagSchema = z.object({
  runId: z.string(),
  version: z.number().int().positive(),
  objective: z.string(),
  nodes: z.array(PlanNodeSchema).min(1).max(32),
  createdBy: z.enum(["planner", "replanner"]),
  createdAtMs: z.number().int(),
});

export const StepEvidenceSchema = z.object({
  nodeId: z.string(),
  status: z.enum(["succeeded", "failed", "unknown", "cancelled"]),
  taint: TaintLevelSchema,
  /** 严格限制回传主上下文的摘要上限 (~1.5k tokens 以内) */
  summary: z.string().max(6000),
  /** 大体积原始输出已 Offload 到 Artifacts，这里只放引用指针 */
  artifactRefs: z.array(
    z.object({
      artifactId: z.string(),
      kind: z.string(),
      byteLength: z.number().int(),
      preview: z.string().max(300),
    })
  ).default([]),
  errorCode: z.string().optional(),
  usage: z.object({
    inputTokens: z.number().int(),
    outputTokens: z.number().int(),
    cachedTokens: z.number().int(),
    latencyMs: z.number().int(),
  }),
});

export const ReplanDecisionSchema = z.discriminatedUnion("action", [
  z.object({ action: z.literal("CONTINUE") }),
  z.object({
    action: z.literal("REVISE"),
    reason: z.string(),
    updatedNodes: z.array(PlanNodeSchema),
  }),
  z.object({
    action: z.literal("INSERT"),
    reason: z.string(),
    insertedNodes: z.array(PlanNodeSchema),
  }),
  z.object({
    action: z.literal("ESCALATE_HITL"),
    reason: z.string(),
    question: z.string(),
  }),
  z.object({
    action: z.literal("ABORT"),
    reason: z.string(),
  }),
]);
```

---

## 3. PES 状态机与调度流转

```mermaid
stateDiagram-v2
    [*] --> TRIAGE: 收到用户 Submission
    TRIAGE --> FAST_PATH: 单步闲聊 / 无工具 / 确定性直答
    FAST_PATH --> FINALIZE: 单次 pi.generation 完成

    TRIAGE --> PLAN: 多步 / 跨源 / 含副作用任务
    PLAN --> DISPATCH: 校验 DAG 无环且符合能力边界

    state DISPATCH {
        [*] --> SelectReady: 选出所有 dependsOn 已完成的 pending 节点
        SelectReady --> GateCheck: 校验 Policy 与 CFI 污点
        GateCheck --> AwaitApproval: 命中 ask 或不可信触发的新增副作用
        GateCheck --> RunParallel: 自动放行 (read / allow 前缀)
        AwaitApproval --> RunParallel: 用户批准
        AwaitApproval --> NodeCancelled: 用户拒绝或超时
    }

    DISPATCH --> WAIT_BATCH: 挂起等待当前并发批次结算 (零线程占用)
    WAIT_BATCH --> ROUTE_REPLAN: 批次全部结束或发生盘中 Steer

    ROUTE_REPLAN --> DISPATCH: CONTINUE (仍有待执行节点)
    ROUTE_REPLAN --> PLAN: REVISE / INSERT (局部修补未执行部分)
    ROUTE_REPLAN --> SUMMARIZE: 所有节点完成 / 达熔断上限 / ABORT

    SUMMARIZE --> FINALIZE: 生成结构化回答与交付物
    FINALIZE --> [*]: 异步触发记忆提取与 lessons 归因
```

### 拓扑校验与并发规则
- **无环校验（DAG Validation）**：任何 Planner / Replanner 产出的 `PlanDag` 在落盘前必须通过拓扑排序检测环路与悬空 `dependsOn`，若校验失败直接触发局部结构修正（最多 1 次）。
- **数据占位符解析（借鉴 ReWOO）**：下游节点可通过 `{{nodes.<id>.summary}}` 或 `{{artifacts.<artifact_id>}}` 引用上游输出，编排器在派发前自动注入精炼依赖，避免把整个对话历史塞给 Worker。
- **确定性节点短路**：当节点 `mode === "deterministic"` 且参数完整时，直接调度工具执行而无需启动 LLM 推理循环，进一步削减 Token 与延迟。

---

## 4. 自适应路由：Fast-Path 与 Bounded Micro-ReAct

1. **为什么需要 Intent Triage（Fast-Path）？**
   纯 PES 对“帮我解释一下这段报错”或“把这句话翻译成英文”做一遍 Planner + Summarizer 是纯粹的延迟与成本浪费。Triage 层通过轻量规则 + 低延迟分类决定是否绕过 PES 直接走单步 `pi.generation`。
2. **为什么每个 Worker 内部保留 Bounded Micro-ReAct？**
   完全静态的计划在探索代码库或翻页检索时过于脆弱（例如第一步 `grep` 没命中需要换个关键词再找一次）。`pes.step_worker` 允许在独立子对话中运行最多 `maxLocalTurns`（默认 3–5 步）的局部 Micro-ReAct：
   - 局部纠错完全在 Worker 的隔离上下文中消化；
   - 超过 `maxLocalTurns` 仍未达成 `expectedOutputContract` 时，Worker 必须诚实失败并汇报已查明的事实，由主控 `ROUTE_REPLAN` 决定是换路径还是止损。

---

## 5. 盘中纠偏（Mid-Run Steering）语义

个人日常使用中，用户经常在 Agent 执行到一半时突然补充：“先别改那个文件，顺便把测试日志也看下”。`qbot-mini` 借鉴 `pi-durable` 的 steering 与生产实践，定义清晰的盘中插入契约：

1. **持久入队**：新输入作为 `Submission` 写入 SQLite 并绑定当前 `runId`，标记 `pending_steer`。
2. **安全边界拦截**：
   - 所有**尚未开始**的 `pending` DAG 节点立即暂停派发；
   - 正在运行中的 `replay: "safe"` 只读子任务允许快速取消或等待当前步收尾；
   - 已经发出且不可中断的 `replay: "never"` 工具调用**必须等待其结果结算**（或进入 `unknown`），绝不中途丢弃审计记录。
3. **重规划汇合**：待当前活跃边界结算完毕后，`pes.orchestrator` 将用户插入消息附带在上下文末尾，强制进入 `ROUTE_REPLAN` 生成 `PlanDag (v+1)`，并将该 `Submission` 在同一事务中标记为 `delivered`，确保崩溃重启后既不丢失也不重复送达。

---

## 6. 溯因总结（Abductive Summarize）与硬熔断

### 溯因总结（借鉴 LoongFlow）
`pes.summarizer` 不仅面向用户做结果排版，还必须产出结构化的内部反思摘要：
- **成功归因**：哪类规划拆解或工具组合一次性命中？
- **失败归因**：哪一步因为什么前提假设错误导致 Replan？（例如“某 CLI 工具在未传入 `--json` 时输出不可解析”）
- 这部分摘要经过脱敏后写入 `memory_items`（`scope = "lessons"`），供未来同类任务在 `PLAN` 阶段召回，形成越用越顺手的个人进化闭环。

### 硬熔断保护（Circuit Breakers）
为防止 Agent 在异常环境下陷入“规划 → 失败 → 重规划”死循环：
- `maxReplanRounds`：默认 `3` 轮（包含局部 `REVISE` 与 `INSERT`）。
- `maxTotalNodes`：单次 Run 累计节点数上限默认 `24`。
- `maxRunWallTimeMs`：单次 Run 默认墙钟上限 `15 分钟`（等待人类审批的挂起时间不计入活跃执行时间）。
- `maxRunCostUsd / maxRunTokens`：用户可配的单次任务预算上限。
- 触发任意熔断阈值时，强制转入 `SUMMARIZE`，基于已收集的 `StepEvidence` 向用户交付**诚实的部分成果、未完成原因及明确卡点**，绝不静默失败或无限空转。
