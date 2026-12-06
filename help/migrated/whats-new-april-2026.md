---
description: 了解 Adobe Learning Manager 2026 年 4 月版本中的新功能與增強功能，包括 API 與 Webhook 變更
jcr-language: en_us
title: Adobe Learning Manager 2026 年 4 月版本的新功能
exl-id: da46f186-3ff3-422a-af49-31c7405fd584
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 20a0924f2fb9abe907806aae75fc4da118c33c84
workflow-type: tm+mt
source-wordcount: '1802'
ht-degree: 0%
---
# Adobe Learning Manager 2026 年 4 月版本的新功能

**給學習者：** Fluidic Player 現在會顯示下一個模組名稱，並顯示一個清晰的退出按鈕。

玩家語言可以透過 LTI 設定，以提供跨平台一致的體驗。 自訂參數名稱為 &#39;locale&#39;，且接受語系代碼。 例如，locale=fr-FR。 Captivate 內容包含統一的目錄、投影片層級完成勾選，以及可靠的筆記匯出功能。

>[!NOTE]
>
>此功能在 FedRAMP 授權的環境中無法使用。 詳情請參閱 [FedRAMP 環境中](/help/migrated/feature-availability-in-fedramp-authorized-environment.md) 的功能可用性。

提供多語言支援，適用於作業輔助工具、檢查清單問題及視訊文字軌（VTT）。 AI 助理在學習過程中幫助學習者獲得答案。

**給管理員和作者** ：Zoom 連接器支援多個同時進行的 VILT 工作階段。 同儕帳戶中的共享課程會顯示真實作者，而非「外部作者」。 管理員可以限制模組的啟動時間。 Learning Object 的到期日期會在 Learner API 中顯示。 檢查清單模組支援加權評分、多語言題目文本，以及可選的審查意見。 自訂憑證提供拖放式編輯器，搭配動態欄位與 AI 生成背景。 未登入的體驗建構器讓您無需登入即可建立公開學習頁面。

**給講師：** 產生 QR 碼，例如報名與出席次數。 在檢查清單評估時加入評論或回饋。

**報告與分析：** SCORM 內容現在可以在 L2 報告中回報多次測驗嘗試。 學習者成績單中，學習時間的計算更為精確。 管理員的學習成績單報告已更新。 提供進階搜尋功能增強功能。

**登入方式：** 了解 Adobe Learning Manager 中 OpenID Connect 登入的運作方式，適用於學習者、作者與管理員。 OpenID Connect（OIDC）是一種基於網頁標準的常見登入方式。 許多組織使用員工與合作夥伴的身份提供者（例如 Okta、Google Workspace 或 Microsoft Entra ID）。

查看 [使用 OIDC](/help/migrated/oidc.md) 登入以取得更多資訊。

## 替代與等效軟體中的 Webhook 與遷移

### Webhooks

當學習者透過替代或關聯完成課程時，ALM 會觸發一個與標準課程完成 webhook 不同的 webhook 事件。 這確保整合能在需要時對替代完成方式做出不同回應。 當發生回溯完成或追溯未完成時，Webhook 事件也會被觸發，涵蓋歷史更新以及關係變更。

查看 [Webhooks](/help/migrated/integration-admin/feature-summary/webhooks.md#webhooks-for-alternates) 以取得更多資訊。

### 遷徙

基於 CSV 的資料模型及導入學習物件（LO）等價性的遷移行為，詳見 [Webhooks](/help/migrated/integration-admin/feature-summary/migration-manual.md#migration-for-alternates-and-equivalents)。

## 自動清除已刪除使用者

自動清除已刪除使用者是一項功能，用來清除已在 ALM 中被刪除的使用者的資料。 清除會在可設定的保留期之後進行，重點放在批量作業，讓大型客戶帳戶能在不影響效能的情況下有效率地處理。

請參閱 [「自動清除已刪除使用者](/help/migrated/administrators/feature-summary/purge-users.md#auto-purge-of-deleted-users) 」以取得更多資訊。

## 設定模組存取時間控制

此增強功能讓 Adobe Learning Manager 的作者與管理員可以定義一個允許學習者開始模組的時間窗口。 在設定的開始/結束視窗之外，模組仍會顯示在課程結構中，但學習者無法啟動該模組。

請參閱 [「設定模組存取時間控制」](/help/migrated/administrators/feature-summary/module-access-time-control.md) 以取得更多資訊。

## 學習者成績單的變更

此版本強化了學習成績單（LT）報告，提供更清晰的可稽核性與合規性支援。

* 在 admin LT 中新增一個「完成方法」欄位，顯示完成是直接完成、交替完成或撤銷，而替代完成現在會利用來源訓練繼承的日期影響狀態、完成日期與完成來源，並在來源被撤銷或直接完成時進行更新。
* 撤銷的替代選項會在所有符合資格的關聯被移除且啟用追溯未完成時，自動調整狀態、完成日期及完成來源。
* 檢視清單模組的審查員回饋已標準化，涵蓋管理員與學習者 LT 及所有匯出管道，皆在更名為「審查員備註」欄位下。
* 最後，學習時間計算現在能更好地區分活躍時間與閒置時間，提升參與度與合規報告的準確性。

請參閱 [「學習者成績單報告](/help/migrated/administrators/feature-summary/reports/changes-in-learner-transcript.md) 中的變更」以取得更多資訊。

## 具評論功能的檢查清單，供審閱者使用

此功能讓審查者在檢查清單評估時能新增評論或回饋。 您可以為每位學習者提供個人化且可執行的回饋。 你也可以選擇在留言中顯示你的名字以達到透明度。 所有備註都會儲存在學員的成績單中，並納入檢查清單報告中。

請參閱 [「設定檢查清單並附註](/help/migrated/authors/feature-summary/courses.md#checklist-with-commenting) 解」以取得更多資訊。

## 多語言清單支援

此功能允許您以多種語言建立和管理檢查清單模組。 每個檢查清單問題、教學與評量標準都可以翻譯，讓審查者和學習者能以他們偏好的語言與清單互動。 系統會以使用者所選的內容語言顯示檢查清單，提升全球團隊的無障礙性與合規性。

檢視 [「在模組中建立多語言檢查清單」](/help/migrated/authors/feature-summary/courses.md#create-a-multi-language-checklist)

## 教師評量問題權重清單

此功能允許您為每個檢查表問題分配不同的最高分數（權重）。 你可以反映每題重要性或難度的不同，這有助於更準確且有意義的評估。 系統會根據你的輸入計算總分，並根據你設定的標準判斷學習者是否通過或不通過。

檢視 [建立加權檢查清單問題](/help/migrated/authors/feature-summary/courses.md#how-to-create-a-weighted-checklist)

## 自訂憑證

Adobe Learning Manager （ALM） 中的自訂憑證讓管理員與作者能為學習者設計、管理並簽發個人化憑證。

此功能包含拖放編輯器、動態欄位、多語言支援及 AI 生成背景，讓組織無需技術專業也能創建品牌證書。

檢視 [設計自訂憑證](/help/migrated/administrators/feature-summary/create-customize-certificate.md)

## 未在 Experience Builder 中登錄的經驗

Experience Builder 中的非登入體驗允許組織向所有訪客（包括尚未登入者）顯示其學習內容與入口網站頁面。 此功能旨在吸引、告知並吸引潛在學習者，透過在要求他們登入或報名前，提供流暢且具品牌特色的培訓預覽。

在 Experience Builder 中檢視 [未登入的體驗](./administrators/feature-summary/non-logged-in-experience.md)

## 進階搜尋功能增強

進階搜尋的搜尋結果現在更準確且相關。 精確的關鍵字匹配會在內容搜尋與元資料中排名較高，讓學習者更容易找到他們真正想要的東西。

學習者現在也能在搜尋結果中看到已註冊的學習物件，即使它們不屬於無障礙目錄的一部分——確保不會遺漏相關內容。 此外，Job Aid 在進階搜尋與內容內搜尋的排名也有所提升，能更快顯示最相關的資源。

>[!NOTE]
>
>此功能在 FedRAMP 授權的環境中無法使用。 詳情請參閱 [FedRAMP 環境中](/help/migrated/feature-availability-in-fedramp-authorized-environment.md) 的功能可用性。

## 多語言工作輔助工具

Adobe Learning Manager （ALM） 中的多語言工作輔助工具讓作者與管理員能在單一工作輔助項目中，以多種語言提供支援文件、指南或資源。 不同地區的學習者都能以偏好語言取得相關教材，提升理解力、合規性及使用者體驗。

請參閱 [「新增多語言工作輔助工具](/help/migrated/authors/feature-summary/job-aids.md#create-a-multilingual-job-aid) 」以取得更多資訊。

## 多語言影片文字軌（VTT）支援（作者專用）

Adobe Learning Manager 中的多語言影片文字軌（VTT）支援，讓作者能為多語言的影片與音訊內容提供字幕與字幕。 此功能簡化了本地化流程，使培訓對全球受眾更為可及，並確保符合無障礙標準。 作者可以直接在平台上自動產生、翻譯、審閱與編輯 VTT 檔案。

請參閱 [多語言 VTT 支援](/help/migrated/authors/feature-summary/content-library.md#multi-lingual-vtt-support) 以取得更多資訊。

## 在同儕帳戶中顯示共用課程的原始作者

當課程透過目錄分享給同儕帳戶時，Adobe Learning Manager 目前會在接收帳戶的學習者、管理員與作者檢視中將作者標記為「外部作者」。 這對學習者與管理者來說，尤其在大型企業中，會帶來挑戰，因為當遇到問題或疑問時，很難辨識並聯絡適當的內容擁有者。

此項強化確保作者資訊能在同儕帳戶中保留並顯示，以供共用課程使用，而非被通用的佔位符取代。

### 有什麼新意

在同儕帳戶中顯示共用課程的實際作者名稱

對於透過外部或同儕目錄分享的課程，接收帳戶中現在會顯示來源帳號的原始作者名稱，而非「外部作者」。

這適用於：

* 學習者應用程式（課程卡或課程詳情）。
* 以學習者身分預覽時的管理員與作者檢視。

查看 [共用課程](/help/migrated/administrators/feature-summary/peer-account.md#author-name-display-for-shared-courses-including-previously-acquired-courses) 的作者名稱顯示以取得更多資訊。

## 對應與替代

透過 ALM 的等效與替代課程，提供無阻礙的學習體驗，並消除重複訓練。 這項新功能允許管理員設定單向（替代）或雙向（等效）規則，完成一次訓練後，另一項訓練可自動獲得交替完成。 這項功能旨在簡化大型學習生態系，確保學習者跳過已掌握的內容，組織大幅減少管理支援工單、消除手動覆寫，並維持更乾淨、更準確的學習者紀錄。

請參閱[&#128279;](/help/migrated/administrators/feature-summary/alternates-equivalence.md)「等效與替代」以取得更多資訊。

## 講師的 QR 碼，例如報名與出席

講師可以自行產生 QR 碼用於：

* 課程實例報名，
* 會議出席，或
* 註冊人數 + 共同出席

在會話層級。 它專為學生進入實體教室或混合教室，需要快速自助方式以 QR 碼註冊並記錄出席情況而設計。

請參閱 [「下載QR碼」以獲取學員報名與出席](/help/migrated/instructors/feature-summary/learners.md#download-qr-codes-for-learner-enrollment-and-attendance) 資訊。

## 帶有工作階段連結的行事曆邀請（ICS）

Adobe Learning Manager 直接在發送給學習者與講師的行事曆邀請（ICS 檔案&#x200B;**）中加入**&#x200B;課程連結。這讓參與者能直接從行事曆加入課程，無需搜尋會議電子郵件。

這項強化提升了 Gmail **和** Outlook **等行事曆用戶端**&#x200B;的使用體驗。

查看 [帶有工作階段連結](/help/migrated/instructors/feature-summary/learners.md#joining-a-session-from-gmail) 的行事曆邀請以取得更多資訊。

## 學習者的 AI 助手

針對學習者的 AI 助理（測試版）幫助他們快速從指定學習內容中找到答案，無需瀏覽整門課程。 你可以用淺顯的語言提問，並獲得準確且針對性的回應，並附有相關課程內容的來源連結。

隨著功能演進，功能、支援情境及限制可能會有所變化。 AI 助理是 Adobe Learning Manager 中由 AI 驅動的生成式聊天夥伴，能利用您信任的學習內容快速且準確地提供答案。 它附有引用，讓你隨時知道資訊來源。

查看 [學習者的 AI 助理](/help/migrated/learners/feature-summary/learner-ai-assistant.md)


## 本次版本中的 API 變更

2026 年 4 月發布的 Adobe Learning Manager 針對公開 API 進行了針對性強化，包括替代與等效功能、時間視窗存取內容、內容導向測驗嘗試、非登入體驗以及工作輔助處理等。 這些變更設計上在很大程度上具備向下相容性，同時允許更精確的整合。

檢視 [四月版本中的 API 變更](/help/migrated/api-changes-alm.md)

## 系統需求

查看 [Adobe Learning Manager 系統需求](/help/migrated/system-requirements.md)。

## 發行說明

查看 [最新版本更新的發行說明](/help/migrated/release-note/release-notes.md) 。

## Adobe Learning Manager 先前版本

* [Adobe Learning Manager 2025 年 10 月版本](/help/migrated/whats-new-october-2025.md)
* [Adobe Learning Manager 2025 年 5 月版本](/help/migrated/whats-new-may-2025.md)
