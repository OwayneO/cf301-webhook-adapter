# cf301-webhook-adapter

專案用於連接 CF301 鬥雞視訊源 的 WebSocket（wss://otdealer.dogila.co），接收並解析賽事事件，並將整理後的內容轉換成 地瓜 Webhook 所需的標準格式進行推送。

## 功能特色

- 連線至 CF301 WebSocket 資源
- 解析賽事事件（狀態、回合、輸贏結果…）
- 自動格式化成地瓜 Webhook Payload
- 穩定長連線（重試、錯誤處理、心跳維持）
- 可自由擴充事件處理邏輯

## 專案結構（示意）

```bash
cf301-webhook-adapter/
│── main.py                # 入口程式
│── socket_client/
│     ├── client.py        # WebSocket / TCP Client 管理
│     ├── handlers.py      # CF301 專用事件解析器
│     ├── config.py        # host / port / env 設定
│── utils/
      ├── webhook.py       # 地瓜 webhook 推送工具
      └── logging.py       # 日誌設定
```

## 安裝 & 執行

1. 安裝套件

```bash
pip install -r requirements.txt
```

2. 設定環境變數（.env）

```env
SOCKET_HOST=wss://otdealer.dogila.co
SOCKET_PORT=443
WEBHOOK_URL=https://your-webhook-endpoint
```

3. 啟動

```bash
python3 main.py
```

## Webhook Payload（範例）

你可以在：

```bash
socket_client/handlers.py
```

中擴增自定義事件邏輯，支援更多 CF301 狀態或轉換格式。
