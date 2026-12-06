---
description: 使用開放式的 Agent2Agent（A2A）協議，將您的 AI 助理與代理工具直接連接至 Adobe Learning Manager 的學習助理功能。
jcr-language: en_us
title: A2A 支援
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Adobe Learning Manager 的 Agent2Agent（A2A） 支援

Adobe Learning Manager 透過開放的 A2A 協議，公開一個學習助理代理 `almLearnerAssistant`程式。 任何相容 A2A 的用戶端（包括您自己的自訂代理程式或支援的第三方 AI 助理）都能利用您組織現有的 Adobe Learning Manager OAuth 憑證，發現其功能並直接呼叫。

代理能根據您組織自有目錄回答學習問題，建立個人化多課程學習路徑，並引導學習者使用 Adobe Learning Manager，所有過程皆透過標準且可探索的介面完成。

## 什麼是 A2A？它在這裡為什麼重要？

Agent2Agent（A2A）是一種開放、與廠商中立的協議，讓獨立的 AI 代理能夠彼此發現彼此的能力並直接溝通，無需進行客製化的點對點整合作業。 你不必為組織使用的所有 AI 助理打造專屬連接器，只需依照 A2A 協議整合一次——任何 A2A 相容客戶端即可與 Adobe Learning Manager 的學習助理溝通。

這表示你組織自有的 AI 計畫——內部助理、代理程式協調平台或支援的第三方工具——可以在不離開員工現有工具的情況下，為他們提供與學習相關的協助。

## 您的整合能做到什麼

Adobe Learning Manager 的公開代理人卡宣稱三種不同的技能。 每個系統在幕後對應到專門的功能，但對你而言，是作為單一且一致的代理。


### 學習問答

**answer_assistant**

回答基於您組織自有 Adobe Learning Manager 目錄的事實性、概念性及內容專屬學習問題——課程、認證、學習計畫及工作輔助工具。 可以總結某項內容，或將兩項並列比較。

「敏捷基礎課程和 Scrum Master 認證有什麼差別？」

### 個人化學習路徑

**learning_path_assistant**

進行引導式對話，了解學習者的目標、目標角色或技能差距，並產出一份保存妥當、結構化且多課程的學習路徑——而非一次性的答案。

「幫我準備擔任產品經理的角色」

### 操作指南

**knowledge_assistant**

逐步指導您以學習者身分使用 Adobe Learning Manager 本身——報名課程、追蹤進度、徽章與證書。 資料來源：官方Experience League文件。

「我該如何報名 Adobe Learning Manager 的課程？」

## 開始

1. 尋找代理卡

   從您 Adobe Learning Manager 網域中已知的發現路徑擷取公開且未經驗證的代理程式卡片。 它會告訴你的 A2A 客戶端代理的名稱、技能、支援的協定版本、端點，以及如何驗證。

   `<your-alm-domain>` 是您組織登入 `learningmanager.adobe.com` 的 Adobe Learning Manager 主機，例如，還是區域性主機，例如 `learningmanagereu.adobe.com`。 用同一個主機做搜尋 API，然後從卡上取得 A2A 端點，而不是自己建置。

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. 使用 Adobe Learning Manager OAuth 令牌進行驗證

   每次發現後的通話都需要在 `Authorization` 標頭中輸入有效的 Adobe Learning Manager 存取權杖。 該令牌必須由代理人代表的學習者&#x200B;*發行*。如果您的組織尚未具備發行憑證的整合，請參閱 [取得學習者存取憑證](#obtain-token)。

   ```
   Authorization: oauth <your-access-token>
   ```

3. 發送訊息

   POST 一個 JSON-RPC 請求至代理程式卡片 `supportedInterfaces`中的 URL 。 以下範例使用 A2A 1.0 （`SendMessage`）。 使用 `SendStreamingMessage` with `Accept: text/event-stream` 可逐步接收答案。 舊版 A2A 0.3 用戶端仍可繼續使用 `message/send` / `message/stream`。

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. 閱讀答案並持續對話

   依序將代理的簡訊串連起來，顯示引用，並在回覆 `contextId` 時（以及 `taskId` 代理等待輸入時）發送後續訊息。

## 代理人卡、技能卡與延伸卡

代理人卡 `/.well-known/agent-card.json` 是公開的，不需要代幣。 快取它，但定期更新，或在公告的端點停止運作時重新更新，這樣端點與功能變更就不需要客戶端版本。 忽略你不認識的欄位。

| 場地 | 內容 |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | 每個協定版本只有一個項目，每個條目為 `url`、 （`JSONRPC`&#x200B;`protocolBinding`） 和 `protocolVersion` （ `0.3`&#x200B;`1.0` 和 ）。目前兩個項目都指向相同的 URL;請選擇符合您客戶版本的那一個。 |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. 推播通知並未被宣傳。 |
| `defaultInputModes` | `text/plain`， （ `application/json` JSON 用於 [學習物件參照](#entities)） |
| `defaultOutputModes` | `text/plain` （結構化資料如引用以 JSON 資料部分形式提供） |
| `securitySchemes` / `securityRequirements` | 使用 Adobe Learning Manager 存取權杖進行 HTTP `bearer` 驗證 — 請參閱[「驗證」。](#auth)目前該方案也包含 `bearerFormat: "JWT"`;Adobe Learning Manager 的存取權杖是 **不透明字串，而非 JWT**，因此請勿將其解碼或驗證為 JWT。 |
| `skills[]` | 以下三個技能，分別具有 `id`、 `name`、 `description`和 `tags` `examples`。 擴充卡片會列出已登入學習者帳戶啟用的技能。 |

| 技能編號 | 名稱 | 使用它用於 |
| --- | --- | --- |
| `answer_assistant` | 答錄助理 | 以目錄為基礎學習問題;依主題、技能或角色尋找內容;總結一個學習對象或比較兩個或以上。 |
| `learning_path_assistant` | 學習路徑助理 | 多輪對話，建立個人化、多課程的學習路徑，朝向目標或角色。 |
| `knowledge_assistant` | 知識助理 | 如何以學習者的&#x200B;*身分使用 Adobe Learning Manager*（報名、進度、徽章、證書、導航），資料來源：Experience League。不適用於管理員、作者或管理員任務。 |

**你不是自己選擇技能的。** 每個請求都會送到同一個端點。 代理會讀取學習者的最新訊息與對話紀錄，並將其導向正確的功能。 完全照著輸入轉發學習者的話語——不要加上像「把這個送給學習路徑助理」這樣的路由指令。

### 公卡與加長（認證）卡之比較

由於 `capabilities.extendedAgentCard` ， `true`已驗證的用戶端可以使用學習者的令牌在代理端點呼叫 `GetExtendedAgentCard` （A2A 1.0）：

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | 公卡 | 擴充卡 |
| --- | --- | --- |
| 如何取得 | `GET /.well-known/agent-card.json`，無標記 | `GetExtendedAgentCard` 使用學習者的存取權杖 |
| 技能列表 | 學習助理能做什麼的一般描述 | 僅為學習者帳戶啟用的功能 |
| 使用它用於 | 登入前的發現 | 決定學習者登入後要提供哪些功能 |

擴展卡中的技能`id`、`name`、 `description`&#x200B;`tags` `examples`可能與公用卡不同，且不同帳號間也可能有所不同。這是預料之中的。 認證後，使用擴充卡，不要硬編碼公卡上的技能ID。 技能不管怎樣都是資訊性的：請求總是送到同一個端點，由代理程式負責路由。

## Authentication {#auth}

| 物業 | 價值 |
| --- | --- |
| 標題 | `Authorization: oauth <access-token>` （推薦）。 `Authorization: Bearer <access-token>` 也被接受，且符合代理卡中宣告的 HTTP 承載方案。 |
| 代幣類型 | 使用者&#x200B;**&#x200B;**（使用者情境）存取權杖，適用於使用助理的使用者。代理人會以該學習者的身份回答，利用其目錄可見性、註冊紀錄及已儲存的學習路徑。 |
| 令牌格式 | 不透明的繩。 把它當成秘密，不要試圖解析（代理人卡的 `bearerFormat: "JWT"` 提示不適用）。 |
| 代幣來源 | 帳戶中的 Adobe Learning Manager OAuth 應用程式 — 請參閱 [取得學習者存取權杖](#obtain-token) |
| 來電者是誰？ | 帳號與學習者僅&#x200B;**從存取權杖中取得**。標頭或請求內文中不需要帳號或使用者識別碼，且任何已傳送的識別碼都會被忽略。 |
| 發現 | `/.well-known/agent-card.json` 不需要代幣。 |

**處理過期的令牌。** 驗證失敗會回傳 **HTTP 401**，而非 JSON-RPC 錯誤。 回應內容取決於該代幣被拒絕的原因：

| 位置 | 401 車身 |
| --- | --- |
| 沒有 `Authorization` 標頭，或值不是格式正確的標記 | HTML 錯誤頁面 （`Content-Type: text/html`） |
| 格式良好的代幣，但已過期、撤銷或未知 | JSON （`Content-Type: application/json`），例如 `{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

串流請求也是如此：401 會以一般 HTTP 回應回傳，而非串流事件。 只根據狀態碼來判斷你的邏輯：對任何 401 進行刷新或重新取得該憑證，然後再嘗試一次請求。 如果重試結果也回傳 401，請停止並請學習者重新登入。 如果 401 是因為標頭遺失或格式不佳而造成的，只要重新整理是無法修復的，所以請檢查標頭是怎麼建立的。 不要解析主體或依賴其欄位，也不要依賴 `WWW-Authenticate` 標頭的存在。

切勿將瀏覽器 Cookie、瀏覽器會話憑證或其他瀏覽器產生的標頭複製到 A2A 整合中，切勿硬編碼令牌，也切勿將令牌寫入日誌或放入網址。 當學習者登出或切換帳戶時，請清除其所有快取的延伸卡片與對話狀態。

### 取得學習者存取權杖 {#obtain-token}

A2A 端點採用標準的 Adobe Learning Manager OAuth 2.0 授權碼流程。 所有 OAuth URL 都與代理卡相同 `<your-alm-domain>` 。 完整細節請參閱 [開發者手冊](https://experienceleague.adobe.com/zh-hant/docs/learning-manager/using/integration/developer-manual)。

1. **註冊申請。** 整合管理員會在 Adobe Learning Manager（*應用程式→註冊*&#x200B;的整合管理員→建立應用程式），並附有您的重新導向 URL 及範圍 `learner:read` 與 `learner:write`。 `learner:write` 用於改變學習者資料的動作，例如儲存個人化學習路徑。 注意 `client_id` 和 `client_secret`。
2. **請讓學習者登入。**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   登入後，學習者會被重新導向。`redirect_uri` `code`檢查一下是否 `state` 吻合。
3. **以代碼交換代幣** （伺服器端）：

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   回應包含 `access_token`、 及 `refresh_token` `expires_in` （秒）。 為該學習者安全地儲存刷新權杖。
4. **在到期** 前或到期時重新整理（以及代理程式中的任何 HTTP 401）：

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   利用 `expires_in` 回應來排程下一次刷新，而非假設固定的更新時間。 如果刷新失敗，請再次讓學習者完成登入。

保留 `client_secret` 並刷新伺服器上的代幣。 僅為快速測試，整合管理員可從 *開發者資源→測試與開發*&#x200B;存取權牌中產生短壽命學習者代幣;請勿在生產環境中使用這些代幣。

## 協定版本（1.0 與 0.3）

同一個端點同時服務兩個版本。 版本由請求標頭選擇 `A2A-Version` ：sent `A2A-Version: 1.0` ，適用於 A2A 1.0;沒有標頭或帶有 `A2A-Version: 0.3`的請求則視為 A2A 0.3。 在對話中持續使用同一個版本。 新的整合應使用 1.0;為相容性提供對 0.3 的支援，未來版本可能會被撤回。

| 概念 | 建議使用 A2A 1.0 | A2A 0.3（舊版） |
| --- | --- | --- |
| 版本標頭 | `A2A-Version: 1.0` | 省略 |
| 傳送（封鎖） | `SendMessage` | `message/send` |
| 傳送（串流） | `SendStreamingMessage` | `message/stream` |
| 取得/取消任務 | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| 使用者角色 | `"role": "ROLE_USER"` | `"role": "user"` |
| 文字部分 | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| JSON 資料部分 | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| 串流事件包裝器 | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| 任務狀態 | `TASK_STATE_WORKING`， `TASK_STATE_INPUT_REQUIRED`， `TASK_STATE_COMPLETED`， ... | `working`， `input-required`， `completed`， ... |
| 非串流回應 | 任務於 `result.task` | 任務直接在 `result`，且; `"kind": "task"`訊息可傳送 `"kind": "message"` |
| 擴展代理卡 | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| 回合結束 | 狀態更新，其狀態為 `TASK_STATE_COMPLETED`、 `TASK_STATE_INPUT_REQUIRED`、 `TASK_STATE_FAILED`或 `TASK_STATE_CANCELED` `TASK_STATE_REJECTED`;接著串流關閉 | 狀態更新與 `"final": true` |

本頁其餘部分顯示 A2A 1.0 範例;請將上述映射套用至 0.3。

## 傳送請求

### 串流請求

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### 非串流請求

使用 `"method": "SendMessage"` 和 `Accept: application/json`。 回合結束後，呼叫會回來。 回答通常需時 5–30 秒，因此請設定用戶端逾時至少 120 秒。

### 請求欄位

| 場地 | 必需 | 筆記 |
| --- | --- | --- |
| `id` | 是的 | JSON-RPC 請求 ID。 每個請求都新增數值。 |
| `message.messageId` | 是的 | 每一回合都有全新、獨特的價值。 |
| `message.role` | 是的 | `ROLE_USER` |
| `message.parts` | 是的 | 一個包含學習者訊息的文字部分，以及一個可選的 JSON 資料部分用於學習物件參考。 其他零件類型（檔案、影像、原始位元組）則被拒絕。 |
| `message.contextId` | 不 | 第一回合省略——代理人會先建立一個並返回。 每次追蹤時都把它送上去。 |
| `message.taskId` | 不 | 將它送去回應正在等待輸入的任務（`INPUT_REQUIRED`）。 切勿傳送已完成任務的 ID。 |
| `configuration` | 不 | 可選配 A2A 1.0 請求設定。 `historyLength` 限制回傳的值 `history` （`0` 回傳 none）。 `returnImmediately: true` 立即回 `SendMessage` 傳任務 `TASK_STATE_WORKING` ，接著你用 `GetTask`該任務進行輪詢。 `acceptedOutputModes` 會被忽略（輸出永遠是文字加上 JSON 資料部分）。 0.3 欄位 `blocking` 對 1.0 請求沒有影響。 |

## 對話、任務與任務狀態

工作會以&#x200B;**對話`contextId`**&#x200B;中的&#x200B;**任務**（`taskId`）形式處理（）。一場對話可以包含許多任務，而一個任務在等待輸入期間可以跨越好幾個回合。 在串流回應 `result.task` 的第一個事件中，兩個 ID 都會回傳;在非串流回應時，則會回傳兩個 ID。

| 州 | 意義 | 客戶應該做什麼 |
| --- | --- | --- |
| `TASK_STATE_WORKING` | 答案正在產生中。 | 繼續看直播吧。 |
| `TASK_STATE_COMPLETED` | 轉彎完成。 | 顯示答案。 如需後續查詢，請發送一則包含相同`contextId`且&#x200B;**否**`taskId`的訊息。 |
| `TASK_STATE_INPUT_REQUIRED` | 客服人員問了學習者一些問題，然後在等待（這在學習路徑對話中很常見）。 | 顯示問題。 將學習者的回覆寄出，並附上相同的`contextId` **&#x200B;**&#x200B;`taskId`與相同的。 |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | 回合結束時沒有答案。 | 顯示錯誤並讓學習者重試。 |
| 其他狀態（例如 `TASK_STATE_AUTH_REQUIRED`、 `TASK_STATE_UNSPECIFIED`） | 此代理目前未使用。 | 如果收到，就把它當作回合結束，並指出錯誤。 |

僅包含 的 `contextId` 後續訊息仍保留對話紀錄，但會啟動新的任務。 `TASK_STATE_COMPLETED` 是一回合的結束，不一定是多回合對話的結束。

你之後可以用 （） 擷取任務`GetTask`，回傳任務的全且 `artifacts`&#x200B;`history` 。`{"id": "<taskId>"}`如果只需要目前狀態，則加入 `"historyLength": 0` ： `history` 則為空或不存在。 以 （`{"id": "<taskId>"}`） 取消執行中的任務`CancelTask`;它會回傳任務 `TASK_STATE_CANCELED`。

**響應形狀因方法而異。** `GetTask`並直接`CancelTask`*返回任務*。`result`&#x200B;`SendMessage` 包裹於 `result.task`：

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

若要從 `GetTask` 結果建立答案（例如在 之後 `returnImmediately: true`），請參考「閱讀非串流回應」。

## 閱讀串流回應

回應是伺服器發送事件。 每個事件都是一行以 JSON-RPC `data:` 回應開頭;事件之間以空白行分隔。 事件可以使用`\r\n`行尾——兩者皆作為分隔符處理`\r\n\r\n`&#x200B;`\n\n`。網路讀取可以分割或合併事件，因此先緩衝直到完整事件到達，然後解析其 JSON。

在下方的簡化範例中，長事件會被換行，並 `…` 標記省略的內容以提升閱讀性。 在 Wire 上，每個事件都是一行包含完整 JSON 的單 `data:` 行。

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### 建立答案文本

1. 每 `statusUpdate` 則訊息都包含回答的一小 **部分** （幾句話）。 依送達順序附上 `text` 零件。
2. **在訊息中跳過文字 `metadata.isFullResponse` 與結構化框架，其 為 `true`。** 每回合結束時，代理人會重新傳送一份合併後的答案;若將其附加，答案會顯示兩次。 （副本也可以是空的。）
3. **請務必合併`citations`工件，包括以標記編號鍵入的 `isFullResponse: true`。**&#x200B;合併後的複本會重複您可能已有的引用，而以鍵合併則可移除重複的引用。 有些回應只會&#x200B;*在合併本中提供引用*，所以跳過會失去引用。參見 [引用資料](#structured)。
4. 有些狀態更新會顯示空白 `message` ——請忽略它們。
5. 資料 `"type": "reasoning"` 部分是關於代理正在做什麼的進度筆記。 顯示 `text` 為進度指示器，或忽略它們;它們不包含在答案中。 範例： `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`。 `reasoningType` 具有資訊性，且可能出現新的數值。
6. 回合結束時，會以協議版本中列出的回合結束狀態更新結束;隨後串流關閉。

## 讀取非串流回應

`SendMessage`回合結束後回傳`result.task`（縮寫;省略 和 `artifactId` 等欄位`messageId`，`…`標記省略內容）：

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

答案不&#x200B;**在**`status.message`中。建置方式與串流相同：將條目`history`部分依序連接`text`&#x200B;`ROLE_AGENT`，跳過與空`metadata.isFullResponse: true`項目的條目（`history`可包含 無或 `parts`的`role`裸`{}`物件）。閱讀每件&#x200B;**`citations`文物的引用**，並依引用編號合併。在非串流式回答中，引用的假象通常都帶有 `isFullResponse: true`，因此 **不要跳過，**&#x200B;否則答案將沒有來源。

**多回合任務。** 當您回覆正在等待輸入的任務（相同 `taskId`），回傳 `history` 時仍包含該任務先前回合的代理訊息。 學習者自己的訊息不包含在內。 若要只顯示新答案，請記住該任務先前回應有多少 `history` 條目，並只處理該位置之後的條目。

## 引用與結構化資料

### 引用

答案文字包含如 `[^1]` 或 `[^8][^9]`的標記。 每個標記都透過一個名為 `citations`的工件來解析。 其資料部分將標記號碼對應到 **多個來源陣列** （一個標記可參考多個來源）。 串流時，引用通常會出現兩次：一次是在答案串流時，一次則在合併副本`isFullResponse: true`中（）。 在非串流回應中，它可能只&#x200B;*會出現*&#x200B;在合併副本中。無論如何`isFullResponse`，都要處理所有`citations`工件，並以標記號碼鍵控，這樣重複的物品才會崩潰，且不會遺失任何東西。

來源欄位取決於答案所依據的是什麼：

| 答案類型 | 來源欄位 | 如何顯示 |
| --- | --- | --- |
| 目錄內容（課程、學習計畫、證照、工作輔助工具） | `lo_id`, `lo_type`, `lo_name` | 顯示 `lo_name`。 欲了解更多詳情，請致電 `GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` （例如 `course:1234567`）。 注意 `lo_id` 是數值字串（例如 `"1234567"`），而實體參照則使用前綴形式。 |
| 操作指南（Experience League） | `document_name`, `document_url`, `url`, `document_id` | 顯示 `document_name`;連結至 `document_url` （備援 `url`））。 兩種方式都可以—— `null` 只顯示名稱但不附連結。 |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

引用資料部分可能包含或不包含 `"mediaType": "application/json"`;請以工件名稱 `citations`來識別，而非以 `mediaType`。 將引用中的其他欄位視為內部欄位，且不要顯示。

### 結構化框架

除了文字與引用外，代理程式還能將結構化框架作為狀態訊息中的 JSON 資料部分或命名的產物傳送。 在文物`name`&#x200B;`data.type`或 上派遣，並保持文字和框架依照抵達順序。忽略你不認識的類型。 在合併副本中，幀也會在回合結束時重複出現 `isFullResponse: true` ;跳過該副本（如同文字）可避免重複顯示。 （引用為例外——詳見上文。）

| 類型 | 其中 | 目的 |
| --- | --- | --- |
| `citations` | 文物名稱 | 答案標記的來源（如上） |
| `reasoning` | 狀態訊息中的資料部分 | 進度記錄（可選顯示）： `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | 狀態訊息中的資料部分 | 學習路徑的建議主題，供學習者確認或變更 |
| `LEARNING_PATH` | 狀態訊息中的資料部分 | 生成的學習路徑 |
| `PERSONALIZED_PATH_SAVED` | 狀態訊息中的資料部分 | 確認路徑已儲存 |

## 詢問特定學習物件

若要總結、詢問或比較特定學習物件，首先使用 Adobe Learning Manager 搜尋 API 識別它們，然後在訊息中以佔位符`{1}`&#x200B;`{2}`、、...以及定義每個佔位符的 JSON 資料部分來引用它們。

### &#x200B;1. 尋找學習對象

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

只有 `query` 是必要條件，且 `include=model.instances` 是取得 所必需 `instanceId`的。 其他參數則是針對學習者選擇器的建議設定： `filter.loTypes`/`filter.snippetTypes` 限制結果為支援的學習物件類型及其名稱， `autoCompleteMode` 並 `matchType=phrase` 調整 Type-A-A-Ahead 的匹配，並將 `persistSearchHistory=false` 這些查詢排除在學習者的搜尋紀錄之外。

| 實體欄位 | 從搜尋回應中看 | 範例 |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` （備用 `data[].id`） | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | 資料分析導論 |
| `instanceId` | 尋找`included[]`與`type: "learningObject"`相同的`id`&#x200B;`loId`條目。它的 `relationships.instances.data[].id` 值用來識別實例。 在包含 `type: "learningObjectInstance"`的條目中查找這些 id`included[]`，並偏好帶有 `isDefault: true` 和 `state: "Active"`的那個。建議但可選：若沒有預設的啟用實例，請使用任一啟用實例或省略 `instanceId`;代理程式仍會從學習物件回應。 | `course:1234567_7654321` |

### &#x200B;2. 在訊息中引用它

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

文本中的每個佔位符必須在 中擁有匹配的金鑰 `entities`。 其他例子：「{1}的先修條件是什麼？」、「完成{1}後我會學到什麼？」、「解釋{1}主題。」、「根據{1}建立複習計畫。」

### &#x200B;3. 比較兩個學習物件

在同一資料部分的每個學習物件中使用一個鍵：

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## 個人化學習路徑對話

先用一般訊息開始，例如「建立個人化學習路徑，幫助我成為資料工程師。」 不需要特殊參數。 接下來的對話會陸續展開：

1. **目標發現** ——客服人員詢問學習者的角色、目標、時間範圍、每週時間及過往經驗。 該回合以 結束。`INPUT_REQUIRED`
2. **主題確認** — 代理會傳送; `TOPIC_TREE_CARD`學習者會確認或要求變更。
3. **能力測驗** ——學習者可以做一個簡短測驗、描述過往經驗，或跳過。
4. **路徑審查** — 代理程式會在 `LEARNING_PATH`介紹文字與儲存/調整提示之間傳送 ，通常是 。 學習者可以提出問題、新增/移除/替換/重新排序課程，或更改目標。
5. **儲存** — 「保存這條學習路徑。」 返回 `PERSONALIZED_PATH_SAVED`。 如果儲存失敗（無可用內容、已儲存路徑限制、服務不可用），代理程式會在文字中說明原因——請顯示。

對每個學習者回覆：把它送到同一個端點，重複使用（`contextId`以及當狀態存在時`INPUT_REQUIRED`）`taskId`的 ，使用新的 `id`/`messageId` 數值，並且轉發學習者的文字而不重寫。

典型的學習者在對話中會回答：「我目前是軟體工程師，每週可以花五小時。」、「我已經懂基本的 Python 和 SQL。」、「這些主題看起來不錯。 繼續。」、「請以專注於 Apache Spark 的課程取代第二門課程。」、「儲存此學習路徑。」

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

目錄外的課程可以包含 `null` `courseID` `externalUrl`、 、 。 `externalProvider` `channel`

## 診斷： `respondingEntity`

代理訊息與產件攜帶 `metadata.respondingEntity`，一個陣列，用來命名產生回應的內部能力。 在整合測試與遙測中，確認問題是否如預期路由非常有用。

| 您可能看到的價值 | 典型需求 |
| --- | --- |
| `yukonGenAiAgent` （引用可能出現 `yukon_genai_agent`瑕疵） | 有關學習內容的問題;依主題、技能或角色尋找課程、認證、學習計畫或工作輔助工具;摘要或比較學習物件;寄送的問題 `entities` |
| `knowledgeAgent` | 關於使用 Adobe Learning Manager 的操作問題 |
| `plpAgent` | 學習路徑對話 |
| `orchestratoragent` | 問候與一般「你能做什麼」的問題直接解答 |

請僅將其視為診斷用途：值值可能會變動，且其拼寫可能因同一回應事件而異（例如 `yukonGenAiAgent` 訊息中卻 `yukon_genai_agent` 有引用偽件，或 `knowledgeAgent` 和 `knowledgeagent`），因此在比較前請先正規化（小寫並移除 `_`）。 它可能不存在（不要因為這點而拒絕原本有效的回應），而且絕不能用它來授權或在客戶端轉送請求。

## 錯誤次數 {#errors}

協定錯誤會以 HTTP 200 **的** JSON-RPC `error` 物件形式回傳。當 `error.data` 包含條 `google.rpc.ErrorInfo` 目時，代表它是 `reason` 穩定且機器可讀的程式碼——比起訊息文字，更偏好它。

這同樣適用於 `SendStreamingMessage`：如果請求被拒絕（例如參數無效，或傳送給已完成任務的訊息），回應將是一個帶有 `Content-Type: application/json`的單一 JSON-RPC 錯誤，而非事件串流。 在解析為伺服器傳送事件之前，請先檢查回應 `Content-Type` 。

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| 程式碼 | 原因 | 當 |
| --- | --- | --- |
| HTTP 401 | — | 缺少、畸形、過期或不明的代幣。 內文為 HTML 表示遺失或格式錯誤的令牌，JSON 表示過期或未知的令牌（參見 [驗證](#auth)）。 只使用狀態碼：檢查標頭是否存在且格式正確，刷新令牌並重試一次;如果再次失敗，請學習者登入。 |
| HTTP 429 | — | 請求太多了。 如果 `Retry-After` 有標頭，請等待該時間;否則則大幅後退。 不要在一個死循環裡重試。 |
| `-32601` | — | 未知的方法名稱（請檢查您協定版本的方法名稱）。 |
| `-32602` | `INVALID_PARAMS` | 無效的請求，例如缺少 `message`。 欄位詳細資料在 `error.data`中。 |
| `-32001` | `TASK_NOT_FOUND` | `GetTask`/`CancelTask` 用於未知任務。 |
| `-32002` | `TASK_NOT_CANCELABLE` | 取消已完成的任務。 |
| `-32004` | `UNSUPPORTED_OPERATION` | 傳送訊息給已完成的任務（例如重複使用已完成回合的 ）。`taskId`只用 `contextId`. 發送後續訊息。 |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | 不支援的零件類型，例如檔案或影像零件。 |
| `-32009` | `VERSION_NOT_SUPPORTED` | `A2A-Version` 標頭設定為非 `1.0` OR `0.3`版本，或僅 1.0 版本（例如 `GetExtendedAgentCard`），稱為 0.3。 |

上述代碼適用於 A2A 1.0 申請。 A2A 0.3 請求可在某些情況下接收通用 `-32603` 請求（例如取消已完成的任務）。

如果代理本身無法完成回答（例如某項依賴服務暫時無法使用），通常會以說明性的簡訊回覆，而非錯誤訊息——直接顯示給學習者看。

## 限制與不支援的功能

| 主題 | 詳細資訊 |
| --- | --- |
| 速率限制 | 每位學員的申請有速率限制。 精確限制未公開，且可能變更;設計為單一互動學習器（一次只請求一個，等待每個答案），並依錯誤說明[&#128279;](#errors)處理 HTTP 429。 |
| 回應時間 | 通常需 5–30 秒;學習路徑步驟可能更長。 使用至少 120 秒的用戶端逾時。 |
| 輸入 | 文字，以及用於學習物件參考的 JSON 資料部分。 不支援檔案、映像及原始位元組部分。 |
| 交通 | 僅限 JSON-RPC over HTTPS 版本。 不提供 REST 與 gRPC 綁定。 |
| 推播通知 | 不支援。 使用串流功能，或 `GetTask` 稍後檢查任務。 |
| 範圍 | 僅限學習者使用案例。 操作指南涵蓋以學習者身份使用 Adobe Learning Manager，而非管理員、作者或管理者任務。 |

## 議定書與技術參考

| 能力 | 詳細資訊 |
| --- | --- |
| 公務人員 | `almLearnerAssistant` |
| 協議版本 | A2A 1.0（目前， `A2A-Version: 1.0`）。 為了與較舊的 A2A 用戶端相容，也接受 0.3 風格的呼叫。 |
| 交通 | JSON-RPC 2.0 透過 HTTPS |
| 方法（1.0） | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| 串流 | 支援版本為 `SendStreamingMessage` （1.0） 或 `message/stream` （0.3） — 回應會在產生時逐步遞交 |
| 輸入格式 | `text/plain`, `application/json` |
| 輸出格式 | `text/plain`，以 JSON 資料部分與產物形式呈現結構化資料 |
| Authentication | Adobe Learning Manager OAuth 存取權杖 （`Authorization: oauth <token>`） |
| 提供者 | Adobe |

## 客戶實施檢查清單

1. 先把 `/.well-known/agent-card.json` 端點拿進 `supportedInterfaces` 來，用你協定版本的版本;不要硬編碼。 登入後，撥打 `GetExtendedAgentCard` 電話查看學習者帳戶啟用的功能。
2. 發送 `Authorization: oauth <token>`;在 HTTP 401 上重新整理權杖並重試一次，然後請學習者登入。 切勿硬編碼或記錄令牌，也不要將它們放入網址，或複製瀏覽器 Cookie。
3. 傳送 `A2A-Version: 1.0` 並使用 1.0 的方法名稱與訊息格式（或一致使用 0.3）。
4. 為每個請求產生新的 `id` 。`messageId`
5. 第一回合省略 `contextId` ;回來的回合則重複使用以作後續行動。 僅在回覆 時才新增`taskId`&#x200B;`INPUT_REQUIRED`。
6. 獨立解析每個 SSE `data:` 事件;接受 `\r\n` 行尾。
7. 將答案文字片段依序附加，並跳過文字與框架。`isFullResponse: true`
8. 透過每個&#x200B;**`citations`工件（包括`isFullResponse: true`一個）解析`[^n]`標記**，並以標記編號為鍵;支援學習物件與文件引用。
9. 使用你的 OAuth 應用程式中的學習者存取權杖，用該刷新權杖重新整理，並將其視為不透明（非 JWT）。
10. 讀取任務`result.task`&#x200B;`SendMessage`，但直接從 `result` 讀取 /`CancelTask`。`GetTask`
11. 依工件名稱 `data.type`或 ;保持其順序;忽略未知類型。
12. 將 `TASK_STATE_COMPLETED`、 `TASK_STATE_INPUT_REQUIRED`、 `TASK_STATE_FAILED`及 `TASK_STATE_CANCELED` `TASK_STATE_REJECTED` 視為回合結束 （0.3： `"final": true`）。
13. 當錯誤存在時，請依 ErrorInfo `reason` 處理;否則請在 `error.code`HTTP 429 上退一步;並至少使用逾時 120 秒。
14. 轉發學習者的話語，保持不變;不要新增路由指令或客戶端路由。
15. 僅用於 `respondingEntity` 診斷。

## 基於瀏覽器的用戶端

A2A 端點不支援來自網頁的跨來源（CORS）請求。 從你的伺服器或其他後端元件呼叫，並將存取權杖保留在伺服器端，而非瀏覽器程式碼中。

如對您的整合有任何疑問，請聯絡您的 Adobe Learning Manager 客戶團隊。
