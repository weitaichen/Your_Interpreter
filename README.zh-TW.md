<div align="center">

# Your Interpreter

**會議、演講、參訪用的英譯中即時字幕系統。**

一位英文講者 →（單向）→ 全場觀眾各自用手機看台灣繁體中文字幕。

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/weitaichen/Your_Interpreter@main/media/intro.mp4"><img src="media/intro.webp" width="840" alt="手機上英文字幕出現後接著補上繁體中文，最後整排手機一起看"></a><br>
  <sub>觀眾頁的實際畫面，句子與譯文為範例。點圖看完整影片。</sub>
</p>

[![Node](https://img.shields.io/badge/node-%E2%89%A520-3c873a)](https://nodejs.org)
[![Dependencies](https://img.shields.io/badge/相依套件-零-brightgreen)](package.json)
[![PWA](https://img.shields.io/badge/PWA-可安裝-5a4fcf)](public/manifest.webmanifest)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

[快速開始](#快速開始) · [架構](#架構) · [三個設計決策](#三個設計決策) · [部署](#部署到-render) · [English](README.md)

</div>

---

## 這是什麼

你坐在一場全英文的演講裡，旁邊十個人如果能看中文會聽得懂很多。

把一台筆電的麥克風對著講者，把網址發給其他人，全場每支手機就會逐句顯示英文與台灣繁體中文，大約落後講者一秒。

```
講者：  "The supply chain, after the kubernetes rollout, went through several phases."
畫面：  供應鏈在 kubernetes 導入之後，經歷了幾個階段。
```

不用裝 App、不用註冊帳號、觀眾人數不影響費用。

## 特點

| | |
| --- | --- |
| **零相依** | `package.json` 裡根本沒有 `dependencies`。Node 20 內建的 `http`、`fetch`、`crypto` 就夠了，`npm install` 等於什麼都不做。 |
| **講台灣話** | 提示詞明列 20 組以上台／中用語對照（軟體不是軟件、網路不是網絡、資料不是數據）並要求全形標點。 |
| **英文先出、中文緊接著補** | 英文一辨識完立刻廣播，譯文稍後補進同一句。觀眾不會盯著空白畫面。 |
| **撐得住會場網路** | 三處自動重連，加上 `Last-Event-ID` 補送 —— 手機斷線再回來，漏掉的句子會自動補上。 |
| **會降級，不會整個死掉** | Deepgram 連續失敗 6 次就自動退回瀏覽器內建的 Web Speech，品質較差但全場還有字幕看。 |
| **詞彙表同時餵兩邊** | 一份 `glossary.json` 同時送進翻譯提示詞和 Deepgram 的 `keyterm` —— 專有名詞**又聽得準、又譯得一致**。 |
| **逐字稿掉不了** | 寫檔、存記憶體、再鏡射一份到操作員瀏覽器的 `localStorage` —— 最後這份是唯一撐得過伺服器重啟的。 |
| **自動整理筆記** | 觀眾按一下就能拿到結構化中文筆記（摘要、大綱、術語表、值得追問的問題），由中英對照逐字稿生成。 |
| **可安裝** | manifest + service worker，觀眾頁可「加入主畫面」全螢幕開啟；Wake Lock 讓手機整場不鎖屏。 |

## 快速開始

```bash
git clone https://github.com/weitaichen/Your_Interpreter.git
cd Your_Interpreter
cp .env.example .env     # 把你的 API key 填進去
node server.mjs
```

啟動時終端機會印出**房間碼**（給觀眾）和**操作金鑰**（只給你自己）。

| 角色 | 網址 |
| --- | --- |
| 操作員（收音） | `http://localhost:8787/captioner` |
| 觀眾 | `http://<你的區網IP>:8787/?room=<房間碼>` |

第二列不用自己打字，收音頁有「複製觀眾網址」按鈕。

> **一把 key 都不填也能跑。** 收音頁會退回瀏覽器 Web Speech，觀眾只會看到英文 —— 足夠在花任何錢之前先把整條路徑跑通。

## 設定

把 `.env.example` 複製成 `.env`。所有變數都是選填。

| 變數 | 說明 |
| --- | --- |
| `DEEPGRAM_API_KEY` | 語音辨識。[Deepgram](https://console.deepgram.com) 新帳號送 US$200 額度。**不填也能跑**，會自動退回 Web Speech。 |
| `GEMINI_API_KEY` | 翻譯。到 [Google AI Studio](https://aistudio.google.com/apikey) 免費申請，不用信用卡。 |
| `ANTHROPIC_API_KEY` | 翻譯（替代）。兩個都填時由 `TRANSLATE_PROVIDER` 決定。 |
| `STT_LANGUAGE` | 講者口音。預設 `en-GB`（英國腔），美國腔改 `en-US`。 |
| `STT_MODEL` | Deepgram 模型，預設 `nova-3`。 |
| `TRANSLATE_PROVIDER` / `TRANSLATE_MODEL` | `gemini` 或 `claude`，以及用哪個模型。 |
| `SUMMARY_MODEL` | 整理筆記用的模型。一場只呼叫一次，值得用強一點的。 |
| `ROOM_CODE` / `OPERATOR_KEY` | 不填會在每次啟動時隨機產生。**多天活動請固定下來**，網址才不會每天變。 |
| `PORT` | 預設 `8787`。 |

**絕對不要把 `.env` 進版控。** `.gitignore` 已經排除了，而且任何 key 都不會送到瀏覽器 —— 收音頁拿到的是 300 秒的 Deepgram 短期 token。

## 架構

```
🎤 講者英文
      │
┌─────▼───────────┐
│ Captioner 收音頁 │  操作員筆電
└─────┬───────────┘
      │ ① 跟 Relay 要 Deepgram 短期 token（300 秒）
      │ ② 直連 Deepgram WSS 送 16kHz PCM
      │ ③ 逐句 POST 純文字回 Relay
┌─────▼──────────────────────┐
│ Relay 伺服器（Node，零相依） │  API key 只在這裡
│  ④ 翻成台灣繁體中文          │
│  ⑤ SSE 廣播 + 逐字稿存檔     │
└─────┬──────────────────────┘
      │ SSE { 英文, 中文 }
   ┌──┴───┬────────┬──────┐
 iPhone Android  筆電    …
```

### 路由

| 方法 | 路徑 | 用途 |
| --- | --- | --- |
| `GET` | `/` · `/viewer` | 觀眾頁 |
| `GET` | `/captioner` | 收音頁 |
| `GET` | `/healthz` | 健康檢查 —— 也用來叫醒休眠中的免費方案實例 |
| `POST` | `/api/stt-token` | 發 300 秒 Deepgram token，key 本身不離開伺服器 |
| `POST` | `/api/caption` | 操作端送出一句完整英文 |
| `GET` | `/api/stream` | 觀眾的 SSE 串流，支援 `Last-Event-ID` 補送 |
| `GET` | `/api/transcript` | 下載中英對照逐字稿 |
| `POST` | `/api/summarize` | 由逐字稿產生結構化中文筆記 |

## 三個設計決策

這三處都刻意沒有選最直覺的做法，理由值得寫下來。

<details>
<summary><b>音訊由收音頁直連 Deepgram，不經過 Relay</b></summary>

<br>

會想讓音訊繞經伺服器，通常是為了不讓 API key 外露 —— 但 Deepgram 的 `/v1/auth/grant` 用 300 秒的短期 token 就解決了，key 本身仍然只在伺服器。

直連換來三件事：會場的上行頻寬只需扛一次音訊而不是兩次、少一跳延遲、Node 端完全不需要自己實作 WebSocket 伺服器 —— 這正是相依清單能保持空白的原因。

</details>

<details>
<summary><b>觀眾端用 SSE 而不是 WebSocket</b></summary>

<br>

觀眾是純單向接收，SSE 剛好就是這麼多協定，而且 `EventSource` **每個瀏覽器都會原生自動重連** —— 斷線韌性直接免費拿到，不用自己寫、也不用自己測重連邏輯。搭配 `Last-Event-ID`，手機在爛網路下掉線再回來，漏掉的句子會立刻補送。

</details>

<details>
<summary><b>選 Render，不選 Vercel</b></summary>

<br>

Vercel 是 serverless，官方文件明說「沒有內建方法可以把訊息廣播到其他實例持有的連線」。這個系統的核心就是「收到一個 POST → 推給十條開著的連線」，而在 Vercel 上這些會落在彼此看不到記憶體的不同實例。

兩條繞路各有代價：

- **外掛 Redis 當共享記憶體** —— 十條連線整天握著約 840 GB-小時，是 Hobby 方案 360 GB-小時的兩倍以上。超額不是收你錢，而是**暫停專案** —— 字幕會在會議中途整個停掉。
- **外包給 Ably／Pusher** —— 這條真的可行，免費額度也夠用（200 連線、600 萬則訊息）。哪天規模超出 Render 就走這條。

選 Render 的理由是：常駐 Node 行程對長連線不設固定時長上限、程式碼零改動即可運作，而且少一個服務就少一個活動前沒排練過的故障點。

</details>

## 部署到 Render

本機跑只有同一個 Wi-Fi 的人連得到。要讓觀眾用自己的手機網路連，就必須有 HTTPS —— 麥克風權限和 PWA 安裝都硬性要求。

1. 把這個 repo 推到 GitHub。`.gitignore` 已排除 `.env` 和 `transcripts/`。
2. Render → **New → Blueprint** → 選這個 repo。
3. Render 讀到 `render.yaml` 會跳出來問你四個祕密：`DEEPGRAM_API_KEY`、`GEMINI_API_KEY`、`ROOM_CODE`、`OPERATOR_KEY`。
4. 拿到網址 `https://<服務名>.onrender.com`。

`render.yaml` 的 `region` 請挑離**會場**最近的節點，不是離你最近的。

> **免費方案要知道的兩件事。** 每月 750 instance 小時，任何活動都遠遠用不完。但閒置 15 分鐘會休眠、喚醒約 1 分鐘 —— 所以開場前兩分鐘先打一次 `/healthz`，或是花 $7／月升 Starter 永不休眠，就不用再想這件事。

> **⚠️ 免費方案沒有持久磁碟。** 實例一重啟 `transcripts/` 就整個消失。所以操作員的瀏覽器自己留了一份，「下載逐字稿」是**直接在本機產生檔案、完全不經過伺服器**。每場散會後按一次 —— 這是唯一要記得的事。

完整待辦在 [**DEPLOY.md**](DEPLOY.md) —— 從建 repo、部署後驗證、彩排，到活動當天的固定流程與故障對照表。

## 針對你的活動調整

活動前把 `glossary.json` 換成你自己的詞彙。這是整個 repo 裡效益最高的一個檔案。

```json
{ "terms": [
    { "en": "Dr. Jane Smith",    "zh": "",         "kt": true },
    { "en": "quantum annealing", "zh": "量子退火", "kt": true },
    { "en": "supply chain",      "zh": "供應鏈" }
]}
```

- `zh: ""` 代表字幕保留英文原文 —— 人名、產品名適用。
- `kt: true` 會額外把這個詞送給 Deepgram 當 **keyterm**。只留給模型很可能聽錯的罕見專有名詞；keyterm 太多會讓模型 force-fitting，把音訊裡根本沒說的詞硬湊出來。上限 40 個。

三支輔助腳本讀的是同一份 `.env`：

```bash
node bench.mjs 20          # 量測從你這台機器出去的真實翻譯延遲
node estimate-cost.mjs 5 6 # 5 天 × 6 小時的費用，提示詞長度從實際檔案讀出來算
node check-deepgram.mjs    # 確認你的 Deepgram key 有哪些權限
```

`bench.mjs` **一定要在你實際會用的那台機器、那個網路環境下跑** —— 數字包含網路往返，而那正是決定你該選哪個模型的依據。

## 成本

以一場 40 小時、全場觀眾的活動估：

| 項目 | 金額 |
| --- | --- |
| Deepgram 語音辨識 | **US$0** —— 約用掉 $19，在 $200 新帳號額度內 |
| Gemini 翻譯 | **US$0～5** —— 多半在免費額度內 |
| Render 免費方案 | **US$0** |
| Render Starter（選配，永不休眠） | US$7／月 |
| **合計** | **US$0～12** |

觀眾人數不影響費用。每句只在伺服器翻譯一次再廣播 —— 50 個觀眾和 1 個觀眾的成本完全相同。

## 檔案結構

```
server.mjs              relay：STT token、翻譯、SSE 廣播、存檔、筆記
public/captioner.html   收音頁 —— 收音、Deepgram WSS、本機逐字稿
public/viewer.html      觀眾頁 —— 字幕、字級、螢幕恆亮、筆記
public/docx.js md.js    前端逐字稿匯出，不經伺服器
glossary.json           你的活動詞彙（翻譯提示詞 + Deepgram keyterm）
render.yaml             Render Blueprint，一鍵部署
bench.mjs               翻譯延遲量測
estimate-cost.mjs       依實際提示詞長度估算費用
check-deepgram.mjs      Deepgram key 權限檢查
```

## 已驗證 / 未驗證

**已測過：** 全部路由與權限檢查、路徑穿越防護、12 個同時觀眾全數收到、中途加入補看、`Last-Event-ID` 斷線補送、逐字稿存檔與下載、Gemini 與 Claude 兩條翻譯路徑的請求格式（以無效 key 打真實端點，回的是授權錯誤而非格式錯誤）、`/healthz`、磁碟消失後改讀記憶體的 fallback、收音頁重新整理後從 localStorage 還原逐字稿。

**未測過**（需要真的 key 或真的環境）：Deepgram 實際串流的完整路徑、實際翻譯品質、Service Worker 註冊、iOS Safari，以及 `SIGTERM` 優雅關閉 —— Windows 不會真的把訊號交給 Node，Linux 才是真實目標環境。

## 授權

[Apache License 2.0](LICENSE)
