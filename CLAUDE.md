# CLAUDE.md — 給在這個 repo 工作的 Claude

- 先讀：`SPEC.md`、`PRODUCT.md`、`DESIGN.md`、`SECURITY.md`、`docs/tiki-express-brand-menu.md`。
- 權限照 `SECURITY.md` 的三級制度；merge、刪檔、`.env` 與金鑰永遠等 Wang 本人。
- **開 PR 前必做（2027-01-01 Wang 指示）**：
  1. 跑 `.claude/skills/verify`（啟動 app、像真人一樣操作訂位／QR 點餐／KDS 出餐確認、試邊界輸入），把回報格式整段貼進 PR 說明。驗不過就回報錯誤，不准宣稱完成。
  2. 跑 `/code-review` 自查 diff，結果貼進 PR 說明。
  3. 角色互審與皮皮的異模型二查照舊，不用等二查結果才開 PR。
- 公開 repo：不放金鑰、不放店家或客人真實資料。
