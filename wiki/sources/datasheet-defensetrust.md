---
schema_version: "1.0.0"
id: "datasheet-defensetrust"
type: "source"
title: "DefenseTrust Data Sheet（2026-10-05）"
summary: "DefenseTrust 產品型錄：情資平台說明、DefenseCloud 蜜罐與欺敵、DPDK 與 DT-1050／2120／3150 規格表；含與核准口徑不一致的「每天更新」「誤報率近乎零」。"
language: "zh-TW"
status: "source_reported"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-defensetrust"]
related: ["entity-defensetrust", "entity-cloud-platforms", "issue-threat-intel-figures", "issue-datasheet-discrepancies", "concept-ngfw-complement", "synthesis-datasheet-spec-summary", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-007", "issue-datasheet-review-checklist", "human-2026-12-05-008"]
---

# DefenseTrust Data Sheet（2026-10-05）

## 來源與時間

- 繁中（主要版本）：[PDF](../../raw/datasheet/%28TW%29DefenseTrust%20datasheet_261005.pdf)，2 頁，頁尾日期 Oct 05, 2026。
- 英文：[PDF](../../raw/datasheet/%28EN%29DefenseTrust%20datasheet_en_261005.pdf)，2 頁，頁尾日期 Oct 05, 2026。
- 登錄紀錄：[manifest](../../raw/datasheet/2026-12-05/datasheet-defensetrust/r1.json) `/variants/zh-TW`、`/variants/en`。
- 使用者於 2026-12-05 放入 `raw/datasheet/` 並要求 Ingest；原始發布管道與網址未提供。
- 繁中版已逐頁閱讀（文字與版面）。**英文版只用文字擷取結果比對，沒有檢視版面**，表格欄位對應以繁中版為準。
- 本文件日期早於 2026-11-01 的使用者確認（情資頻率、零誤判禁用），因此內含當時尚未修正的說法。

## 內容摘要：第 1 頁（產品說明）

標題為「New Generation Threat Management／新世代威脅情資管理平台」。側欄 Features 六項：IP／Domain 可信度、全球最新情資（19 種類威脅情資）、X-Forwarded-For (XFF)、獵補系統（原文用字）、AI 情資分析報告、即時比對／更新全球黑名單。

- **產品簡介**：提供「最全面的 IP 和 Domain 威脅資料庫」，有效攔截超過 80% 的已知惡意網站（網路釣魚、惡意軟體下載、殭屍網路、C&C 連線）；採 Inline 模式高速比較並減少網路延遲；原文寫情資資料庫「每天更新，是業界最快、誤報率近乎零」、完全自動化；內建硬體旁路與軟體旁路，減少設備或電源故障時的停機時間。
- **DefenseCloud 新世代情資雲**：蜜罐（honeypot）誘餌設置機制讓用戶端主動偵測潛在威脅；欺敵技術（deception technology）製造混亂網路環境、誘導攻擊者，便於 DefenseCloud 威脅情資獵捕系統識別未明攻擊。附圖標示「DefenseCloud (Asia-Japan) Hunting System（亞洲獵捕系統）」，流程圖註明來源為 Gartner〈Deception Should Be Part of Your Threat Detection Strategy〉（Pete Shoard）。
- **精準阻擋 & 全球情報快速更新**（三欄）：「全球情資，每日更新，協助企業做到防禦零時差攻擊」；整合全球最新情資來源；「對惡意 IP 的阻擋近乎零誤判」。
- **全新開發、高速處理效能**：採用 DPDK 開發以提高雙向轉發效能；全新 DB 與資料結構讓查詢更快。
- **強化資訊安全、提升防火牆效能**：稱可大幅降低 NGFW 資安工作負載；分析可疑流量的 IP 類別列出惡意網站、釣魚網站、惡意軟體、惡意中繼連線、Web 攻擊、殭屍網路。

## 內容摘要：第 2 頁（硬體規格表，繁中版）

表下註記：「效能多寡依據購買授權限制，本公司保留修改產品規格之權利而不另行通知」。

| 項目 | DT-1050 | DT-2120 | DT-3150 |
|---|---|---|---|
| Threat Protection Throughput | 36 Gbps | 72 Gbps | 122 Gbps |
| Routing Policy Throughput | 1 或 5 Gbps* | 10 或 20 Gbps* | 30 或 50 Gbps* |
| 同時連線數（最大） | 8,000K | 10,000K | 16,000K |
| 新建連線數（每秒） | 800K | 1000K | 1600K |
| GbE RJ45 埠／（內建硬體 Bypass 組數） | 12 (4) | 8 (2) | 8 (2) |
| GbE SFP 埠 | 6 | 2 | 2 |
| 10 GbE SFP+ 埠／（Bypass 組數） | – | 2 (1) | 4 (2) |
| 40 GbE QSFP+ 埠 | – | – | 2 |
| 100 GbE QSFP28 埠 | – | – | – |
| USB 埠／Console Ports | 2／1 | 2／1 | 2／1 |
| 可擴充槽數 | 1 | 1 | 0 |
| 儲存空間（報表） | 500 GB | 1 TB | 2 TB |
| Form Factor | 1U Rackmount | 1U Rackmount | 1U Rackmount |
| 電源供應 | 300W single | 400W 1U redundant | 400W 1U redundant |

全機型共通的功能列：

- 全球威脅情報數量 (IP, Domain) 即時更新：**1,000,000~1,200,000**。
- 威脅情報匯入方式：API／Import List for CSV。
- 應用識別：APP／URL／SaaS／Custom；第七層流量管控：Fixed／Dynamic／Blocking／Services bind to user。
- X-Forwarded-For (XFF) 支援；RADIUS 認證。
- AI 情資分析報表匯出格式：PDF／CSV／Markdown。
- 情資類別 (15+)：垃圾郵件、釣魚網站、殭屍網路、惡意軟體、C&C 伺服器、掃瞄器節點、Proxy 代理、Web 攻擊等。
- 情資防禦雲：蜜罐與欺敵系統＆DefenseCloud 追溯查詢 IP／URL／Domain 資料。
- 自動應用程式更新：APP／URL／Geo IP／Threat Intelligence。
- 工作模式：Inline／Mirror。
- 頻寬流量及行為管控：應用程式管理類別 (10,000±)、網頁管理類別 (64+)；流控與累計限制（無「AI 分配」與「自訂降速」字樣）。
- X-View 統計分析報表（內建，WebUI）：即時儀表、歷史報表（含情報命中日誌，匯出 PDF／Excel／CSV／HTML）、連線紀錄、系統日誌、資料備份。

## 英文版差異（文字擷取比對）

- 繁中「全球情資，每日更新」在英文版為「Close to real-time updates on global threat intelligence」；繁中「防禦零時差攻擊」在英文版為「defend against known zero-day attacks」。
- 英文簡介把「near-zero false positives」歸因於「UGUARD's proprietary Threat Analysis engine」，繁中無此句；英文版未提旁路機制。
- 應用類別範例英文版列 PPStream、Databases，繁中列 ChatGPT；網頁類別範例也不同。
- 規格數值（效能、情資數量、介面）在可辨識範圍內一致。

## 時效與限制

- **規格數字已核准為現行宣稱**（[使用者確認](human-2026-12-05-007.md)，2026-12-05），並列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；發布前須由人員對照最新型錄確認。宣傳措辭不在核准範圍。
- **本型錄將改版**（[使用者確認](human-2026-12-05-002.md)，2026-12-05，五份型錄都會改版）；時程與修改內容未定，以下內容是改版前的版本。
- 「每天更新」「業界最快」「誤報率近乎零」「近乎零誤判」與 [核准口徑](../issues/threat-intel-figures.md) 不一致：經使用者確認的說法是「情資最晚每小時更新、DefenseTrust 每 3 分鐘請求」，且「零誤判／誤報率近乎零」不可使用。本文件這些句子只保留為來源紀錄，新稿不要引用；經 [使用者確認](human-2026-12-05-001.md)（2026-12-05）型錄會改版，時程未定；見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。
- 「攔截超過 80% 已知惡意網站」與核准口徑一致；「1,000,000~1,200,000」與核准的「百萬筆等級」一致。
- 側欄寫「19 種類威脅情資」，規格表寫「情資類別 (15+)」，兩個數字同頁不一；經 [使用者確認](human-2026-12-05-008.md)（2026-12-05）以 15+ 為主。
- 「最全面」「防禦零時差攻擊」是絕對化措辭，沒有測試條件。
- 規格是 2026-10-05 版型錄的說法，原文自註可不另行通知修改。

## 原文瑕疵

- 「Porxy代理」（應為 Proxy）、「追朔查詢」（應為追溯）、「獵補系統」與內文「獵捕系統」用字不一。

## 整合去向

[DefenseTrust](../entities/defensetrust.md)、[DefenseCloud](../entities/cloud-platforms.md)、[情資數字](../issues/threat-intel-figures.md)、[補強 NGFW](../concepts/ngfw-complement.md)、[產品規格總覽](../syntheses/datasheet-spec-summary.md)。
