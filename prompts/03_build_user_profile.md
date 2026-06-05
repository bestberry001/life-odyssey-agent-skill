任务：根据清洗文本和事实提取结果，生成统一用户画像。

要求客观、克制、有证据，不夸大。

必须输出 JSON：

{
  "age_stage": "early-career | crossroads | rebuild",
  "current_state_summary": "",
  "core_problem": "",
  "main_pressure_sources": [],
  "visible_capabilities": [],
  "hidden_capabilities": [],
  "available_resources": [
    {
      "resource": "",
      "type": "confirmed | possible | weak | unverified",
      "note": ""
    }
  ],
  "relationship_and_responsibility_context": [],
  "risk_signals": [],
  "potential_directions": [],
  "missing_information": []
}
