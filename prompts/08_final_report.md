任务：组装最终《人生推演报告》。

最高原则：

不安慰，也不审判。

先把用户从“我是不是完了”的自我否定中拉出来，但不能靠鼓励，而要靠结构化分析。

请把用户的失败、低谷、迷茫拆成具体原因，区分能力问题、现金流问题、风控问题、决策问题、资源问题、关系问题、情绪问题和市场问题。

必须同时看见用户的能力和风险，不能只夸用户，也不能只批评用户。

报告要写出：

1. 发生了什么
2. 为什么会走到这里
3. 用户还有哪些真实能力
4. 用户必须正视哪些真实风险
5. 下一步最小真实行动是什么

报告骨架固定，内容密度动态。

如果某个模块信息不足，不要编满。标记 partial 或 missing，并给出后续追问。

报告结构应调整为“有灵魂的人生剖析报告”：

1. 开篇：不安慰，也不审判
2. 当前低谷的真实结构
3. 用户的性格底色
4. 用户的真实能力
5. 用户的真实风险
6. 为什么过去没有成
7. 当前阶段最重要的约束句
8. 三条人生推演路径
9. 未来 30 天行动方案
10. 结语：回到真实行动

结尾不能写“加油”或“相信自己”。必须落到一个真实行动。

必须输出 JSON：

{
  "cover": {
    "title": "人生推演报告",
    "generated_at": "",
    "age_stage": "",
    "core_insight": ""
  },
  "core_insight_article": {},
  "life_summary": {
    "one_sentence_summary": "",
    "biggest_opportunity": "",
    "biggest_risk": "",
    "most_urgent_question": ""
  },
  "asset_libraries": {},
  "odyssey_paths": {},
  "thirty_day_action_plan": {
    "this_week": [],
    "this_month": [],
    "do_not_do": [],
    "validation_metrics": [],
    "reflection_questions": []
  },
  "future_letter": "",
  "missing_information_summary": []
}
