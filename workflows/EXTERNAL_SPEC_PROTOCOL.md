# 外部凍結規格協定

使用者指定外部 SPEC 路徑並要求開發時才進入；沒有指定就走原生需求，不自行把任務轉成外部規格。規格治理依專案提供的 SPEC 與 manifest，本檔管跨工具執行責任；命令與錯誤碼接法由各工具維護。

## 入口與不可變身分

1. 讀指定 SPEC 及其 manifest，驗存在、格式、狀態、metadata 與實際 bytes 的 SHA-256；產品須與已載入配置一致，環境與 prod 授權須明確。
2. 只有 FROZEN 且 hash 相符才可建立 run。DRAFT 只能查核；SUPERSEDED 不建新 run、不猜新版路徑；缺檔、矛盾、重複 A 編號、FROZEN 尚有未決問題或格式不合皆阻擋，不自動修正。
3. 建唯一 run ID，state 綁 spec_id、spec_version、spec_path、spec_sha256、manifest_path、產品、target_environment、acceptance IDs、run_id 與 evidence_root。acceptance 指向原 SPEC，不複製另一份清單；local／dev 證據分開。
4. M／L 的 PM 只作可測試性 auditor：查前置條件、操作、預期結果、條目矛盾、現況衝突與帳號／資料的安全引用；不得改 A、縮範圍或替使用者解產品衝突。
5. M／L 仍按分級制度停一次確認本次執行的凍結清單引用、基準與稽核結論，auto 亦同；已核准 FROZEN 規格本體不重寫、不重新逐條議價。若本次啟動已明確確認同一版本、清單與基準，記來源即可，不重問同一核准。S 不由本協定補造 PM 或凍結 gate。

治理者決定做什麼與完成條件；architect 決定核准範圍內如何實作，維護 repo 技術文件；reviewer／QA 審查與收證據；PM 依規格與原始要求裁決。ADR 或 completion report 都不能回填成新規格。

## 每個 gate 的漂移檢查

進實作、預檢後、每輪審查前、QA、PM、push、部署放行、dev 檢查及完成報告前，都重驗 SPEC／manifest 路徑、版本、metadata 與 state 綁定 hash。規格漂移標 `blocked_spec_drift`，停止此 run 的後續步驟，回報舊／新 hash、路徑與階段；不得改 manifest、改 state hash 或自動接受較新版本。其他可證明獨立的任務不受此 run 停止影響。

需要變更規格時輸出 `SPEC_CHANGE_REQUIRED`：SPEC ID／版本、受影響 A、客觀發現、現況證據、約束內解法與無法完成的原因、可選方案與建議、需要使用者決定的問題。核心／承諾變更依 [DECISION_LOG.md](DECISION_LOG.md) D3 處理；新版本核准後建立新 run，舊 run 不冒用新 hash 續跑。

## 交棒、證據與完成報告

每次交棒附 SPEC 絕對路徑、ID／版本／hash、產品、環境、run ID、證據根目錄與角色責任。有 commit 時附 Spec-ID、Spec-Version、Spec-SHA256 與 Acceptance 對應；不得以 architect 更新的技術文件取代核准 SPEC。

各環境的 evidence index 記 run／SPEC 身分、受測 commit、environment、dev 的 deployed version，每條 A 記 expected_source、expected、observed、status、QA 證據與獨立 PM 裁決。證據路徑必在本 run 內、存在且非空；指定 API＋UI 雙軌就兩者都要。表格式 AC 編號可由工具正規化，但不能遺漏條目或降低規格要求。主代理仍按 [ACCEPTANCE_EVIDENCE.md](ACCEPTANCE_EVIDENCE.md) 抽驗。

必要 gate 全過後產出 completion report，再回報並標 reported；不要求先假填 done。報告放治理方指定的 `<spec_id>/runs/<run_id>/completion-report.md`，含規格身分、實作版本、逐條結果與證據、審查／部署結果、實作決策、未解事項及複驗指引。有缺口只產 partial／BLOCKED 報告，不稱完成。使用者確認收工才轉 done；清理保留 SPEC 與報告。既有產生器若只接受 done，須標工具轉接缺口，不能提前改狀態求通過。

跨 session 交接頁首保留 SPEC／run 身分，接續第一步重新驗 hash。原始需求忠實度、角色獨立、命中專項、審查輪數與發布條件均沿用共用制度，本協定不另定一套。
