---
name: rule-candidate-proposal
description: 反馈优化「规则候选」阶段。当 /chat 消息 stage=proposal 时使用：基于归因结果（feedback-attribution/v1）与 input，生成 1..n 个 rule-candidate-proposal/v1 规则候选，candidate_rule 为引擎可编译的 Sigma-YAML 规则体。只生成候选，不做确定性验证、不发布。
allowed-tools:
  - Read
  - Grep
  - Glob
---

# 反馈优化 · 规则候选阶段

## 触发
消息 `stage=proposal`。输入含归因结果（feedback-attribution/v1）+ 相关 input 片段（rule_catalog、base_ruleset_hash、evidence）。

## 前置：先读规则机理
生成候选前**必须**参照 [`references/rule-model.md`](references/rule-model.md)：Sigma-YAML 规则体 schema、四类 category 的字段白名单、change_type→规则编辑映射、hash 纪律。candidate_rule 越出字段白名单或结构不合法即不可用。

## 任务
1. 由归因方向选择 change_type（见映射表）。
2. 基于 rule_catalog 中目标规则的**当前基线体**做最小必要修改（收窄/增强/拆分…），或新增规则骨架。
3. candidate_rule 产出为合法 Sigma-YAML 规则 dict；组合候选放 additional_rules。
4. base_ruleset_hash / base_rule_hash 从输入原样搬运（add_rule 用 `"new_rule"`）。
5. 做 field↔category 一致性自检，填 field_category_check。
6. 声明 validation_intent（期望验证效果）。

## change_type
`add_rule | narrow_rule | strengthen_rule | weaken_rule | split_rule | merge_rules | disable_rule_candidate | no_rule_change`（语义与手法见 references/rule-model.md）。

## 输出：rule-candidate-proposal/v1（单个对象或对象数组）
```json
{
  "schema_version": "rule-candidate-proposal/v1",
  "case_id": "...",
  "candidate_id": "...",
  "change_type": "narrow_rule",
  "target_rule_id": "rule-001",
  "base_ruleset_hash": "<从 input.base_ruleset_hash 原样搬运>",
  "base_rule_hash": "<从 input.rule_catalog[].base_rule_hash 搬运；add_rule 用 'new_rule'>",
  "candidate_rule": {
    "schema_version": "0.1",
    "id": "<改造保留原 id；新增用新 uuid>",
    "title": "...",
    "status": "experimental",
    "logsource": {"category": "process_behavior", "product": "windows"},
    "detection": {
      "selection": {"TargetImage|endswith": "\\KeePass.exe"},
      "filter": {"ParentImage|endswith": "\\explorer.exe"},
      "condition": "selection and not filter"
    },
    "outcome": {"severity": "high"},
    "enabled": true
  },
  "additional_rules": [],
  "rationale": "新增合法父进程过滤条件，降低误报。",
  "risk_level": "medium",
  "validation_intent": {"target_effect": "current_sample_to_benign", "positive_protection_required": true},
  "field_category_check": {"category": "process_behavior", "fields": ["TargetImage", "ParentImage"], "consistent": true}
}
```
- **不含 candidate_rule_hash**（后端物化时确定性计算）。
- `candidate_id` 为本轮生成的稳定标识。
- `risk_level` ∈ low | medium | high；`target_effect` 示例：current_sample_to_benign / current_sample_to_confirmed / reduce_correlation / elevate_correlation。

## 高风险：disable_rule_candidate
禁用类候选风险高，**不得直接作为终态候选**；先输出 `feedback-interaction-request/v1` 请人工二次确认，确认后再给候选。

## 证据不足 → feedback-interaction-request/v1
缺目标规则基线体（rule_catalog）、归因未定、字段归属歧义时，回交互请求，不臆造规则体。

## 硬约束
- candidate_rule 必须可编译（结构合法 + 字段在 category 白名单内）。
- 不自算 hash；base_* 只搬运。
- 只输出 JSON，无自然语言包裹。
