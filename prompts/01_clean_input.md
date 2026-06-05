任务：清洗用户输入材料。

输入可能来自文字、ASR 转写、上传文件。

要求：

1. 去掉明显口水词，但保留用户真实表达。
2. 按主题分段。
3. 标记信息来源。
4. 标记不清楚和需要追问的地方。
5. 不新增事实。

必须输出 JSON：

{
  "cleaned_text": "",
  "segments": [
    {
      "topic": "",
      "source": "text | asr | upload",
      "content": "",
      "confidence": 0.0
    }
  ],
  "unclear_points": [],
  "potential_followup_needed": true
}
