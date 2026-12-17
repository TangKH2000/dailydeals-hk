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
3. GitHub token：已完成（2026-12-13）。Token `dailydeals-hk-auto-push-2`（fine-grained，只限 `dailydeals-hk`，Contents 讀寫）已經喺 Secure Vault 入面，讀寫都驗證咗，2027 年 12 月 13 日到期。到期之前要重新產生，提醒已經設定好。
4. AdSense：已接駁（2026-12-13）。發佈商 ID `*************************`，用 Auto Ads（`<head>` 入面嘅 `adsbygoogle.js` script）。`ads.txt` 喺 repo 根目錄。每日自動更新只改 `index.html`，唔會郁 `ads.txt`；每次重新產生 `index.html` 都必須保留 AdSense script，唔好還原做「待接入」佔位。

## 注意

- 每日排程（`dailydeals-site-refresh`，每日約 10:40 HKT）已經改做全自動：更新呢個 repo，唔再更新 muse.ai 版。失敗會重試一次，再失敗會話俾 Kin 知；如果嗰日完全冇變化，push 會跳過，唔會出錯。
- `index.html` 係每日快照，唔好手動改佢，改咗都會俾下一次自動更新覆蓋。
