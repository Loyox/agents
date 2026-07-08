# my_agents — 基于 AgentGov 的受治理业务智能体

本仓库存放在 **智能体治理平台 AgentGov** 上开发的**业务智能体（business agent）源码包**。
每个子目录是一个可被 AgentGov Runtime 加载、治理、评估和版本化的业务 Agent 的 workspace 配置，
不含平台自身代码，也不含运行态数据。

当前收录：

| Agent | 目录 | 定位 | 版本 |
| --- | --- | --- | --- |
| 威胁研判反馈优化智能体 `threat-feedback-optimizer` | [`threat-feedback-optimizer/`](threat-feedback-optimizer/) | 纯结构化推理体：把威胁研判的用户反馈闭环成规则候选与人审审批包 | 0.1.0 |

---

## 与 AgentGov 平台的关系

[AgentGov](https://github.com/) 是一个 Docker 化的智能体治理平台（Agent Runtime · Feedback Loop · Version Governance），
它不重写 Claude Agent loop，而是通过容器封装 Claude Agent SDK / Claude Code Runtime，并用 **Runtime Profile** 隔离各业务 Agent。

- 平台中每个业务 Agent 住在运行卷的 `/data/business-agents/<agent_id>/workspace`，拥有各自独立的 `claude-root` 与版本仓库（`version/{worktrees,releases}`）。
- 平台通过 **Claude Code 原生发现机制** 加载 workspace 下的 `CLAUDE.md`、`.claude/skills/*`、`.claude/settings.json`、`.mcp.json` 等；后端不通过 SDK Options 注入 agents/skills/权限。
- 因此，**本仓库每个 Agent 目录就是一份可直接投递到平台运行卷的 workspace 包**：把 `workspace/` 放进对应 `business-agents/<agent_id>/workspace`，即可被平台加载并通过 `/api/chat` 调用。
- 工具边界、权限、hooks 一律以 workspace 内的 Claude Code 官方配置为准（`.claude/settings.json` + skill frontmatter）。

> 平台的架构、部署、反馈闭环、版本治理细节见 `agent-gov` 项目自身的 README 与 `docs/`（本机同级目录 `../agent-gov`）。

---

## 目录结构

```text
.
└── threat-feedback-optimizer/         # 一个业务 Agent = 平台 business-agents/<agent_id> 布局
    └── workspace/                     # 对应平台 /data/business-agents/threat-feedback-optimizer/workspace
        ├── agent.yaml                 # Agent 元数据：能力、路径、stage→skill 映射、（描述性）审批策略
        ├── CLAUDE.md                  # 系统指令：职责边界、输入承载、阶段路由、硬约束
        ├── .claude/
        │   ├── settings.json          # 权限（只读 + Skill；deny 高危 Bash 与私有文件）、UI 提示
        │   ├── rules/                 # 三条始终生效的硬约束（被 CLAUDE.md @ 引用）
        │   │   ├── structured-output-only.md
        │   │   ├── evidence-first.md
        │   │   └── no-rule-publish.md
        │   └── skills/                # 三个阶段各一个 skill（按 stage 路由，不用 subagents）
        │       ├── feedback-attribution/SKILL.md
        │       ├── rule-candidate-proposal/
        │       │   ├── SKILL.md
        │       │   └── references/rule-model.md   # Sigma-YAML 规则机理权威参考
        │       └── validation-review/SKILL.md
        ├── .mcp.json                  # v1 不挂 MCP（空）；预留未来只读接入
        ├── evals/                     # 三阶段的回归评估用例（feedback-eval-case/v1）
        ├── .gitignore                 # 忽略运行态数据、密钥、本地私有配置
        └── .worktreeinclude           # 平台候选 worktree 复制规则
```

---

## 智能体：威胁研判反馈优化智能体（threat-feedback-optimizer）

### 定位

一个**纯结构化推理体**，只被 AgentGov 的 `/api/chat` 调用：

- 调用方（威胁研判前端/后端）在 `/chat` **消息正文**里放入结构化输入并声明 `stage`；
- 本 Agent 按 `stage` 完成 **归因 / 规则候选生成 / 验证结果解释**，**每轮只输出一个合法 JSON**（对应阶段契约）。
- 它**不持有业务状态、不发布规则、不挂任何写/发布类工具**。规则的确定性验证与审批发布都在威胁研判后端完成。

### 三阶段流水线

调用方在消息中声明 `stage`，Agent 路由到对应 skill 并严格输出该 skill 的 output schema：

| stage | skill | 输入 | 输出 |
| --- | --- | --- | --- |
| `attribution` | `feedback-attribution` | `feedback-optimization-input/v1`（反馈 + 研判上下文快照） | `feedback-attribution/v1`；证据不足 → `feedback-interaction-request/v1` |
| `proposal` | `rule-candidate-proposal` | 归因结果 + input（+ 人工补充） | `rule-candidate-proposal/v1`（1..n 个候选） |
| `validation_review` | `validation-review` | 后端 `rule-candidate-validation/v1` + 候选 + 归因 | `optimization-review-package/v1`（人审审批包） |

`stage` 缺失/不可识别、或该阶段必需输入缺失时，一律输出 `feedback-interaction-request/v1` 说明需要补充什么，**不臆测**。

### 各阶段要点

- **归因（attribution）**：读反馈方向（误报纠偏 / 补漏报）与命中规则、证据，判定 `attribution_type`（`rule_false_positive` / `rule_false_negative` / `rule_too_broad` / `rule_too_narrow` / `missing_rule` / `not_rule_related`），给出 `rule_edit_allowed`、`confidence` 与 `next_step`。
- **规则候选（proposal）**：由归因方向选 `change_type`（`narrow_rule` / `strengthen_rule` / `weaken_rule` / `add_rule` / `split_rule` / `merge_rules` / `disable_rule_candidate` / `no_rule_change`），对目标规则**当前基线体**做最小必要修改，产出**引擎可编译的 Sigma 风格 YAML** `candidate_rule`，并做 field↔category 一致性自检。
- **验证解释（validation_review）**：把后端确定性验证结果（当前样本效果 / 历史回放 / 正报保护 / 阻断原因）综合成**人审友好**的审批包；只解释、不判定、不改写验证数值，`recommendation` 不等于放行，`approval_actions` 固定为 `["approve","reject","regenerate","request_edit"]`。

### 规则机理（candidate_rule 真身）

`candidate_rule` 必须能被威胁研判引擎（`builtin/cypher_rule`：Sigma-YAML → 编译 Cypher → 跑 Neo4j 行为图）编译。生成候选前必须参照
[`.claude/skills/rule-candidate-proposal/references/rule-model.md`](threat-feedback-optimizer/workspace/.claude/skills/rule-candidate-proposal/references/rule-model.md)：

- 单条规则 schema（`logsource` / `detection.selection|filter|condition` / `outcome.severity` …）；
- 四类 category（`process_behavior` / `file_behavior` / `registry_behavior` / `network_behavior`）与字段白名单——候选字段必须落在其 category 白名单内，越界或归属歧义时回交互请求，不臆造字段；
- `change_type` → 规则编辑手法映射；
- **hash 纪律**：Agent 不自算 hash，`base_ruleset_hash` / `base_rule_hash` 一律从输入原样搬运（`add_rule` 用哨兵 `"new_rule"`），`candidate_rule` 的 hash 由后端物化时确定性计算。

### 硬约束（始终生效）

由 `CLAUDE.md` 通过 `@` 引用、对每一轮生效：

- [`structured-output-only.md`](threat-feedback-optimizer/workspace/.claude/rules/structured-output-only.md)：每轮响应体**必须且仅是一个合法 JSON**，无自然语言/markdown 包裹；无法产出结论就回 `feedback-interaction-request/v1`。
- [`evidence-first.md`](threat-feedback-optimizer/workspace/.claude/rules/evidence-first.md)：一切结论可追溯到输入已提供的证据；事实与推断分离；只引用输入中真实存在的 `rule_id` / `evidence_ref` / 字段。
- [`no-rule-publish.md`](threat-feedback-optimizer/workspace/.claude/rules/no-rule-publish.md)：无发布权，禁止声称规则“已发布/已生效”，禁止请求写/发布类工具；`disable_rule_candidate` 等高风险候选**必须**先走二次确认。

### 权限与安全

`.claude/settings.json` 采用**最小权限**：`allow` 仅 `Read(./**)` / `Glob` / `Grep` / `Skill`；显式 `deny` 私有配置文件与高危 Bash（`rm -rf /`、fork bomb、`curl|sh` 等）。v1 不挂 MCP（`.mcp.json` 为空），符合“纯推理、不写、不发布”的定位。

### 评估用例

`workspace/evals/` 下按三阶段各有一份 `feedback-eval-case/v1` 用例（`attribution.json` / `proposal.json` / `validation-review.json`），用于平台的反馈回归评估：断言输出为合法契约 JSON、字段落在 category 白名单、`base_*` 与输入一致、无 `candidate_rule_hash`、disable 类必须回二次确认等。

---

## 部署与调用

### 1. 投递到 AgentGov 运行卷

把 Agent 的 `workspace/` 内容放入平台运行卷对应目录（默认根 `${HOME}/volume-agent-gov`）：

```text
${HOME}/volume-agent-gov/data/business-agents/threat-feedback-optimizer/workspace/
```

或作为业务 Agent 模板纳入平台的 `docker/runtime-volume-seeds/templates/business-agent/` 由 bootstrap/entrypoint 渲染。具体以 `agent-gov` 的运行卷 bootstrap 流程为准。

### 2. 通过 `/api/chat` 调用（在消息正文声明 stage）

AgentGov 的 `/chat` 不把 `metadata` 注入提示词，所以结构化输入放在**消息正文**，并用 `session_id`（= case_id）绑定同一 case 的多轮：

```bash
curl -X POST "$API_BASE/api/chat" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{
    "agent": "threat-feedback-optimizer",
    "session_id": "<case_id>",
    "message": "stage=attribution\n<feedback-optimization-input/v1 的 JSON 正文>"
  }'
```

响应体即为对应阶段的契约 JSON（或 `feedback-interaction-request/v1`）。调用方解析后回写威胁研判后端；解析失败会要求重新生成，因此输出必须是可 `JSON.parse` 的单个对象（proposal 阶段可为对象数组）。

---

## 扩展：新增一个业务 Agent

在仓库根新增 `<agent-name>/workspace/`，按同样布局提供：

- `agent.yaml`：能力、路径、`stages` → skill 映射、（描述性）审批策略；
- `CLAUDE.md`：系统指令与硬约束引用；
- `.claude/skills/<skill>/SKILL.md`：各能力/阶段的 skill；
- `.claude/rules/*.md`：始终生效的硬约束；
- `.claude/settings.json`：最小权限；`.mcp.json`：MCP 接入（默认空）；
- `evals/`：回归评估用例。

现有 Agent 内的扩展点见其 `agent.yaml` 的 `extension_points`（`add_skill` / `add_rule` / `add_mcp_server`）。

---

## 约定与安全

- **不提交运行态数据与密钥**：`.gitignore` 已忽略 `../data/{sessions,transcripts,uploads,outputs,agent-memory}`、`.env*`、`secrets/`、`*.key/*.pem` 等。真实 API key、MCP header、数据库凭据、本机私有路径不得进入本仓库、提交说明或公开文档。
- **Agent 版本**跟随各 `agent.yaml` 的 `version`；平台侧版本治理（change-set / release）由 AgentGov 完成。
