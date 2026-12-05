---
schema_version: "1.0.0"
id: "entity-defensetrust"
type: "entity"
title: "DefenseTrust"
summary: "整合情資比對、策略阻擋、部署與報表的來源說法，加上 2026-10 型錄的機型與規格；數字與絕對化用語另列待確認。"
language: "zh-TW"
status: "source_reported"
created: "2026-11-01"
updated: "2026-12-05"
sources: ["facebook-pfbid0AMmGpcRMbRVaJt5HDHR6Ap49giTEcmR8sXYGvPregZ75e8PrgB4LLGuPNoL3Ap1Vl", "official-news-045", "official-news-060", "official-news-005", "official-news-006", "official-news-012", "official-news-013", "official-news-017", "official-news-018", "official-news-020", "official-news-024", "official-news-034", "official-news-041", "official-news-054", "official-news-055", "official-news-058", "datasheet-defensetrust", "datasheet-defensecloud", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-004", "human-2026-12-05-005", "human-2026-12-05-006", "human-2026-12-05-007", "human-2026-12-05-008"]
related: ["human-2026-11-01-005", "human-2026-11-01-003", "human-2026-11-01-004", "human-2026-11-01-002", "concept-threat-intelligence", "issue-facebook-cta", "issue-time-sensitive-claims", "issue-promotion-language", "issue-threat-intel-figures", "concept-ngfw-complement", "concept-iso-27001", "entity-x-view", "entity-aaeon", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-004", "human-2026-12-05-005", "human-2026-12-05-006", "issue-datasheet-review-checklist", "human-2026-12-05-008"]
---

# DefenseTrust


## 來源支持的產品說法

[Facebook 貼文](../sources/facebook-threat-intelligence-update.md) 說明 IP／Domain 情資分類比對、依企業安全策略處理命中連線，以及由日誌觀察紀錄。這是來源敘述，不是本次功能驗測。見 [威脅情資](../concepts/threat-intelligence.md)。

[合作公告](../sources/official-news-045.md) 繁中版稱 DefenseTrust 為「新世代威脅情資管理平台，整合全球即時黑名單與情資來源」；英日版未翻譯此段，依 [決策 Q8](../../docs/DECISIONS.md) 以繁中為準，見 [語言差異](../issues/promotion-language.md)。來源沒有列出情資來源名稱、數量或更新頻率。

## 2024–2026 功能與定位

| 面向 | 來源說法 | 來源 |
|---|---|---|
| 定位 | 2024「新世代威脅管理」；2024-11「企業的威脅情資中心」；2025-11「次世代防火牆的好幫手」 | [news/6](../sources/official-news-006.md)、[news/13](../sources/official-news-013.md)、[news/34](../sources/official-news-034.md) |
| 情資 | 在 Defense Cloud 之上整合 OSINT 與第三方情資（如 X-Force）；蜜罐與欺敵技術獵捕。註：DefenseCloud 網站的「X-Force」分類經 [使用者說明](../sources/human-2026-12-05-005.md) 是尚未歸類的情資加台灣本地情資來源，與此處舊文章的說法分開看；X-Force 名稱 [可對外提及](../sources/human-2026-12-05-006.md) | [news/18](../sources/official-news-018.md)、[news/24](../sources/official-news-024.md)、[news/34](../sources/official-news-034.md)、[news/55](../sources/official-news-055.md) |
| 阻擋範圍 | 惡意網站、惡意下載、釣魚、殭屍網路、C&C；稱可判斷加密 SSL 連線 | [news/12](../sources/official-news-012.md)、[news/41](../sources/official-news-041.md)、[news/54](../sources/official-news-054.md) |
| 功能條列 | 19 種惡意檢測引擎、IP 洗白名單（1 小時）、Geo-IP 國別阻擋、DNS 攔截、XFF 代理 IP 解析、DGA 偵測、Domain Reputation | [news/41](../sources/official-news-041.md)、[news/55](../sources/official-news-055.md) |
| 部署 | Inline 模式、DPDK 封包轉發、Non-SQL 資料庫、硬體與軟體旁路 | [news/18](../sources/official-news-018.md)（[iThome PR 同稿](../sources/external-c8131160ce99.md)）、[news/41](../sources/official-news-041.md) |
| 內建管理 | 群組／用戶、安全策略、流量管理、黑白名單、憑證管理、Radius；[X-View](x-view.md) 報表與 AI 情資分析報告 | [news/17](../sources/official-news-017.md)、[news/20](../sources/official-news-020.md)、[news/41](../sources/official-news-041.md) |
| 硬體 | 搭載 AAEON FWS-7541 的來源說法 | [news/24](../sources/official-news-024.md)，見 [AAEON](aaeon.md) |
| 流程與日誌 | 情資更新→分類比對→命中→依策略阻擋；日誌可見命中紀錄與處理結果 | [news/58](../sources/official-news-058.md) |

適用客群在不同篇寫法不同：政府、醫療、大型企業內網（[news/34](../sources/official-news-034.md)），政府、金融、跨國企業、大型製造業（[news/41](../sources/official-news-041.md)）。與防火牆的關係見 [補強 NGFW](../concepts/ngfw-complement.md)；合規說法見 [ISO 27001](../concepts/iso-27001.md)。

經 [使用者澄清](../sources/human-2026-11-01-002.md)（2026-11-01）：DefenseTrust **每 3 分鐘請求情資**，情資**最晚每小時更新**；不可寫成情資每 3 分鐘更新。另經使用者確認：最新情資保持在**百萬筆等級**（[確認](../sources/human-2026-11-01-003.md)），**有效攔截超過 80% 已知惡意網站**是正確描述（[確認](../sources/human-2026-11-01-004.md)）。情資涵蓋國家數經 [使用者確認](../sources/human-2026-12-05-004.md)（2026-12-05）**更新為 227 個國家**（原 224）；「零誤判」「誤報率近乎零」**不可使用**（可能被過度解釋，[確認](../sources/human-2026-11-01-005.md)）。見 [情資數字](../issues/threat-intel-figures.md)。

## 跨來源的語氣差異

[合作公告](../sources/official-news-045.md) 及 [news/21](../sources/official-news-021.md)、[news/24](../sources/official-news-024.md) 使用「零時差防禦」，[news/5](../sources/official-news-005.md) 甚至寫「情資不受零時差攻擊」；Facebook 說法帶有「命中情資」及「依策略」條件。兩者可並存為不同文案表達，不能將前者擴張成攔截所有未知攻擊的技術保證。撰稿應保留條件，待產品負責人確認正式宣稱。

## 待確認

[CTA 連結](../issues/facebook-cta.md) 目的地不符；[修補快照](../sources/official-news-060.md) 的驗證中狀態尚無較新資料。品牌別名 Defense Trust 僅用於檢索歸一，引用原文時保留原有拼法。

## 型錄規格（2026-10-05 Data Sheet）

[DefenseTrust 型錄](../sources/datasheet-defensetrust.md) 列出機型與數值。**核准狀態**：規格數字經 [使用者確認](../sources/human-2026-12-05-007.md)（2026-12-05）核准為現行宣稱，但列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；型錄隨時可能變動，發布前須由人員對照最新型錄確認。宣傳措辭不在核准範圍。

- **機型**：DT-1050、DT-2120、DT-3150；Threat Protection Throughput 36／72／122 Gbps，同時連線數 8,000K／10,000K／16,000K，皆為 1U，RJ45 與 10G SFP+ 內建硬體 Bypass。依據：繁中 PDF 第 2 頁「硬體規格表」。
- **情資相關規格**：全球威脅情報數量 (IP, Domain) 1,000,000~1,200,000，與核准的「百萬筆等級」一致；情資匯入 API／CSV 清單；情資類別 (15+)；AI 情資分析報表匯出 PDF／CSV／Markdown；工作模式 Inline／Mirror。
- 型錄也列出應用識別、第七層流量管控、應用程式管理類別 (10,000±) 與內建 [X-View](x-view.md) 報表（含情報命中日誌）。
- 與 DefenseCloud 的關係：型錄稱蜜罐與欺敵系統由 DefenseCloud 獵捕系統提供，並可追溯查詢 IP／URL／Domain；[DefenseCloud 型錄](../sources/datasheet-defensecloud.md) 的架構圖是 DefenseCloud 向 DefenseTrust 更新情資庫。

**不可沿用的型錄句子**：型錄日期早於 2026-11-01 的使用者確認，仍寫「情資資料庫每天更新」「業界最快」「誤報率近乎零」「近乎零誤判」。新稿一律用上方核准口徑。經 [使用者確認](../sources/human-2026-12-05-001.md)（2026-12-05）型錄會改版（並 [確認](../sources/human-2026-12-05-002.md) 五份型錄都會改版），時程未定；新版到手前不要引用這些句子。型錄側欄寫「19 種類威脅情資」，規格表寫「情資類別 (15+)」；經 [使用者確認](../sources/human-2026-12-05-008.md)（2026-12-05）**以 15+ 為主**，上表舊文章的「19 種惡意檢測引擎」不作現行寫法。見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)；各產品並排見 [產品規格總覽](../syntheses/datasheet-spec-summary.md)。
