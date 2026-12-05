---
schema_version: "1.0.0"
id: "entity-x-view"
type: "entity"
title: "X-View 集中報表"
summary: "跨 AgileLink、DefenseTrust、Traffic Shaper 的集中管理報表與 AI 情資報告說法。"
language: "zh-TW"
status: "source_reported"
created: "2026-11-01"
updated: "2026-12-05"
sources: ["official-news-020", "official-news-022", "official-news-024", "official-news-032", "official-news-039", "official-news-041", "official-news-044", "datasheet-agilelink", "datasheet-defensetrust", "datasheet-trafficshaper"]
related: ["entity-defensetrust", "entity-agilelink", "entity-trafficshaper", "issue-translation-differences", "synthesis-datasheet-spec-summary"]
---

# X-View 集中報表

## 來源支持的說法

- [news/24](../sources/official-news-024.md)（2025-05）稱 X-View 蒐集 AgileLink、DefenseTrust、Traffic Shaper、SD-WAN 的資料，支援 PDF／CSV／HTML 匯出；同篇把 X-View 列為六大解決方案之一。
- [news/20](../sources/official-news-020.md) 稱 X-View 報表可依日／週／月／年查詢用戶、群組活動與阻斷紀錄。
- [news/39](../sources/official-news-039.md) 稱 [AgileLink](agilelink.md) 內建 X-View 報表；[news/41](../sources/official-news-041.md) 稱 X-View 內建 AI 情資分析報告；[news/44](../sources/official-news-044.md) 把 X-View 報表列為 AgileLink 與 Traffic Shaper 的價值之一。
- [news/32](../sources/official-news-032.md)（2025-09）的七大解決方案另列「AI 情資報告分析報表」，可生成 PDF／WORD／Markdown；與 X-View 的關係未明說。
- COMPUTEX 2025 講座 5/22 主題為 X-View 集中管理報表，見 [news/22](../sources/official-news-022.md)。
- 2026 年三份型錄（[AgileLink](../sources/datasheet-agilelink.md)、[DefenseTrust](../sources/datasheet-defensetrust.md)、[TrafficShaper](../sources/datasheet-trafficshaper.md)）的規格表都有「X-View 統計分析報表（內建，WebUI），支援管理者自定義資料搜尋條件」區塊，內容為即時數據儀表（Top 10 應用服務／用戶／訪問網站等）、歷史數據報表（排程自動與手動報表）、連線紀錄、系統日誌與資料備份。歷史報表另含各產品專屬項目：AgileLink 有 GTC 報表，DefenseTrust 有情報命中日誌。匯出格式 AgileLink 與 DefenseTrust 為 PDF／Excel／CSV／HTML，TrafficShaper 繁中版為 PDF／Excel／HTML（英文版多列 CSV）。型錄把 X-View 寫成各設備的內建報表，沒有提到跨設備集中管理。

## 限制

名稱與定位在不同年份、語言間不一致（產品、功能或內建報表）；[news/24](../sources/official-news-024.md) 有「X-Veiw」錯字。撰稿前請產品確認正式名稱與歸屬；三語差異見 [翻譯差異](../issues/translation-differences.md)。
