# 餐廳訂位＋QR 點餐＋廚房出餐 — Phase 4A 開工包（2026-12-18 定案）

Wang 2026-12-18 晚改題：取代寵物美容演練，做朋友真的能用的系統並部署。
流程：1 餐廳訂位 → 2 當日掃桌上 QR Code 點餐 → 3 訂單即時傳廚房專用介面 → 出餐後逐項確認「哪一桌的哪一道已出餐」。
分期：4A Design System＋Figma 三介面稿（uiux agent 用寫入型 Figma MCP 產圖）→ 4B Next.js＋Supabase 實作 → 4C Vercel 部署給朋友試用。

## Wang 開工前只需兩件事
1. 裝 Figma 桌面版、註冊免費帳號（寫入型 MCP 要靠 Figma 插件＋本機 WebSocket，桌面版最穩）。
2. 把下面提示詞貼給 Antigravity；它要你授權裝 MCP／跑插件時，照分級同意（裝依賴人工確認）。

朋友資料（店名、菜單品項價格、桌數、訂位時段/人數上限）先不用，4A/4B 用範例菜單，4C 試用前再換真資料。

## Phase 4A 提示詞（直接複製）
```
Phase 4A：Design System + Figma 三介面稿（先不寫系統功能，那是 4B）
背景：餐廳訂位 + 當日掃桌號 QR Code 點餐 + 廚房出餐確認，之後要部署給真實店家用。
Design System 是接案資產：之後換產品只換色系與品牌，不重畫。

1. 先確認寫入型 Figma MCP（cursor-talk-to-figma-mcp 類，Plugin + WebSocket）
   能連上我的 Figma 並真的建立節點；連不上就停下回報卡點與替代方案
   （Figma Plugin API 腳本），不要假裝產好圖。
2. 在 Figma 建 Design System 頁：
   - Tokens（Variables）：color（primary/neutral/success/warning/danger，
     含深色廚房介面用色）、字級階層、間距、圓角
   - UI Kit 元件 + Variants：Button（primary/secondary/disabled/loading）、
     Input、Select、Card、Badge（訂單狀態：待出餐/製作中/已出餐）、
     數量加減器、桌號標籤、導覽列、空狀態、Toast
3. 用上述元件組三個介面稿（手機優先，廚房台平板/桌面）：
   A. 客人端：訂位（日期/時段/人數/姓名電話）、掃 QR 後菜單列表
      （分類、品項、價格、加入購物車）、購物車確認送出、訂單狀態頁
   B. 廚房出餐台：依桌號分組的訂單卡、每道菜逐項按鈕
      （開始製作 / 已出餐）、等待時間顯示、新單提醒狀態
   C. 店家後台：今日訂位列表、桌位與 QR 管理、菜單品項上下架
4. 同步產出 docs/specs/restaurant-design-system.md：tokens 對照表、
   元件清單與 Variants、每個介面的狀態與互動規則，給 4B frontend 照做；
   色系抽成一處設定，寫明換品牌色要改哪裡。
5. 分支 feature/phase4a-design-system，PR 到 develop 不要自己 merge。
回報：Figma 檔案連結與頁面截圖說明、元件/tokens 清單、spec 文件路徑、
PR 連結；MCP 連不上時回報實際錯誤訊息。
```

## 皮皮驗收清單（PR／Figma 連結來時照此查）
- Figma 檔案真的存在且可開：Design System 頁 tokens 是 Variables（不是散落色票）、元件有 Variants 不是複製貼上多份。
- 三介面稿齊全且用同一套元件；廚房台逐項出餐按鈕與桌號辨識夠大（油手/遠看情境）、深色或高對比。
- 客人端 QR 流程狀態完整：未掃碼不能點餐、送出後看得到自己訂單狀態、加點是新一輪訂單不是覆蓋。
- spec 文件 tokens 與 Figma 對得起來、換色系步驟寫得出來（接案沿用證據）。
- 無 .env／Key／朋友個資進 repo；PR 目標 develop。

## 4B 先記的 SA 注意點（實作時查）
- 每桌 QR 帶不可猜測 token（不是只編桌號），可由後台重置，避免客人改網址幫別桌亂點。
- 訂單送出要防重複（idempotency key），廚房逐項狀態變更留時間戳與操作紀錄。
- 廚房台與後台要登入（店家帳號），客人端免登入但只能看自己那桌當日訂單。
- Realtime 斷線重連後要補抓未出餐訂單，不能漏單；新單要有聲音/視覺提醒。
- 訂位與點餐是兩條線：訂位到店後由店家帶位綁桌號，QR 點餐才啟用。

## 2026-12-27 順序調整（Wang 定案）
先趕餐廳 Phase 4A（規格＋Design System 文件雛形），完成後建虛擬辦公室工作流模板：不做多層樓，重點是每位角色工作流程明確、工作流清楚；視覺樣式先在 Muse 虛擬辦公室測試建立，沒問題再複製到平台。趕在 2026-12-29 Antigravity 降免費版前，之後 Codex 接手。

## 2026-12-29 補充：店家品牌與範例菜單（Wang 確認方向）

朋友餐廳現為福隆 **TIKI EXPRESS**（原 TIKI Republik，2026-06 搬至貢寮興隆街 13-3 號，IG @tikirepublik，店長狗 Macho）。Wang 尚未去過新店，細節先照研究方向建立，做出來再跟店家討論調整。

需求分析請一併讀 `docs/tiki-express-brand-menu.md`（同步自共享知識庫 wang-knowledge-base `projects/restaurant-tiki-express-brand-menu-draft.md`），重點：
- Tiki／玻里尼西亞海島風 Design System 色票與三介面風格規則
- 20 道 MVP 範例種子菜單（中英雙語、示範價格，非正式菜單）
- 多出餐站路由（炸台／窯烤／爐台／吧台／甜點）、雙語、客製選項、標籤過敏原
- 外帶野餐流程是否進 MVP、訂位寵物欄位、桌數與訂位規則後台可設定

## 2027-01-01 補充：UX 流程白板 Review（皮皮）

Claude 白板「餐廳 QR 點餐系統 UX 流程」已由皮皮 review，結論在 `docs/ux-flow-review-2027-01-01.md`（同步自共享知識庫 wang-knowledge-base `projects/restaurant-ux-flow-review-2027-01-01.md`）。修白板與寫需求分析書前必讀，重點：狀態機拆品項／訂單批次／桌次三層、「待確認」改「待接單」不做人工審核、桌未開掃碼 UX 與開桌通知、靜態印刷 QR 不能自動換新的風險、補訂位流程、取消與缺料路徑；G1–G8 與 D1–D3 定案建議照該檔。
