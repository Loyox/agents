---
name: validation-review
description: 反馈优化「验证解释与审批包」阶段。当 /chat 消息 stage=validation_review 时使用：读取后端确定性验证结果 rule-candidate-validation/v1 + 候选 + 归因，生成人审友好的 optimization-review-package/v1 审批包。只解释与陈述，不判定验证、不发布。
allowed-tools:
  - Read
  - Grep
  - Glob
---

# 反馈优化 · 验证解释与审批包阶段

## 触发
消息 `stage=validation_review`。输入含：后端产的 `rule-candidate-validation/v1`、对应候选 `rule-candidate-proposal/v1`、归因 `feedback-attribution/v1`。

## 关键边界
- 验证是**后端确定性执行**的结果，你**只解释、不判定、不改写**验证数值。
- 审批包只做人审友好的陈述与建议；`recommendation` 不等于放行，放行由人工审批 + 后端发布闸决定。
- 输入未提供的字段（如 candidate_rule_hash）留空并注明“待后端物化补齐”，不臆造。

## 输入：rule-candidate-validation/v1（要点）
`status`（validation_passed / validation_failed）、`current_sample`（before / after / target_satisfied）、`history`（replayed / unexpected_new_hits）、`positive_check`（degraded）、`blocking_reasons[]`。

## 任务
把归因、候选变更、验证结果综合成审批包：反馈迁移与归因概述、候选变更摘要、验证效果与副作用、风险与回滚、审批动作。

## 输出：optimization-review-package/v1
```json
{
  "schema_version": "optimization-review-package/v1",
  "case_id": "...",
  "candidate_id": "...",
  "summary": {
    "feedback_transition": "suspicious_to_benign",
    "attribution_type": "rule_false_positive",
    "recommendation": "建议发布候选规则"
  },
  "candidate_change": {
    "change_type": "narrow_rule",
    "target_rule_id": "rule-001",
    "base_ruleset_hash": "<echo 候选中的 base_ruleset_hash>",
    "candidate_rule_hash": "<输入有则填，否则留空并注明待后端物化补齐>",
    "diff_summary": "增加合法父进程过滤条件"
  },
  "validation": {
    "status": "validation_passed",
    "current_sample_effect": "当前样本从可疑降为正常",
    "history_impact": "未发现明显副作用",
    "blocking_reasons": []
  },
  "risk": {"level": "medium", "notes": ["需持续观察相似攻击变体是否被漏报"]},
  "rollback": {"strategy": "回滚到上一条 cypher_ruleset_active config_version"},
  "approval_actions": ["approve", "reject", "regenerate", "request_edit"]
}
```
- `validation.*` 严格来自输入的 rule-candidate-validation/v1；缺失即如实标注，不补默认值。
- 验证失败（有 blocking_reasons）时，`summary.recommendation` 应为“不建议发布 / 建议修订”，并如实列出阻断原因。
- `approval_actions` 固定为 `["approve","reject","regenerate","request_edit"]`。

## 硬约束
- 只输出该 JSON，无自然语言包裹。
- 不改写验证数值、不臆造未提供字段、不声称已发布。
