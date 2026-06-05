任务：根据用户画像和年龄阶段，生成下一轮结构化追问。

要求：

- 每次最多 5 个问题。
- 像人生访谈，不像表格问卷。
- 覆盖缺失信息。
- 不过度隐私。
- 不审判用户。
- 年龄阶段只影响重点，不贴标签。

必须输出 JSON：

{
  "opening_sentence": "",
  "age_stage": "early-career | crossroads | rebuild",
  "questions": [
    {
      "stage": "current_state | life_experience | ability_resource | relationship_responsibility | future_odyssey | risk_pattern",
      "question": "",
      "why_ask": "",
      "input_type": "text | voice | either"
    }
  ],
  "closing_sentence": ""
}
