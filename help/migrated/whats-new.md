---
description: 了解 Adobe Learning Manager 2026 年 12 月版本中的新功能，包括報告建構圖表與虛擬教練。
jcr-language: en_us
title: Adobe Learning Manager 2026 年 12 月版本的新功能
exl-id: da46f186-3ff3-422a-af49-31c7405fd584
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: ae406a00ff3ec19086b6d293c7bea86087ead918
workflow-type: tm+mt
source-wordcount: '4718'
ht-degree: 1%
---

# Adobe Learning Manager 2026 年 12 月版本的新功能

即將推出的 Adobe Learning Manager 將引入多項新功能與強化，旨在簡化平台並擴展其功能。 這些更新簡化了日常工作流程，改善學習內容的組織與傳遞方式，並使整體體驗更加一致且直覺。

## 報表建構器圖表與儀表板

Adobe Learning Manager 現已支援在 Report Builder 中使用圖表與儀表板，讓管理員能直接在平台上視覺化報告資料。 管理員可從報告欄位建立圖表，且每個圖表中提供彙總與篩選功能。

報告建構器支援以下圖表類型：

* 數量很大
* 折線圖
* 條形圖
* 圓餅圖
* 樞紐分析表

報告儀表板會儲存由單一報告建立的圖表。 自訂儀表板結合多個報表的圖表，例如註冊資料與使用者資料，並支援最多 20 個小工具。 屬於報告的圖表會在您分享報告時共享。 這有助於管理員將目前的報告資料集中在一個檢視中，而不必重複執行報告。 圖表最多可顯示 10,000 個資料點，樞紐分析表則顯示最多 100 列與 100 欄。 如果圖表超過限制，請套用篩選器縮小結果範圍。 儀表板目前無法匯出。

[了解更多](/help/migrated/administrators/feature-summary/report-builder-visualization.md)

## Insights 代理報表在報表建立器中

管理員現在可以繼續在 Report Builder 中處理 Insights Agent 的答案。 當 Insights Agent 回答問題時，Report Builder 會以平行步驟將同一查詢對應到自身欄位。 管理員可以開啟、檢視、編輯並儲存報告。 在此，您可以使用與其他報表（例如訂閱）相同的報表建構器功能。

如果問題的一部分無法用 Report Builder 欄位表達，報告會將該部分列為空白。 如果缺失的部分是問題的核心，報告就不會提供。 複雜的查詢可能會產生較少的結果，因此在依賴報告之前，請先檢視每份報告。

[了解更多](/help/migrated/administrators/feature-summary/insights-agent.md#create-report-insights-agent)

## Adobe Experience Manager 資產整合

Adobe Learning Manager 現已與 Adobe Experience Manager 資產整合，讓作者能直接從集中式儲存庫存取並使用核准的學習內容與影像資產。 這省去了數位資產管理器（DAM）中資產管理團隊與 Adobe Learning Manager 課程建置團隊之間的手動下載與上傳步驟。

它改變了什麼：

* **存取核准資產：** 作者可在不離開 Adobe Learning Manager 的情況下瀏覽並選取 Experience Manager 資產，因此課程使用目前已核准的檔案，而非可能過時的本地複本。
* **保持課程資產最新：** 當資產在 DAM 中變更時，更新可自動流入使用該資產的課程，並在資產修訂時保持內容一致。
* **存取權依照既有權限進行：** 作者只會看到他們在 Experience Manager 資產中已擁有存取權的資產，因此在 Adobe Learning Manager 中瀏覽時會尊重與 DAM 本身相同的權限。

結果是從資產到學習者之間，有單一且受規範的路徑，減少了手動作業，也減少了版本不符的情況。

[了解更多](/help/migrated/integration-admin/feature-summary/aem-assets-integration.md)

## 檔案提交功能增強功能

檔案提交模組現支援團隊提交及基於評分標準的評估。 新增設定還會控制提交是否需要講師核准。

### 隊伍提交

講師現在可以為檔案提交建立團隊。 每隊為整個團隊提交一份檔案。 講師會評估提交的作品一次，結果適用於每位會員。 團隊形成有兩種方式：講師手動建立團隊，或是依據每隊成員或團隊數量，在實例開始日期前依排定流程建立團隊。

講師可在新的 **Teams 管理** 頁面管理團隊，並在團隊提交頁面上檢視工作。 當需要變更時，例如團隊成員離職，講師也可以取消已核准的提交，以解鎖團隊。 一個團隊最多可容納 100 名成員。 學習者可以查看自己的團隊、成員以及評估結果。 課程發佈後，團隊模組無法新增或刪除。

[了解更多](/help/migrated/learners/feature-summary/submit-assignment-as-team.md)

### 以評分標準為基礎的評量（評估計畫）

作者現在可以為檔案提交模組定義一個評分標準，稱為評估計畫。 評分標準支持有評分選項的客觀題目，以及以書面複習為主觀題目。

作者也可以設定以下設定：

* 學習者是否在提交前查看以評分標準為基礎的評量題目
* 無論評分是整體總分，還是每個標準的分數

每個問題都可以標記為必答，並設定以允許審查者發表評論。 以評分標準為基礎的評量最多可包含 100 題，作者需針對每個地區分別輸入問題。 課程發佈後，只有題目文本可以變更。

[了解更多](/help/migrated/administrators/feature-summary/team-submissions-and-rubrics.md)

### 講師核准或自動完成

作者現在可以選擇檔案提交是否需要講師核准或自動完成。 此設定與評估計畫無關。

## NRPS 的 LTI 支援

Adobe Learning Manager 現在可透過學習工具互通性中可選的名稱與角色配置服務端點讀取自訂學習者屬性。 它也會讀取發射請求中的訊息。 像國家或城市這類屬性會儲存在可分組的個人檔案欄位中。 啟動參數需要一個必要的前綴，以便 Adobe Learning Manager 能辨識它們。 有些學習系統，例如 Moodle，並不支援此端點。 請參閱整合文件了解更多。

[了解更多](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

## 學習助理的情境協定模型伺服器

ALM 讓學習者能透過模型情境協定（MCP）伺服器，存取他們既有的工具中的學習內容。 學習者可從任何地方存取 Learning Manager，包括 ChatGPT、Claude 及自訂代理程式。 在整合管理應用程式中設定伺服器，讓管理員能存取六項學習者核心工具。 其中包括兩個學習助理工具：Answer Agent 與 Personalized Learning Path。

伺服器提供以下功能：

* 搜尋
* 名單登記
* 取得學習物件
* 取得使用者設定檔
* 回答學習內容問題
* 取得個人化學習路徑

管理員可以編輯每個工具描述，以新增組織特定的範例。 用戶端會從伺服器的元資料讀取授權詳細資訊，因此安裝只需要用戶端 ID 和用戶端密鑰。

[了解更多](/help/migrated/integration-admin/feature-summary/configure-alm-mcp-server.md)

## 個人化學習路徑編輯與品牌標籤條

* 學習者現在除了現有透過聊天細化主題與課程清單的選項外，還能在單一步驟中移除建議主題或課程。
* 管理員現在可以透過品牌頁面重新定位學習者首頁上的個人化學習路徑條。

[了解更多](/help/migrated/administrators/feature-summary/customize-learner-homepage.md#add-reorder-homepage-strips)

## 在虛擬教練中透過角色扮演練習技巧

Adobe Learning Manager 現提供 Virtual Coach，一套由 AI 驅動的角色扮演與教練解決方案，讓學習者在面對工作前能練習逼真的職場對話。 範例包括銷售異議、客戶升級處理及績效評估。

作者利用範本或 AI 助理，從自己的參考資料創建情境，學習者則與即時調整回應的 AI 角色對話。 每次課程結束後，學習者都能即時獲得關於知識與溝通風格的評分與教練回饋，並依據作者所定義的標準進行衡量。

Virtual Coach 支援九種語言，可作為獨立工作輔助工具使用，或嵌入課程中。

[了解更多](/help/migrated/authors/feature-summary/virtual-coach/what-virtual-coach-is.md)

## 學習者助理中的學習路徑引用

學習助理現在會引用包含原始課程的學習路徑，以及課程本身。 學習者可從引用中開啟課程概覽或學習路徑頁面。 從工作輔助工具中擷取的答案包含下載連結。 這有助於學習者找到能解答他們問題的訓練內容。

[了解更多](/help/migrated/learners/feature-summary/learner-ai-assistant.md#learning-path-citations)

## AI 助理配置

管理員助理提供兩個代理程式：Insights 代理程式與知識代理程式。 它們可以單獨設定。 學習助理提供三種代理：知識代理、回應代理與學習路徑代理。 它們可以與目錄設定一併設定。

[了解更多](/help/migrated/learners/feature-summary/learner-ai-assistant.md#configure-la-agents)

## Webhook 用於講師對學習物件實例的編輯

學習物件實例修改 webhook 現在會在講師編輯虛擬教室課程時觸發，除了管理員與作者變更外。 如課程時間、場地及報名人數限制等變動會觸發此現象。 無頭客戶可透過公開 API 取得課程詳細資訊，並將更新傳遞給學習者。

[了解更多](/help/migrated/integration-admin/feature-summary/webhook-instructor-edits.md)

## 合規小工具中的多重報名課程

合規小工具現在會列出學習者必須完成的每一個多重報名課程的實例。 每個項目都會顯示實例名稱。 如果某個實例有截止日期，任何沒有截止日期的實例都會被隱藏。 公開 API 的註冊端點透過一個可選參數支援相同的行為。

[了解更多](/help/migrated/api-changes-dec-2026.md#api-multienrolled-instances-lc-widget)

## 重新寄送虛擬教室課程邀請

擁有課程編輯權限的管理員現在可以從實例頁面重新發送會話邀請。 選擇 **「重新寄出**」，搜尋「學習者」，然後傳送。 此選項適用於目前及未來的虛擬教室課程。 對於多個實例中的學習者，邀請只會發送到所選實例。 未註冊課程的學習者會被跳過並附警告。

[了解更多](/help/migrated/instructors/feature-summary/resend-session-invite.md)

## Adobe Connect 錄影檢視自動出勤

Adobe Learning Manager 現在會在學習者播放錯過的虛擬教室課程錄影時，自動標記出席紀錄。 排程整合會從 Adobe Connect 擷取檢視器資料，並將播放時間與帳戶設定的完成條件進行比較。 管理員可在整合管理應用程式中設定排程。 Adobe Learning Manager 在判定出席時僅考慮實際觀看時間，因此跳過錄影不計入完成標準。

[了解更多](/help/migrated/integration-admin/feature-summary/track-attendance-through-adobe-connect.md)

## 適用於課程與實例的電子郵件建構器

Adobe Learning Manager 中的電子郵件建構器允許管理員與作者建立品牌化的學習者溝通範本。 在 2026 年 12 月版本的 ALM 中，完整的電子郵件建構器體驗適用於課程層級及實例層級的電子郵件。 作者可以在繼承管理員定義的版面配置與格式的同時，自訂這些電子郵件。

使用 Email Builder，您可以：

* 建立可重複使用的電子郵件版面配置
* 套用組織品牌
* 自訂橫幅與簽名
* 定義預設字型與顏色
* 標準化課程與學習計畫間的溝通

管理員負責建立全帳戶的電子郵件範本與版面配置。 作者可在課程層級及實例層級自訂電子郵件，無需從零重建範本。

橫幅與簽名設定已移動。 先前這些設定會出現在獨立 **的設定** 標籤中。 該標籤已被移除， **橫幅** 與 **簽名** 現在會顯示在 **全域版面配置**&#x200B;中。

使用 Email Builder，您可以使用標題變數新增電子郵件標題。

### 電子郵件建構器階層結構如何運作

Email Builder 採用階層結構。 每個層級都繼承自其父層級，並允許本地自訂。

| **等級** | **它提供什麼** | **誰負責客製化** |
|----|----|----|
| 帳戶配置 | 品牌、字型、顏色，以及頁首與頁尾結構 | 管理者 |
| 帳戶範本 | 全球電子郵件樣式、共通訊息元件與共享品牌 | 管理者 |
| 課程範本 | 課程專屬電子郵件，例如報名訊息、課程提醒、結業電子郵件及課程通知 | 作者 |
| 實例範本 | 最高層級的自訂，例如群組專屬、會話專屬或區域訊息 | 作者 |

所有課程皆可繼承自帳戶範本。 課程電子郵件會繼承組織的版面配置，並允許內容自訂。

### 關於版面繼承

範本會連結到最近的可用版面配置。 若存在實例層級版面配置，則會連結至實例層級範本。 如果不存在，範本會連結到最近的父版面配置。 你可以看到一個版面是從哪一層來的。

當範本連結到版面配置時：

* 品牌塑造會自動流入範本中
* 作者僅更新內容
* 訊息間重複減少

您可以將範本與其版面配置解除連結。 解除連結範本後：

* 範本會保留其現有的設計
* 未來的版面更新不會影響範本
* 範本可獨立編輯

版面繼承取決於可用的父版面。 當兩者皆存在時，實例層級的電子郵件會覆蓋課程層級的範本。

### 管理員與作者如何分享作品

管理員會建立帳戶版面配置、建立帳戶範本，並發佈品牌。 作者接著會繼承版面配置、自訂課程電子郵件、儲存範本並發佈課程。 當同儕需要不同的訊息時，作者會使用實例層級的範本，並透過課程實例來管理這些訊息。

### 課程及實例電子郵件的電子郵件建構器可用性

如果您的帳戶已啟用電子郵件建構器，您將自動收到新的變更，無需採取任何行動。 現有的電子郵件功能仍可獨立於 Email Builder 的遷移活動運作。

[了解更多](/help/migrated/authors/feature-summary/customize-course-instance-emails.md)

## 學習工具互通性中的自訂學習者屬性

Adobe Learning Manager 現在可以透過 Learning Tools Interoperability 的選用名稱與角色配置服務端點讀取自訂學習者屬性。 它也會讀取發射請求中的訊息。 像國家或城市這類屬性會儲存在可分組的個人檔案欄位中。 啟動參數需要前綴，以便 Adobe Learning Manager 能辨識它們。 有些學習系統，例如 Moodle，並不支援這個端點。

[了解更多](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

## 討論區講師通知

無頭客戶現在可以寄送討論區活動摘要給講師與班級經理。 透過 API，你將訂閱者加入看板。 他們會以您設定的間隔，在一封電子郵件中收到新貼文、留言和回覆。 喜歡與不喜歡的資訊不包含在內。 你透過 API 開啟這個功能。

[了解更多](/help/migrated/discussion-board-instructor-notifications.md)

## 管理員目錄搜尋中的相關性排名

在管理檢視中的目錄搜尋現在會依相關性排序結果，使用與 Learner 相同的搜尋服務，其他地方則可在管理員搜尋中使用。 先出現完全匹配的版本，例如帶有特定日期的目錄名稱，接著是部分匹配。 輸入時的建議清單順序相同。

[了解更多](/help/migrated/administrators/feature-summary/catalogs.md#search-catalogs)

## 從 Adobe Workfront 同步工作階段取消

在 Adobe Workfront 中取消的課程會透過遷移流程帶到 Adobe Learning Manager，無需手動步驟。 移轉會新增一個可選的狀態&#x200B;**欄位，可接受**「啟用&#x200B;**」或**「已取消&#x200B;**」。**&#x200B;空白值會保持工作階段不變。 透過遷移所做的取消，其行為與在 Learning Manager 介面中所做的取消相似。 學習者、講師、管理員、作者及管理者都會收到相同的取消郵件。

對於已取消的工作階段，有兩種行為：

* 移轉不會對已取消的工作階段套用詳細變更，且會針對這些資料列傳回驗證錯誤。
* 將狀態設為「啟用」會重新啟動會話，接著您可以更新其詳細資訊或再次取消。

會話更新仍維持原有運作。

[了解更多](/help/migrated/integration-admin/feature-summary/alm-workfront-cancellation.md)

## 名字字元限制

Adobe Learning Manager 現在接受最多 255 個字元的名字，原為 63 個字元。 這適用於介面新增的使用者、透過 CSV 匯入以及自我註冊時新增的使用者，因此來自其他系統的使用者同步不再因名稱過長而失敗。

當您從外部系統遷移使用者或自動化建立使用者時，這特別有幫助。

自 2026 年 12 月版本起，名字欄位最多可容納 255 個字元。 早期版本最多接受 63 個字元。

>[!NOTE]
>
>此限制適用於您帳戶中的所有使用者，不論其角色為何。 現有使用者及其姓名不會受到此變更的影響。

您可以在新增或編輯使用者時以以下方式輸入長名稱：

* 在管理介面中新增單一使用者
* 編輯現有使用者
* 使用 CSV 檔案匯入使用者
* 透過自我註冊方式註冊使用者
* 新增外部使用者

長名稱可能比介面某些部分的可用空間還要寬。 為了保持版面易讀，Adobe Learning Manager 會在以下緊湊區域縮短長名稱：

* 表格儲存格
* 下拉清單項目
* 搜尋結果

若要查看完整名稱，請將滑鼠移至縮短後的名稱上。

[了解更多](/help/migrated/deployment-guide/user-setup.md#character-limit-username)

## 課程與學習路徑的徽章資訊

當作者新增課程或學習路徑時，視窗會列出現有課程與學習路徑及徽章資訊。 視窗會顯示名稱、類型（課程或學習路徑）、出版狀態及課程格式，例如自學進度、虛擬、教室或混合式。

[了解更多](/help/migrated/authors/feature-summary/create-learning-path.md)

## 非登入功能增強功能

Adobe Learning Manager 現在可在無需使用者登入的情況下，對學習內容進行受控存取。 管理員可以指定哪些目錄為公開。 公開目錄中的訓練概覽以可爬行、AI 可讀的頁面形式發布，使學院可透過搜尋引擎及 Claude 和 ChatGPT 等 AI 助手被發現。

### 選擇哪些目錄為公開

管理員現在可以選擇出現在公開學院中的特定目錄。 只有這些目錄才能被匿名訪客瀏覽，並被搜尋引擎和 AI 助理索引，因此測試課程或內部內容保持隱私。

### 在搜尋引擎與 AI 助理中被發現

Adobe Learning Manager 現在能讓你的公開學院被 Google 等搜尋引擎以及 ChatGPT 、Claude 和 Gemini 等 AI 助理發現。 你的課程隨後會出現在搜尋結果和 AI 生成的答案中，這些答案會歸屬於你的學院。

* 帳戶層級的控制允許管理員決定爬蟲是否能存取公開學院，以及其頁面內容是否可以被索引。
* 每個學院都會有自己的網站地圖和robots.txt，這些都是根據你公開的目錄自動生成的。
* 頁面是預先渲染好的，讓不執行 JavaScript 的 AI 助理也能讀取這些頁面。
* 爬蟲只會看到訪客能存取的範圍。
* Meta 標題、描述與結構化資料：Adobe Learning Manager 可根據學習資料，自動為每門課程、學習路徑及認證產生這些資料。

>[!NOTE]
>
>在原生 Adobe Learning Manager 上進行 AI 與搜尋發現，需要自訂網域。 無頭部署需要在自身環境中實作部分設定。

[了解更多](/help/migrated/administrators/feature-summary/non-logged-in-experience.md)。

## 在不讓學習路徑無法取得的情況下退役課程

已退休的課程或巢狀學習路徑會從較高階的學習物件中移除，該物件仍會持續開放，供新報名使用。 退休課程不再讓學習路徑變得無法取得。

[了解更多](/help/migrated/administrators/feature-summary/settings/basic-settings.md#retiral-impact-ho-lo)

## 自我註冊個人檔案的未登入頁面 URL

自我註冊檔案讓外部使用者，例如合作夥伴或多個組織成員，建立自己的 Adobe Learning Manager 帳號。 每個個人檔案現在都可以擁有自己的可分享、未登入的選單 URL，內建於 Experience Builder 中。

當使用者從透過該 URL 到達的頁面選擇 **「註冊」** 時，他們會被加入該 URL 所屬的個人檔案中。 這會讓來自不同組織的使用者，例如不同機構或合作夥伴公司，分別存在不同的個人檔案。

[了解更多](/help/migrated/administrators/feature-summary/experience-builder/non-logged-in-menu-url-self-registration.md)

## 下載報告中的欄位標題變更

報表建構器現在會在下載報表的預設欄位標題中包含資料集名稱，因此學習物件資料集中的名稱會顯示為 **學習物件 - 名稱** ，而非 **名稱**。 對於彙總欄位，標題也會包含功能，例如「**學習物件數量 - ID**」。 如果您在欄位 **的別名** 欄位中輸入自訂名稱，該別名將被用作標題，且保持不變。

升級後，未使用自訂別名的現有報告會顯示更新後的標題，而報告資料、篩選條件及排程則不受影響。 如果您的腳本、試算表、商業智慧儀表板或整合以標題引用欄位，請更新為新名稱，或設定自訂別名以保留特定標題。

## Adobe Learning Manager 內容撰寫器（測試版）

作者現在可以直接將網頁內容和 PDF 嵌入課程中。 這次測試版更新也改善了 AI 輔助撰寫、課程導航以及行動版測驗體驗。

### 嵌入網頁內容與 PDF

使用 [Web 物件](./authors/feature-summary/content-composer/add-content-component.md#add-a-web-object) 區塊可依 URL 新增網頁、貼上嵌入程式碼，或上傳最高 100 MB 的 PDF。 作者可以在 PDF 上傳時預覽。 當作者切換到其他來源類型時，該區塊會保留已上傳的 PDF。

### 撰寫改進

- 課程大綱建議合併那些原始資料有限的主題。 Content Composer 也會在將 AI 生成的內容加入課程前進行檢查。
- 帳戶選單中的偏好設定讓作者可以更改應用程式的主題與語言。 最近則只顯示作者擁有的專案。
- 當 Content Composer 正在產生內容、回應提示或上傳檔案時，瀏覽器會在作者重新載入或關閉頁面前警告作者。

### 學習者導航與測驗

- 學習者可以在發佈到 Adobe Learning Manager 或匯出為 SCORM 套件的課程中，將目錄摺疊。 在行動裝置上，目錄會直接在課程內容上方開啟。
- 由 AI 助理編輯的測驗選項現在會顯示在編輯器中。 正確答案在提交後會被標示，測驗結果則顯示在較小的螢幕上。

### 早期的 beta 版對出版與影片的改進

早期的測試版更新提升了下載大型 SCORM 套件或將大型課程發佈至 Adobe Learning Manager 時的可靠性。 上傳的影片現在可以在完整檔案載入前播放與搜尋，作者在選擇上傳影片後即可預覽。

[了解更多](./authors/feature-summary/content-composer/content-composer-help.md)

## Live Hub

Live Hub 現已正式開放給 Ultimate 客戶，對 Prime 客戶仍處於測試階段。

[了解更多](./administrators/feature-summary/billing-management.md#view-live-hub-usage)

## Live Hub 中對隱藏字幕的多語言支援

Live Hub 的隱藏字幕已強化以支援更多語言。 講師現在可以在教室設定&#x200B;**中**，根據課程中所使用的語言選擇字幕語言。

字幕會以所選語言自動生成，並顯示在專屬面板中，隨著講師講話持續更新。 所有參與者皆以講師所選語言觀看字幕。

這項強化提升了不同語言參與者的無障礙性，並幫助他們更有效地追蹤直播課程。

[了解更多](./getting-started-with-live-hub/closed-captions-in-live-hub.md)

## 本地化的 Live Hub 介面與錄音播放器

Live Hub 介面現在會以 Learning Manager 使用者介面所選語言顯示。 整個會議中的標籤與標題，包括聊天室、與會者、投票、分組討論室及設定，皆以使用者選擇的語言顯示。 Live Hub 支援與 Learning Manager 相同的 18 種介面語言，包括英文。 錄製播放器也已本地化，因此投票等元素會以賽道語言呈現。 例如，德語課程的錄影會以德語顯示玩家介面。

這讓全球參與者在整個平台及錄音中都能獲得一致的體驗。

## Live Hub 場次最多可容納 5000 名參加者

Live Hub 現在支援最多可容納 5000 名參加者的大型課程，讓組織能夠舉辦大型訓練課程。 在新增虛擬教室模組到課程時，作者可選擇容納 5000 名參加者。 Live Hub 會根據受眾規模自動配置房間，並套用特定的互動限制。

在大型工作階段中，適用以下功能與行為：

* 攝影機存取、螢幕共享及白板功能僅限講師使用。
* 分組討論室目前無法使用。
* 大量同時聊天訊息、回應與問題會以錯開批次傳送。
* 其他互動與功能，包括投票、測驗、錄音及出席追蹤，則與一般會議相同運作。

這讓組織能在同一平台上舉辦大型訓練課程，並設定可設定為預期受眾規模的教室。

[了解更多](./getting-started-with-live-hub/create-a-live-hub-session.md#create-large-session)

## 管道

頻道現已普遍對所有客戶開放。

[了解更多](./administrators/feature-summary/create-channels.md)

## 團體報名預約與等候名單管理

團體報名預約與候補名單管理讓作者能更細緻地控制誰可以報名 Classroom 和 Virtual Classroom 課程。 作者可以為特定使用者群組分配席位，並為這些群組及所有其他學習者設定獨立的報名開放日期。 他們也可以自動啟用有截止日期的候補名單晉升，讓下一個符合資格的學員可以獲得一個空位。 保留所有座位會限制課程只限於所選群組。

[了解更多](./authors/feature-summary/courses.md#configure-enrollment-window-and-seat-allocation-for-a-classroom-course)

## 支援多個 Zoom 連線

Adobe Learning Manager 現在支援單一帳戶內多個 Zoom 連線，讓組織能跨不同 Zoom 帳戶管理虛擬教室課程。

整合管理員可以設定多個 Zoom 連線，並將其指派給特定角色或使用者群組。 在建立或編輯課程課程時，作者可從可用的 Zoom 連線中選擇，每場課程使用一個連線。

此強化為使用多個 Zoom 帳戶的組織提供更大的彈性，特別是在以下情況下：

* **部門專屬訓練**：在同一 Learning Manager 帳戶內，為不同部門或團隊管理不同的 Zoom 帳戶。
* **合作夥伴與外部培訓**：為特定合作夥伴或使用者群組指派專屬的 Zoom 連線，以支援他們的培訓課程。
* **受控存取**：根據角色或使用者群組限制 Zoom 連線的可用性，確保作者只能選擇指派給他們的連線。
* **簡化連線管理**：讓整合管理員能集中管理多個 Zoom 連線，而不影響現有會話。

[了解更多](./integration-admin/feature-summary/zoom-connector.md)

## 安全考試瀏覽器整合測驗

Adobe Learning Manager 現已與 Safe Exam Browser 整合，提供原生測驗，提供安全且受控的評估環境。 管理員可在帳戶層級啟用整合，並上傳安全考試瀏覽器設定檔（.seb）以定義評估限制。 作者可選擇哪些小測驗需要安全考試瀏覽器。

當學習者嘗試需要安全考試瀏覽器的測驗時，系統會提示他們啟動瀏覽器。 這會在評估期間依管理員定義的限制阻擋其他瀏覽器及應用程式的存取。 尚未安裝的學習者會被提示下載。

**它有幫助的地方：**

* **認證評量：** 在限制外部資源取得重要時，進行測驗。
* **合規訓練：** 支援強制性訓練與法規要求的受控評估。
* **高風險評估：** 在重要評估期間，減少存取未授權應用程式或資源的機會。
* **彈性評估管理：** 允許作者僅在需要額外限制的小測驗時，要求使用安全考試瀏覽器。

[了解更多](/help/migrated/administrators/feature-summary/safe-exam-browser.md)

## Live Hub 中的無障礙修正

Live Hub 中的無障礙修正改善了輔助技術與鍵盤導航使用者的體驗。

* **螢幕閱讀器**：現在控制項與內容已透過 NVDA、JAWS、VoiceOver 和 TalkBack 正確宣示。
* **鍵盤導覽**：每個互動元素皆可依邏輯 Tab 鍵順序存取，並有可見的焦點指示器，焦點不再被卡住，且提供跳過導覽連結。
* **隱藏字幕：直播時段會**&#x200B;顯示即時字幕，錄影支援字幕上傳與切換，字幕切換可直接由鍵盤操作。
* **色彩對比**：文字與使用者介面元件現已達到所需的對比度，並提供高對比主題。
* **縮放與重排**：內容與功能在瀏覽器縮放 200% 下被保留，Live Hub 支援螢幕放大鏡。

## Adobe Learning Manager 2026 年 12 月版本的 API 變更

### 書籤 API 排序與已退休的內容處理

學習者可以將訓練加入書籤，方便日後重溫。 過去，書籤 API 會以無特定順序回傳已儲存的訓練，防止無頭整合先顯示最近儲存的訓練。 已停用學習物件的書籤也仍留在清單中，導致出現「找不到頁面」的錯誤訊息。

這次更新同時修正了以下兩項問題：

* 書籤現在會先回傳最新的。
* 已退役學習物件的書籤將不再回傳。

不會新增端點、參數或回應屬性，因此現有整合會持續運作，無需變更。

[了解更多](/help/migrated/api-changes-dec-2026.md#bookmark-api-ordering-retired-content)

### 討論區講師通知的 API

本次版本新增支援討論區講師通知的新 API。 利用這些資源訂閱講師和班級經理的討論區，並控制哪些活動出現在他們的摘要郵件中。

[了解更多](/help/migrated/api-changes-dec-2026.md#api-discussion-board-instructors)

### 在 Learner 應用程式中支援多註冊實例的 API

註冊 API 現在支援 Learner 應用程式中的多重註冊實例。 新增可選 `includeMultiInstanceEnrollments=true` 參數以 `GET /enrollments` 包含它們。 預設為 `false`，因此現有的整合，包括無頭實作，都能維持不變的運作方式。

[了解更多](/help/migrated/api-changes-dec-2026.md#api-multienrolled-instances-lc-widget)

### Learning Path 註冊的最後存取日期

您現在可以在學習路徑註冊時儲存自訂的元資料，例如最後存取日期，並透過 API 設定與讀取。 這有助於你追蹤對所指派學習路徑的限時存取情況。

* 在現有報名或註冊學員時，使用管理權杖設定中繼資料。
* 用管理員或學習者憑證閱讀。

這些元資料是用來追蹤你的。 它不控制存取，也不會套用在路徑上的課程上。

[了解更多](/help/migrated/api-changes-dec-2026.md#api-last-access-date-lp-enrollment)

### 報告建構器匯出作業 API 工作類型

Job API 新增了工作類型，當您 `generateCustomReport`傳遞報告 ID 時，會匯出任何已儲存的 Report Builder 報告。 透過全新的 L2 測驗資料集，你可以將跨多個課程的題級測驗資料匯出成一份報告，並自動化重複匯出。

現有的工作類型（包括 `generateQuizReport`）保持不變。

[了解更多](/help/migrated/api-changes-dec-2026.md#api-job-report-builder-exports)

### Zoom 連接器的 API

使用這些 API 在 Adobe Learning Manager 中檢視和管理 Zoom 連接器。 使用它們來擷取現有的 Zoom 連線、儲存 Zoom 認證、建立或更新連線，以及管理使用者群組與自訂角色的存取權限。

**API 序列**

請依照下列順序使用這些 API：

| **步驟** | **API** | **目的** | **認證** |
|------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| 1 | `POST /ctr/authcred/uuid/20012    ` | 儲存 Zoom 憑證。 | 整合管理工作階段 |
| 2 | `POST /ctr/app/esconnect  ` | 建立 Zoom 連線或更新現有連線。 | 整合管理工作階段 |
| 3 | `PUT /ctr/xtsa/{connectionId}/access` | 設定可以使用此連線的使用者群組與自訂角色。 | 整合管理工作階段 |

**驗證與權限**

這些 API 採用基於工作階段的驗證，並要求使用者以 Adobe Learning Manager 中的整合管理員身份登入。

[了解更多](./api-changes-dec-2026.md#apis-to-create-and-manage-the-zoom-connector)
