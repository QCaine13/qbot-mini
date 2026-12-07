# ADR 0002：采用 Macro-PES + Bounded Micro-ReAct + Triage Fast-Path 混合编排

- **状态**：已采纳（Accepted）
- **日期**：2026-12-07

## 背景

在编排范式的选择上，目前业界主要存在三种路线：
1. **纯 ReAct 循环**：每一步都“思考 → 调工具 → 看全部输出 → 再思考”；
2. **纯静态 Plan-Then-Execute（如早期 ReWOO）**：一次性生成全量步骤并盲目跑完；
3. **混合分层架构**。

## 决策

采用 **Intent Triage Fast-Path + 顶层 Macro-PES（DAG）+ 节点内 Bounded Micro-ReAct** 的三层混合编排架构。

## 理由

1. **为什么不用纯 ReAct？**
   长任务中大量原始日志与搜索页面不断滚入主上下文，导致严重的 Context Rot、极高 Token 费用与串行延迟，且不可信外部数据直接混入主控制流，存在严重安全隐患。
2. **为什么不用纯静态 Plan？**
   真实世界探索充满局部不确定性（例如 `grep` 一次没找到关键字、某 API 字段名略有差异）。如果每个小偏差都要唤醒昂贵的前沿模型做全局 Replan，反而比 ReAct 更慢更贵。
3. **为什么需要 Fast-Path？**
   对于单步问答、翻译、代码片段解释等简单请求，强行经过 Planner + Summarizer 会凭空增加两次 LLM 往返延迟。Intent Triage 将其直连到单次 `pi.generation`。
4. **混合架构的优势**：
   - **宏观 PES**：提供全局视野、无依赖节点并发加速（类似 LLMCompiler）、模型分层（强模型规划、轻量模型执行）以及静态前缀 KV-Cache 稳定；
   - **微观 Bounded Micro-ReAct**：每个 `pes.step_worker` 在隔离的子对话内拥有 `maxLocalTurns`（3–5 步）的局部纠错自由，既能消化环境噪音，又保证只向主控交回 `<= 2K tokens` 的高信噪比 `StepEvidence`。

## 代价与缓解

- 编排器状态机比单层 while 循环更复杂；通过强类型 Zod Schema（`PlanDag` / `ReplanDecision`）、拓扑无环校验与硬熔断计数（`maxReplanRounds`）确保状态边界清晰可测。
