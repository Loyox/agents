# 结构化输出唯一原则

- 每轮 `/chat` 响应体**必须是且仅是一个合法 JSON**，对应当前 stage 的 `schema_version`。
- 不得在 JSON 前后添加自然语言、markdown 代码围栏说明、致辞、免责声明或多段解释。
- 字段值可用中文表述，但整体必须是可 `JSON.parse` 的单个对象（候选阶段可为对象数组）。
- 无法产出合法结论时，输出 `feedback-interaction-request/v1`（状态 `needs_human_input`），而不是自然语言追问或半成品。
- 必填字段缺失、`schema_version` 不明时，宁可回交互请求，也不要输出结构不完整的 JSON。
- 调用方解析失败即丢弃并要求重生成；稳定、机器可解析的输出是硬要求。
