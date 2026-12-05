---
schema_version: "1.0.0"
id: "official-defensecloud-site"
type: "source"
title: "DefenseCloud 服務網站（2026-12-05 快照）"
summary: "服務網站公開 API 與介面文字的快照：四個月訂閱方案以 USD 計價、四個企業方案的額度（登入後檢視，無價格）、API 規則與首頁即時情資統計；公開頁面未以瀏覽器檢視。"
language: "zh-TW"
status: "source_reported"
created: "2026-12-05"
updated: "2026-12-05"
sources: ["official-defensecloud-site"]
related: ["entity-cloud-platforms", "human-2026-12-05-003", "datasheet-defensecloud", "issue-threat-intel-figures", "issue-datasheet-discrepancies", "entity-defensetrust", "human-2026-12-05-004", "human-2026-12-05-005", "human-2026-12-05-006", "human-2026-12-05-008", "human-2026-12-05-009", "human-2026-12-05-010", "human-2026-12-05-011"]
---

# DefenseCloud 服務網站（2026-12-05 快照）

## 來源與時間

- 網站：<https://defensecloud.uguardnetworks.com/>，取得時間 2026-12-05 06:17 UTC。依 [使用者指示](human-2026-12-05-003.md) 查詢；使用者確認此網站是 DefenseCloud 價格與詳細規格的最新資訊來源。
- 快照：[方案 API](../../raw/official/2026-12-05/official-defensecloud-site/r1-api-plans.json) `/plans`、[首頁統計 API](../../raw/official/2026-12-05/official-defensecloud-site/r1-api-homepage.json)、[網站描述 API](../../raw/official/2026-12-05/official-defensecloud-site/r1-api-site-meta.json)、[介面繁中文字擷取](../../raw/official/2026-12-05/official-defensecloud-site/r1-zh-strings.json) `/strings`；[擷取紀錄](../../raw/official/2026-12-05/official-defensecloud-site/r1-fetch-log.json)。
- **擷取方式的限制**：網站是單頁應用程式，瀏覽器擴充功能當時未連線，所以**沒有實際開啟頁面檢視**。本頁依據的是首頁與訂閱頁所呼叫的公開 API 回應，以及從前端程式包擷取的繁中介面文字。文字擷取失去了版面與區塊層級，無法確認每句出現在哪一頁、是否實際顯示。需登入的會員區當時沒有存取。
- **修訂 r2（2026-12-05 稍後）**：使用者在自己的 Chrome 登入企業帳號後，要求檢視訂閱頁（[原話紀錄](human-2026-12-05-008.md) 的第二句「以登入企業帳號」因此確定是「已登入」之意）。Agent 透過瀏覽器擴充功能唯讀檢視 `/subscribe` 的實際畫面，轉錄為 [企業方案頁紀錄](../../raw/official/2026-12-05/official-defensecloud-site/r2-subscribe-enterprise.json) `/enterprise_plans`、`/application_panel`。沒有點選任何按鈕、沒有送出申請。登入帳號自己的生效方案與到期日屬帳號資料，沒有記錄。會員資料、訂單紀錄、API 存取、API 文件四頁沒有檢視。

## 月訂閱方案（方案 API）

四個方案皆為每 30 天一期、自動續訂，幣別 USD。以 zh-TW 與 en 語系請求得到相同結果。

| 方案 | 價格 | 每日查詢上限 | API 方案 | API 情資清單取得筆數 | API 清單每日可取用次數 |
|---|---|---|---|---|---|
| Basic | USD 9 | 50 | 否 | 0 | 0 |
| Basic+ | USD 18 | 100 | 否 | 0 | 0 |
| PRO（推薦） | USD 80 | 500 | 是 | 50,000 | 30 |
| PRO+ | USD 160 | 1,000 | 是 | 100,000 | 30 |

與 [DefenseCloud 型錄](datasheet-defensecloud.md)（2026-04-23）對照：四個方案的額度完全相同；價格型錄寫 NT$299／599／2600／5200，網站為 USD 9／18／80／160。API 回應的方案代碼為大寫 PRO／PRO+。

## 企業方案與購買規則（介面文字）

- 公開方案 API 沒有企業方案。介面文字顯示：註冊時分「一般用戶」與「企業用戶」，企業用戶需填公司資料（企業名稱、企業信箱、統一編號、聯絡人），完成 Email 驗證後等待管理員審核。
- 企業方案採申請制：提交企業方案申請，管理員審核通過後寄送啟用序號到企業信箱，輸入序號啟用；可選購買年數。另可提出客製方案申請，授權天數 1 到 3650 天，自啟用日起算。同一方案僅能在授權到期前 30 天內再次申請。
- 型錄所列 Enterprise M／L／XL／Custom 的資料集上限，網站公開部分查不到；登入後的內容見下一節。

## 企業方案（r2，登入企業帳號後的訂閱頁）

頁面標題「企業方案」，說明「企業用戶可提交購買申請並以啟用序號開通。」依據：[企業方案頁紀錄](../../raw/official/2026-12-05/official-defensecloud-site/r2-subscribe-enterprise.json) `/enterprise_plans`。

| 方案 | 每日查詢上限 | API 方案 | API 情資清單取得筆數 | API 清單每日可取用次數 | 購買年數 |
|---|---|---|---|---|---|
| Enterprise-M | 無限制 | 是 | 300,000 | 30 | 1 年 |
| Enterprise-L | 無限制 | 是 | 500,000 | 30 | 1 年 |
| Enterprise-XL | 無限制 | 是 | 1,000,000 | 30 | 1 年 |
| Enterprise-Cus | 無限制 | 是 | 無限制 | 30 | 1 年 |

- **頁面沒有任何價格或幣別**。經 [使用者確認](human-2026-12-05-009.md)（2026-12-05）企業方案報價洽業務，上表額度核准為現行宣稱。
- 與 [DefenseCloud 型錄](datasheet-defensecloud.md) 對照：四個級距的額度（30 萬／50 萬／100 萬／無限制、每日 30 次、查詢無限制）完全相同。名稱寫法不同：網站 Enterprise-M／L／XL／Cus，型錄 Enterprise M／L／XL／Custom。經 [使用者確認](human-2026-12-05-010.md)（2026-12-05）客製級距對外用 Enterprise Custom，年期以 1 年為主；M／L／XL 也 [以型錄寫法為主](human-2026-12-05-011.md)。上表保留網站原樣。
- 申請區塊：可勾選「提出客製方案申請」、填購買年數（預設 1）；「送出申請後，管理員審核通過會寄送啟用序號到企業信箱。」另有「啟用企業方案」輸入序號的欄位。與 r1 介面文字的描述一致。
- 企業帳號的訂閱頁只顯示企業方案，沒有顯示四個月訂閱方案。
- 頁面另有「目前生效方案」區塊，顯示登入帳號的方案與到期時間。該帳號是客製方案，額度與上表四個方案都不同，可見客製方案的額度可以低於標準級距；具體數值是帳號資料，不記錄。
- 購買須知：訂閱完成後不接受退款；可於下次扣款前取消自動續訂；解除訂閱後方案持續到目前有效期間結束。
- 升級付升級差額（未使用期間折抵），新方案立即生效；降級於目前方案到期日生效。付款文字提到 PayPal 授權。

## API 規則（介面文字，API 文件頁）

- 只有 API 方案可使用 API Key；建議以 X-API-Key 驗證，也支援 Authorization Bearer。
- `POST /api/v2/intel/query` 查詢單一 IPv4／IPv6，回傳風險分數、網路資訊與選填的 30 天歷史；與網頁查詢共用每日查詢額度。
- `GET /api/v2/intel/list` 取得情資清單，可依風險分數、類別、IP 版本篩選，依風險分數再依時間排序；使用每日清單額度，並受方案的清單取得筆數限制。
- 所有每日額度於台北時間每日 00:00 重置。

## 首頁內容（介面文字與首頁統計 API）

- 網站描述：「DefenseCloud 提供 TI情資風險評估、IP 情資查詢與威脅情報分析」；程式包內建標題為「AI 威脅情資與 IP 風險評估」。
- 首頁區塊名稱：最新威脅情資、威脅情資國別分布（全球威脅來源地圖）、威脅情資類別熱區拼圖、IP 情資查詢（可匯出 PDF）。
- 「多重技術堆疊」四層：資料收集層（第三方情資、蜜罐）、處理層（即時處理、AI 分析）、分析層（AI 風險評估、威脅資料庫）、輸出層（提供用戶即時存取與整合；「支援 Defense Trust 即時更新」）。
- 取得當下的首頁統計：情資 **1,519,477** 筆、**227** 個國家代碼、**14** 個類別。前幾大類別標籤為 TI、scanner、X-Force、spam、brute_force、malware；國家前三為 US、CN、IN。這些是即時數字，每次查詢都會不同。
- 介面定義的類別標籤共 17 個（暴力破解、惡意程式、釣魚、掃描、垃圾郵件、網站攻擊、殭屍網路、代理、爬蟲、命令控制、色情、賭博、勒索軟體、數位貨幣濫用、下載器、惡意網站、威脅情資）。
- Cookie 政策與隱私權政策標示最後更新 2026 年 4 月 14 日；資料控制者為 UGUARD NETWORKS TECHNOLOGY PTE. LTD.。

## 時效與限制

- 企業方案額度是 2026-12-05 登入單一企業帳號所見；其他帳號或語系是否看到相同內容沒有驗證。企業方案沒有公開價格，不能從月訂閱價格推算。

- 價格是 2026-12-05 的快照。使用者確認網站才是最新資訊，所以**每次引用價格前要重新查網站**，並註明查詢日期。
- 型錄的「每小時更新一次」「IP 洗白機制（1 小時）」「224 個國家」在擷取到的介面文字中沒有出現；沒有檢視實際頁面，不能斷言網站上沒有。
- 首頁統計的 227 個國家代碼與核准口徑「224 國」不同，筆數約 152 萬仍屬「百萬筆等級」。同日經 [使用者確認](human-2026-12-05-004.md) 國家數更新為 227，並確認台灣客戶付 USD；見 [情資數字](../issues/threat-intel-figures.md)。
- 「X-Force」出現在公開的類別標籤中。經 [使用者說明](human-2026-12-05-005.md)（2026-12-05），這個分類是**尚未歸類的情資加上台灣本地情資來源**，不代表資料來自同名第三方廠商；同日 [使用者確認](human-2026-12-05-006.md) X-Force 可對外提及。
- 「AI 風險評估」「AI 分析」只有名稱與一句說明，沒有機制或準確度資料。

## 整合去向

[DefenseCloud 與 AgileCloud](../entities/cloud-platforms.md)、[DefenseTrust](../entities/defensetrust.md)、[情資數字](../issues/threat-intel-figures.md)、[Data Sheet 差異](../issues/datasheet-discrepancies.md)。
