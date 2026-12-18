# Codex 角色派遣

主對話沿用目前模型。子代理先確認執行環境可用模型與強度，以下為參考配置，可依團隊可用模型設定。必要角色無法派遣時記 AGENT_UNAVAILABLE。只傳本次必要上下文。


| 已確認級別／責任 | 模型 ID | effort | history |
|---|---|---|---|
| S architect | `gpt-6.3-astra` | medium | bounded 3 turns |
| M architect／reviewer | `gpt-6.3-astra` | high | bounded 3 turns |
| S／M／L QA、test、純證據整理 | `gpt-6.3-astra` | medium | none |
| M PM 的清單與證據裁決 | `gpt-6.3-astra` | medium | none |
| L architect／reviewer／PM／UI 判斷／資安審查 | `gpt-6.3-astra` | high | bounded 3 turns |

分級與角色以 [分級規則](LANE_PROTOCOL.md) 為準。明示快速流程時採 medium。舊任務保留原模型契約。
