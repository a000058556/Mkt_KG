---
schema_version: "1.0.0"
id: "datasheet-agilelink"
type: "source"
title: "AgileLink Data Sheet（2026-09-16）"
summary: "AgileLink 產品型錄：STARLINK 整合、SLB、2FA、DNSSEC、GTC 說明與 AL-300B_OT～AL-6000B 六款機型規格表；繁中與英文版入門機型規格不同。"
language: "zh-TW"
status: "source_reported"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["datasheet-agilelink"]
related: ["entity-agilelink", "entity-warptunnel", "concept-global-traffic-collaboration", "entity-x-view", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-007", "issue-datasheet-review-checklist"]
---

# AgileLink Data Sheet（2026-09-16）

## 來源與時間

- 繁中（主要版本）：[PDF](../../raw/datasheet/%28TW%29AgileLink_datasheet_260916.pdf)，2 頁，頁尾日期 Sep 16, 2026。
- 英文：[PDF](../../raw/datasheet/%28EN%29AgileLink_datasheet_260916.pdf)，2 頁，頁尾日期 Sep 16, 2026。
- 登錄紀錄：[manifest](../../raw/datasheet/2026-12-05/datasheet-agilelink/r1.json) `/variants/zh-TW`、`/variants/en`（檔案路徑與 SHA-256）。
- 使用者於 2026-12-05 放入 `raw/datasheet/` 並要求 Ingest；原始發布管道與網址未提供。版權列為 ©2026 UGUARD NETWORKS TECHNOLOGY PTE. LTD.。
- 兩個語言版本都已逐頁閱讀（文字與版面）。產品照片、圖示與 CEF 設定畫面截圖只作版面參考，不從中推論規格。

## 內容摘要：第 1 頁（產品說明）

標題為「New Generation WAN Management／新世代廣域網路管理暨 Starlink 低軌衛星整合」。側欄 Features 六項：STARLINK 低軌衛星、GTC 全球流量協作、應用識別、PBR for SaaS、SSL VPN (2FA)、WarpTunnel VPN 聚合。

- **定位**：整合專線、寬頻、4G/5G 與 STARLINK 低軌衛星網路，建構高可用的虛擬網路架構。
- **STARLINK Dashboard**：衛星遮蔽圖（Obstruction Map）、即時丟包率監測（Packet Loss）、延遲線圖（Latency Graph）。線路異常時依即時線路品質自動切換至最佳可用線路（包含 STARLINK）。原文寫「確保語音、視訊與關鍵應用不中斷、不延遲」，未附測試條件。
- **SLB 伺服器負載平衡**：流量分配、健康檢測、故障轉移；第 4 點「GSLB 跨地區部署支援」標示 **Coming Soon**。
- **支援使用 CEF 格式的標準 Syslog 整合**（附設定畫面）。
- **X-View 報表系統**：內建報表，含累計線上流量、最新速率、已建立連線數、歷史記錄與統計，以及 Top N 存取來源、應用程式使用、存取網站，可匯出。
- **雙重身份驗證（2FA）**：登入時需提供兩種驗證方式。
- **DNSSEC 防護**：以數位簽章驗證 DNS 回應的真實性與完整性。
- **Global Traffic Collaboration 全球流量協作**：把源自 Internet 連入公司內部服務的流量分散引導到不同線路；支援 SOA、SRV、A、CNAME、NS、MX、TXT、PTR 記錄，CNAME 支援「*」。

## 內容摘要：第 2 頁（硬體規格表，繁中版）

表下註記：「效能多寡依據購買授權限制，本公司保留修改產品規格之權利而不另行通知」。帶 * 的數值依授權而定。

| 項目 | AL-300B_OT | AL-600B | AL-1000B | AL-3000B | AL-5000B | AL-6000B |
|---|---|---|---|---|---|---|
| WAN Throughput | 4 Gbps | 6 Gbps | 20 Gbps | 40 Gbps | 60 Gbps | 80 Gbps |
| Routing Policy Throughput | 300 Mbps | 600 Mbps | 1 或 2 Gbps* | 3 或 5 Gbps* | 8 或 10 Gbps* | 12、15 或 20 Gbps* |
| 同時連線數（最大理論值） | 1,000K | 4,000K | 6,000K | 8,000K | 10,000K | 12,000K |
| 新建連線數（每秒理論值） | 50K | 100K | 400K | 800K | 1,000K | 1,200K |
| WarpTunnel VPN 隧道 | 60 | 120 | 240 | 360 | 480 | 660 |
| Concurrent SSL VPN 使用者帳號數 | – | 50 | 200 | 300 | 500 | 1,000 |
| GbE RJ45 埠 | 2 | 6 | 12 | 8 | 12 | 4 |
| GbE SFP 埠 | 2 | – | 4 | – | 4 | 4 |
| 2.5GbE RJ45 埠 | 2 | – | – | – | – | – |
| 10 GbE SFP+ 埠 | – | – | – | 4 | 4 | 8 |
| 管理介面／HA 介面 | – | 1/1 | 1/1 | 1/1 | 1/1 | 1/1 |
| 擴充槽 | – | 1 | 1 | 1 | 0 | 5 |
| Form Factor | DIN-rail | 1U Rackmount | 1U Rackmount | 1U Rackmount | 1U Rackmount | 2U Rackmount |
| Storage（報表） | SSD 128 GB | SSD 500 GB | SSD 1 TB | SSD 2 TB | SSD 4 TB | SSD 8 TB |
| 電源供應 | 9 to 36V DC | 72W single | 300W single | 400W 1U redundant | 400W 1U redundant | 800W 2U redundant |
| 工作溫度 | -40°C to +70°C | 0°C to +45°C | 同左 | 同左 | 同左 | 同左 |

全機型共通的功能列：

- WAN 負載平衡：輪循（來源 IP＋目的 IP）、輪循（來源 IP）、上傳流量、下載流量、總流量；最佳路由＝最低延遲、最快回應。
- SLB 伺服器負載平衡（伺服器權重 %）、健康檢測（ICMP／TCP／DNS／HTTP／HTTPS）、故障轉移。
- 網管設定 2FA（兩步驟驗證）、RADIUS／TACACS+ 認證、DNSSEC 防護。
- 路由協定：靜態／BGP／OSPF；策略路由：IP／Domain／Country／SaaS。
- GTC：權重／上傳流量／下載流量／總流量；動態網域 DDNS：CloudFlare／NO-IP／DynDNS／FreeDNS。
- 應用識別：APP／URL／SaaS／自訂；Layer 7 頻寬管理：固定／動態／阻斷流量／特定使用者綁定服務。
- WarpTunnel：PAT 策略／一對一位址／埠映射／Tunnel 聚合；SSL VPN (2FA)；Client-based SSL VPN 支援 Windows 11、Windows 10、Android（AL-300B_OT 欄為「–」）。
- HA 模式 Active-Standby；工作模式：路由（Routing）／橋接（Bridge）。
- 頻寬流量及行為管控：應用程式管理類別 (9,100±)、網頁管理類別 (64+)；流控含保障／最大／預留、三級優先權、AI 分配、排程；累計限制、強制斷線、自訂降速、多階段加倍懲罰、國別阻斷與限流。
- X-View 統計分析報表（內建，WebUI）：即時儀表、歷史報表（含 GTC 報表，匯出 PDF／Excel／CSV／HTML）、連線紀錄、系統日誌、CEF 格式（ArcSight、Splunk）、資料備份（FTP／SFTP／FTPS，Config 外拋備份）。
- FCC／CE 安規認證。

## 英文版差異

英文版第一欄機型寫 **AL-300B**（沒有 _OT），規格與繁中 AL-300B_OT 不同：GbE RJ45 6 埠、無 SFP 與 2.5GbE、Desktop、40W single power supply、工作溫度與其他機型同為 0°C to +45°C、Concurrent SSL VPN 帳號數 20、SSL VPN 支援作業系統列涵蓋全機型。效能四列與 WarpTunnel 隧道數相同。英文版應用類別範例多列 PPStream，流量管控規則未列「多階段加倍懲罰」。型錄本身沒有說明兩者關係；經 [使用者確認](human-2026-12-05-001.md)（2026-12-05），AL-300B 與 AL-300B_OT 是兩款不同機型，不是翻譯錯誤。見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。

## 時效與限制

- **規格數字已核准為現行宣稱**（[使用者確認](human-2026-12-05-007.md)，2026-12-05），並列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；發布前須由人員對照最新型錄確認。宣傳措辭不在核准範圍。
- **本型錄將改版**（[使用者確認](human-2026-12-05-002.md)，2026-12-05，五份型錄都會改版）；時程與修改內容未定，以下內容是改版前的版本。
- 規格是 2026-09-16 版型錄的說法，原文自註規格可不另行通知修改；連線數標為「理論值」。不能當作實測或現行保證。
- 「不中斷、不延遲」「高韌性、高可用性」是宣傳措辭，沒有切換時間或 SLA。
- GSLB 為 Coming Soon，不可寫成已提供。
- 與既有文章的差異：GTC 支援記錄類型本文件列 PTR、未列 AAAA（[news/7](official-news-007.md) 有 AAAA；[news/39](official-news-039.md) 無 PTR），見 [GTC](../concepts/global-traffic-collaboration.md)。

## 原文瑕疵

- 第 1 頁首段寫「Agilelink」（小寫 l）；規格表寫「Layer 7 頻寛管理」（「寛」字）。
- SLB 第 4 點「支援 ：：支援多地區」冒號重複。

## 整合去向

[AgileLink](../entities/agilelink.md)、[WarpTunnel™](../entities/warptunnel.md)、[GTC](../concepts/global-traffic-collaboration.md)、[X-View](../entities/x-view.md)、[產品規格總覽](../syntheses/datasheet-spec-summary.md)。
