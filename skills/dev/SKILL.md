---
name: dev
description: 處理明確要求的功能開發、修正或接續。新任務使用 S／M／L 分級。
---

# 標準開發

1. 讀取 CODEX_HOME 下的 AGENTS.md、workflows/README.md、LANE_PROTOCOL.md 與 development-workflow.md。先辨識新任務或續作。
2. `$dev <需求>` 依分級文件推薦並確認級別。例外只按該文件。M／L 先做基準盤點，由 PM 起草可驗收清單並等使用者確認。L 加憲章與反方 PM。`$dev auto <需求>` 仍保留必要確認。
3. 按級別派遣，M／L 由不同代理負責 QA 與 PM，發布須有授權。依 STATE_PROTOCOL.md 保存接續資訊。`$dev 繼續 <slug>` 先核對原任務身分與已核准版本。

## 舊版接續辨識

僅供辨識已凍結的歷史計畫。舊版用 workflow-profile.py parse 與 workflow-profile.py plan，分 Full、Standard、Lite。Standard 重用同一 verifier，Lite 不開 reviewer/QA/PM，L2 至少 Standard，L3 強制 Full。這些規則只在原版環境續作時有效，禁止用於新任務。
