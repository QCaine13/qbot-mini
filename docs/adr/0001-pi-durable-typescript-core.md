# ADR 0001：采用 TypeScript + `pi-durable` + SQLite WAL 作为核心底座

- **状态**：已采纳（Accepted）
- **日期**：2026-12-07

## 背景

设计新一代轻量个人 Agent（`qbot-mini`）时，面临两条技术路线选择：
1. 从零用系统级语言（如 Rust + PostgreSQL）构建完整的分布式核心、状态机、连接池与调度引擎；
2. 基于开源 TypeScript 持久化代理运行时 **`@earendil-works/pi-durable`** 与单文件 **SQLite WAL** 构建极简内核，并通过标准 HTTP / WebSocket 协议向 CLI、Web UI 或原生桌面/移动壳暴露能力。

## 决策

采用 **TypeScript（pnpm Monorepo）+ `@earendil-works/pi-durable` + SQLite WAL** 作为 `qbot-mini` 的核心底座。

## 理由

1. **精准匹配个人 Agent 的部署形态**：个人全天候 Agent 最看重“下载即跑、单文件备份、零 PostgreSQL 集群运维”。SQLite WAL 配合 `synchronous=FULL` 与串行写纪律即可提供可靠 ACID 检查点。
2. **直接站在 `pi-durable` 的原语之上**：`pi-durable` 已经沉淀了 `Conversation`、`Submission`（幂等）、`defineTask`（检查点状态机）、`defineDoc`（结构化文档状态）与 `SqliteStorage`，能够把研发重心直接集中在 **PES 编排、上下文工程与安全门控** 上，而不是重复造轮子。
3. **Extension 生态与极高迭代速度**：TypeScript + Zod 可以对 `PlanDag`、`StepEvidence`、MCP 工具声明和前后端协议共享同一套 Schema，大幅缩短从设计到真实工作流落地的周期。
4. **不锁死未来扩展性**：`pi-durable` 自身抽象了 `Storage` 接口，且 `qbot-mini` 对外暴露标准 REST + `seq` 游标事件流；未来如有需要，可平滑切换到 Cloudflare Durable Objects、PostgreSQL，或接入任意语言的原生客户端。

## 代价与缓解

- **单进程 CPU/IO 边界**：Node.js/TypeScript 不适合承担重度原生桌面 GUI 自动化或大规模多租户并发；通过把重型工具执行下沉到子进程、OS 沙箱或可选远端节点（M4）来缓解。
- **单文件写入吞吐**：所有写事务必须保持短小精悍（大体积产物外置到 `artifacts/` 文件目录，不进 SQLite 主事务）。
