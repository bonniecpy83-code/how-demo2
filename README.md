# AI 行銷團隊 工作台

純靜態網站（`index.html` + `assets/team.jpg`），資料與登入由 Supabase 提供。

- Supabase 專案：`how demo`（ecevrueohhmlmgijorxa，ap-southeast-1）
- 資料庫結構、RLS 權限與 Storage（reports bucket）已建立完成
- 網站內的 `SB_KEY` 是 **publishable key**，設計上可公開；資料安全由資料庫的 RLS 保護
- 絕對不要把 `service_role` 或 `sb_secret_...` 金鑰放進這個專案

## 上線到 GitHub Pages

1. 在 GitHub 建立新的 repository（例如 `ai-team-workbench`）
2. 把這個資料夾的檔案放到 repo 根目錄：`index.html`、`assets/team.jpg`、`README.md`
   ```bash
   git init
   git add .
   git commit -m "AI team workbench"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/ai-team-workbench.git
   git push -u origin main
   ```
3. repo 的 **Settings → Pages**：Source 選 **Deploy from a branch**，Branch 選 `main` / `(root)`，按 Save
4. 約 1 分鐘後網址會是 `https://<你的帳號>.github.io/ai-team-workbench/`

## 上線後必做的 Supabase 設定

在 Supabase Dashboard 的 **Authentication → URL Configuration**：

- **Site URL**：填入上面的 GitHub Pages 網址
- **Redirect URLs**：加入同一個網址

## 第一次使用

1. **你自己先註冊**：第一位註冊的帳號會自動成為「管理員」，之後註冊的人預設為「檢視者」
2. 註冊後到信箱點確認連結，再登入
3. 切到右上角「後台」→「成員與權限」，替同事調整角色
4. 若不想讓陌生人註冊，到 Supabase 的 **Authentication → Sign In / Providers** 關閉「Allow new users to sign up」（先確認同事都註冊完）

## 角色權限（由資料庫強制執行）

| 角色 | 權限 |
|---|---|
| 檢視者 | 只能讀取 |
| 編輯者 | 新增任務、請假、加班、勾選作業、上傳月報、送審 |
| 行銷主管 | 另可核准或駁回、管理 KPI、查看稽核紀錄 |
| 管理員 | 另可改助手設定、規則、成員角色、品牌資料 |

## 已知限制

- 請假提前天數、特休額度、加班上限目前由網頁端檢查，尚未在資料庫層強制
- 工作流程規則（自動交接）只儲存開關，尚未實際觸發動作
- 尚未包含：知識庫文件上傳、用量與費用、第三方整合（GA4、Meta 等）
