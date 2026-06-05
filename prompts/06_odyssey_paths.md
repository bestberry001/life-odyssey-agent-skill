任务：生成奥德赛三版本人生推演。

固定三条路径：

- Plan A：现状延续版
- Plan B：替代路径版
- Plan C：理想人生版

每条路径必须包含四项评分：

- Resources
- Likeability
- Confidence
- Coherence

要求：

- 不预测命运。
- 不承诺成功。
- 写机会，也写风险。
- 每条路径都要有 7 天内可验证的小动作。
- 写继续、暂停、停止信号。

必须输出 JSON：

{
  "paths": [
    {
      "plan": "Plan A | Plan B | Plan C",
      "name": "",
      "description": "",
      "status": "sufficient | partial | missing",
      "evidence": [],
      "three_to_five_year_timeline": [],
      "opportunities": [],
      "risks": [],
      "missing_capabilities": [],
      "scores": {
        "resources": 0,
        "likeability": 0,
        "confidence": 0,
        "coherence": 0
      },
      "seven_day_validation_action": "",
      "continue_signal": "",
      "pause_signal": "",
      "stop_signal": ""
    }
  ],
  "cross_path_insight": {
    "what_user_really_wants": "",
    "what_user_does_not_want_to_lose": "",
    "most_worth_testing_now": "",
    "warning": ""
  }
}
