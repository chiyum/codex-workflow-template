# 共用工作制度 · Codex 公開版

版本 `shared-workflow/2026-11-19`，包含截至 2026-12-18 的制度修訂。安裝後新建任務適用。續作依原核准版本、角色、plan、證據身分與重試額度，在原環境執行。換工具或改名不得重設任務。

## 依情境讀取

- [S／M／L 分級與角色](LANE_PROTOCOL.md)
- [凍結、驗收與證據](ACCEPTANCE_EVIDENCE.md)
- [決策、待決與 ADR](DECISION_LOG.md)
- [切版設計參考流程（DESIGN.md 整合指南）](DESIGN_FLOW.md)
- [設計工作流的互動與動效適配](DESIGN_MOTION.md)
- [設計品質基準（Claude／Codex 共用）](DESIGN_QUALITY.md)
- [外部凍結規格協定](EXTERNAL_SPEC_PROTOCOL.md)
- [遙測、評分與復盤](METRICS_RETRO.md)
- [規劃到執行的交接規約](PLANNING_HANDOFF.md)
- [審查與驗收代理的按需校準](REVIEW_CALIBRATION.md)
- [任務狀態與續作](STATE_PROTOCOL.md)
- [共用開發骨架](development-workflow.md)

## 工具邊界

[角色派遣](effort-routing.md)只處理模型與上下文。[快速流程](rapid-change-workflow.md)僅限明確指定。各工具獨立保存身分、狀態與證據。本套件只安裝 Codex 端，設計資源目錄及選用的外部能力由專案提供。

舊版 workflow-profile.py 與按 profile 驗證的收據工具僅適用舊任務。新任務依分級文件安排實際角色，依證據規則逐條記錄，工具不支援時註明限制。禁止將 S／M／L 映射回舊 profile 或虛報自動通過。
