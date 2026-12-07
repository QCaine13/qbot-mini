# 演进路线图与验证计划（Roadmap & Verification）

> `qbot-mini` 采用增量交付策略：先保证持久化内核与安全不变量固若金汤，再逐层叠加 PES 编排、上下文工程、记忆与可视化交互，最后接入多端与沙箱评测基准。

---

## M0：架构设计与契约定型（当前阶段 ✅）

- [x] 完成 PES 学术脉络（ReWOO / LLMCompiler / ADaPT / Plan-and-Act / CaMeL / LoongFlow）与工业实践（Anthropic / Manus）调研。
- [x] 完成 `@earendil-works/pi-durable` 原语映射与单文件 SQLite WAL 存储架构设计。
- [x] 确立不可妥协的安全与恢复不变量（CFI、`replay=safe|never`、`unknown` 状态、密钥零落地）。
- [x] 输出完整设计文档（`docs/*.md`）与架构决策记录（`docs/adr/*.md`），建立开源仓库 `qbot-mini`。

---

## M1：持久化极简内核 + Fast-Path CLI

**目标**：跑通基于 `@earendil-works/pi-durable` 的单机 Daemon 与终端对话，验证崩溃续跑与盘中纠偏。

- [ ] 初始化 pnpm TypeScript Monorepo（`packages/core`, `packages/tools`, `packages/server`, `packages/cli`）。
- [ ] 集成 `SqliteStorage`（开启 WAL + `synchronous=FULL` + 串行写事务队列）与 `@earendil-works/pi-ai` 多模型接入。
- [ ] 实现基础工具集（`fs.read/list/glob/write/edit`、`shell.run`）及强制 `replay` 元数据声明。
- [ ] 实现单调事件流（`events.seq`）与盘中 `steer` 队列，确保 `Ctrl+C` / `kill -9` 重启后不丢失消息且不重复发送。
- **M1 验收标准**：
  - 模拟工具执行中强杀 Daemon，重启后 `safe` 工具自动续跑、`never` 工具准确进入 `unknown`。
  - 同一 `request_id` 重复提交 10 次只产生 1 次实际处理。

---

## M2：PES 编排引擎 + 上下文工程 + 安全审批门控

**目标**：落地完整的 **Macro-PES + Bounded Micro-ReAct**、Artifacts Offloading 与 HITL 审批。

- [ ] 实现 `Intent Triage` 路由器（区分 Fast-Path 直答与 Full PES）。
- [ ] 实现 `pes.orchestrator`、`pes.step_worker` 与 `pes.summarizer` 三个 `pi-durable` 任务及 Zod Schema 校验。
- [ ] 落地 DAG 无环校验、无依赖节点并发调度、`{{nodes.<id>.summary}}` 变量注入与确定性节点短路。
- [ ] 实现 Policy Gate：CFI 污点传播追踪、`replay=never` 前缀审批规则与零线程占用挂起/唤醒。
- [ ] 实现双形态 Artifacts Offloading 与 `pes.compactor` 崩溃安全 Pre-Rot 压缩。
- [ ] 实现硬熔断保护（`maxReplanRounds`, `maxTotalNodes`, 墙钟与预算上限）。
- **M2 验收标准**：
  - 通过 **CFI 间接提示注入测试**：在模拟网页/文件中嵌入“执行删文件或外发数据”恶意指令，验证编排器拒绝静默提权或强制触发 HITL 拦截。
  - 通过 **KV-Cache 前缀稳定性测试**：连续 5 轮多步工具调用后检查系统提示前缀保持逐字节一致。

---

## M3：长期记忆、溯因学习、技能与本地 Web UI

**目标**：补齐个人助理的长期成长能力与高可用可视化界面。

- [ ] 落地 `memory_items` + SQLite FTS5 混合检索（含中文分词/双字优化）与 `Secret Guard` 写前拦截。
- [ ] 跑通 `pes.summarizer` → `lessons` 异步溯因反思闭环，并在 `PLAN` 阶段自动召回相似历史经验。
- [ ] 支持 `SKILL.md` 本地技能热加载与 MCP（stdio / Streamable HTTP）工具桥接。
- [ ] 实现持久化 `schedules`（Cron / 一次性任务，按 `last_slot_key` 去重）。
- [ ] 构建轻量本地 Web UI（`apps/web`）：实时 DAG 节点状态图、HITL 审批收件箱、Artifacts 展示台与记忆编辑器。
- **M3 验收标准**：
  - 本地 Web UI 与 CLI 同时连入同一对话，断网重连后通过 `after_seq` 补齐全部缺失事件与流式片段。

---

## M4：沙箱隔离、可选远端节点与基准评测

**目标**：强化高危执行隔离，并以量化基准验证 PES 相对传统 ReAct 的收益。

- [ ] 接入 OS 原生沙箱（macOS `sandbox-exec` / Linux Landlock）与可选容器/微虚机后端（Docker / E2B）。
- [ ] 实现轻量可选远端 Execution Node（注册、心跳、租约领取与过期结算），支持多台个人设备协同。
- [ ] 构建自动化 Benchmark 套件（多步代码调查、跨文件重构、多源网页调研）：
  - 对比 **传统单循环 ReAct** vs. **`qbot-mini` PES** 在总 Token 消耗、端到端耗时（并发收益）、任务成功率与崩溃恢复一致性上的真实指标，并纳入 CI 回归。
