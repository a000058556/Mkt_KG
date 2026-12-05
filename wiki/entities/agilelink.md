---
schema_version: "1.0.0"
id: "entity-agilelink"
type: "entity"
title: "AgileLink"
summary: "整合多 WAN、策略路由與 DNS 安全定位的產品敘述，加上 2026-09 型錄的機型與規格；與修補狀態分層保存。"
language: "zh-TW"
status: "source_reported"
created: "2026-11-01"
updated: "2026-12-05"
sources: ["official-news-056", "official-news-045", "official-news-060", "official-news-001", "official-news-007", "official-news-019", "official-news-024", "official-news-031", "official-news-032", "official-news-033", "official-news-039", "official-news-044", "official-news-048", "official-news-059", "datasheet-agilelink", "datasheet-agilecloud", "human-2026-12-05-001", "human-2026-12-05-002", "human-2026-12-05-007"]
related: ["concept-wan-resilience", "event-metaage-partnership", "issue-time-sensitive-claims", "issue-promotion-language", "entity-warptunnel", "concept-global-traffic-collaboration", "entity-x-view", "concept-legacy-replacement", "event-cve-2026-php", "concept-traffic-management", "issue-datasheet-discrepancies", "synthesis-datasheet-spec-summary", "human-2026-12-05-001", "human-2026-12-05-002", "issue-datasheet-review-checklist"]
---

# AgileLink


## 來源支持的產品說法

[2026-08 備援文章](../sources/official-news-056.md) 的功能條列描述多 WAN 整合、備援及 PBR，列出專線、寬頻（繁中原文寫「頻寬」，見來源頁）、4G/5G、STARLINK；對應需求是降低單線故障影響並安排應用流量路徑。見 [WAN 韌性](../concepts/wan-resilience.md)。

DNS 安全定位：同一篇三語均稱 AgileLink 是「WAN Load Balance 與 DNS Security」產品。[合作公告](../sources/official-news-045.md) 繁中版另寫支援 GTC DNS 與 DNSSEC 保護機制、可整合多線路與低軌衛星，並以 X-View 集中報表與 AI 情資分析報告掌握風險；英日版未翻譯此段，依 [決策 Q8](../../docs/DECISIONS.md) 以繁中為準，見 [語言差異](../issues/promotion-language.md)。兩篇都沒有說明 DNS 防護的機制細節或適用版本。

以上均為 source_reported。型號與規格自 2026-12-05 起有型錄可查（見下節），版本與部署條件仍待確認。

## 2024–2026 來源中的功能演進

| 功能／訴求 | 來源 |
|---|---|
| 「New Generation WAN Management (NGWM)」；線路狀態偵測、故障自動導向；FortiWAN 替代訴求 | [news/1](../sources/official-news-001.md)，見 [舊設備替代](../concepts/legacy-replacement.md) |
| GTC DNS 入站分流與 DNSSEC | [news/19](../sources/official-news-019.md)、[news/24](../sources/official-news-024.md)、[news/39](../sources/official-news-039.md)，見 [GTC](../concepts/global-traffic-collaboration.md) |
| [WarpTunnel™](warptunnel.md) VPN／多 WAN 聚合 | [news/24](../sources/official-news-024.md)、[news/33](../sources/official-news-033.md)、[news/39](../sources/official-news-039.md) |
| STARLINK 低軌衛星整合（2025-08 東京整合的來源說法） | [news/32](../sources/official-news-032.md)、[news/39](../sources/official-news-039.md)、[news/48](../sources/official-news-048.md) |
| PBR、Flow Control 頻寬管理、內建 [X-View](x-view.md) 報表、CEF／Syslog 整合 SOC／SIEM | [news/39](../sources/official-news-039.md) |
| 與 Traffic Shaper 一起處理 AI／SaaS 流量 | [news/44](../sources/official-news-044.md)，見 [流量管理](../concepts/traffic-management.md) |

news/39 另有 [iThome PR 同稿](../sources/external-a101bb7881fe.md)，非獨立佐證。[news/31](../sources/official-news-031.md)（2025-07）是 AgileLink 升版公告，三語正文只有圖片，版本與內容未知。[news/39](../sources/official-news-039.md) 原文同樣寫「頻寬」指寬頻線路。以上皆為 source_reported。

## 行銷可用的議題

可用「備援是否能接手」與「關鍵應用走哪條線」作為訪談和文章題目；原文提到 ERP、雲端、VPN 等場景，不代表已驗證所有場景效能。

## 應分開處理的內容

- [合作公告](../sources/official-news-045.md) 的 2026 優惠已到原訂截止日，不能繼續使用限時促銷 CTA。
- [修補快照](../sources/official-news-060.md) 只記錄 2026-10-30 的產品處理狀態，不是此頁的現行版本清單。
- 2026-10 PHP 漏洞的說明與修補歷程見 [CVE 事件](../events/cve-2026-php.md)。
- 切換時間、會話保持與零中斷保證沒有測試資料（[news/1](../sources/official-news-001.md) 甚至稱網路電話「不會有任何中斷或延遲的感覺」）；見 [時效及宣稱事項](../issues/time-sensitive-claims.md)。

## 型錄規格（2026-09-16 Data Sheet）

[AgileLink 型錄](../sources/datasheet-agilelink.md) 是目前唯一列出機型與數值的來源。**核准狀態**：規格數字經 [使用者確認](../sources/human-2026-12-05-007.md)（2026-12-05）核准為現行宣稱，但列入 [人工審核確認清單](../issues/datasheet-review-checklist.md)；型錄隨時可能變動，發布前須由人員對照最新型錄確認。

- **機型**：AL-300B_OT、AL-600B、AL-1000B、AL-3000B、AL-5000B、AL-6000B；WAN Throughput 4～80 Gbps，同時連線數 1,000K～12,000K（型錄標為最大理論值），WarpTunnel VPN 隧道 60～660 條，SSL VPN 同時帳號 50～1,000（AL-300B_OT 無）。依據：繁中 PDF 第 2 頁「硬體規格表」。
- **型錄新增、既有文章未見的功能**：SLB 伺服器負載平衡（權重、健康檢測、故障轉移）、網管設定與 SSL VPN 的 2FA、STARLINK Dashboard（遮蔽圖、丟包率、延遲線圖）、RADIUS／TACACS+、BGP／OSPF、DDNS、HA Active-Standby、路由／橋接模式。依據：第 1 頁各段與第 2 頁「網路功能」。
- **GSLB 跨地區部署** 標示 Coming Soon，不可寫成已提供。
- 應用程式管理類別 (9,100±)、網頁類別 (64+)、內建 [X-View](x-view.md) 報表與 CEF（ArcSight、Splunk）。
- [AgileCloud 型錄](../sources/datasheet-agilecloud.md) 的架構圖以 AgileLink 與「AgileLink OT」作為被監控設備。

限制：型錄自註效能依購買授權而定、規格可不另行通知修改。繁中版入門機型是 AL-300B_OT（DIN-rail、寬溫、DC 供電），英文版同位置是 AL-300B（Desktop、6 個 GbE RJ45、40W 電源、SSL VPN 同時帳號 20）；經 [使用者確認](../sources/human-2026-12-05-001.md)（2026-12-05），**兩者是兩款不同機型**，因此 AgileLink 共有七款機型見於型錄，效能數字兩款相同。其他差異見 [Data Sheet 差異](../issues/datasheet-discrepancies.md)。型錄仍寫「確保語音、視訊與關鍵應用不中斷、不延遲」，同樣沒有測試條件。[使用者確認](../sources/human-2026-12-05-002.md)（2026-12-05）型錄會改版，規格以新版為準。各產品並排見 [產品規格總覽](../syntheses/datasheet-spec-summary.md)。
