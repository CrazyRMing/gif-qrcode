# GIF QR Code GitHub Pages

這個資料夾已整理成可上傳到 GitHub Pages 的靜態網站。

## 內容

- `index.html`: 首頁，顯示 GIF 與對應 QR code。
- `assets/gifs/SSR_scan_fit_animation_residual_abs_sum_renamed.gif`: GitHub Pages 使用的 GIF 檔。
- `qr/SSR_scan_fit_animation_residual_abs_sum_renamed.png`: 掃描後開啟 GIF 的 QR code。

## 預設網址

如果 GitHub 帳號是 `CrazyRMing`，repository 名稱是 `gif-qrcode`，發布後網址會是：

- 首頁: `https://CrazyRMing.github.io/gif-qrcode/`
- GIF: `https://CrazyRMing.github.io/gif-qrcode/assets/gifs/SSR_scan_fit_animation_residual_abs_sum_renamed.gif`
- 短網址: `https://tinyurl.com/2d3ynzls`

目前 QR code 指向上面的 GIF 網址。

## 發布步驟

1. 在 GitHub 建立 public repository：`gif-qrcode`
2. 將本資料夾推送到該 repository。
3. 到 GitHub repository 的 `Settings` -> `Pages`。
4. Source 選擇 `Deploy from a branch`。
5. Branch 選擇 `main`，資料夾選擇 `/ (root)`，按 `Save`。
6. 等待 GitHub Pages 部署完成後，使用首頁或 GIF 網址測試 QR code。

如果 GitHub 帳號或 repository 名稱不同，需要重新產生 QR code，否則掃描會導向舊網址。
