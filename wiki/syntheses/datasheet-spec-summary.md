---
schema_version: "1.0.0"
id: "synthesis-datasheet-spec-summary"
type: "synthesis"
title: "產品規格總覽：2026 年 Data Sheet"
summary: "把五份型錄的機型、效能級距、部署模式與共通功能並排，供撰稿查規格；數值為型錄說法，未經核准。"
language: "zh-TW"
status: "inferred"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-agilelink", "datasheet-defensetrust", "datasheet-trafficshaper", "datasheet-agilecloud", "datasheet-defensecloud", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-003", "official-defensecloud-site", "human-2026-12-05-007"]
related: ["entity-agilelink", "entity-defensetrust", "entity-trafficshaper", "entity-cloud-platforms", "entity-x-view", "issue-datasheet-discrepancies", "synthesis-messaging-timeline", "human-2026-12-05-001", "human-2026-12-05-002", "official-defensecloud-site", "issue-datasheet-review-checklist"]
---

# 產品規格總覽：2026 年 Data Sheet

本頁是 Agent 依五份型錄整理的對照，方便撰稿時查機型與級距。各欄數值出自來源頁轉錄的繁中版規格表；完整表格、英日差異與限制請看來源頁。硬體規格與 AgileCloud VM 配置的數字經 [使用者確認](../sources/human-2026-12-05-007.md)（2026-12-05）**核准為現行宣稱**，條件是列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)：型錄自註「效能依購買授權而定、規格可不另行通知修改」，發布前須由人員對照最新型錄確認。[使用者確認](../sources/human-2026-12-05-002.md)（2026-12-05）**五份型錄都會改版**，時程未定；本頁是改版前的版本，新版到手後需重新整理。

## 文件版本

| 產品 | 型錄日期 | 語言版本 | 來源頁 |
|---|---|---|---|
| DefenseCloud | 繁中 2026-04-23；日文 2026-05-12 | 繁中、日文 | [DefenseCloud 型錄](../sources/datasheet-defensecloud.md) |
| AgileCloud | 頁面無日期；檔名 2026-08-27（繁中）、2026-09-07（英文） | 繁中、英文 | [AgileCloud 型錄](../sources/datasheet-agilecloud.md) |
| AgileLink | 2026-09-16 | 繁中、英文 | [AgileLink 型錄](../sources/datasheet-agilelink.md) |
| TrafficShaper | 2026-09-16 | 繁中、英文 | [TrafficShaper 型錄](../sources/datasheet-trafficshaper.md) |
| DefenseTrust | 2026-10-05 | 繁中、英文 | [DefenseTrust 型錄](../sources/datasheet-defensetrust.md) |

## 硬體產品：機型與效能級距

| 產品 | 機型（由小到大） | 主要效能指標 | 同時連線數 | 部署／工作模式 |
|---|---|---|---|---|
| AgileLink | AL-300B_OT、AL-600B、AL-1000B、AL-3000B、AL-5000B、AL-6000B | WAN Throughput 4／6／20／40／60／80 Gbps | 1,000K～12,000K（最大理論值） | 路由／橋接；HA Active-Standby |
| DefenseTrust | DT-1050、DT-2120、DT-3150 | Threat Protection Throughput 36／72／122 Gbps | 8,000K～16,000K | Inline／Mirror；RJ45 與 SFP+ 內建硬體 Bypass |
| TrafficShaper | TS-100A、TS-1000A、TS-3000A、TS-5000A | Link Speed with Shaping 5／10／20／40 Gbps | 2,000K～10,000K | 橋接 (Inline)／旁接 (SPAN)；RJ45 與 SFP+ 內建硬體 Bypass |

三個產品的指標名稱不同（WAN Throughput、Threat Protection Throughput、Link Speed with Shaping），不能跨產品直接比大小。三者都另列「Routing Policy Throughput」，數值明顯較小且依授權分級（例如 AL-1000B 為 1 或 2 Gbps、DT-1050 為 1 或 5 Gbps、TS-1000A 為 1 或 2 Gbps）；型錄沒有解釋兩種 Throughput 的量測條件。這是整理時的觀察，寫稿引用任一數字前請向產品確認條件。

除 AL-300B_OT（DIN-rail）與 AL-6000B（2U）外，其餘機型皆為 1U Rackmount。AL-300B_OT 是唯一標示寬溫（-40°C to +70°C）與 DC 供電的機型；英文版同位置是另一款機型 AL-300B（Desktop，[使用者確認](../sources/human-2026-12-05-001.md) 兩者為不同機型），見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。

## 各產品型錄才有的重點

- **AgileLink**：STARLINK Dashboard（遮蔽圖、丟包率、延遲）、SLB 伺服器負載平衡（GSLB 為 Coming Soon）、GTC、DNSSEC、WarpTunnel VPN 隧道 60～660 條、SSL VPN (2FA) 帳號 50～1,000、BGP／OSPF、CEF／Syslog。
- **DefenseTrust**：全球威脅情報數量 1,000,000~1,200,000、情資類別 (15+)、情資匯入 API／CSV、XFF、AI 情資分析報表（PDF／CSV／Markdown）、蜜罐與欺敵系統。
- **TrafficShaper**：資產特徵資料庫 (600+)、IPAM、防止私接 DHCP、AAA 認證 (802.1X) 與多種帳號來源、訪客管理、跨三層 MAC 識別、終端管理。
- **AgileCloud**：以 VM 部署的集中監控、告警與報表；1~20 台設備建議 CPU 20 core、記憶體 64G、頻寬 100M。架構圖只畫 AgileLink。
- **DefenseCloud**：SaaS 情資查詢，月訂閱 Basic／Basic+／Pro／Pro+ 與企業版 M／L／XL／Custom；價格與詳細規格以 [服務網站](../sources/official-defensecloud-site.md) 為準（[使用者確認](../sources/human-2026-12-05-003.md)），2026-12-05 為 USD 9／18／80／160；型錄的 NT$ 價格不作現行依據。

## 三個硬體產品共通的功能

依三份規格表都出現的列：

- 應用識別（APP／URL／SaaS／自訂）與第七層流量管控（固定／動態／阻斷／使用者綁定服務）。
- 應用程式管理類別（AgileLink 9,100±；DefenseTrust、TrafficShaper 10,000±）與網頁管理類別 (64+)。
- 流控：保障／最大／預留、子通道、三級優先權、排程；流量或使用時間的日／週／月累計限制。
- [X-View](../entities/x-view.md) 統計分析報表（內建，WebUI）：即時儀表、歷史報表、連線紀錄、系統日誌、排程備份（FTP／SFTP／FTPS）。

這顯示三個產品共用同一套流量識別與報表基礎；「共用平台」是依規格表重疊所作的推論，型錄沒有明說。

## 使用提醒

- 引用任何規格數字時，在稿件查核表標示「發布前人工確認」，清單見 [人工審核確認清單](../issues/datasheet-review-checklist.md)。
- 效能數字引用時加上型錄日期與「依授權而定」，連線數若出自 AgileLink 要保留「理論值」。
- 不要引用 DefenseTrust 型錄的「每天更新」「誤報率近乎零」「業界最快」（五份型錄已確認都會改版），改用 [核准口徑](../issues/threat-intel-figures.md)。
- TS-100A 以繁中版為準（已確認）。DefenseCloud 價格引用前重新查服務網站。Coming Soon 功能與其餘語言版本差異在確認前不要對外使用，清單見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。
- 型錄日期落在 [訊息時間軸](messaging-timeline.md) 的 2026 年第二至第四季，可對照同期官網文章的說法。
