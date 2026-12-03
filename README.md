# 日沐工作室（RIMU Studio）網站

這個資料夾是可直接發布到 GitHub Pages 的純靜態網站，不使用 Cookie、分析工具、外部字型、第三方 JavaScript 或建置程序。

正式網址是 `https://games.hirimu.cc/`。

## 頁面

- `/`：日沐工作室首頁（工作室介紹與作品列表）
- `/privacy/purr-and-pick/`：Purr & Pick（星願郵局）繁中／英文隱私權政策

隱私權政策路徑必須維持 `/privacy/purr-and-pick/`，因為 Google Play Console 已經填入舊網址：

```text
https://kelvinlin9.github.io/rimu-studio-site/privacy/purr-and-pick/
```

自訂網域啟用後，請把 Play Console 的隱私權政策網址更新為：

```text
https://games.hirimu.cc/privacy/purr-and-pick/
```

舊的 github.io 網址先不要刪；啟用後請實際開啟一次，確認是否會導向新網址。

## 發布方式

網站從 GitHub 公開 Repository `rimu-studio-site` 的 `main` 分支根目錄發布（Settings → Pages → Deploy from a branch → `main` / `/(root)`）。

根目錄的 `CNAME` 檔已寫入 `games.hirimu.cc`。只提交這個檔案還不夠，還要在 GitHub 設定自訂網域。

推送本分支到 `main` 之後，請依下列順序操作：

1. 在網域 DNS 新增一筆 CNAME：主機名稱 `games`，值 `kelvinlin9.github.io.`（不要包含 repository 名稱）。
2. 打開 Repository `Settings` → `Pages`，在 Custom domain 填入 `games.hirimu.cc` 後儲存。
3. 等 GitHub 完成 DNS 檢查後，勾選 Enforce HTTPS。憑證有時要等幾小時到 24 小時才會就緒。

說明見：<https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site>

## app-ads.txt

請不要手動編造這個檔案。等 AdMob 提供專屬程式碼片段後，把內容存成 Repository 根目錄的 `app-ads.txt`，公開網址會是：

```text
https://games.hirimu.cc/app-ads.txt
```

Google Play 的「開發人員網站」請填 `https://games.hirimu.cc`（可含路徑，不必填完整的 app-ads.txt 網址）。若只填 `https://hirimu.cc`，AdMob 只會到根網域找檔案，找不到這個子網域上的檔案。說明見：<https://support.google.com/admob/answer/9363762>

## 發布前驗證

- 中文工作室名稱：日沐工作室
- 英文工作室名稱：RIMU Studio
- 公開聯絡 Email：`hi.rimu.sunbathe@gmail.com`
- 隱私權政策生效日期：2026-11-29（ads-only v1：AdMob／UMP 獎勵廣告與同意聲明；本版本不提供應用程式內購買；release 不含 Play 遊戲服務）
- 網址能在未登入 GitHub 的無痕視窗開啟
- 網址使用 HTTPS，頁面不是 PDF，內容不可要求登入或編輯權限
- 每次加入廣告、分析、帳號、雲端存檔、內購、連線服務或第三方 SDK 時，先更新政策與 Google Play Data Safety
