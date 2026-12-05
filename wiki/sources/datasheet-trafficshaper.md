---
schema_version: "1.0.0"
id: "datasheet-trafficshaper"
type: "source"
title: "TrafficShaper Data Sheet（2026-09-16）"
summary: "TrafficShaper 產品型錄：Layer 7 應用識別與流量管控、認證整合、資產識別與 TS-100A～TS-5000A 規格表；繁中與英文版 TS-100A 介面數不同。"
language: "zh-TW"
status: "source_reported"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-trafficshaper"]
related: ["entity-trafficshaper", "concept-traffic-management", "entity-x-view", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-002", "human-2026-12-05-003", "human-2026-12-05-007", "issue-datasheet-review-checklist"]
---

# TrafficShaper Data Sheet（2026-09-16）

## 來源與時間

- 繁中（主要版本）：[PDF](../../raw/datasheet/%28TW%29Traffic%20Shaper%20_datasheet_260916.pdf)，2 頁，頁尾日期 Sep 16, 2026。
- 英文：[PDF](../../raw/datasheet/%28EN%29Traffic%20Shaper%20_datasheet_260916.pdf)，2 頁，頁尾日期 Sep 16, 2026。
- 登錄紀錄：[manifest](../../raw/datasheet/2026-12-05/datasheet-trafficshaper/r1.json) `/variants/zh-TW`、`/variants/en`。
- 使用者於 2026-12-05 放入 `raw/datasheet/` 並要求 Ingest；原始發布管道與網址未提供。
- 兩個語言版本都已逐頁閱讀（文字與版面）。Dashboard 截圖內的數值不作為規格依據。

## 內容摘要：第 1 頁（產品說明）

標題為「New Generation Traffic Management／新世代內網流量管理」。側欄 Features 六項：Traffic Control (AI Bandwidth)、AAA 認證 (802.1X)、資產識別、IPAM、多重限流控管、跨三層 MAC 識別。

- **定位**：把內部網路之間的流量傳輸與資產識別，以及內網至網際網路的流量，執行由內到外的管控與稽核；功能含應用程式識別、內網頻寬管控、流量限額、人員身份驗證、網路行為記錄。
- **Layer7 應用識別功能**：識別 (10,000±) 筆應用程式、內建 64 種以上網頁類別、資產識別管理、IPAM 管理、自訂應用程式特徵、防止私接 DHCP。
- **Layer7 流量管控功能**：以 URL 位址、應用程式、網域、檔案類型等條件制定管控政策；跨三層識別；黑白名單管理；AI Bandwidth（智能）。
- **認證整合機制**：AAA 認證機制 (802.1X)、異質認證系統整合、階層式組織管理框架、訪客管理、Google FIM 聯合身份識別管理。
- **X-View 報表系統**：內建歷史統計報表；用戶 MAC 實名管理搭配累計線上流量、最新速率、已建立連線數與歷史記錄；Top N 存取來源、應用程式使用、存取網站。
- **TrafficShaper Dashboard**：畫面截圖（設備資源、即時網路流量、前十名站點、前十名服務即時流量分佈）。

## 內容摘要：第 2 頁（硬體規格表，繁中版）

表下註記：「效能多寡依據購買授權限制，本公司保留修改產品規格之權利而不另行通知」。

| 項目 | TS-100A | TS-1000A | TS-3000A | TS-5000A |
|---|---|---|---|---|
| Link Speed with Shaping | 5 Gbps | 10 Gbps | 20 Gbps | 40 Gbps |
| Routing Policy Throughput | 100 或 300 Mbps* | 1 或 2 Gbps* | 3 或 5 Gbps* | 10 或 20 Gbps* |
| 同時連線數 | 2,000K | 6,000K | 8,000K | 10,000K |
| 新建連線數／秒 | 100K | 600K | 1,000K | 1,500K |
| GbE RJ45 埠／（內建硬體 Bypass 組數） | 6／(1) | 14／(4) | 10／(2) | 8／(2) |
| GbE SFP 埠 | – | 4 | – | – |
| 10 GbE SFP+ 埠／（Bypass 組數） | – | – | 2 (1) | 8 (2) |
| 40 GbE QSFP+ 埠 | – | – | – | – |
| 可擴充槽數 | 1 | 1 | 1 | 1 |
| 設備尺寸 | 1U Rackmount | 1U Rackmount | 1U Rackmount | 1U Rackmount |
| 內建硬碟空間（報表） | 500 GB | 1 TB | 2 TB | 4 TB |
| 電源供應 | 65W single | 300W single | 400W 1U redundant | 400W 1U redundant |

全機型共通的功能列：

- 應用程式管理類別 (10,000±)、網頁管理類別 (64+)、資產特徵資料庫 (600+)（電腦主機、網路設備、安全設備、辦公室設備、視訊設備、儲存設備等）。
- 應用程式流控：阻斷、上傳下載流控（保障／最大／預留）、子通道流控、三級優先權、AI 分配、方向連線數、排程。
- http & https 網頁訪問管理：阻斷、關鍵字過濾、流控、優先權、排程。
- 流量頻寬管控規則：流量或使用時間（日／週／月）累計限制、最大速率、最大連線數、強制斷網、自訂降速、多階段加倍懲罰、國別阻斷與限流。
- 來源身份綁定：IP／MAC／IP+MAC／VLAN。
- AAA 認證／自訂認證頁面：RADIUS／AD／LDAP／POP3／802.1X／SSO／Gmail 或網域綁定認證，跨 L3 終端 MAC 識別，支援客製編輯。
- 訪客帳號管理：手動或自動產生單筆、批次帳號，效期設定，帳密郵件網域綁定。
- 靜態路由、IPv6 支援；特徵庫自動更新（App 應用、URL、Country）。
- 系統管理：WebUI（繁中、英文）／Console／SSH，RBAC（三階層並支援限定管理內容）；告警以 Log 或 Email 通知。
- 工作模式：橋接 (Inline)／旁接 (SPAN)。
- 終端管理：共享上網管理、移動裝置發現、終端提醒、資產管理。
- X-View 統計分析報表（內建，WebUI）：即時儀表、歷史報表（匯出 PDF／Excel／HTML）、連線紀錄、系統日誌（含認證）、資料備份（FTP／SFTP／FTPS）。
- FCC／CE 安規認證。

## 英文版差異

- **TS-100A**：英文版 GbE RJ45 為 6／(2)、GbE SFP 為 2；繁中為 6／(1)、SFP「–」。經 [使用者確認](human-2026-12-05-003.md)（2026-12-05）**以繁中版為準**。
- 英文版規格表多一列「2FA：Two-factor authentication」，繁中沒有。
- 歷史報表匯出格式英文版多列 CSV；英文版 RBAC 註記為「IP/MAC scanning over Layer3」，繁中為「三階層並支援限定管理內容」。
- 英文版副標加註「(NGTM)」，並說明 Intelligent Bandwidth Management「powered by UGUARD NETWORKS' proprietary AI/ML technology」；繁中只寫「AI Bandwidth (智能)」。
- 英文版頁尾沒有電話。

逐項整理見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。

## 時效與限制

- **規格數字已核准為現行宣稱**（[使用者確認](human-2026-12-05-007.md)，2026-12-05），並列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；發布前須由人員對照最新型錄確認。宣傳措辭不在核准範圍。
- **本型錄將改版**（[使用者確認](human-2026-12-05-002.md)，2026-12-05，五份型錄都會改版）；時程與修改內容未定，以下內容是改版前的版本。
- 規格是 2026-09-16 版型錄的說法，原文自註可不另行通知修改；沒有測試條件。
- 「AI Bandwidth」「AI 分配」只有名稱，沒有機制說明；英文版的自有 AI/ML 說法未見於繁中，不宜擴寫。
- 型錄未提 [AgileShaper](../entities/agileshaper.md)；兩者關係以使用者確認為準。

## 整合去向

[TrafficShaper](../entities/trafficshaper.md)、[頻寬與流量管理](../concepts/traffic-management.md)、[X-View](../entities/x-view.md)、[產品規格總覽](../syntheses/datasheet-spec-summary.md)。
