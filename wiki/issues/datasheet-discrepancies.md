---
schema_version: "1.0.0"
id: "issue-datasheet-discrepancies"
type: "issue"
title: "待確認：Data Sheet 語言版本差異與不符核准口徑的說法"
summary: "五份型錄的差異與不符核准口徑的說法；改版、AL-300B 兩款機型、TS-100A 以繁中為準、DefenseCloud 以服務網站為準已確認，其餘英文版差異與規格核准仍待確認。"
language: "zh-TW"
status: "needs_review"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-agilelink", "datasheet-defensetrust", "datasheet-trafficshaper", "datasheet-agilecloud", "datasheet-defensecloud", "human-2026-11-01-002", "human-2026-11-01-005", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-003", "official-defensecloud-site", "human-2026-12-05-004", "human-2026-12-05-007", "human-2026-12-05-008"]
related: ["issue-threat-intel-figures", "issue-translation-differences", "issue-time-sensitive-claims", "synthesis-datasheet-spec-summary", "entity-agilelink", "entity-defensetrust", "entity-trafficshaper", "entity-cloud-platforms", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-003", "official-defensecloud-site", "human-2026-12-05-004", "issue-datasheet-review-checklist", "human-2026-12-05-008"]
---

# 待確認：Data Sheet 語言版本差異與不符核准口徑的說法

2026-12-05 Ingest 五份產品型錄（ingest-004）時發現的問題。依 [決策 Q8](../../docs/DECISIONS.md)，Wiki 採用繁中版數值；但以繁中為準只決定採用哪個版本，不代表繁中數值已被確認正確。規格差異若是英文版才對，繁中型錄就需要更正。

## 1. 與核准口徑不一致（DefenseTrust 型錄）

[DefenseTrust 型錄](../sources/datasheet-defensetrust.md)（2026-10-05）第 1 頁的說法，與 2026-11-01 使用者確認的 [情資數字口徑](threat-intel-figures.md) 對照：

| 型錄寫法 | 核准口徑 | 處置 |
|---|---|---|
| 情資資料庫「每天更新」「全球情資，每日更新」 | 情資最晚每小時更新；DefenseTrust 每 3 分鐘請求（[澄清](../sources/human-2026-11-01-002.md)） | 新稿用核准口徑 |
| 「誤報率近乎零」「對惡意 IP 的阻擋近乎零誤判」 | 不可使用（[確認](../sources/human-2026-11-01-005.md)） | 新稿不得引用 |
| 「業界最快」「最全面」 | 未經確認，不建議使用 | 新稿不得引用 |
| 「防禦零時差攻擊」 | 絕對化措辭，見 [時效及宣稱事項](time-sensitive-claims.md) | 保留條件或不用 |
| 攔截超過 80% 已知惡意網站；情資 1,000,000~1,200,000 | 一致 | 可用 |

型錄日期早於使用者確認，所以這不是新矛盾，而是型錄尚未跟上。[決策 Q10](../../docs/DECISIONS.md)「舊文章不修改」針對的是官網既有文章；型錄是仍在發送的銷售文件，**已確認（2026-12-05）**：[使用者確認](../sources/human-2026-12-05-001.md)「型錄會改版」，並 [進一步確認](../sources/human-2026-12-05-002.md)「五份型錄都會改版」（`claim-datasheets-revision-all`），不比照不修改。改版時程與內容未確認；改版前，本 Wiki 把這些句子視為歷史來源用語，新稿不得引用。新版型錄到手後以新 raw 快照重新 Ingest。

## 2. 繁中與英文版規格不同

| 產品 | 項目 | 繁中版 | 英文版 |
|---|---|---|---|
| [AgileLink](../sources/datasheet-agilelink.md) | 入門機型名稱 | AL-300B_OT | AL-300B |
| | GbE RJ45／GbE SFP／2.5GbE RJ45 | 2／2／2 | 6／–／– |
| | Form Factor | DIN-rail | Desktop |
| | 電源 | 9 to 36V DC | 40W single power supply |
| | 工作溫度 | -40°C to +70°C | 0°C to +45°C（與其他機型同列） |
| | Concurrent SSL VPN 帳號數 | – | 20 |
| | Client-based SSL VPN 支援作業系統 | –（其他機型有） | 全機型 |
| [TrafficShaper](../sources/datasheet-trafficshaper.md) | TS-100A GbE RJ45／(Bypass 組數) | 6／(1) | 6／(2) |
| | TS-100A GbE SFP | – | 2 |
| | 歷史報表匯出格式 | PDF、Excel、HTML | PDF／Excel／CSV／HTML |
| | 2FA 功能列 | 無 | 有 |
| | RBAC 註記 | 三階層並支援限定管理內容 | IP/MAC scanning over Layer3 |

AgileLink 兩版的效能數字相同（4 Gbps、300 Mbps、1,000K、50K、60 條隧道），只有硬體形態不同，**已確認（2026-12-05）**：[使用者確認](../sources/human-2026-12-05-001.md) AL-300B 與 AL-300B_OT 是兩款機型（`claim-agilelink-al300b-models`），繁中版列 AL-300B_OT、英文版列 AL-300B，不是翻譯錯誤。上表 AgileLink 各列因此是兩款機型的規格對照。兩款的規格數值仍是型錄說法；是否都在銷售、各語言型錄是否會同時列出兩款未確認。TrafficShaper 的 TS-100A 兩列經 [使用者確認](../sources/human-2026-12-05-003.md)（2026-12-05）以繁中版為準（`claim-trafficshaper-ts100a-spec`）；匯出格式、2FA 列與 RBAC 註記仍待確認。

## 3. 型錄之間與型錄內部的口徑差異

- **應用程式管理類別**：AgileLink 寫 (9,100±)，TrafficShaper 與 DefenseTrust 寫 (10,000±)。是否共用同一特徵庫未說明。
- **情資種類**：DefenseTrust 型錄側欄「19 種類威脅情資」，同份規格表「情資類別 (15+)」。既有文章有「19 種惡意檢測引擎」「13 類」等說法，見 [情資數字](threat-intel-figures.md)。**已確認（2026-12-05）**：[使用者確認](../sources/human-2026-12-05-008.md) 以 15+ 為主。
- **流量管控規則**：AgileLink 與 TrafficShaper 列有「自訂降速、多階段加倍懲罰、國別阻斷與限流」與「AI 分配」，DefenseTrust 沒有。可能是產品差異，未確認。
- **DefenseTrust 工作模式** 寫 Inline／Mirror；TrafficShaper 寫橋接 (Inline)／旁接 (SPAN)。用詞不同，是否同義未說明。
- **GTC 支援記錄類型**：型錄列 PTR、不列 AAAA；[news/7](../sources/official-news-007.md) 有 AAAA，[news/39](../sources/official-news-039.md) 無 PTR。見 [GTC](../concepts/global-traffic-collaboration.md)。

## 4. 價格與版本時效（DefenseCloud、AgileCloud）

- [DefenseCloud 型錄](../sources/datasheet-defensecloud.md) 繁中版（2026-04-23）列 NT$299／599／2600／5200 月訂閱價；較晚的日文版（2026-05-12）不列價格。繁中檔名沒有日期，無法確認是否為最新版。**已確認（2026-12-05）**：[使用者確認](../sources/human-2026-12-05-003.md) 價格與詳細規格以服務網站為準（`claim-defensecloud-site-authority`）。[服務網站快照](../sources/official-defensecloud-site.md) 當日為 USD 9／18／80／160，額度與型錄相同；型錄 NT$ 價格不作現行依據。[使用者確認](../sources/human-2026-12-05-004.md) 台灣客戶同樣付 USD。
- DefenseCloud 型錄是五份中最舊的；之後 DefenseTrust 型錄（2026-10）的情資數量寫 100～120 萬，DefenseCloud 截圖畫面約 160～170 萬，兩者是不同時間、不同口徑的數字，不要互相換算。
- [AgileCloud 型錄](../sources/datasheet-agilecloud.md) 頁面沒有日期，繁中檔名 260827、英文檔名 260907。規格表建議 VMware ESXi 6.5，版本偏舊；型錄未說明是最低版本還是建議版本以外也支援。**待確認：部署形態（客戶自建 VM 或代管）、支援的產品線、超過 20 台設備的配置。**

## 5. 絕對化與未定義的措辭

- AgileLink「確保語音、視訊與關鍵應用不中斷、不延遲」：沒有切換時間或 SLA。
- AgileLink GSLB 標示 Coming Soon：不可寫成已提供，上市時間未知。
- TrafficShaper「AI Bandwidth」「AI 分配」、AgileCloud「AI 智慧流量分析與預測」「合規管理體系」：沒有機制或驗證說明。
- DefenseCloud「IP 洗白機制（1 小時）」：運作方式未說明；日文版譯為 IP 白名單登錄功能。

## 6. 原文瑕疵（僅記錄）

DefenseTrust：「Porxy代理」「追朔查詢」「獵補系統」。AgileLink：「Agilelink」「頻寛」「：：」。DefenseCloud：版權列「PTE,. LTD.」；日文版殘留中文「無限制」。

## 需要使用者決定

1. ~~型錄是否改版~~：已確認五份型錄都會改版（2026-12-05）；時程與內容未定。
2. ~~AL-300B 與 AL-300B_OT~~：已確認是兩款機型（2026-12-05）。TS-100A 已確認以繁中版為準（2026-12-05）。
3. ~~DefenseCloud 月訂閱價格~~：已確認以服務網站為準（2026-12-05）；引用前重新查網站。
4. ~~型錄規格數字是否核准~~：已核准為現行宣稱（2026-12-05），並列入 [人工審核確認清單](datasheet-review-checklist.md)，發布前須人工確認。

規格整理見 [產品規格總覽](../syntheses/datasheet-spec-summary.md)；官網文章的翻譯差異另見 [翻譯差異](translation-differences.md)。

## 型錄的國家數

[DefenseCloud 型錄](../sources/datasheet-defensecloud.md) 寫「平台已涵蓋 224 個國家」；[使用者確認](../sources/human-2026-12-05-004.md)（2026-12-05）核准口徑已更新為 227，型錄改版時應一併更新。

## 改版前的使用方式

[使用者確認](../sources/human-2026-12-05-002.md)（2026-12-05）五份型錄都會改版。本頁第 2 至第 6 節的差異與瑕疵可作為改版時的檢查清單；新版型錄到手後以新 raw 快照重新 Ingest，逐項對照是否已修正。改版前引用任何型錄規格都要註明型錄日期。
