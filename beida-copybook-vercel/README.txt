北大親子讀經班｜佛經手抄本製作坊

部署方式（Vercel）：
1. 將本資料夾內的 index.html、vercel.json 放入 GitHub 專案根目錄。
2. 到 Vercel 選 Add New -> Project，匯入該 GitHub Repository。
3. Framework Preset 選 Other；Build Command、Output Directory、Install Command 均留空或使用預設。
4. 按 Deploy。部署完成後會取得 https://xxxx.vercel.app 網址。
5. 回到網站「分享給親子班」區塊，貼上正式網址並產生 QR Code。
6. 用手機相機掃描 QR Code，確認可正常開啟及列印。

注意：
- 本網站為純前端靜態網站，不需要資料庫、環境變數或登入。
- 使用者輸入的自訂經文只在當前瀏覽器頁面處理，不會上傳保存。
- 清松手寫體若要在所有裝置一致顯示，需確認字型授權並將字型檔加入網站；目前提供系統字型替代選項。
- PDF 輸出使用瀏覽器列印功能，請選擇「另存為 PDF」及 A4 紙張。
- QR Code 圖片由 QRServer 外部服務產生，產生時會將網址送至該服務。
