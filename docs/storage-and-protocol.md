# 存储设计、同步协议与可观测性（Storage & Protocol）

> 本文档定义 `qbot-mini` 基于 SQLite WAL 的单文件存储Schema、跨客户端增量事件游标协议、可选远端节点接入规范，以及面向 PES 编排的质量评测指标体系。

---

## 1. SQLite WAL 持久化底座

遵循 `pi-durable` 的存储抽象，`qbot-mini` 默认采用单文件 **SQLite（WAL 模式）** 作为零运维单一事实源，并通过 `Storage` 接口保留向云端数据库迁移的可插拔性。

### 强制数据库 Pragmas
```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = FULL;       -- 保证电源/进程崩溃后检查点不损坏
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 5000;
PRAGMA temp_store = MEMORY;
```

### 写入串行纪律
所有核心状态跃迁（`Submission` 去重入库、Task 检查点提交、审批决定与规则更新、事件 `seq` 递增）都在短小、串行的写事务中完成，读取通过 WAL 并发进行，彻底消除竞态条件与游标倒退。

---

## 2. 核心表结构设计（DDL 草案）

在 `@earendil-works/pi-durable` 核心表（`conversations`, `entries`, `submissions`, `tasks`, `docs`）之上，`qbot-mini` 扩展以下领域表：

```sql
-- 1. 全局单调事件流（供 CLI / Web / Mobile 增量同步与断线重连）
CREATE TABLE IF NOT EXISTS events (
    seq             INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id TEXT NOT NULL,
    run_id          TEXT,
    kind            TEXT NOT NULL, -- 'token_delta' | 'plan_updated' | 'node_state' | 'approval_req' | 'steer_delivered' | 'final_answer'
    payload_json    TEXT NOT NULL,
    created_at_ms   INTEGER NOT NULL
);
CREATE INDEX IF NOT EXISTS idx_events_conv_seq ON events(conversation_id, seq);

-- 2. 工具调用审计与副作用去重账本
CREATE TABLE IF NOT EXISTS tool_calls (
    id               TEXT PRIMARY KEY,
    idempotency_key  TEXT NOT NULL UNIQUE,
    run_id           TEXT NOT NULL,
    plan_version     INTEGER NOT NULL,
    node_id          TEXT NOT NULL,
    tool_name        TEXT NOT NULL,
    replay_policy    TEXT NOT NULL CHECK (replay_policy IN ('safe', 'never')),
    taint_in         TEXT NOT NULL CHECK (taint_in IN ('trusted', 'untrusted')),
    taint_out        TEXT NOT NULL CHECK (taint_out IN ('trusted', 'untrusted')),
    args_redacted    TEXT NOT NULL, -- 已脱敏的参数 JSON
    status           TEXT NOT NULL CHECK (status IN ('queued', 'awaiting_approval', 'running', 'succeeded', 'failed', 'unknown', 'cancelled')),
    result_summary   TEXT,
    artifact_id      TEXT,
    started_at_ms    INTEGER,
    finished_at_ms   INTEGER
);

-- 3. 人类审批请求与持久化规则
CREATE TABLE IF NOT EXISTS approvals (
    id              TEXT PRIMARY KEY,
    tool_call_id    TEXT NOT NULL REFERENCES tool_calls(id) ON DELETE CASCADE,
    conversation_id TEXT NOT NULL,
    title           TEXT NOT NULL,
    detail_json     TEXT NOT NULL, -- 参数摘要、受影响路径、是否因 untrusted 后重规划触发
    decision        TEXT CHECK (decision IN ('allow_once', 'allow_prefix', 'deny')),
    decided_at_ms   INTEGER
);

CREATE TABLE IF NOT EXISTS approval_rules (
    id              TEXT PRIMARY KEY,
    agent_id        TEXT NOT NULL, -- '*' 表示全局，或指定具体 agent
    tool_name       TEXT NOT NULL,
    pattern         TEXT NOT NULL, -- 如 'git status' 或 'GET api.github.com'
    action          TEXT NOT NULL CHECK (action IN ('allow', 'ask', 'deny')),
    created_at_ms   INTEGER NOT NULL
);

-- 4. 内容寻址大产物与交付物元数据
CREATE TABLE IF NOT EXISTS artifacts (
    id              TEXT PRIMARY KEY,
    sha256          TEXT NOT NULL,
    kind            TEXT NOT NULL CHECK (kind IN ('capture', 'deliverable', 'attachment')),
    conversation_id TEXT NOT NULL,
    title           TEXT,
    mime_type       TEXT NOT NULL,
    byte_length     INTEGER NOT NULL,
    storage_relpath TEXT NOT NULL,
    trashed_at_ms   INTEGER,
    created_at_ms   INTEGER NOT NULL
);

-- 5. 结构化长期记忆与溯因经验库 + FTS5 索引
CREATE TABLE IF NOT EXISTS memory_items (
    id              TEXT PRIMARY KEY,
    scope           TEXT NOT NULL, -- 'user' | 'agent:<id>' | 'project:<hash>' | 'lessons'
    content         TEXT NOT NULL,
    pinned          INTEGER NOT NULL DEFAULT 0,
    supersedes_id   TEXT,
    source_run_id   TEXT,
    created_at_ms   INTEGER NOT NULL,
    updated_at_ms   INTEGER NOT NULL
);

CREATE VIRTUAL TABLE IF NOT EXISTS memory_fts USING fts5(
    item_id UNINDEXED,
    scope UNINDEXED,
    content,
    tokenize = 'unicode61'
);

-- 6. 定时日程与 PES 运行指标追踪
CREATE TABLE IF NOT EXISTS schedules (
    id              TEXT PRIMARY KEY,
    agent_id        TEXT NOT NULL,
    conversation_id TEXT,
    cron_expr       TEXT,
    next_run_at_ms  INTEGER NOT NULL,
    prompt          TEXT NOT NULL,
    enabled         INTEGER NOT NULL DEFAULT 1,
    last_slot_key   TEXT UNIQUE -- 每个时间槽至多触发一次
);

CREATE TABLE IF NOT EXISTS pes_traces (
    run_id            TEXT PRIMARY KEY,
    conversation_id   TEXT NOT NULL,
    route             TEXT NOT NULL CHECK (route IN ('fast_path', 'pes')),
    plan_versions     INTEGER NOT NULL DEFAULT 0,
    replan_rounds     INTEGER NOT NULL DEFAULT 0,
    nodes_total       INTEGER NOT NULL DEFAULT 0,
    nodes_succeeded   INTEGER NOT NULL DEFAULT 0,
    total_in_tokens   INTEGER NOT NULL DEFAULT 0,
    total_out_tokens  INTEGER NOT NULL DEFAULT 0,
    cached_tokens     INTEGER NOT NULL DEFAULT 0,
    wall_time_ms      INTEGER NOT NULL DEFAULT 0,
    outcome           TEXT NOT NULL
);
```

---

## 3. 多端通信与增量同步协议

客户端（CLI、Web UI、Mobile）与 `qbot-mini` Daemon 之间采用统一的无状态 REST + 有序流协议：

| 端点 | 方法 | 幂等/游标语义 | 用途 |
|---|---|---|---|
| `/v1/conversations/:id/submit` | `POST` | 必填 `request_id` 去重 | 提交新消息或盘中 `steer` |
| `/v1/conversations/:id/events?after_seq=N` | `GET` / `WS` | 从 `seq > N` 顺序重放并实时推送 | 断线重连零漏事件、多端同步流式输出与 DAG 状态 |
| `/v1/runs/:runId/plan` | `GET` | 读取最新 `pes.plan` 快照 | 实时渲染 DAG 拓扑、节点状态与耗时 |
| `/v1/approvals/:id/decide` | `POST` | 必填 `request_id` + 原子更新规则 | 批准（单次/前缀）或拒绝工具调用，并唤醒休眠任务 |
| `/v1/artifacts/:id` | `GET` | 支持 `Range` / 分页读取 | 查看或下载外置长日志与最终交付物 |

---

## 4. 可选远端执行节点协议（Optional Execution Node）

`qbot-mini` 默认在单机本地直接执行工具；当用户希望让家里的桌面电脑或云端容器沙箱共同作为工具执行手时，可选开启轻量节点协议：
- **注册与声明**：节点上报 `node_id`、操作系统、工作区根目录与可用命令/沙箱能力；节点凭证仅代表该节点本身。
- **长轮询领取与租约**：节点携带 `lease_ttl_ms` 领取就绪任务；执行期间定期续租与上报进度。
- **租约过期保护**：若节点失联超过租约时间，Daemon 严格依据 `replay` 属性结算（`safe` 回收重试，`never` 置为 `unknown` 禁止重派），并在节点恢复后拒收过期租约回执。

---

## 5. 可观测性与 PES 评测指标

为避免 Agent 架构陷入“体感变快/变聪明”的玄学，核心内置 `pes_traces` 埋点并关注以下 5 个工程北极星指标：

1. **首次规划直通率（First-Plan Pass Rate）**：无需 Replan 即完成任务的比例（衡量 Planner 拆解质量与 `lessons` 反馈有效性）。
2. **Replan 原因分布**：统计重规划触发源（工具失败 / 环境信息缺失 / 用户盘中 Steer / CFI 拦截）。
3. **Token 与延迟对比（PES vs. ReAct）**：同类多步任务下，PES 隔离执行相比传统单循环 ReAct 节省的总输入 Token 与并发加速比。
4. **KV-Cache 命中率**：`cached_tokens / total_in_tokens`，监控静态前缀是否被意外破坏。
5. **副作用安全审计率**：验证 `replay: "never"` 在模拟崩溃测试中 100% 转入 `unknown` 且零重复执行。
