# DESIGN.md — 餐廳 QR 點餐設計原則（草稿 v0.1，2027-01-01）

> 狀態：**草稿，待 Wang 確認**。品牌方向取自 `docs/tiki-express-brand-menu.md`（Wang 2026-12-29 確認方向）；Phase 4A 設計系統規格目前在 `wango-wango/ai-agency-platform` 的 `docs/specs/restaurant-design-system.md`，需求分析書建議 4B 開工時複製進本 repo 的 `docs/specs/`。兩者衝突時以 4A 規格為準，並回報差異。

## 風格

Tiki／玻里尼西亞海島風（不是純夏威夷）：芥末黃、再生木、熱帶植物、暖琥珀燈光、粗體招牌字。吉祥物是店長狗 Macho（空購物車、訂單完成、等待出餐的插圖與文案）；圖片素材需店家提供或授權，不抓 IG 照片。

## Tokens（換品牌只改這一處）

| token | 建議色 | 用途 |
|---|---|---|
| primary | 深棕櫚綠 `#14532D` 或深海藍綠 `#0F766E` | 導覽、主按鈕 |
| accent | 芥末黃 `#EAB308`／落日橘 `#F97316` | 價格、推薦、次要 CTA |
| hibiscus | 珊瑚紅 `#E11D48` | 售完、警示、辣度 |
| background | 沙灘米 `#FFF7E6` | 客人端底色 |
| surface | 木紋深棕 `#292524` | 廚房台深色底 |

色票集中在一個設定檔（Tailwind v4 theme 變數），元件裡不寫死色碼。

## 三個介面的規則

1. **客人端（手機優先）**：沙灘米底、圓角卡片、分類 chips、品項卡含圖與中英雙語名、標籤（推薦、辣、素、海鮮、含酒精）、底部固定購物車條。390px 無橫向捲動，觸控目標 ≥ 44px。
2. **廚房出餐台 KDS**：強制深色（`data-theme="kds-dark"`）、超大桌號、逐項按鈕 ≥ 48px、備註用高對比黃／藍字；逾時 15 分鐘紅框置頂。**不加特效**，主題色只用在標籤。
3. **店家後台**：清楚優先；刪除一定有確認步驟；已有訂單的品項只能下架不能硬刪。

## 狀態一定要畫

每個畫面都要有：載入中、空狀態、錯誤、離線／重連（KDS 的 `LIVE`／`RECONNECTING` 燈）、disabled、送出中（loading 鎖定）。

## 字體與語言

標題可用圓潤展示字體，內文與價格用高可讀無襯線字體。客人端 zh-TW／en 切換。

## 特效

照共享知識庫 `learning/web-animation-libraries.md`：先挑元件、附連結或畫面讓 Wang 選，一頁主特效 1–2 個。需求分析書候選：Animate UI（後台 tabs、dialog；Commons Clause，不可轉售元件）、Motion Primitives（訂單狀態變化）、React Bits（訂位頁標題）。公開前查授權，WebGL 測手機效能。
