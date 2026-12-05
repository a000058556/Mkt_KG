---
schema_version: "1.0.0"
id: "datasheet-agilecloud"
type: "source"
title: "AgileCloud Data Sheet（檔名日期 2026-08-27）"
summary: "AgileCloud 產品型錄：集中化監控告警、雲端報表、AI 流量分析與異常偵測說明，以及 1~20 台設備的 VM 配置參考。"
language: "zh-TW"
status: "source_reported"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-agilecloud"]
related: ["entity-cloud-platforms", "entity-agilelink", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-002", "human-2026-12-05-007", "issue-datasheet-review-checklist"]
---

# AgileCloud Data Sheet（檔名日期 2026-08-27）

## 來源與時間

- 繁中（主要版本）：[PDF](../../raw/datasheet/%28TW%29AgileCloud_datasheet_260827.pdf)，1 頁。頁面上沒有印日期；檔名標 260827。
- 英文：[PDF](../../raw/datasheet/%28EN%29AgileCloud_datasheet_260907.pdf)，1 頁，檔名標 260907（比繁中檔晚 11 天）。
- 登錄紀錄：[manifest](../../raw/datasheet/2026-12-05/datasheet-agilecloud/r1.json) `/variants/zh-TW`、`/variants/en`。
- 使用者於 2026-12-05 放入 `raw/datasheet/` 並要求 Ingest；原始發布管道與網址未提供。因頁面無日期，登錄表的發布日期為 null，檔名日期只作版本線索。
- 繁中版已逐頁閱讀（文字與版面）。**英文版只用文字擷取結果比對，沒有檢視版面**。

## 內容摘要

標題為「AI-Powered WAN Usage Analysis／企業級 AI 雲端監控與告警服務」。側欄 Features 三項：雲端集中化監控與報表管理、設備即時狀態監控與智慧告警、AI 驅動 WAN 流量與使用分析。

- **定位**：AI 驅動的雲端網路與資安管理平台，整合 WAN 管理、流量分析告警。小標「提前知道問題、即時處理異常、用數據做對決策」。
- **1. 集中化監控與告警管理**：跨設備、跨據點的集中化監控與告警，涵蓋網路狀態、資安事件與硬體健康（CPU、風扇、電源供應器）。
- **2. 雲端報表與資安治理**：集中化報表管理與分析；原文稱可「建立可量化的資安治理與合規管理體系」。
- **3. AI 智慧流量分析與預測**：以 AI 分析 WAN 使用情況與流量行為，識別網路瓶頸、異常流量與潛在風險，並提供趨勢預測與最佳化建議。
- **異常流量偵測功能**：系統週期性觀察 WAN 流量行為，加速識別異常流量，協助 IT 定位可疑連線與潛在攻擊行為。
- **架構圖**：AgileCloud 上接兩台 AgileLink 與一台 AgileLink OT，下方經 L3 Switch 連到 Data flow 與 OA Office Environment。圖中沒有 DefenseTrust 或 TrafficShaper。

## 規格表

| 設備數量 | VM 配置參考 | 接收資料的最低頻寬需求 | 備註 |
|---|---|---|---|
| 1~20 | CPU 20 core；記憶體 64G；硬碟容量以每個用戶 (IP) 每天 5M 計算＋預留空間 (4T)；支援 VM 平台 VMware（建議版本 ESXI 6.5）、Proxmox VE（建議版本 9.2） | 100M | 硬碟容量依總用戶人數與資料保存時間決定。範例：5M × 10,000 用戶 × 360 天 = 18T，加預留 4T，設定 22T |

## 英文版差異（文字擷取比對）

內容結構與數值一致（20 core、64 GB、5 MB per user per day、4 TB、100M、ESXi 6.5、Proxmox VE 9.2、22 TB 範例）。未發現數值差異。

## 時效與限制

- **規格數字已核准為現行宣稱**（[使用者確認](human-2026-12-05-007.md)，2026-12-05），並列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；發布前須由人員對照最新型錄確認。宣傳措辭不在核准範圍。
- **本型錄將改版**（[使用者確認](human-2026-12-05-002.md)，2026-12-05，五份型錄都會改版）；時程與修改內容未定，以下內容是改版前的版本。
- 規格表是「VM 配置參考」，代表 AgileCloud 以 VM 形式部署在客戶環境；型錄沒有說明是否另有 UGUARD 代管的雲端服務、授權方式或價格。
- 架構圖只畫 AgileLink／AgileLink OT，型錄沒有說明是否支援其他產品線。
- 「趨勢預測」「精準決策」「合規管理體系」沒有驗證條件或對應標準，不能寫成合規保證。
- 規格表只有 1~20 台設備一個級距，超過 20 台的配置未說明。

## 整合去向

[DefenseCloud 與 AgileCloud](../entities/cloud-platforms.md)、[AgileLink](../entities/agilelink.md)、[產品規格總覽](../syntheses/datasheet-spec-summary.md)；待確認事項見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。
