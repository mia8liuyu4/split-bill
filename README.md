# 發票分帳

拍下發票或收據，用 AI 辨識店家、品項、金額與幣別，指定誰分攤哪一項，自動算出每個人應付多少、誰要轉帳給誰。支援外幣帳單與匯率換算。

整個程式只有一個檔案：`index.html`，不需要安裝或編譯。

## 放上 GitHub Pages

1. 在 GitHub 建立新的 repository，例如 `split-bill`（設為 Public）。
2. 上傳 `index.html`（和這份 `README.md`）到 repository 根目錄。
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等一兩分鐘，網址會是 `https://<你的帳號>.github.io/split-bill/`。

## 第一次使用

1. 到 [console.anthropic.com](https://console.anthropic.com/settings/keys) 建立 API 金鑰，並在 **Limits** 設定每月花費上限。
2. 打開網頁，在右側「AI 辨識設定」貼上金鑰並儲存。
3. 建立分帳群組、加入成員，就可以上傳發票了。

## 注意事項

- **API 金鑰只存在你自己的瀏覽器**（localStorage），辨識時直接送到 Anthropic。不要把金鑰寫進 `index.html` 或上傳到 GitHub，任何人都看得到。
- 朋友用同一個網址時，要各自貼上自己的金鑰才能用 AI 辨識；沒有金鑰也能手動輸入或貼上文字。
- GitHub 版的帳單資料只存在各自的瀏覽器，不會同步。算完請用「複製結算文字」貼到群組。
- 「抓今日匯率」使用 open.er-api.com 的參考匯率，實際刷卡匯率可能不同，可以自行修改。
- AI 辨識使用 Claude Opus 5.5（`claude-opus-5-5`），每張收據約 NT$1～2。若遇到模型拒絕處理，會自動改由其他模型重試（server-side fallback）。
