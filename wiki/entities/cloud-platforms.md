---
schema_version: "1.0.0"
id: "entity-cloud-platforms"
type: "entity"
title: "DefenseCloud 與 AgileCloud"
summary: "DefenseCloud 情資雲與訂閱方案、AgileCloud 雲端監控的來源說法；DefenseCloud 價格以服務網站為準、以 USD 計價（台灣客戶亦同），情資涵蓋 227 國。"
language: "zh-TW"
status: "source_reported"
created: "2026-11-01"
updated: "2026-12-05"
sources: ["official-news-045", "official-news-017", "official-news-018", "official-news-020", "official-news-041", "official-news-046", "official-news-048", "official-news-054", "official-news-055", "external-37c35327340f", "external-b7bcc1e07edf", "datasheet-defensecloud", "datasheet-agilecloud", "datasheet-defensetrust", "human-2026-12-05-002", "human-2026-12-05-003", "official-defensecloud-site", "human-2026-12-05-004", "human-2026-12-05-005", "human-2026-12-05-006", "human-2026-12-05-007", "human-2026-12-05-009", "human-2026-12-05-010", "human-2026-12-05-011"]
related: ["entity-uguard", "concept-threat-intelligence", "entity-defensetrust", "issue-threat-intel-figures", "event-computex-2026", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "entity-agilelink", "human-2026-12-05-002", "human-2026-12-05-003", "official-defensecloud-site", "human-2026-12-05-004", "human-2026-12-05-005", "human-2026-12-05-006", "issue-datasheet-review-checklist", "human-2026-12-05-009", "human-2026-12-05-010", "human-2026-12-05-011"]
---

# DefenseCloud 與 AgileCloud


## DefenseCloud

- 角色：UGUARD 自建情資雲與獵捕系統，以蜜罐與欺敵技術誘導攻擊者、蒐集情資，整合開源與第三方情資後匯入 [DefenseTrust](defensetrust.md)（[news/17](../sources/official-news-017.md)、[news/18](../sources/official-news-018.md)、[news/20](../sources/official-news-020.md)）。[news/41](../sources/official-news-041.md)、[news/46](../sources/official-news-046.md) 稱其為 SaaS 威脅情資服務平台。
- 訂閱方案（[news/46](../sources/official-news-046.md)，2026-04）：個人／小型企業「查詢月訂閱制」Pro 套餐（稱每小時更新）；企業版 Enterprise_Custom 完全客製化 TI 雲端服務、「依需求提供無限制資料量」，洽業務。媒體同稿見 [iThome PR](../sources/external-37c35327340f.md)。
- 服務形式（[news/54](../sources/official-news-054.md)，2026-06）：全球情資即時查詢、結合 DefenseTrust、訂閱制情資服務、情資買斷／年度服務；媒體以「發表 DefenseCloud 與 Defense Trust 整合方案」報導，見 [資安人](../sources/external-b7bcc1e07edf.md)。
- 覆蓋：「224 個國家（與地區）」（[news/46](../sources/official-news-046.md)、[news/54](../sources/official-news-054.md)、[news/55](../sources/official-news-055.md)）。經使用者確認，情資最晚每小時更新，DefenseTrust 每 3 分鐘請求一次（[澄清](../sources/human-2026-11-01-002.md)）；最新情資保持在百萬筆等級（[確認](../sources/human-2026-11-01-003.md)）。國家數經 [使用者確認](../sources/human-2026-12-05-004.md)（2026-12-05）更新為 **227 個國家**（原 224，[舊確認](../sources/human-2026-11-01-005.md)），見 [情資數字](../issues/threat-intel-figures.md)。
- 型錄（[DefenseCloud 型錄](../sources/datasheet-defensecloud.md)，繁中 2026-04-23、日文 2026-05-12）：月訂閱分 Basic、Basic+、Pro、Pro+ 四級，每日查詢上限 50／100／500／1,000，Pro 以上才有 API（情資清單 50,000／100,000 筆、每日可取得 30 次）；企業版分 Enterprise M／L／XL／Custom，情資資料集上限 30 萬／50 萬／100 萬／無限制（客製化），API 30 次／天。繁中版列有 NT$299／599／2600／5200（每 30 天）的價格，日文版沒有價格；**價格是否現行未確認**。依據：繁中 PDF 第 2 頁方案卡片。
- 企業方案（[服務網站](../sources/official-defensecloud-site.md)，2026-12-05 登入企業帳號檢視訂閱頁）：Enterprise-M／L／XL／Cus，每日查詢皆無限制、皆含 API、清單每日可取用 30 次、購買年數 1 年；API 情資清單取得筆數 300,000／500,000／1,000,000／無限制，與型錄相同。**網站沒有列企業方案價格**，報價洽業務；採申請、管理員審核、啟用序號開通。經 [使用者確認](../sources/human-2026-12-05-009.md)（2026-12-05）**額度核准為現行宣稱、報價寫「洽業務」**（`claim-defensecloud-enterprise-limits`、`claim-defensecloud-enterprise-pricing`）；不得寫出或推算企業方案金額。額度仍以網站為準，引用前重新查網站。另經 [使用者確認](../sources/human-2026-12-05-010.md)（2026-12-05）：客製級距對外名稱用 **Enterprise Custom**（不寫網站介面的 Enterprise-Cus）；年期**以 1 年為主**，是否有其他年期未確認。其餘三級也 [以型錄寫法為主](../sources/human-2026-12-05-011.md)：**Enterprise M、Enterprise L、Enterprise XL**（空格，不加連字號）。
- 型錄另列「買斷式情資查詢透過 API 以 JSON 格式整合」「可整合至 SIEM 平台」「IP 洗白機制（1 小時）」；後者運作方式未說明。[DefenseTrust 型錄](../sources/datasheet-defensetrust.md) 把獵捕系統標為「DefenseCloud (Asia-Japan) Hunting System（亞洲獵捕系統）」。
- **現行價格與規格以服務網站為準**（[使用者確認](../sources/human-2026-12-05-003.md)，2026-12-05）。[服務網站快照](../sources/official-defensecloud-site.md)（2026-12-05）的月訂閱為 Basic USD 9、Basic+ USD 18、PRO USD 80、PRO+ USD 160（每 30 天、自動續訂），額度與型錄相同；型錄的 NT$ 價格不作現行依據；[使用者確認](../sources/human-2026-12-05-004.md) **台灣客戶同樣付 USD**。企業方案在網站上採企業帳號審核、申請與啟用序號，額度未公開。網站另載明訂閱後不退款、每日額度於台北時間 00:00 重置。引用價格前請重新查網站並註明日期。
- 網站類別標籤中的「X-Force」經 [使用者說明](../sources/human-2026-12-05-005.md)（2026-12-05）是**尚未歸類的情資加上台灣本地情資來源**；引用類別統計時不要寫成第三方廠商的情資。[使用者確認](../sources/human-2026-12-05-006.md) X-Force 名稱**可對外提及**，但未確認任何合作或授權關係。

## AgileCloud

[合作公告](../sources/official-news-045.md) 的 Jason Yen 引言把 AgileCloud 描述為雲端管理平台；[news/48](../sources/official-news-048.md)（COMPUTEX 2026）稱其為 AI 驅動的雲端監控平台，提供跨據點雲端報表與硬體異常智慧告警。見 [COMPUTEX 2026](../events/computex-2026.md)。

型錄（[AgileCloud 型錄](../sources/datasheet-agilecloud.md)，檔名日期 2026-08-27）稱其為「企業級 AI 雲端監控與告警服務」，三項功能是集中化監控與告警管理（含 CPU、風扇、電源供應器的硬體健康）、雲端報表與資安治理、AI 智慧流量分析與預測，另有異常流量偵測。規格表是 VM 配置參考：1~20 台設備建議 CPU 20 core、記憶體 64G、最低頻寬 100M，硬碟以每用戶 (IP) 每天 5M 加預留 4T 估算，支援 VMware 與 Proxmox VE。架構圖中被監控的設備是 [AgileLink](agilelink.md) 與 AgileLink OT。VM 配置數字經 [使用者確認](../sources/human-2026-12-05-007.md) 核准為現行宣稱，並列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)。型錄沒有說明是否支援其他產品、是否有代管服務或價格；「合規管理體系」「趨勢預測」沒有驗證條件。

## 證據邊界

2026-12-05 起型錄補上了方案表、價格與 VM 配置（見上兩節「型錄」段），但價格只見於 2026-04 的繁中版、時效未確認；現行套餐、資料量口徑與設備相容性仍是時間點的來源說法，撰稿前需產品確認，見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。[使用者確認](../sources/human-2026-12-05-002.md)（2026-12-05）DefenseCloud 與 AgileCloud 型錄都會改版，方案表與配置以新版為準。目前兩個平台仍共用本頁，資料增加後可拆頁並保留別名導向。關聯：[UGUARD](uguard.md)、[威脅情資](../concepts/threat-intelligence.md)。
