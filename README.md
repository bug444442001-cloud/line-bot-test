# LINE 通知機器人（測試版）

這是一個使用 LINE Messaging API 建立的簡易通知機器人。當使用者傳送訊息給機器人時，伺服器會即時回覆並可觸發自動化動作（如寄送 Email）。

## 🚀 功能特色

- 接收使用者訊息並即時回覆
- 可擴充為觸發 Email、記錄日誌等自動化流程
- 使用 Python Flask 架設 Webhook 伺服器

## 🛠 使用方式

1. 建立 LINE Messaging API 頻道並取得 Channel Access Token 和 Channel Secret
2. 部署 Flask Webhook 伺服器（可使用 Ngrok 測試）
3. 將 Webhook URL 設定到 LINE Developers Console
4. 加入機器人為好友並開始互動

## 🔐 隱私政策

本 LINE 機器人僅用於個人用途，不會收集、儲存或分享任何使用者個人資料。所有訊息僅用於即時回覆，並不會進行任何形式的分析或保存。

若有任何疑問，請聯絡開發者。

## 📜 使用條款

本 LINE 機器人為個人開發測試用途，使用者可自由與機器人互動。請勿傳送違法、騷擾或不當內容。

開發者保留隨時終止服務的權利。

## 📧 聯絡方式

如有問題或建議，歡迎聯絡開發者：`your.email@example.com`
