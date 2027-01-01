# SECURITY.md — 餐廳 QR 點餐資安原則（草稿 v0.1，2027-01-01）

> 狀態：**草稿，待 Wang 確認**。底線照共享知識庫 `projects/agent-security-permission-standard.md`（2026-12-30 修訂一，Wang 核准生效）與 `projects/claude-permission-policy.md`；產品本身的安全規則照 `SPEC.md` 與 4A 功能規格 §4。衝突時取較嚴者。
> **這是公開 repo**：這裡只寫原則與變數名稱，不放金鑰、不放店家或客人的真實資料。

## 產品的 P0 紅線（缺一不可，SPEC／4A 規格 §4）

1. **QR 不可猜**：每桌 ≥ 128-bit 亂數 token，資料庫只存 hash；清桌自動輪換、後台一鍵重發；失效回 401／410；依 IP＋token 節流（例：每分鐘 30 次）。
2. **防重複下單**：前端 idempotencyKey＋送出鎖定；DB `UNIQUE (table_id, idempotency_key)`；重送回既有訂單。
3. **廚房與後台要登入**：伺服器端 session（HTTP-only、Secure、SameSite=Lax）；密碼用 Argon2id 或 bcrypt；5 分鐘失敗 5 次暫時鎖定。
4. **Realtime 補單**：`order_events` 遞增序號、重連與切回前景補拉、保底輪詢，0 漏單。

## 角色權限（RBAC）

| 角色 | 可以 | 不可以 |
|---|---|---|
| 客人（免登入） | 用有效 token 點自己那桌、看自己那桌當日訂單；訂位、用「編號＋手機後四碼」查詢或取消 | 看別桌、改價格 |
| kitchen | 讀 KDS、改品項狀態 | 改菜單價格、重發 QR、看營收 |
| staff | 訂位、開桌／清桌、標記上桌 | 改菜單、管人員 |
| admin | 全部（菜單、桌位 QR、人員、報表、作廢訂單，作廢要寫稽核紀錄） | — |

## 個資與資料流（上線前要補完整資料流圖）

- 蒐集：訂位時的姓名、手機、備註（可能含過敏等健康資訊）。
- 存放：正式資料庫，只由伺服器存取，不給前端或 Agent 直連。
- 誰看得到：staff、admin；客人只看自己的訂位。
- 保留多久：**待決定**（建議訂位日後一段時間刪除或遮罩手機，請 Wang 與店家決定）。
- 告知：訂位頁要寫清楚蒐集什麼、為什麼、保留多久。
- 測試與 seed 只用假資料；截圖、log、PR 說明不放真實電話。

## 開發權限分級（Agent 替 Wang 做的動作）

| 級別 | 例子 | 放行 |
|---|---|---|
| 🟢 綠 | 讀檔、跑測試／build／lint、寫文件草稿、commit 到 feature 分支 | 自動，記 log |
| 🟡 黃 | 開 PR、裝依賴、裝 skill／plugin／MCP、改資料模型、改規格、部署 preview | 先給建議與影響再放行；**本 repo 公開，公開內容相關的黃級只由 Wang 本人放行** |
| 🔴 紅 | merge、直接 push 或 force push 主分支、改寫歷史、刪檔刪分支、正式部署、`.env` 與金鑰、改連接器或 repo 權限、branch protection、付費、對外發訊息 | 永遠由 Wang 本人 |

權限表的「落實方式」：Claude 開發 session 用 Wang 授權的同一個 GitHub 存取，同 repo 內誰能寫哪個檔**僅靠規範**，以 PR review、branch protection 與 `dispatch-log.md` 補強。

## 金鑰

- 值只放部署平台的秘密管理（Vercel、Supabase 後台），由 Wang 本人輸入；repo 只放 `.env.example`（變數名稱【TBD】，Part 1 建骨架時定）。
- 開發／測試／正式的資料庫與金鑰分開。
- Agent 看到疑似金鑰不複製、不轉述，只通報出現在哪裡；截圖或聊天室曝光過的一律作廢重發（由 Wang 執行）。

## 上線前檢查（照知識庫標準 §7）

- [ ] 權限表完成（含落實方式）
- [ ] 主分支已開 branch protection（目前 repo 只有 `main`，`develop`／`uat`／`prod` 待建）
- [ ] 資料流圖完成、訂位頁有蒐集告知
- [ ] repo 與聊天室無金鑰；測試無真實個資
- [ ] 客人輸入、備註、上傳的菜單照片都視為不可信輸入（防 XSS、檔案類型檢查）
- [ ] 稽核紀錄可回溯（作廢品項、ready→preparing 復原）

## 回報漏洞

請私下告訴 repo 擁有者，不要在公開 issue 寫漏洞細節或可重現步驟。
