---
schema_version: "1.0.0"
id: "issue-datasheet-review-checklist"
type: "issue"
title: "人工審核確認清單：型錄規格數字"
summary: "已核准但發布前必須由人員對照最新型錄確認的規格數字；型錄隨時可能變動，本清單長期保持待審。"
language: "zh-TW"
status: "needs_review"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["human-2026-12-05-007", "datasheet-agilelink", "datasheet-defensetrust", "datasheet-trafficshaper", "datasheet-agilecloud", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-003", "human-2026-12-05-008", "human-2026-12-05-009", "official-defensecloud-site", "human-2026-12-05-010", "human-2026-12-05-011"]
related: ["synthesis-datasheet-spec-summary", "issue-datasheet-discrepancies", "entity-agilelink", "entity-defensetrust", "entity-trafficshaper", "entity-cloud-platforms", "writing-product-article"]
---

# 人工審核確認清單：型錄規格數字

## 規則

[使用者確認](../sources/human-2026-12-05-007.md)（2026-12-05）：型錄規格數字核准為現行宣稱，但要列為人工審核確認清單，因為型錄隨時都可能變動。

1. 下列數字可以寫進稿件，不必再標成「未核准」。
2. 稿件用到任何一項，查核表該列要寫「發布前人工確認」，並註明型錄日期。
3. 發布前由人員對照**最新版型錄**逐項確認；數字不同就以最新型錄為準，並通知知識庫更新。
4. 五份型錄 [已確認都會改版](../sources/human-2026-12-05-002.md)。新版到手後重新 Ingest，本清單逐項重審；重審前，清單上的數字只代表下表所列型錄日期的版本。
5. 引用時保留型錄的條件用語：帶 * 的數值「依購買授權而定」，AgileLink 連線數是「理論值」。

本頁狀態固定為 needs_review，是刻意的：它是一份長期有效的待審清單，不代表數字有疑問。

## AgileLink（型錄 2026-09-16）

來源：[AgileLink 型錄](../sources/datasheet-agilelink.md) 第 2 頁；宣稱 `claim-agilelink-datasheet-specs`。

| 確認 | 項目 | AL-300B_OT | AL-600B | AL-1000B | AL-3000B | AL-5000B | AL-6000B |
|---|---|---|---|---|---|---|---|
| ☐ | WAN Throughput | 4 Gbps | 6 Gbps | 20 Gbps | 40 Gbps | 60 Gbps | 80 Gbps |
| ☐ | Routing Policy Throughput | 300 Mbps | 600 Mbps | 1 或 2 Gbps* | 3 或 5 Gbps* | 8 或 10 Gbps* | 12、15 或 20 Gbps* |
| ☐ | 同時連線數（最大理論值） | 1,000K | 4,000K | 6,000K | 8,000K | 10,000K | 12,000K |
| ☐ | 新建連線數（每秒理論值） | 50K | 100K | 400K | 800K | 1,000K | 1,200K |
| ☐ | WarpTunnel VPN 隧道 | 60 | 120 | 240 | 360 | 480 | 660 |
| ☐ | SSL VPN 同時帳號數 | – | 50 | 200 | 300 | 500 | 1,000 |
| ☐ | 介面、外型、儲存、電源、工作溫度 | 見來源頁完整表格 | 同左 | 同左 | 同左 | 同左 | 同左 |

- ☐ AL-300B（英文版型錄所列，[已確認是另一款機型](../sources/human-2026-12-05-001.md)）：效能四項與 AL-300B_OT 相同；GbE RJ45 6 埠、Desktop、40W 電源、0°C to +45°C、SSL VPN 同時帳號 20。
- ☐ 應用程式管理類別 (9,100±)、網頁管理類別 (64+)。
- ☐ GSLB 仍標示 Coming Soon（上市後要更新寫法）。

## DefenseTrust（型錄 2026-10-05）

來源：[DefenseTrust 型錄](../sources/datasheet-defensetrust.md) 第 2 頁；宣稱 `claim-defensetrust-datasheet-specs`。

| 確認 | 項目 | DT-1050 | DT-2120 | DT-3150 |
|---|---|---|---|---|
| ☐ | Threat Protection Throughput | 36 Gbps | 72 Gbps | 122 Gbps |
| ☐ | Routing Policy Throughput | 1 或 5 Gbps* | 10 或 20 Gbps* | 30 或 50 Gbps* |
| ☐ | 同時連線數（最大） | 8,000K | 10,000K | 16,000K |
| ☐ | 新建連線數（每秒） | 800K | 1000K | 1600K |
| ☐ | 介面與 Bypass 組數、儲存、電源 | 見來源頁完整表格 | 同左 | 同左 |

- ☐ 全球威脅情報數量 (IP, Domain) 1,000,000~1,200,000（對外仍可用核准口徑「百萬筆等級」）。
- ☐ 情資類別 (15+)。型錄側欄另寫「19 種類威脅情資」；[使用者確認](../sources/human-2026-12-05-008.md)（2026-12-05）**以 15+ 為主**。
- ☐ 應用程式管理類別 (10,000±)、網頁管理類別 (64+)。

## TrafficShaper（型錄 2026-09-16，繁中版）

來源：[TrafficShaper 型錄](../sources/datasheet-trafficshaper.md) 第 2 頁；宣稱 `claim-trafficshaper-datasheet-specs`。TS-100A [以繁中版為準](../sources/human-2026-12-05-003.md)。

| 確認 | 項目 | TS-100A | TS-1000A | TS-3000A | TS-5000A |
|---|---|---|---|---|---|
| ☐ | Link Speed with Shaping | 5 Gbps | 10 Gbps | 20 Gbps | 40 Gbps |
| ☐ | Routing Policy Throughput | 100 或 300 Mbps* | 1 或 2 Gbps* | 3 或 5 Gbps* | 10 或 20 Gbps* |
| ☐ | 同時連線數 | 2,000K | 6,000K | 8,000K | 10,000K |
| ☐ | 新建連線數／秒 | 100K | 600K | 1,000K | 1,500K |
| ☐ | GbE RJ45／(Bypass 組數) | 6／(1) | 14／(4) | 10／(2) | 8／(2) |
| ☐ | 其餘介面、儲存、電源 | 見來源頁完整表格 | 同左 | 同左 | 同左 |

- ☐ 應用程式管理類別 (10,000±)、網頁管理類別 (64+)、資產特徵資料庫 (600+)。

## AgileCloud（型錄檔名日期 2026-08-27）

來源：[AgileCloud 型錄](../sources/datasheet-agilecloud.md) 規格表；宣稱 `claim-agilecloud-datasheet`。

- ☐ 設備數量 1~20：CPU 20 core、記憶體 64G、接收資料最低頻寬 100M。
- ☐ 硬碟容量：每用戶 (IP) 每天 5M＋預留 4T；範例 10,000 用戶 × 360 天為 22T。
- ☐ 支援 VM 平台：VMware（建議 ESXi 6.5）、Proxmox VE（建議 9.2）。

## 不在本清單的項目

- **DefenseCloud 方案額度與價格**：以 [服務網站](../sources/official-defensecloud-site.md) 為準，引用前重新查網站。
- ☐ DefenseCloud 企業方案額度（[使用者核准](../sources/human-2026-12-05-009.md)，2026-12-05）：Enterprise-M／L／XL／Cus，查詢無限制，API 情資清單 300,000／500,000／1,000,000／無限制，每日 30 次。企業方案頁需登入企業帳號才看得到，確認時由有帳號的人員查看。報價一律寫「洽業務」。稿件中的級距名稱依型錄寫 Enterprise M／L／XL（[使用者確認](../sources/human-2026-12-05-011.md)，2026-12-05），上列連字號寫法是網站介面標籤。客製級距對外寫 Enterprise Custom，年期以 1 年為主（[使用者確認](../sources/human-2026-12-05-010.md)，2026-12-05）。
- **型錄的宣傳措辭**（不中斷、不延遲、每天更新、誤報率近乎零、業界最快、防禦零時差攻擊）：不是規格數字，沒有核准，限制見 [Data Sheet 差異](datasheet-discrepancies.md)。
- TrafficShaper 英文版獨有的 2FA 列、CSV 匯出與 RBAC 註記：尚未確認。

規格並排比較見 [產品規格總覽](../syntheses/datasheet-spec-summary.md)；撰稿流程見 [產品文章寫法](../writing/product-article.md)。
