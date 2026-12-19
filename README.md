# dsh-memory — 主体记忆

Memory 负责保存和组织彼岸主体在长期工作中积累的知识与状态。

主要职责：

- 事实、经验与知识管理
- 可复用技能的提炼、保存和检索
- 失败经验与负知识管理
- 知识来源、时态和有效性维护
- TaskGraph 管理
- 当前任务位置与恢复所需状态

Memory 负责主体自身的记忆与任务状态，不替代其他组件的会话交接和过程监督职责。

## 安装

四个包都发布在 `@corvus-dsh/*` 作用域下，当前通道是 **beta**。npm 上的裸名 `dsh-memory` / `dsh-observer` 已被第三方注册，请始终使用带作用域的名字。

```bash
# 路线 A：npm registry（已发布产物，可复现具体版本）
dsh plugin add @corvus-dsh/dsh-memory@beta

# 同一生态的另外三个包
dsh plugin add @corvus-dsh/dsh-paradise@beta
dsh plugin add @corvus-dsh/dsh-graft-slice@beta
dsh plugin add @corvus-dsh/dsh-observer@beta
```

也可以直接从 GitHub 安装仓库当前状态：

```bash
dsh plugin add github:corvus-dsh/dsh-memory
```

`dsh-paradise` 是内核，其余三个依赖它提供的协议：先装内核，再装业务插件。

装完确认：

```bash
dsh plugin list
```

四行都应为 `active`。某个插件为 `null` 或显示异常时，先看宿主日志里该包的启动错误，最常见的原因是 Node 版本过低。

卸载：

```bash
dsh plugin remove dsh-observer
dsh plugin remove dsh-graft-slice
dsh plugin remove dsh-memory
dsh plugin remove dsh-paradise
```

要求：

| 项 | 版本 |
|---|---|
| Node | ≥ 22.5.0（`node:sqlite` 需要） |
| DSH | ≥ 0.2.1-rc.5 |
| 外部依赖 | 零。全部只用 Node 内置模块 |

## 记忆模型

一次抽取分成四层，各自落盘：

| 层 | 是什么 | 落点 |
|---|---|---|
| Fact | 客观发生的现象，必须带 seq 指针 | `<memoryDir>/facts.jsonl` |
| Experience | 单次试错得出的结论 | `<memoryDir>/experiences.jsonl` |
| Negative Path | 绝不能再踩的坑（现象 / 原因 / 替代做法） | `<memoryDir>/negatives.jsonl` |
| Skill | 经过验证、可复用的程序性资产 | `<skillsDir>/<name>/SKILL.md` |

每条记忆带有来源（`human` / `tool` / `inferred`）和有效性窗口（`valid_at` / `invalid_at` / `superseded_by`）。被取代的记录不删除，检索时按有效性门禁过滤，审计记录追加到 `.memory-audit.jsonl`。

检索分两步：先用 `IDF × 鲜活度 × 重要度` 做低阈值词法召回，再由一次 LLM 裁决判断哪些候选真的会改变这次任务的做法。LLM 不可用时放弃注入（fail-closed），候选只留在 `memory_search` 的诊断结果里。

## 工具

| 工具 | 作用 |
|---|---|
| `memory_harvest` | 采矿：读交接台账 → 读会话日志 → 四层抽取 → 写入技能 / 负知识 / 事实 / 经验 |
| `memory_stats` | 技能数、负知识数、事实数、经验数、已处理会话数、目录路径 |
| `memory_search` | 本地词法检索；`semantic:true` 再加一次 LLM 过滤 |
| `memory_forget` | 删除一条技能（显式、可审计，永不自动） |
| `memory_suggestions` | 列出待审核的技能 / 负知识 |
| `memory_approve` | 批准一条待审核项 |
| `memory_reject` | 拒绝一条待审核项（可审计，不写入） |
| `memory_contribute` | 从指定任务图节点提交一条知识并标记该节点已采集 |
| `memory_migrate_evidence` | 为旧证据指针补上来源会话 id |
| `memory_graph_read` | 读取任务图（节点、状态、知识指针、边） |
| `memory_graph_update` | 编辑任务图（增删节点、锁目标、约束、完成等） |

## 配置

配置写在 `cordis.patch.yml` 的 `config` 下：

| 键 | 含义 |
|---|---|
| `graftDataDir` | graft 插件的数据目录（读 `.retired.json`） |
| `skillsDir` | 技能落盘目录；默认 `~/.agents/skills` |
| `memoryDir` | 负知识 / 进度账本；默认 `<paths.data>/.dsh-memory` |
| `harvestLimit` | 单次最多处理几个已退休会话（默认 3） |
| `extractor` | `llm`（用宿主模型抽取）或 `off`（只扫账本，不花 token） |
| `retrieval` | pre-step 是否检索（默认 `true`） |
| `retrievalFloor` | 词法召回下限，默认 `0.20` |
| `retrievalThreshold` | 严格阈值，仅离线模式使用，默认 `0.55` |
| `semanticFilter` | 是否启用 LLM 精准裁决（默认 `true`） |
| `filterProvider` / `filterModel` | 裁决调用使用的模型路由 |

## 与其它组件的关系

- 与 `dsh-graft-slice`：只通过台账文件（`.retired.json` / `.transferred.json` / `.layout.json`）和宿主 `sessionQuery` 耦合，不 import 对方代码。
- 与 `dsh-paradise`：跨进程锁使用彼岸层的租约；记忆存储仍是自己的 `SKILL.md` 文件树。
- 与 `dsh-observer`：Observer 在合适的时机触发 `memory_harvest`，Memory 不反向依赖 Observer。

## 技术文档索引

- [ARCHITECTURE.md](ARCHITECTURE.md)：架构、模块与技术债记录。
- [ARCHITECTURE-INVARIANTS.md](ARCHITECTURE-INVARIANTS.md)：不可退让的架构不变量。
- [MODULE-REGISTRY.md](MODULE-REGISTRY.md)：模块登记表。
- [COMPAT-0.2.2-rc.1.md](COMPAT-0.2.2-rc.1.md)：宿主兼容性说明。
- [docs/memory-baseline-report.md](docs/memory-baseline-report.md)：记忆基线报告。
- [docs/retrieve-families-and-tiers.md](docs/retrieve-families-and-tiers.md)：检索族与分层。
- [docs/memory-known-defects.md](docs/memory-known-defects.md)：已知缺陷。
- [docs/incidents/2026-11-18-evidence-errors.md](docs/incidents/2026-11-18-evidence-errors.md)：证据判读失误复盘。

## 项目状态与限制

- 默认分支版本以 `package.json` / `manifest.json` 为准。
- 抽取依赖宿主模型（`extractor: 'llm'`）；模型不可用时只扫描台账、不产生新记忆。
- 工作区隔离是硬门禁：别的工作区产生的记忆不会被注入（`scope: global` 除外）。
- 任务图工具提供 Read / Update 两半；Mission 的创建与读取不在本仓当前版本的实现范围内。
- 客户端面板需要一次宿主重启和页面刷新才会进入 boot graph。

## 开发

```bash
node scripts/build.mjs
node --test test/*.test.mjs
```

`lib/` 是由 `src/` 构建的产物；改动能力时请同步更新本文档与相关技术文档。

## 许可

MIT
