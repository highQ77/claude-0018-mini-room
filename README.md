# 會議室：PeerJS 多人視訊聊天室

一個用 [PeerJS](https://peerjs.com/)（WebRTC）做的多人會議室，支援文字、語音和視訊。整個程式只有一個 `index.html`，不需要安裝套件、不需要建置，也不用自己架伺服器。

## 功能

- **文字聊天**：訊息直接傳給房間裡的每個人，會顯示發送者和時間。
- **語音和視訊**：多人同時通話，每個人可以分別開關麥克風和鏡頭。
- **麥克風和鏡頭預設關閉**：加入時不會詢問權限，第一次按下開啟時，瀏覽器才會詢問。
- **說話偵測**：有人說話時，他的畫面會亮起藍色外框。
- **狀態同步**：每個人的麥克風和鏡頭狀態會即時同步。鏡頭關閉時改顯示名字縮寫的頭像。
- **成員列表**：可以看到誰在會議中，以及每個人的麥克風和鏡頭狀態。
- **邀請連結**：一鍵複製連結，對方點開後會自動填好房間名稱。
- **主持人離開不影響會議**：建立房間的人離開後，剩下的成員會自動選出新的人接手，會議繼續進行。
- **響應式介面**：桌機和手機都能使用。
- **快速鍵**：`⌘/Ctrl + D` 開關麥克風，`⌘/Ctrl + E` 開關鏡頭。

## 快速開始

瀏覽器只有在 **`localhost` 或 HTTPS** 網址下才能使用麥克風和鏡頭，所以不能直接雙擊開啟 `index.html`，要用一個本機伺服器來開。

```bash
cd claude-0018
python3 -m http.server 8000
```

開啟 <http://localhost:8000>，輸入顯示名稱和房間名稱（中文也可以），按「加入會議」。

**單機測試**：開兩、三個瀏覽器分頁，輸入同一個房間名稱，就能互相看到彼此。

## 部署（給其他裝置使用）

手機或其他電腦要連進來，網頁必須放在 **HTTPS** 網址上，例如：

| 方式 | 說明 |
| --- | --- |
| GitHub Pages / Netlify / Vercel / Cloudflare Pages | 直接上傳 `index.html`，平台會自動提供 HTTPS |
| `ngrok http 8000` | 臨時把本機伺服器分享成一個 HTTPS 網址，適合測試 |

## 運作原理

```
            ┌───────────────────────┐
            │  PeerJS 配對伺服器     │  只負責讓大家找到彼此
            └──────────┬────────────┘
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
   ┌───────┐  WebRTC  ┌───────┐  WebRTC  ┌───────┐
   │ 成員 A │◀────────▶│ 成員 B │◀────────▶│ 成員 C │
   └───────┘          └───────┘          └───────┘
       ▲                                     ▲
       └─────────────── WebRTC ──────────────┘
```

1. **目錄主機**：PeerJS 本身沒有「房間」的概念。程式會把房間名稱轉成一個固定的 Peer ID（`pjroom-<房間名稱的十六進位編碼>`），第一個成功註冊這個 ID 的人就是「目錄主機」，負責記錄房間裡有哪些成員。
2. **加入房間**：新成員先連到目錄主機拿到成員名單，再跟名單上每個人各自直接連線（網狀 / mesh 架構），分別建立文字通道和影音通話。
3. **主持人交接**：目錄主機離開後，其他成員會在隨機的短暫延遲後搶著註冊同一個 ID，搶到的人成為新的目錄主機，其他人再重新登記。成員之間原本的連線不受影響。
4. **預設關閉麥克風和鏡頭**：加入時先送出「空白」的影音軌道（黑畫面、無聲）。按下開啟時才向瀏覽器要權限，再把真的軌道替換進每一路通話，不需要重新連線。

## 隱私與安全

- 影音和文字都透過 WebRTC 在成員之間直接傳送，並以 DTLS/SRTP 加密。PeerJS 配對伺服器只用來交換連線資訊，看不到通話內容。
- 聊天紀錄不會存到任何地方，離開或重新整理頁面後就會消失。
- **只要知道房間名稱就能加入**，沒有密碼或身分驗證。請使用不容易被猜到的房間名稱。

## 限制

| 項目 | 說明 |
| --- | --- |
| 人數 | 網狀架構下，每個人都要把影像分別傳給其他每一個人。視訊建議 **4～6 人**以內，只用語音或文字可以多一些。更大規模需要改用 SFU（例如 LiveKit、mediasoup）。 |
| 網路穿透 | 目前只用公開的 STUN 伺服器，在公司防火牆、對稱型 NAT 或部分行動網路下可能連不上。要穩定的話，需要設定 TURN 伺服器，見下方「進階設定」。 |
| 配對伺服器 | 預設使用 PeerJS 官方的免費雲端伺服器（`0.peerjs.com`），不保證服務品質。正式使用的話，建議自己架設。 |
| 瀏覽器 | 支援新版的 Chrome、Edge、Firefox、Safari（包含 iOS / iPadOS）。建議使用最新版。 |

## 進階設定

### 加入 TURN 伺服器

在 `index.html` 裡找到 `peer = new Peer();`，改成：

```js
peer = new Peer({
  config: {
    iceServers: [
      { urls: 'stun:stun.l.google.com:19302' },
      { urls: 'turn:your.turn.server:3478', username: 'user', credential: 'pass' },
    ],
  },
});
```

TURN 伺服器可以用 [coturn](https://github.com/coturn/coturn) 自己架設，或使用 Twilio、Metered、Cloudflare Calls 等付費服務。

### 自己架設 PeerJS 配對伺服器

```bash
npx peer --port 9000 --path /myapp
```

接著把程式裡**兩處** `new Peer(...)` 都加上伺服器設定：一處是 `peer = new Peer()`，另一處是 `claimDirectory()` 裡的 `new Peer(dirId)`。

```js
const PEER_OPTS = { host: 'your.server.com', port: 443, path: '/myapp', secure: true };
peer = new Peer(PEER_OPTS);
// claimDirectory() 內：
const p = new Peer(dirId, PEER_OPTS);
```

## 檔案結構

```
.
├── index.html   # 整個程式：HTML、CSS、JavaScript 都在這裡
└── README.md
```

## 技術

- [PeerJS 1.5.4](https://peerjs.com/)（從 unpkg CDN 載入）
- WebRTC：`getUserMedia`、`RTCPeerConnection`、`RTCRtpSender.replaceTrack`
- Web Audio API：用來偵測誰在說話
- 原生 HTML / CSS / JavaScript，沒有使用任何框架
