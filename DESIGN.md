# DESIGN.md — 餐廳 QR 點餐設計原則（草稿 v0.1，2027-01-01）

> 狀態：**草稿，待 Wang 確認**。品牌方向取自 `docs/tiki-express-brand-menu.md`（Wang 2026-12-29 確認方向）；Phase 4A 設計系統規格目前在 `wango-wango/ai-agency-platform` 的 `docs/specs/restaurant-design-system.md`，需求分析書建議 4B 開工時複製進本 repo 的 `docs/specs/`。兩者衝突時以 4A 規格為準，並回報差異。

## 風格

Tiki／玻里尼西亞海島風（不是純夏威夷）：芥末黃、再生木、熱帶植物、暖琥珀燈光、粗體招牌字。吉祥物是店長狗 Macho（空購物車、訂單完成、等待出餐的插圖與文案）；圖片素材需店家提供或授權，不抓 IG 照片。

## Tokens（換品牌只改這一處）

照 4A 規格的 white-label 做法：品牌色只覆寫 `--brand-*` 變數（放在一個 `[data-brand="tiki-express"]` 區塊），元件裡不寫死色碼；**KDS 用自己的 `--kds-*` token，不吃品牌色**（4A 規格 §4）。

品牌文件的 Tiki 色票（待對應到 4A token 名稱，與 Figma Variables 一起定案）：

| 品牌文件色 | 建議對應 | 用途 |
|---|---|---|
| 深棕櫚綠 `#14532D` 或深海藍綠 `#0F766E` | `--brand-primary`（hover／subtle 另算） | 導覽、主按鈕 |
| 芥末黃 `#EAB308`／落日橘 `#F97316` | 待對應（4A 沒有 accent 變數，要不要新增待決定） | 價格、推薦、次要 CTA |
| 珊瑚紅 `#E11D48` | 待對應（售完、警示用 4A 的語意色或新增） | 售完、警示、辣度 |
| 沙灘米 `#FFF7E6` | 客人端背景（待對應） | 客人端底色 |
| 木紋深棕 `#292524` | **不用在 KDS 底色**；KDS 維持 4A 的 `--kds-bg-canvas #0B0F17` | 後台或裝飾（待決定） |

**和 4A 規格的差異（回報給 Wang）**：品牌文件建議 KDS 用木紋深棕底，4A 規格要求 KDS 不用品牌色。本草稿照 4A 規格；要改需 Wang 決定。換品牌時若主色偏淺（如芥末黃），`--brand-on-primary` 要改深色以維持對比 ≥ 4.5:1。

## 三個介面的規則

1. **客人端（手機優先）**：沙灘米底、圓角卡片、分類 chips、品項卡含圖與中英雙語名、標籤（推薦、辣、素、海鮮、含酒精）、底部固定購物車條。390px 無橫向捲動，觸控目標 ≥ 44px。
2. **廚房出餐台 KDS**：強制深色（`data-theme="kds-dark"`，`--kds-*` token）、超大桌號、逐項按鈕 ≥ 48px、備註用高對比黃／藍字；逾時 15 分鐘紅框置頂。**不加特效、不用品牌色**。
3. **店家後台**：清楚優先；刪除一定有確認步驟；已有訂單的品項只能下架不能硬刪。

## 狀態一定要畫

每個畫面都要有：載入中、空狀態、錯誤、離線／重連（KDS 的 `LIVE`／`RECONNECTING` 燈）、disabled、送出中（loading 鎖定）。

## 字體與語言

標題可用圓潤展示字體，內文與價格用高可讀無襯線字體。客人端 zh-TW／en 切換。

## 特效

照共享知識庫 `learning/web-animation-libraries.md`：先挑元件、附連結或畫面讓 Wang 選，一頁主特效 1–2 個。需求分析書候選：Animate UI（後台 tabs、dialog；Commons Clause，不可轉售元件）、Motion Primitives（訂單狀態變化）、React Bits（訂位頁標題）。公開前查授權，WebGL 測手機效能。
