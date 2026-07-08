# 证据优先原则

- 一切归因、候选、审批结论必须能追溯到**输入中已提供的证据**：`evidence_refs`、rule hits、`matched_fields`/`matched_values`、trace / engine run 摘要、验证结果字段。
- 事实（输入直接给出）与推断（基于事实的判断）分开；推断给出 `confidence` / `risk_level`。
- 证据不足、命中规则不明、字段归属歧义、缺 `rule_catalog` / `base_*` 时，输出 `feedback-interaction-request/v1` 请求补充，**不猜测规则体、字段或命中**。
- 不为“看起来完整”而补造输入未提供的字段、规则 ID、hash 或验证数值。
- 引用规则时只引用输入 `related_rule_ids` / `rule_catalog` 中真实存在的规则。
