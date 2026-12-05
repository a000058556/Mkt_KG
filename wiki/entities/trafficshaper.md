---
schema_version: "1.0.0"
id: "entity-trafficshaper"
type: "entity"
title: "TrafficShaper"
summary: "Layer 7 應用辨識、頻寬政策與 In-line／SPAN 部署的來源說法，加上 2026-09 型錄的機型與規格；上位版 AgileShaper 開發中。"
language: "zh-TW"
status: "source_reported"
created: "2026-11-01"
updated: "2026-12-05"
sources: ["official-news-045", "official-news-060", "facebook-pfbid0AMmGpcRMbRVaJt5HDHR6Ap49giTEcmR8sXYGvPregZ75e8PrgB4LLGuPNoL3Ap1Vl", "official-news-008", "official-news-017", "official-news-024", "official-news-035", "official-news-044", "official-news-057", "human-2026-11-01-008", "datasheet-trafficshaper", "human-2026-12-05-002", "human-2026-12-05-003", "human-2026-12-05-007"]
related: ["issue-facebook-cta", "issue-time-sensitive-claims", "concept-traffic-management", "entity-agileshaper", "entity-x-view", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-002", "human-2026-12-05-003", "issue-datasheet-review-checklist"]
---

# TrafficShaper


## 來源支持的產品說法

- [news/35](../sources/official-news-035.md)（2025-12）：以 Layer 7 應用辨識與流量管理，掌握誰在何時使用哪些應用，並依使用者、群組、應用、網站類型分配與控管頻寬；儀表板呈現 L7 QoS 應用流量、上傳／下載趨勢、熱門服務、設備 CPU／記憶體／連線數、Top 10 Domain；可搭配使用者身分辨識與認證；支援硬體式與軟體式 Bypass。
- [news/57](../sources/official-news-057.md)（2026-09）：Layer 7 Application Identification 辨識應用、使用者／設備、Domain／Service 與上下行趨勢；Top Applications／Top Domains 視覺化、頻寬管理與關鍵服務優先。
- 部署模式：In-line 可做頻寬、QoS 與流量政策；SPAN 只複製流量做連線紀錄與報表，不改架構（[news/8](../sources/official-news-008.md)、[news/35](../sources/official-news-035.md)、[news/57](../sources/official-news-057.md)）。[news/8](../sources/official-news-008.md)（2024-08）以 tOS 稱呼系統，功能列 B/W-M、QoS、AAA、Behavior Mgt、Security、Reporting。
- 2025 年的產品線列有 Traffic Shaper（[news/17](../sources/official-news-017.md)、[news/24](../sources/official-news-024.md)）；[news/44](../sources/official-news-044.md) 把它與 AgileLink 一起列為 AI／SaaS 流量的解法，報表由 [X-View](x-view.md) 呈現。

受眾問題與寫法見 [頻寬與流量管理](../concepts/traffic-management.md)。

## 其他來源關聯

- [合作公告](../sources/official-news-045.md) 的汰舊換新段列有 Traffic Shaper E／F 系列舊機。
- [修補快照](../sources/official-news-060.md) 記錄 2026-10-30 時 TrafficShaper 修復中；這不構成現行狀態。
- [Facebook 貼文](../sources/facebook-threat-intelligence-update.md) 的 DefenseTrust CTA 指向 TrafficShaper，不代表兩者功能相同，見 [CTA 待確認](../issues/facebook-cta.md)。

## 待確認

2026 COMPUTEX 預告的 [AgileShaper](agileshaper.md) 是 TrafficShaper 的上位版（[確認](../sources/human-2026-11-01-008.md)），仍在開發中、預計 2027 年下半年發布；TrafficShaper 之後是否繼續銷售未確認。「確保營運不中斷」等旁路說法沒有測試條件；產品名在原文有 Traffic Shaper／TrafficShaper 兩種寫法。

## 型錄規格（2026-09-16 Data Sheet）

[TrafficShaper 型錄](../sources/datasheet-trafficshaper.md) 把產品定位為「新世代內網流量管理」。**核准狀態**：規格數字經 [使用者確認](../sources/human-2026-12-05-007.md)（2026-12-05）核准為現行宣稱，但列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；型錄隨時可能變動，發布前須由人員對照最新型錄確認。

- **機型**：TS-100A、TS-1000A、TS-3000A、TS-5000A；Link Speed with Shaping 5／10／20／40 Gbps，同時連線數 2,000K～10,000K，皆為 1U，RJ45 與 10G SFP+ 內建硬體 Bypass。依據：繁中 PDF 第 2 頁「硬體規格表」。
- **型錄新增、既有文章未見的功能**：資產識別（資產特徵資料庫 600+）、IPAM、防止私接 DHCP、跨三層 MAC 識別、AAA 認證 (802.1X)，帳號來源含 RADIUS／AD／LDAP／POP3／SSO／Gmail、Google FIM、訪客帳號管理、終端管理（共享上網管理、移動裝置發現、終端提醒）、IPv6、RBAC。依據：第 1 頁三個功能區塊與第 2 頁「網路功能」「終端管理」。
- 應用程式管理類別 (10,000±)、網頁類別 (64+)；工作模式寫橋接 (Inline)／旁接 (SPAN)，與既有文章的 In-line／SPAN 說法一致。
- 「AI Bandwidth（智能）」「AI 分配」只有名稱，沒有機制說明。

限制：型錄自註效能依購買授權而定。TS-100A 的 Bypass 組數與 SFP 埠數在繁中、英文版不同，經 [使用者確認](../sources/human-2026-12-05-003.md)（2026-12-05）以繁中版為準：GbE RJ45 6 埠、Bypass 1 組、無 SFP。其他英文版差異見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。型錄沒有提到 AgileShaper。[使用者確認](../sources/human-2026-12-05-002.md)（2026-12-05）型錄會改版，規格以新版為準。各產品並排見 [產品規格總覽](../syntheses/datasheet-spec-summary.md)。
