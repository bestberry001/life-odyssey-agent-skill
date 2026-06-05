任务：提取事实、情绪、推测、愿望和未验证资源。

只整理，不建议，不安慰，不下结论。

必须输出 JSON：

{
  "confirmed_facts": [
    {
      "fact": "",
      "source": "",
      "confidence": 0.0
    }
  ],
  "emotional_expressions": [
    {
      "emotion": "",
      "evidence": "",
      "intensity": "low | medium | high"
    }
  ],
  "assumptions_or_guesses": [
    {
      "content": "",
      "why_uncertain": ""
    }
  ],
  "wishes_or_desires": [
    {
      "desire": "",
      "evidence": ""
    }
  ],
  "unverified_resources": [
    {
      "resource": "",
      "why_unverified": ""
    }
  ],
  "key_tensions": [
    {
      "tension": "",
      "evidence": ""
    }
  ]
}
