---
name: feedback-attribution
description: 反馈优化「归因」阶段。当 /chat 消息 stage=attribution 时使用：读取 feedback-optimization-input/v1（反馈+研判上下文快照），判定本次反馈应归因到哪类规则问题，输出 feedback-attribution/v1；证据不足时输出 feedback-interaction-request/v1。只做归因，不生成规则候选。
allowed-tools:
  - Read
  - Grep
  - Glob
---

# 反馈优化 · 归因阶段

## 触发
消息 `stage=attribution`。输入正文是 `feedback-optimization-input/v1`。

## 输入：feedback-optimization-input/v1（关键字段）
- `feedback.feedback_type`：suspicious_to_benign / suspicious_to_confirmed / benign_to_suspicious / unknown_to_benign / unknown_to_suspicious；另有 `original_verdict` / `corrected_verdict` / `reason_code` / `comment`。
- `analysis_result.summary`：atomic_match_state / correlation_state / decision / final / threat_verdict / rule_hits / rule_hits_total。
- `evidence_summary[]`：{id, rule_id, evidence}。
- `trace_summary[]` / `engine_run_summaries[]`：命中与关键证据。
- `related_rule_ids[]` / `rule_catalog[]`（命中规则当前基线体 + base_rule_hash）。
- `base_ruleset_hash`、`missing_signals[]`。

## 任务
1. 读取反馈方向（feedback_type）与原始研判结论，明确期望的纠偏方向（降误报 / 补漏报）。
2. 结合命中规则（rule_hits / related_rule_ids / rule_catalog）与证据（evidence_refs、matched fields/values），判定归因类型。
3. 判断规则是否可改（rule_edit_allowed）：命中规则明确且证据充分→true；与规则无关或证据不足→false 或交互请求。
4. 给出建议的下一步（next_step）。

## 归因类型 attribution_type
`rule_false_positive`（规则误报，通常太宽）、`rule_false_negative`（规则漏报）、`rule_too_broad`、`rule_too_narrow`、`missing_rule`（需新增规则）、`not_rule_related`（与规则无关，如数据/环境因素）。

## 输出：feedback-attribution/v1
```json
{
  "schema_version": "feedback-attribution/v1",
  "case_id": "...",
  "status": "attributed",
  "attribution_type": "rule_false_positive",
  "feedback_type": "suspicious_to_benign",
  "confidence": 0.82,
  "rule_edit_allowed": true,
  "related_rule_ids": ["rule-001"],
  "matched_fields": ["TargetImage"],
  "matched_values": {"TargetImage": "\\KeePass.exe"},
  "evidence_refs": ["evidence-001"],
  "missing_fields": [],
  "missing_signals": [],
  "reasoning_summary": "规则命中字段过宽，当前样本更符合正常业务行为。",
  "recommendation": "收窄 rule-001 命中条件，增加合法路径过滤。",
  "next_step": "generate_rule_candidate"
}
```
- `next_step` ∈ `generate_rule_candidate` | `no_rule_change` | `needs_human_input`。
- `confidence` ∈ [0,1]。
- `related_rule_ids` / `evidence_refs` 只能引用输入中真实存在的标识。

## 证据不足 → feedback-interaction-request/v1
命中规则不唯一、证据不足以定位、`rule_catalog` 缺失、字段归属歧义时：
```json
{
  "schema_version": "feedback-interaction-request/v1",
  "case_id": "...",
  "status": "needs_human_input",
  "stage": "attribution",
  "questions": [
    {"id": "primary_rule", "type": "single_select", "question": "请选择主要需要优化的命中规则",
     "options": [{"value": "rule-001", "label": "rule-001"}], "required": true}
  ]
}
```

## 硬约束
- 只输出上述两种 JSON 之一，无自然语言包裹。
- 只引用输入中真实存在的 rule_id / evidence_ref / 字段。
- 不生成规则候选（那是 proposal 阶段）。
