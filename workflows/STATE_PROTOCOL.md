# 任務狀態與續作

制度生效、任務身分與舊任務沿原契約依 [README.md](README.md)。兩工具共用規則，各自保存任務產物，不共用 state 檔或用同 slug 合併任務。

## 身分與必要紀錄

新任務記 tool、task／slug、建立時間、`workflow_version: shared-workflow/2026-11-19`、產品、cwd／repo、目標環境、狀態、目前階段、next_action 與更新時間。code 任務另記 `lane: S|M|L`、lane_source、estimated_minutes；改級保存原級別與使用者裁決。S 也建 state，但不要求不存在的 acceptance、憲章或正式證據 owner。

M／L 保存基準 receipt、核准來源、acceptance／SPEC 路徑與版本 hash、必要 gate、真實角色身分及證據引用。每次 gate 轉換、發布、批次或待決改變時更新。來源未知就寫 unavailable 原因，不填假零或虛構核准。

session 只能取 runtime 直接提供、明示參數或任務已綁定且可驗證的識別；與 transcript 的 session identity 核對。**無法證明即記 unavailable，不用最新 transcript、mtime 或跨 profile 猜測**。精確取得與恢復方法留各工具轉接。

## 狀態語義

| 狀態 | 意義 |
|---|---|
| `running` | 有正在進行的已授權工作；可同時有隔離的 D2／D3，next_action 必指向獨立必做項 |
| `awaiting_user` | 無安全獨立工作、主線受阻或詢問機制必須整體暫停，等待使用者 |
| `awaiting_next_batch` | 本批完成，已留交接，等明確接續 |
| `retry_exhausted` | 同一執行階段的傳輸恢復額度用盡；不等於產品退修次數上限 |
| `blocked_spec_drift` | 外部 SPEC 漂移，本 run 停止，不能自行接受新 hash |
| `ready_for_release` | 必要本地條件已過，發布尚缺授權或環境條件；不能稱已部署 |
| `reported` | 已完成本次授權範圍內必要工作並回報，等使用者確認收工；不立即清證據 |
| `done` | 必要工作完成且使用者明確確認收工；同一動作依證據規約清理 |
| `not_eligible` | 明確選用的選用流程不適用；不自動改成執行中 |

不得用 `complete`／`completed` 或缺狀態代替新任務的明確語義。部分完成、必要 gate 缺證據或必做待決未解不寫 reported／done，不宣稱可發布；在對應狀態記清楚完成範圍與缺口。

## 接續與恢復

未完且可續作就續作；等待須有可驗證的接續來源與期限，等待中斷時同回合接上或明說已停。程序存活不算進展；局部受阻只停相依項。等待中結束回合前，確認接續來源仍有效。

先讀 state、[規劃交接](PLANNING_HANDOFF.md)、原始要求、核准版本、待決與決策來源；核對 repo／worktree／HEAD／dirty、部署、證據與核准仍適用。不重問已決、不重跑無關有效證據，不以完成通知取代產物。

原 `retry_scope`、各階段已用恢復額度、baseline／release identity、寫入者與不可變契約均保留。換 session 不歸零；真正換階段才建立新的 scope 並保留歷史。業務退修依共用開發骨架的無進展三次規則，不能與工具傳輸恢復混算。

questions 只放待使用者決定的問題；已決方案在 handoff／決策紀錄／ADR，詳 [DECISION_LOG.md](DECISION_LOG.md)。批次與交棒使用同一主交接檔，不建競爭計畫。

背景續跑、看門狗與模型切換是工具能力，不是本制度承諾。未真的執行不得聲稱背景工作中；必要角色不可用記 AGENT_UNAVAILABLE。舊任務續作若身分或契約不可證，先查直接來源，只停相依工作，不自動套新制度。
