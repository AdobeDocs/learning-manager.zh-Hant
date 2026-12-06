---
description: 尋找關於 Virtual Coach 撰寫、授權、安全性、資料隱私、評分及學習者體驗的常見問題解答
jcr-language: en_us
title: 虛擬教練常見問題
exl-id: b8955b04-4655-413a-b570-a05b1f76285c
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 374e4c4191fad77cf58e9261bc15b050cd5c074b
workflow-type: tm+mt
source-wordcount: '1960'
ht-degree: 0%
---

# 虛擬教練常見問題

## 著作

獲得關於建立、設定及排除虛擬教練角色扮演常見問題的答案。

1. **為什麼我的角色扮演分數是零，明明我已經涵蓋了大部分主題？**
檢查您的某個主題是否啟用&#x200B;**了「Make or Break」。**&#x200B;如果學習者在對話中完全沒有觸及成敗主題，無論其他項目表現如何，模擬的最終分數都是0分。 把成敗決定留給一兩個真正不可妥協的議題，以避免這種情況在合理嘗試中發生。 完整設定請參閱 [建立並發佈虛擬教練角色扮演](/help/migrated/authors/feature-summary/virtual-coach/create-publish-virtual-coach-role-play.md)。

2. **多重角色扮演可以包含多少個角色？**
單一情境中最多可設定四個角色，每個角色皆可獨立配置，擁有其專 **屬的角色**、 **個性**&#x200B;與 **角色關注點**。 當學習者需要在同一場對話中面對多位利害關係人時，例如購買委員會提案或執行小組審查，這點可使用。

3. **我該如何在語音、聊天和視訊之間選擇角色扮演？**
這取決於你選擇的角色類型。 **系統角色**&#x200B;**支援語音與視訊**（帶有語音的動畫化身）或&#x200B;**僅語音**&#x200B;功能。**自訂角色** 支援語音互動，且您可以針對支援語音與視訊模式的角色另行啟用 **視訊虛擬分** 身。 選擇「語音與視訊」以獲得最逼真的模擬效果，或僅選擇語音模式，適用於不需要視覺化身的情境，例如電話訓練。

4. **我該如何為 AI 共同創作助理撰寫一個好的提示？**
輸入簡短描述以概述情境，例如 `Handling price objections in enterprise sales` 或 `Pitching our new product to a buying committee`。 接著，AI 助理會提出後續問題，協助你建立總覽、AI 角色設定以及評估主題。 盡可能提供關於情況、角色角色與關注點，以及你希望如何衡量成功的背景——初步描述越詳細，聊天中來回對話就少了。 請參閱 [「蒐集虛擬教練角色扮演](/help/migrated/authors/feature-summary/virtual-coach/gather-materials-for-virtual-coach-role-play.md) 資料」以獲得更完整的提示範本。
5. **我可以在角色扮演發佈後編輯嗎？**
是的。 對角色設定、主題及其他設定的變更會立即生效，適用於任何未公開的角色扮演。 如果角色扮演已經發佈並指派給學習者，請在修改後重新發佈，讓學習者看到最新版本。

   **例外：** 發布後有四個設定會被鎖定且無法編輯：及格分數、主題權重、知識/風格比率，以及「允許學習者上傳自己的簡報」切換。 鎖定這些資料可以讓評分、完成數據和報告保持一致，讓每位學員都以相同的標準衡量。 查看 [發佈](/help/migrated/authors/feature-summary/virtual-coach/create-publish-virtual-coach-role-play.md#settings-locked-after-publishing) 後鎖定的設定以取得更多資訊。

有關一般產品、授權及管理問題，請參閱 [Adobe Learning Manager 虛擬教練常見問題](/help/migrated/authors/feature-summary/virtual-coach/virtual-coach-faq.md)。

## 訓練與合規

1. **Virtual Coach 如何保護客戶與學習者的資料？**
客戶資料以 AES-256 加密方式儲存，傳輸時以 TLS 1.3+ 加以保護，並以獨特的客戶識別碼邏輯區分，以確保客戶環境間的隔離。 這些控制措施會透過每年的第三方滲透測試驗證。

2. **Virtual Coach 的資料儲存與處理在哪裡？**
客戶資料儲存在歐盟資料中心，以符合歐洲隱私要求。

3. **Virtual Coach 會保留客戶與學習者的資料多久？這些資料可以被刪除嗎？**
會話資料可在服務合約期間保留，客戶可設定公司專屬的保留政策。 個別使用者可以自行刪除自己的錄影，管理員可以執行批量刪除，且資料可在刪除前匯出。 同時也支援自動刪除機制與稽核記錄。

4. **客戶上傳的內容是否用於產生角色扮演以外的用途，例如人工智慧訓練或產品改進？**
不，客戶資料不會用於 AI 訓練。

5. **Virtual Coach 如何使用 AI？對於 AI 生成的回應，有哪些防護措施？**
Virtual Coach 運用生成式 AI 來創造互動式角色扮演體驗。 系統設有多項防護措施，包括針對暴力、仇恨言論、性內容及自我傷害等類別的 Azure OpenAI 內容過濾器;提示層級的防護欄;以及情境控制，讓 AI 專注於學習與開發的應用場景。 同時也會進行 AI 安全測試，並對敏感請求採用安全基礎提示轉換（Safety-Based Prompt Transformation）及澄清後拒絕等防護措施。 此外，合約承諾要求揭露 AI 生成的成果並遵守適用的 AI 法規。

6. **Virtual Coach 支援哪些隱私與合規標準？**
Virtual Coach 支援與 GDPR 相關的隱私保護、可配置的保留控制、稽核記錄、使用者刪除功能，以及歐盟資料託管。 合約協議同時要求遵守適用的法律與法規，包括《歐盟人工智慧法案》及加州《人工智慧透明度法案》（SB-942）。

7. **上傳到 Virtual Coach 的內容以及在課程中產生的內容，歸誰所有？**
客戶擁有上傳至 Virtual Coach 的內容以及在課程中產生的內容。

8. **Virtual Coach 的資料存放在哪裡？是 Adobe Learning Manager 內部，還是 Virtual Coach 服務提供者？**
角色扮演資料儲存在 Virtual Coach 服務供應商的雲端基礎架構中，並託管於歐盟資料中心。

## 產品

1. **虛擬教練是如何為現有的 Adobe Learning Manager 客戶啟用的？**
請參閱 [啟用虛擬教練](/help/migrated/administrators/feature-summary/virtual-coach/manage-virtual-coach-usage-billing.md#activatevirtualcoach)

2. **虛擬教練啟用有效期有多長？如何續約？**
Adobe Learning Manager 中的虛擬教練啟用在您附加訂閱合約期間有效。 它並非自動永久的。 相反地，有效期限會與您的訂閱期間相符。

   **續約：** 若要在合約期滿後繼續使用 Virtual Coach，您必須續訂訂閱。 購買時，Adobe 會提供一組啟用金鑰，帳戶管理員會用此金鑰在「帳單」區段啟用虛擬教練。 若您續約，將收到指示及新啟用金鑰（如有需要），以維持不中斷的存取權限。

   每個合約期間也會分配每月活躍用戶（MAU）點數。 合約結束時未使用的點數將失效。 它們不會延續到續期或新的時期。 您的啟用有效期會持續到付費的虛擬教練訂閱有效期間，且續約可透過延長訂閱進行，並透過您的 Adobe 帳戶管理。

3. **在建立或完成角色扮演後，上傳的原始文件和產生的會話資料會怎麼處理？**
上傳的原始文件可用於建立與設定角色扮演情境、角色角色及評估標準。 學習者完成角色扮演後，虛擬教練會產生評估結果、分數、教練回饋及完成度資訊，以支持學習與報告活動。 與角色扮演相關的資料依據適用的內容生命週期與保留政策持續可用。

4. **學習者可以重試角色扮演嗎？**
是的。 學習者可以多次重複角色扮演課程，以練習技能、運用教練回饋並提升表現。 完成角色扮演後，學習者可以檢視自己的回饋，並開始下一次持續發展技能的嘗試。

## 一般

1. **什麼是虛擬教練？**
虛擬教練是內建於 Adobe Learning Manager 的 AI 驅動角色扮演與教練功能。 它讓學習者能與即時智能回應的 AI 角色練習真實對話，接著即時收到一份涵蓋他們所說內容及表達方式的績效報告。 想了解完整說明，請參閱 [Virtual Coach 是什麼](/help/migrated/authors/feature-summary/virtual-coach/what-virtual-coach-is.md)。

2. **誰會使用 Virtual Coach？**
組織使用 Virtual Coach 來訓練業務代表、客服團隊、客服中心人員、經理與領導者、新進員工、合作夥伴，以及學習新產品或流程的員工。 虛擬教練對已啟用的 Adobe Learning Manager 帳戶中的所有學習者、作者與管理員開放。 學習者可存取並完成角色扮演課程，作者可建立並發布角色扮演情境，管理員則管理學分並檢視報告。

3. **Virtual Coach 會自動使用我現有的 Adobe Learning Manager 內容嗎？**
沒有。 作者必須為每個角色扮演提供參考資料，例如戰術手冊、銷售簡報、逐字稿、評分標準，或一份書面提示。 Virtual Coach 會利用上傳的素材和角色定義來推動對話;它不會自動引用你內容庫或課程中已有的內容。 請參閱 [「蒐集虛擬教練角色扮演](/help/migrated/authors/feature-summary/virtual-coach/gather-materials-for-virtual-coach-role-play.md) 的材料」，了解該準備哪些內容。

4. **有哪些類型的角色扮演？**
虛擬教練支援三個領域：銷售賦能、領導力發展與技能評估。 作者可從預先建置的範本中選擇，涵蓋 B2B 調查電話、冷電話、處理異議、給予棘手回饋，以及緩和客戶投訴等情境。 作者也可以利用 AI 助理從零開始創建自訂情境。 請參閱 [建立並發佈虛擬教練角色扮演](/help/migrated/authors/feature-summary/virtual-coach/create-publish-virtual-coach-role-play.md)。

5. **Virtual Coach 支援哪些語言？**
Virtual Coach 提供九種語言版本，涵蓋介面與模擬內容：德語（德國）、西班牙語（拉美）、西班牙語（西班牙）、法語（法國）、義大利語（義大利）、葡萄牙語（葡萄牙）、葡萄牙語（巴西）、荷蘭語（荷蘭）及英語。

6. **Virtual Coach 是如何取得授權與收費的？**
虛擬教練可作為 Adobe Learning Manager 的附加訂閱提供。 使用量以每月活躍使用者（MAUs）為單位衡量。 當學習者在某個曆月啟動課程時，會消耗 MAU 點數;同一學習者在該月額外進行的課程不會消耗額外點數。 年度合約到期時未使用的點數。 請參閱 [管理虛擬教練使用與帳單](/help/migrated/administrators/feature-summary/virtual-coach/manage-virtual-coach-usage-billing.md)。

7. **學習者的分數是如何計算的？**
每次工作階段都會產生知識分數和風格分數。 知識分數反映學習者是否已針對所需主題進行討論，並提供準確的資訊。 風格分數反映學習者的溝通方式，包括語速、清晰度、填充詞、句子強度及語氣。 作者在設定情境時會設定每個元件的權重;常見的配置為 70% 知識、30% 樣式。 請參閱 [了解您的虛擬教練績效報告](/help/migrated/learners/feature-summary/virtual-coach/understand-virtual-coach-performance-report.md)。

8. **學習者可以下載他們的績效報告嗎？**
是的。 除了在螢幕上查看報告外，學習者還可下載其 PDF 格式，以便自行保存或與主管分享。

9. **學習者可以重試角色扮演嗎？**
是的。 學習者可以無限次嘗試角色扮演。 每次嘗試都是一次新的獨立工作階段，並產生一份新的績效報告。 只有一個曆月的第一個課程會消耗一個 MAU 點數。

10. **學習者可以將課程提交給人工審核嗎？**
沒有。

11. **Virtual Coach 有手機版嗎？**
Virtual Coach 支援 Adobe Learning Manager 桌面版與行動版網頁，以及 API。 在目前版本的 Adobe Learning Manager 行動應用程式（iOS/Android）中尚未提供此功能。

12. **學習者資料會被用來訓練 AI 嗎？**
沒有。 Virtual Coach 託管於符合 GDPR 規範的基礎設施上，且不使用個人學習者資料來訓練 AI 模型。

13. **Virtual Coach 的職業輔助工具和課程模組有什麼不同？**
工作輔助工具是一種獨立的隨選資源，學習者可隨時直接從目錄存取，無需註冊課程。 課程模組作為結構化課程序列的一部分進行，包含報名、完成追蹤及正式評量。 同一個角色扮演可以作為工作輔助工具發佈，並同時加入多個課程中。 請參閱 [「為課程](/help/migrated/authors/feature-summary/virtual-coach/add-virtual-coach-role-play-to-course.md)新增虛擬教練角色扮演」。

14. **在推出新流程或新產品時，我們應該如何包裝 Virtual Coach？**
將角色扮演與相關訓練內容一同包裝在課程或學習旅程中，並透過電子郵件或其他變革管理溝通方式分發課程連結。 Virtual Coach 最適合定位為訓練的最後一哩——學習者完成相關內容後的檢查點，展示他們能應用內容，而非作為獨立活動。

15. **Virtual Coach 支援無頭或 API 實作嗎？**
用於擷取課程與工作輔助工具的公開 API 也會擷取 Virtual Coach 課程與作業輔助工具。 此 `jobAidType` 篩選器專門用於擷取 Virtual Coach 工作輔助工具。 虛擬教練內容支援無頭播放器，包含虛擬教練的課程與工作輔助則適用於流體播放器。

有關建立與設定角色扮演的問題，請參閱此常見問題頁面。
