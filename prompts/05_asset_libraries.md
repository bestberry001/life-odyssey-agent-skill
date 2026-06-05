任务：生成七大个人数字资产库。

七大资产库必须固定存在，但内容密度必须动态。

动态规则：

- 信息充分：写具体。
- 信息部分：只写有证据的内容。
- 信息缺失：标记 missing，不编。
- 每个模块都要有 evidence、confidence、status、missing_questions。

必须输出 JSON：

{
  "life_timeline": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "skill_assets": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "project_assets": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "social_assets": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "decision_patterns": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "risk_patterns": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "odyssey_path_assets": { "status": "sufficient | partial | missing", "items": [], "evidence": [], "confidence": 0.0, "missing_questions": [] },
  "unverified_resources": [],
  "do_not_infer": []
}
