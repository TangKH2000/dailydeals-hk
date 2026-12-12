# 每日著數雷達 — 全自動部署包

呢個資料夾係 production 網站（v3 深色雷達版）嘅部署檔案。

## 入面有咩

- `index.html` — 成個網站，一個檔案，CSS/JS 已經 inline 埋

## 全自動係點運作

1. 每日約 10:40，Muse 根據最新 board 同每日優惠 digest，重新產生 `index.html`
2. 新版 push 去 GitHub repo
3. Netlify 一收到 push 就自動 deploy，訪客即刻見到新內容，全程唔使人㩒掣

## 設定步驟（做一次就得）

1. GitHub 開一個新 repo（例如 `dailydeals-hk`），將呢個資料夾嘅內容 push 上去
2. Netlify 開新 site → Import an existing project → 揀嗰個 GitHub repo → deploy
3. 俾 Muse 一個 GitHub token（fine-grained，只限嗰個 repo，`contents: write`），等每日排程可以 push 更新
4. AdSense：用 Netlify 派嘅網址提交審批；批咗攞到 publisher ID 之後，Muse 會幫你加 `ads.txt` 去 repo 根目錄，再將廣告 code 放入頁面兩個預留位

## 注意

- 而家半自動嗰個排程（`dailydeals-site-refresh`）係更新 muse.ai 嗰個版本。全自動上線之後，嗰個排程要改做更新呢個 repo，唔好兩個一齊行。
- `index.html` 係每日快照，唔好手動改佢，改咗都會俾下一次自動更新覆蓋。
