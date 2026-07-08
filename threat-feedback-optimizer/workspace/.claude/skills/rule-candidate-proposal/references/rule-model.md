# 威胁研判规则机理参考（candidate_rule 真身）

本文件是生成 `candidate_rule` 的权威参考。candidate_rule 必须是威胁研判引擎
（`builtin/cypher_rule`，Sigma 风格 YAML → 编译 Cypher 跑 Neo4j 行为图）可编译的规则体。

## 1. 单条规则 schema

```yaml
schema_version: '0.1'
id: <uuid>                       # 改造已有规则时保留原 id；新增规则用新 uuid
title: <string>
description: <string>
status: experimental             # 反馈候选/新增规则统一 experimental
version: <string>
logsource:
  category: process_behavior     # 见 §2
  product: windows               # 平台
detection:
  selection:                     # dict（单分支）或 list[dict]（多字段/多分支）
    TargetImage|endswith: \KeePass.exe
  condition: selection
outcome:
  severity: high                 # low | medium | high | critical
tags: []
enabled: true
```

- 多字段：同一 selection dict 内多个字段为 AND；多分支/白名单用额外具名块（如 `filter`）配合 `condition`（如 `selection and not filter`）表达。
- 字段修饰符沿用 Sigma 习惯：`|endswith`、`|startswith`、`|contains`、`|re` 等。

## 2. category 与字段白名单

支持的 category：`process_behavior` / `file_behavior` / `registry_behavior` / `network_behavior`。
每个 category 有字段白名单（真相源在引擎侧 `field_mapping.yaml` 的 `categories`）。

- **候选字段必须落在其 category 白名单内**；越界或归属歧义时不要硬编，改为输出
  `feedback-interaction-request/v1` 请人工澄清字段归属。
- workspace 内**不内联完整字段表**（会随引擎版本漂移）。策略：
  - 输入 `rule_catalog` 已给目标规则基线体时，以其现有字段与 category 为准做**最小改动**。
  - 需要引入新字段而不确定其 category 归属时，回交互请求，不臆造字段名。

## 3. change_type（语义）→ 规则编辑映射

| change_type | 对 candidate_rule 的含义 | 典型手法 |
| --- | --- | --- |
| `narrow_rule` | 降误报：收窄命中面 | 增加过滤子句 / 收紧字段匹配值 / 追加 AND 条件 |
| `strengthen_rule` | 提升确认威胁能力 | 抬 `outcome.severity` / 补充关联规则 |
| `weaken_rule` | 降低规则强度 | 放宽匹配 / 降 severity（慎用，风险 ≥ medium） |
| `add_rule` | 补漏报：新增规则骨架 | 新 uuid；base_rule_hash='new_rule'；跳过正报保护 |
| `split_rule` | 拆成多条更精确规则 | candidate_rule + additional_rules |
| `merge_rules` | 合并/组合“同生共死”多规则 | 主规则 + additional_rules |
| `disable_rule_candidate` | 禁用目标规则 | 高风险，必须先二次确认 |
| `no_rule_change` | 不建议改规则 | 无 candidate_rule |

## 4. hash 纪律

- 口径：`sha256(yaml.safe_dump(rule, sort_keys=False))`。
- 智能体**不自算 hash**：
  - `base_ruleset_hash`：从 `input.base_ruleset_hash` 原样搬运。
  - `base_rule_hash`：从 `input.rule_catalog[].base_rule_hash` 搬运；add_rule 用哨兵 `"new_rule"`。
  - candidate_rule 的哈希由威胁研判后端物化时确定性计算，不在候选里给出。
- 作用：候选携带 base_*，后端发布前校验规则集/规则未漂移（发布闸三重校验）。

## 5. 正报保护

- 收窄/禁用类改动可能让既有“确认正报”漏配，后端会用正报保护集回放校验。
- 候选用 `validation_intent.positive_protection_required=true` 声明需要保护；add_rule 通常不涉及既有正报。
