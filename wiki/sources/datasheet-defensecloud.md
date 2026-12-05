---
schema_version: "1.0.0"
id: "datasheet-defensecloud"
type: "source"
title: "DefenseCloud Data Sheet（繁中 2026-04-23／日文 2026-05-12）"
summary: "DefenseCloud 產品型錄：SaaS 情資查詢、結合 DefenseTrust、訂閱與買斷方案；繁中版列出 NT$ 月訂閱價格，日文版沒有價格。"
language: "zh-TW"
status: "source_reported"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-defensecloud"]
related: ["entity-cloud-platforms", "entity-defensetrust", "issue-threat-intel-figures", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-002", "human-2026-12-05-003", "official-defensecloud-site", "human-2026-12-05-004"]
---

# DefenseCloud Data Sheet（繁中 2026-04-23／日文 2026-05-12）

## 來源與時間

- 繁中（主要版本）：[PDF](../../raw/datasheet/%28TW%29DefenseCloud_datasheet.pdf)，2 頁，頁尾日期 Apr 23, 2026；檔名沒有日期。
- 日文：[PDF](../../raw/datasheet/%28JP%29DefenseCloud_datasheet_260512.pdf)，2 頁，頁尾日期 May 12, 2026。本批沒有英文版。
- 登錄紀錄：[manifest](../../raw/datasheet/2026-12-05/datasheet-defensecloud/r1.json) `/variants/zh-TW`、`/variants/jp`。
- 使用者於 2026-12-05 放入 `raw/datasheet/` 並要求 Ingest；原始發布管道與網址未提供。
- 兩個語言版本都已逐頁閱讀（文字與版面）。QR Code 未解碼；世界地圖截圖內的數字只記為截圖畫面。
- 本文件是五份型錄中最舊的一份（2026-04），早於 [news/46](official-news-046.md)（2026-04-29）數日，內容與該篇及 [news/54](official-news-054.md) 高度重疊。

## 內容摘要：第 1 頁

標題為「SaaS Threat Intelligence Cloud Platform／SaaS 威脅情資雲服務平台」。側欄 Features 五項：雲端 SaaS 威脅情資服務、Defense Trust 客戶情資分析、訂閱制情資查詢與更新、買斷式情資查詢透過 API 以 JSON 格式整合威脅情報、IP 洗白機制（1 小時）。

- **定位**：SaaS 服務平台，透過蜜罐獵捕系統即時更新威脅情資庫。
- **1. 全球威脅情資即時查詢**：提供 IP、網域的惡意情資即時查詢。
- **2. DefenseCloud 結合 Defense Trust**：結合 Defense Trust「威脅情資牆」，即時同步有效的威脅情資，協助判斷或阻擋惡意 IP、網域連線。
- **3. 訂閱制情資服務**：訂閱制威脅情資查詢與更新。
- **4. 情資買斷／年度服務**：可選「情資買斷」或「年度服務」，並可直接整合至 SIEM 平台。四個企業級距：Enterprise M（中型環境）、L（大型企業）、XL（高流量／高資安需求場景）、Custom（客製化情資策略與專屬資料源）。
- **全球威脅情資分布與風險洞察**：把「百萬筆攻擊來源」視覺化在世界地圖上；「平台已涵蓋 224 個國家，並持續更新全球情資」。截圖畫面顯示約 160 萬筆與 224（日文版截圖約 170 萬筆），是截圖當下的畫面，不是規格。
- **架構圖**：DefenseCloud 向 DefenseTrust「Update TI Database」，OA Office Environment 向 DefenseCloud「Query TI Details」。

## 內容摘要：第 2 頁（方案）

價值主張四則：主動識別風險、快速決策應變、資安成為競爭力、客製化情資雲與客戶現有情資庫整合。訂購方式：「月訂閱制」請至 DefenseCloud 平台訂購（附 QR Code）；企業版洽 UGUARD NETWORKS 業務。

**1. 個人方案／小型企業－查詢訂閱制（月）**。原文說明：「Pro 套餐」包含威脅情報更新機制（每小時更新一次），相當於每小時刷新一次 IP 白名單。

| 方案 | 價格（繁中版） | 每日查詢上限 | API 方案 | API 情資清單筆數 | API 情資每日可取得次數 |
|---|---|---|---|---|---|
| Basic | NT$299／30 天 | 50 | 否 | 0 | 0 |
| Basic+ | NT$599／30 天 | 100 | 否 | 0 | 0 |
| Pro（推薦） | NT$2600／30 天 | 500 | 是 | 50,000 | 30 |
| Pro+ | NT$5200／30 天 | 1,000 | 是 | 100,000 | 30 |

**2. 企業版方案**。原文說明：Enterprise Custom 是「完全客製化」的威脅情報 (TI) 雲端服務，整合企業自有與全球情資，依需求提供無限制資料量與 UGUARD TI 整合。

| 方案 | 適用 | 每日查詢上限 | 威脅情報 (TI) 資料集限制 | API 方案 |
|---|---|---|---|---|
| Enterprise M | 中型環境 | 無限制 | 30 萬 | 30 次／天 |
| Enterprise L | 大型企業 | 無限制 | 50 萬 | 30 次／天 |
| Enterprise XL | 高流量／高資安需求場景 | 無限制 | 100 萬 | 30 次／天 |
| Enterprise Custom（推薦） | 客製化情資策略與專屬資料源 | 無限制 | 無限制（客製化） | 30 次／天 |

企業版沒有列價格。

## 日文版差異

- **沒有價格**：日文版四張月訂閱卡片不含 NT$ 金額；方案數值（查詢上限、API 筆數與次數、企業版資料集 300,000／500,000／1,000,000）與繁中一致。卡片欄位為英文。
- 日文版頁尾日期晚 19 天（May 12, 2026）；聯絡方式只列電子郵件，沒有電話，也沒有 QR Code 與平台訂購說明。
- 標題為「脅威インテリジェンス検索サービス」（威脅情資查詢服務），沒有「SaaS 雲服務平台」字樣。
- 側欄「IP 洗白機制（1 小時）」在日文版為「IPホワイトリスト登録機能（1時間周期の更新）」（IP 白名單登錄功能）。
- 「百萬筆攻擊來源」在日文版為「数百万件」（數百萬件）。
- 日文版企業方案卡片殘留一處中文「無限制」。

## 時效與限制

- **本型錄將改版**（[使用者確認](human-2026-12-05-002.md)，2026-12-05，五份型錄都會改版）；時程與修改內容未定，以下內容是改版前的版本。
- **價格**：NT$ 金額只見於 2026-04-23 的繁中版，較晚的日文版已不列。價格是否仍為現行、是否含稅、是否適用台灣以外地區都沒有說明，經 [使用者確認](human-2026-12-05-003.md)（2026-12-05），價格與詳細規格以 [服務網站](official-defensecloud-site.md) 為準；網站當日為 USD 9／18／80／160，本型錄的 NT$ 價格不作現行依據（`claim-defensecloud-datasheet-pricing` 已改 superseded）。
- 「每小時更新一次」「百萬筆」與 [核准口徑](../issues/threat-intel-figures.md) 一致；「224 個國家」是當時的說法，核准口徑已於 2026-12-05 [更新為 227](human-2026-12-05-004.md)。
- 「IP 洗白機制（1 小時）」與「每小時刷新一次 IP 白名單」沒有解釋運作方式（是誤判 IP 的解除，還是白名單同步），不宜自行詮釋。
- 「即時」同步與查詢沒有延遲數據；與「最晚每小時更新」並用時，以核准口徑為準。
- Enterprise Custom 的「無限制資料量」是方案描述，不是效能保證。

## 原文瑕疵

- 版權列寫「PTE,. LTD.」（多一個逗號），繁中與日文版皆同。
- 正文寫法有 DefenseCloud／Defense Cloud、Defense Trust 等不一致。

## 整合去向

[DefenseCloud 與 AgileCloud](../entities/cloud-platforms.md)、[DefenseTrust](../entities/defensetrust.md)、[情資數字](../issues/threat-intel-figures.md)、[產品規格總覽](../syntheses/datasheet-spec-summary.md)；待確認事項見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。
