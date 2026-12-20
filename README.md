# 營養轉介與回訪紀錄｜HIMSS DHI 對照示範

互動展示版：五步驟分工與執行時間、轉介 Dashboard、DHI 延伸指標、個別營養師工作量，以及列印／存 PDF。各區塊對照 HIMSS 數位健康指標（DHI）現行四大面向：治理與人力、資訊互通性、預測性分析、以人為本的健康照護。

1. 直接開啟 `index.html`，或啟用 GitHub Pages（`main` 分支、`/` 根目錄）。
2. 按「載入虛構示範」查看流程與統計；按「清空輸入」回到空白。
3. 轉介 Dashboard 顯示同一批轉介的件數及比率；DHI 延伸指標（自動觸發轉介、數位管道回訪、電子回填）為選填。
4. 執行時間軸會檢查時間先後與觀察截止日，並計算各步間隔。
5. 工作量是按實際執行者統計的作業次數，不是病人人數；可新增或移除營養師列。
6. 匯出：「下載 FHIR MeasureReport」產生 HL7 FHIR R4 彙總型 MeasureReport（JSON）；「下載工作量 CSV」可用 Excel 開啟。檔案只在本機產生。
7. RD01–RD06 是示範代碼。請勿輸入或上傳病人資料、院內紀錄或憑證。輸入只保留在當前頁面，不送出、不儲存；頁面以內容安全政策（CSP）封鎖所有對外連線。

DHI 2.0 已在 HIMSS26 APAC 預覽（五大面向、AI 融入各面向、「AI 賦能人力」獨立成面向），評量項目仍在制定中，本頁仍以現行四面向對照。

本頁是展示工具，不是 HIMSS 官方工具、院內作業系統或正式評分。參考：[HIMSS Digital Health Indicator](https://www.himss.org/maturity-models/digital-health-indicator/)。
