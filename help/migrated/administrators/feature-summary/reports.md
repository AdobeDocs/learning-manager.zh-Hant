---
description: 了解 Learning Manager 應用程式中與管理員角色相關聯的報告。
jcr-language: en_us
title: 報表
contentowner: manochan
exl-id: 31b176b7-4b8f-4851-a0c5-4eee58bceb41
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '8686'
ht-degree: 0%
---
# 報表 {#reports}

了解 Learning Manager 應用程式中與管理員角色相關聯的報告。

Adobe Learning Manager 讓您能建立多樣化的報告，以追蹤、監控及控制學習者的活動。 學習者的活動會被追蹤並自動記錄到資料庫中。 管理員與管理員報告會從資料庫產生。

## 概觀 {#overview}

報告產生流程對管理員與管理者而言相似。 經理可以查看與其下屬相對應的報告，而管理員則可以查看所有全組織的報告。

報告會彙整在儀表板中。 報告必須存在於儀表板內。 **[!UICONTROL Default Dashboard]** A 預設存在於報告頁面中。您新增的任何報告都會移至此預設儀表板。 若要將報告新增至個別儀表板，請使用下拉箭頭選擇 **[!UICONTROL Add Report]**。 如需建立儀表板的更多資訊，請參閱本頁的儀表板章節。

## 報告類型 {#typesofreports}

Adobe Learning Manager 支援四種主要類型的報告，例如完成度、所花費的時間、技能與效能。 您可以使用以下報告類型來產生 300+ 種變化的報告：

* 學習者課程交付統計
* 課程成效報告
* 學習者技能導向報告
* 學習計畫註冊統計資料
* 學習者所花費的學習時間
* 學習者人數
* 認證完成

## 使用者活動儀表板 {#useractivitydashboards}

查看平台上所有用戶活動的摘要。 設定使用者群組並套用篩選器。

使用者活動儀表板會顯示帳戶中使用者的活動。 列出的三份報告如下：

* **註冊使用者：** 此報告提供您帳戶每週註冊的使用者數量資訊。 對於擁有每月活躍單位授權的帳戶，報告會顯示 MAU 單位。

* **使用者訪問報告：** 此報告提供每日存取平台的使用者數量資訊。 同時也提供每月報告。

* **學習時間報告：** 此報告提供平台每日學習時間的資訊。 同時也提供每月報告。

### 註冊使用者 {#registeredusers}

Learning Manager 每週記錄系統中註冊的使用者數量。 管理員可以查看此報告，以了解該週中某天已登記的使用者數量。 登記的計數一旦儲存一週，就不會改變。 因此，歷史註冊人數與系統中目前的學習者集合並無關聯。

此報告提供您帳戶每週註冊用戶數量的資訊。

對於擁有每月活躍單位授權的帳戶，報告會顯示 MAU 單位。

![](assets/registered-usersreport.png)
*註冊使用者報告*

***針對每月存取單位帳戶：***

**每月活躍使用者報告**

此報告顯示每月在學習平台上活躍的學習者數量。 如果使用者執行了此處提及的任何學習動作，該月即視為活躍狀態。 這跟每月活躍單位的計算方式相同。

當月度活動次數被計算並儲存一個月後，不會改變。 因此，顯示的歷史統計數與系統中目前的學習者集合並無關聯。

### 使用者訪問次數 {#uservisits}

此報告顯示在一天或一個月期間內存取系統的總學習者數量。 瀏覽學習平台而不消耗任何學習內容，也被視為「存取」該學習平台。 這有助於管理員了解存取系統的總用戶集合。 在每月的 1 日，Learning Manager 會建立上個月存取平台總數的紀錄。 它也會擷取這些使用者的使用者群組資訊。

只有由管理員設定的使用者群組會被記錄。 這讓管理員也能對使用者群組套用篩選條件，以取得歷史的月度資料。 請注意，若使用者群組設定被修改，且 Learning Manager 先前幾個月未記錄該使用者群組的資料，則 Learning Manager 將無法顯示先前數月新設定的使用者群組資料。

本報告包含使用網頁、行動應用程式、無頭客製化解決方案等各種形式存取平台的用戶資料。 裝置應用程式使用圖表中特別提到的是使用 Learning Manager 裝置應用程式存取平台的使用者。 這有助於管理員識別其帳戶中行動應用程式的使用情況。

![](assets/user-visit-report.png)
*使用者訪問報告*

### 學習時間報告 {#learningtimespentreport}

在這裡，您可以看到雙軸折線圖，顯示所有學習者在 12 個月期間內所花費的總學習時間。 第二條軸代表個人學習所花的時間中位數。

不同學習對象（例如學習計畫與認證）所花費的時間計算如下：

* 自學課程，內容有靜態與互動內容
* 附網址的活動課程。
* 啟用週末標記的週末會話。
* VC 連線場次，出席會自動標記。
* 不同學習對象（例如學習計畫與認證）所花費的時間
* xAPI 活動課程的 xAPI 語句。

你還可以進一步將圖表匯出為 Excel 試算表。

提供一個篩選器，用來選擇使用者群組設定，有助於檢視不同使用者群組的資料。

所選日期與使用者群組篩選器會套用到儀表板中所有相關圖表。

>[!NOTE]
>
>對於 **[!UICONTROL User Visits]** 和 **[!UICONTROL Learning Time Spent]** 報告，預設資料（未設定使用者群組時）將顯示整個帳戶的資料。

## 訓練內容儀表板 {#trainingcontentdashboard}

訓練內容儀表板提供平台上可用訓練的洞見。 您可以查看熱門訓練或追蹤所有可用的訓練內容。

### 訓練報告 {#trainingsreport}

本報告提供平台中（以已發佈狀態）每月提供的總訓練資訊。 它能反映隨時間提供的培訓數量。

![](assets/training-report.png)
*訓練報告*

### 現役訓練報告 {#activetrainingsreport}

本報告提供在所選時段內進行中的訓練資訊。 主動訓練是指在指定時間內報名、觀看或完成的訓練。

對於進行中訓練，所有根使用者（具管理員角色）內部群組的資料將可供選取，且尚未進行使用者群組設定。 除了根使用者群組外，若有需要，您還可以設定另外 10 個使用者群組。

![](assets/active-trainingsreport.png)
*現役訓練報告*

>[!NOTE]
>
>選取 和 **[!UICONTROL 12 months]** 篩選器時&#x200B;**[!UICONTROL All Users]**，資料不會如預期顯示，但當你選擇 **[!UICONTROL All internal user group]時，資料會顯示。**

<table>
 <tbody>
  <tr>
   <td>
    <p><b>參考資料</b></p></td>
   <td>
    <p><b>公制</b></p></td>
   <td>
    <p><b>說明</b></p></td>
  </tr>
  <tr>
   <td>
    <p>1</p></td>
   <td>
    <p>起始比率（%）</p></td>
   <td>
    <p>已開始課程的學習者人數與報名人數的比率。</p></td>
  </tr>
  <tr>
   <td>
    <p>2</p></td>
   <td>
    <p>完工率（%）</p></td>
   <td>
    <p>已完成課程的總使用者與已開始課程的總使用者之比率。<br></p></td>
  </tr>
  <tr>
   <td>
    <p>3</p></td>
   <td>
    <p>學習者回饋</p></td>
   <td>
    <p>所有收到的 L1 回饋回應，以 1 到 10 的尺度平均，四捨五入至最接近的整數。<br></p></td>
  </tr>
  <tr>
   <td>
    <p>4</p></td>
   <td>
    <p>經理回饋</p></td>
   <td>
    <p>所有L3回饋回應的平均值，以1到5為單位四捨五入至最接近的整數<br></p></td>
  </tr>
 </tbody>
</table>

訓練報告還有兩個額外欄位：

1. 課程的平均星級評分。
1. 評分課程的學習者人數。
1. 嵌入路徑
1. 嵌入路徑 ID
1. 內嵌課程識別碼

>[!NOTE]
>
>啟動率、完成率、學員回饋及經理回饋不受所套用篩選條件影響。 這些篩選條件只影響註冊、檢視和完成次數。

>[!NOTE]
>
>對於這兩個報告（訓練內容、使用者活動），您最多可設定 10 個使用者群組。 處理完成並讓新設定的篩選器可用可能需要最多 24 小時。

## 學習摘要儀表板 {#dashboards}

### 產生儀表板報告

>[!INFO]
>
>在本訓練中，您將學習如何從資料庫產生儀表板報告。<br><br>[![按鈕](assets/launch-training-button.png)](https://content.adobelearningmanageracademy.com/app/learner?accountId=98632#/course/8318854)</br></br>


如果您無法啟動訓練，請寫入 <almacademy@adobe.com>。

請參閱平台上所有學習活動的摘要報告。 在此頁面上，您可以看到所選根使用者團隊及外部設定檔的以下摘要資訊。 時間範圍也可以選擇：

* 以報名次數、瀏覽次數與完成次數的形式呈現學習摘要
* 頂尖技能
* 合規摘要

![](assets/summary-charts.png)
*摘要圖表*

如果有內部根層級管理器，它們會依序顯示。

所有外部設定檔都會列在內部設定檔之後（內部根層級使用者）。

如果外部設定檔有經理，則該管理者階層會顯示在 **[!UICONTROL Showing Data For]** 下拉清單中。 使用者會在所有詳細頁面（學習摘要、合規與技能狀態）中列出於管理者階層中

若沒有，則所有個別使用者資料將顯示在清單中。

若要查看各內部團隊報名的更細緻細節，請點擊 **[!UICONTROL Learning Summary Details]**。

![](assets/learning-sunnarydetails.png)
*學習摘要細節*

當您點選任何報名項目時，可以看到每位管理者的學習者，以及學習對象所屬的報名項目。 你也可以查看每位學習者的進度與完成度詳細資訊。

![](assets/learners-for-a-manager.png)
*指派給管理者的學習者*

點選任一團隊並將其報告匯出為 csv。 管理員可選擇使用者群組或個別使用者，然後從下拉清單匯出詳細資料 **[!UICONTROL Action]** ，為任一使用者群組或個別使用者匯出報告。

此外，你還可以看到正在進行中且已達成的技能的長條圖視圖。 你可以新增或移除你想在圖表中呈現的技能。

![](assets/skill-status-stackedbarchart.png)
*技能狀態堆疊長條圖*

### 合規儀表板

**Adobe Learning Manager** 為所有管理員與管理者提供合規儀表板。 管理員可以建立合規儀表板並與管理者分享。 經理將能在其應用程式中查看新分享的儀表板，並輕鬆追蹤團隊成員在特定培訓中的合規情況。 合規儀表板允許管理員將自訂合規課程分類為特定類別（例如銷售、行銷與法律）。 自訂合規類別由 **[!UICONTROL Catalog Labels]**&#x200B;提供 支援。

![](assets/compliance-dashboard-admin.png)

_合規儀表板-管理員檢視_

管理員也可以選擇 **[!UICONTROL Go to Compliance dashboard]**&#x200B;來檢查每位經理團隊的合規狀態。 管理員可以與管理者個別或群組分享一組訓練課程。 這有助於管理者輕鬆追蹤團隊成員在指定訓練上的遵從情況。

#### 管理工作流程

##### 建立自訂合規標籤

合規標籤是一種目錄標籤，用來將課程/學習路徑/認證歸類為合規類型。
若要建立自訂合規標籤，請依照以下步驟操作：

1. 在系統管理員應用程式中，前往 **[!UICONTROL Settings]** > **[!UICONTROL General]**。
1. 選擇 **[!UICONTROL Custom Compliance type]** 選項以啟用自訂合規標籤。


   ![](assets/custom-compliance.png)
   _啟用自訂合規_

   >[!NOTE]
   >
   >這個新的目錄標籤是為了將課程、學習路徑與認證分類為合規類型。 要啟用此 **[!UICONTROL Custom Compliance type]** 選項，您必須先在同一頁面中啟用該 **[!UICONTROL Show Catalog Label]** 選項。

1. 前往 **[!UICONTROL Settings]** > **[!UICONTROL Catalog Label]** 並選取 **[!UICONTROL Compliance type]**。
1. 在文字方塊中 **[!UICONTROL Value]** 輸入數值（例如：Legal、Sales）並選擇 **[!UICONTROL Add Value]**。

   ![](assets/custom-compliance-values.png)
   _新增自訂合規值_

1. 選擇 **[!UICONTROL Save]**。

>[!NOTE]
>
>作者必須在應用程式中建立或編輯課程時加入這些合規標籤。 請參閱 [「為課程/學習路徑/認證](/help/migrated/authors/feature-summary/courses.md#add-compliance-labels-to-courselearning-pathcertification)新增合規標籤」。

##### 建立並分享合規儀表板

若要建立並分享合規儀表板，請依照以下步驟操作：

1. 去 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]**。
1. 在該 **[!UICONTROL Compliance Dashboard]** 區段中，選取 **[!UICONTROL Shared with Managers]**。
1. 從&#x200B;**[!UICONTROL Select Compliance Label]**&#x200B;下拉選單中選取&#x200B;**[!UICONTROL Share dashboard]**&#x200B;並選取已建立的標籤。


   ![](assets/compliance-type.png)
   _選擇合規類型_

1. 在文字方塊中 **[!UICONTROL Share with]** 輸入並選擇經理的名稱。
1. 選擇 **[!UICONTROL Share]** 將儀表板傳送給所選的管理者。

>[!NOTE]
>
>分享新儀表板會覆蓋所選經理應用程式中的現有儀表板。 管理者將能查看由管理員新分享的儀表板。

#### 與管理員及自訂管理員共享合規儀表板

管理員可以與其他管理員及自訂管理員共享儀表板，讓他們能即時存取所有合規儀表板。

請依照以下步驟與管理員及自訂管理員分享儀表板：

1. 以 .s **[!UICONTROL Admin]**&#x200B;登入
2. 導覽至 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]**。
3. 在該&#x200B;**[!UICONTROL Compliance Dashboard]**&#x200B;區段選擇&#x200B;**[!UICONTROL Admin View]**。
4. 選擇按鈕 **[!UICONTROL Share Dashboard]** 。

   ![](assets/share-dashboard.png)
   _分享儀表板 - 管理員_

5. 從下拉選單中 **[!UICONTROL Select Custom Compliance]** 選擇合規標籤。 此選項將選取所有具有所選合規標籤的課程。
6. 選擇您想與管理員分享的其他課程、學習路徑或認證。

   ![](assets/share-button.png)
   _分享合規儀表板_

7. 選取您想要分享儀表板的使用者或使用者群組，然後選擇 **[!UICONTROL Share]**。

##### 檢視合規儀表板 – 自訂管理員與其他管理員

所有自訂管理員及所選使用者群組中的其他管理員都能在其應用程式中查看合規儀表板。

請依照以下步驟檢視合規儀表板：

1. 導覽至 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]** > **[!UICONTROL Compliance Dashboard]**。
2. 在該&#x200B;**[!UICONTROL Compliance Dashboard]**&#x200B;區段選擇&#x200B;**[!UICONTROL Your View]**。
3. 選擇此 **[!UICONTROL Go to Compliance Dashboard]** 選項，即可看到管理員分享的新合規儀表板。

   ![](assets/compliance-custom-view.png)
   _檢視合規儀表板 - 自訂管理員_

#### 與店長分享

管理員可以將合規儀表板分享給門市經理，讓他們能監控學習者的合規進度。

請依照以下步驟與店長分享儀表板：

1. 以 .s **[!UICONTROL Admin]**&#x200B;登入
2. 導覽至 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]** > **[!UICONTROL Compliance Dashboard]**。
3. 在該&#x200B;**[!UICONTROL Compliance Dashboard]**&#x200B;區段選擇&#x200B;**[!UICONTROL Manager View]**。
4. 選擇按鈕 **[!UICONTROL Share Dashboard]** 。

   ![](assets/share-manager.png)
   _與管理者分享合規儀表板_

5. 從下拉選單中 **[!UICONTROL Select Custom Compliance]** 選擇合規標籤。
此選項將選取所有具有所選合規標籤的課程。
6. 選擇您想與管理員分享的其他課程、學習路徑或認證。
7. 選取您想要分享儀表板的使用者或使用者群組，然後選擇 **[!UICONTROL Share]**。

##### 檢視合規儀表板 – 經理

請參閱本文 [查看合規委員會](/help/migrated/managers/feature-summary/manager-dashboard.md#view-the-dashboard) 以取得更多資訊。

#### 編輯儀表板

請依照以下步驟編輯合規儀表板：

1. 以 .s **[!UICONTROL Admin]**&#x200B;登入
2. 導覽至 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]** > **[!UICONTROL Compliance Dashboard]**。
3. 選取 **[!UICONTROL Admin View]** 或 **[!UICONTROL Manager View]** 選擇該 **[!UICONTROL Compliance Dashboard]** 區段。 您可以在本節中查看合規儀表板。
4. 在合規儀表板中選擇 **[!UICONTROL Edit]** 您想編輯的項目。

   ![](assets/edit.png)
   _編輯合規儀表板_

5. 變更所需資料並選擇 **[!UICONTROL Share]**。
6. 合規儀表板將與所選經理共享。

#### 撤回儀表板 - 管理員

請依照以下步驟移除合規儀表板：

1. 以 .s **[!UICONTROL Admin]**&#x200B;登入
2. 導覽至 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]** > **[!UICONTROL Compliance Dashboard]**。
3. 選取 **[!UICONTROL Admin View]** 或 **[!UICONTROL Manager View]** 選擇該 **[!UICONTROL Compliance Dashboard]** 區段。 您可以在本節中查看合規儀表板。
4. 在合規儀表板上選擇 **[!UICONTROL Withdraw]** 您想移除的選項，然後選擇 **[!UICONTROL Proceed]**。
5. 此操作將從管理者應用程式中移除共用的合規儀表板。

   ![](assets/manager-edit.png)
   _撤回合規儀表板_

#### 為學習者設定預設合規小工具

請依照以下步驟設定學習者的預設合規小工具：

1. 以 .s **[!UICONTROL Admin]**&#x200B;登入
2. 導覽至 **[!UICONTROL Reports]** > **[!UICONTROL Learning Summary]** > **[!UICONTROL Compliance Dashboard]**。
3. 在該&#x200B;**[!UICONTROL Compliance Dashboard]**&#x200B;區段選擇&#x200B;**[!UICONTROL Learner View]**。
4. 在該&#x200B;**[!UICONTROL Learner View]**&#x200B;區段中選擇&#x200B;**[!UICONTROL Change]**。

   ![](assets/learner-widget.png)
   _為學習者設定預設合規小工具_
5. 從下拉選單中 **[!UICONTROL Custom Compliance]** 選擇合規標籤。 此選項將選取所有具有所選合規標籤的課程。
6. 選取 **[!UICONTROL Proceed]** 以設定預設合規元件。

學習者可以在首頁的合規小工具上查看所選課程或學習路徑。 [請參閱合規儀表板小工具](/help/migrated/learners/feature-summary/learner-home-page.md#compliance-dashboard-widget)以取得更多資訊。

## 自訂報告

管理員可以使用本 **[!UICONTROL Reports]** 區段提供的自訂範本產生特定報告。

### 範例報告 {#samplereports}

用來 **[!UICONTROL Sample Reports]** 顯示一些基於範例資料點的指標性報告的標籤。 探索這些報告，了解你可以利用帳戶資料產生的各種功能豐富的報告類型。

### 儀表板報告 {#dashboardreports}

儀表板是報告的集合。 報告可依您選擇分組至儀表板中。 若要檢視您建立的所有看板，請點選此看板標籤。 從 **[!UICONTROL View Dashboard]** 下拉清單中，您可以選擇預設看板或您建立的儀表板。

### Excel 報表 {#excelreports}

此 **[!UICONTROL Excel Reports]** 標籤允許您將報告匯出為 XLS 檔案格式。

以下是可供下載的報告類型。

* 課程報告
* 學習者成績單
* 公告報告
* 工作輔助工具報告
* 內容稽核軌跡
* 使用者稽核軌跡
* 登入/存取報告
* 遊戲化逐字稿
* 遊戲化審計追蹤

### 課程報告 {#coursereports}

作為管理員，您可以下載課程報告。 請依照以下步驟操作：

1. 打開 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Excel Reports]** > **[!UICONTROL Course Reports]**。
1. **[!UICONTROL Course Report]**&#x200B;對話出現了。選取您想要擷取報告的課程，然後按一下 **[!UICONTROL Show]**。

   ![](assets/course-reports.png)
   *課程報告*

1. 您將被重新導向至課程頁面。 您可以依用戶及題目選擇特定報名類型，匯出測驗分數。
1. 選擇 **[!UICONTROL Export Quiz Score]** 以匯出報告。 會出現一個 **[!UICONTROL Generating Report Request]** 對話框。 點擊 **[!UICONTROL OK]** 確認。

   ![](assets/generating-reportrequest.png)
   *產生報告請求*

   >[!NOTE]
   >
   >若模組設定了多重測驗選項，匯出測驗分數報告將包含每次嘗試的分數詳細資訊。

### 產生課程報告

>[!INFO]
>
>在本訓練中，您將學習如何匯出課程報告，並為這些報告設定電子郵件訂閱。<br><br>[![按鈕](assets/launch-training-button.png)](https://content.adobelearningmanageracademy.com/app/learner?accountId=98632#/course/8318904)</br></br>


如果您無法啟動訓練，請寫入 <almacademy@adobe.com>。

### 學習者成績單 {#LearnerTranscripts-1}

Adobe Learning Manager 讓組織的管理員能夠產生與學習者相關聯的成績單。

更多資訊請參閱 [學員成績單](/help/migrated/administrators/feature-summary/reports/learner-transcripts.md) 。

### 公告 報告 {#announcementsreports}

作為管理員，您可以產生您所寄出的所有公告的報告。 報告中包含以下細節：

* 公告類型
* 公告名稱
* 公告日期
* 公告狀態
* 學習者姓名

要下載報告，請依照以下任一步驟操作：

1. 打開 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Excel Reports]** > **[!UICONTROL Announcements Report]**。 **[!UICONTROL Generating Report Request]**&#x200B;對話框隨即開啟。點選確定。
1. [!UICONTROL **公告**] > [!UICONTROL **動作**] > [!UICONTROL **匯出報告**]。

   ![](assets/announcements.png)
   *公告報告*

1. 您可以點擊 **[!UICONTROL Export Report]** 設定圖示下方，擷取特定公告的報告。

   ![](assets/announcements-specific-report.png)
   *報告以獲取具體公告*

### 工作輔助工具報告 {#jobaidsreport}

工作輔助工具是學習者無需註冊特定學習對象（如課程或學習計畫）即可存取的訓練內容。 管理員可以擷取並下載工作輔助工具報告。

擷取後的報告包含以下資訊：

* 名稱
* 工作輔助工具類型
* 就業援助現況（已公布或撤回）
* 報名日期
* 完工日期
* 下載日期
* 學習者姓名
* 經理人名稱
* 創建者

要下載報告，請執行下列其中一項操作：

* 打開  **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Excel Reports]** > **[!UICONTROL Job Aid Reports]**。 **[!UICONTROL Generating Report Request]**&#x200B;對話方塊隨即出現。點擊 **[!UICONTROL Ok]**。
* 打開 **[!UICONTROL Job Aid]** > **[!UICONTROL Actions]** > **[!UICONTROL Export Report]**。

![](assets/job-aids.png)
*工作輔助工具報告*

* 您也可以點擊 **[!UICONTROL Export Report]** 設定圖示下方，擷取特定工作輔助工具的報告。

![](assets/job-aid-specific-download.png)
*特定工作輔助報告*

### 工作輔助工具報告

在清單中選擇 **[!UICONTROL Job Aids Report]** 後，你會看到兩個選項：

![工作輔助工具報告](assets/job-aids-new.png)
*下載工作輔助工具 使用者註冊報告*

**所有工作輔助工具**：若帳戶中的工作輔助工具數量少於 1,000 萬，產生的報告將包含所有工作輔助工具的登記資訊。 這將成為預設選項。 若列數超過 1,000 萬，將顯示錯誤，您必須手動選擇所需的工作輔助工具。

**已選取的工作輔助工具**：若選擇此選項，您可以輸入想要產生報告的工作輔助工具。 你最多只能選擇 10 種工作輔助工具。 Adobe Learning Manager 會檢查工作輔助工具數量是否超過 1,000 萬個。

![工作輔助工具 報名](assets/job-aids-2-new.png)
*選擇工作輔助工具*

**工作輔助工具報告**

若選擇此選項，系統中所有工作輔助工具的詳細資訊及其中繼資料與訓練內容都會被下載。

下載的報告包含以下欄位：

* 工作援助名稱
* 語言
* 身分證
* 類型
* 持續時間（分鐘）
* 州
* 發布日期（UTC時區）
* 依名稱建立
* 由電子郵件建立
* 由使用者建立 唯一識別碼
* 型錄
* 學習路徑
* 課程
* 標籤
* 技能

**作業輔助使用者註冊報告**

註冊報告包含使用者註冊及其他資訊的詳細資訊。

下載的報告包含以下欄位：

* 工作援助名稱
* 類型
* 州
* 註冊日期（UTC時區）
* 完成日期（UTC時區）
* 下載日期（UTC時區）
* 學習者姓名
* 電子郵件
* 使用者唯一識別碼
* 經理姓名
* 經理電子郵件
* 管理員使用者唯一識別碼
* 以姓名指派
* 由電子郵件指派
* 依使用者唯一識別碼指派
* 依名稱創建
* 由電子郵件建立
* 由使用者唯一識別碼建立
* 職務代碼
* 新場
* 簡介

### 內容稽核追蹤報告 {#contentaudittrailreports}

使用 **[!UICONTROL Content Audit Trail]** 報告產生器，產生課程在系統中生命週期內所做的所有變更與編輯報告。 產生的報告擷取了以下資訊。

* 物件識別碼
* 物件名稱
* 物件類型
* 改裝類型
* 說明
* 參考的物件識別碼
* 參考的物件名稱
* 依使用者名稱修改
* 依使用者 ID 修改
* 修改日期（UTC時區）

在「 **修改類型** 」欄位中，您將獲得以下詳細資訊：

| 改裝類型 | 說明 |
| --- | --- |
| 創建 | 課程已建立 |
| 認證新增 | 認證已新增至目錄 |
| 移除認證 | 認證已從目錄中移除 |
| 內容新增 | 新增至模組的內容 |
| 課程新增 | 課程已新增至學習路徑 |
| 課程移除 | 課程已從學習路徑中移除 |
| 自訂標籤新增 | 自訂標籤已新增至目錄 |
| 自訂標籤移除 | 自訂標籤已從目錄中移除 |
| 刪除 | 目錄已刪除 |
| 工作援助新增 | 工作輔助工具已新增至目錄 |
| 移除工作輔助工具 | 作業輔助工具已從目錄中移除 |
| 學習路徑新增 | 學習路徑已新增至目錄 |
| Learning Path 移除 | 學習路徑已從目錄中移除 |
| 模組內容新增 | 課程新增模組（內容部分） |
| 模組內容移除 | 課程（內容部分）移除模組 |
| 已發表 | 已發佈並新增至預設目錄的課程或學習路徑 |
| 再版 | 課程重刊 |
| 新增資源 | 課程新增資源 |
| 資源移除 | 課程中移除的資源 |
| 已退休 | 賽道退役 |
| 共用目錄新增 | 目錄已分享至目錄 |
| 共用目錄移除 | 目錄共享功能已從目錄中移除 |
| 共享目錄更新 | 目錄共享狀態：啟用 |
| 更新 | 課程或學習路徑已更新 |
| 使用者群組新增 | 使用者群組已新增至目錄 |
| 移除使用者群組 | 使用者群組已從目錄中移除 |

產生的報告中不會擷取有關元資料的資訊。

若要產生課程軌跡稽核報告，請依照以下步驟操作。

1. 選擇 **[!UICONTROL Report]** > **[!UICONTROL Excel reports]** > **[!UICONTROL Course Audit Trail]**。 **[!UICONTROL Content Audit Trail]**&#x200B;對話方塊隨即出現。

   ![](assets/course-audit-trial.png)
   *賽道稽核軌跡*

1. 選擇您想要下載報告的課程、學習計畫及認證。 若未指定，所有報告預設都會下載。
1. 選擇報告的日期範圍並點擊 **[!UICONTROL Generate]**。
1. 報告會產生，並通知您內容稽核報告已完成。 你可以下載報告。

### 使用者稽核追蹤報告 {#useraudittrailreports}

使用者稽核追蹤記錄使用者、使用者群組及自我註冊檔案的生命週期。 使用者新增、刪除、管理員變更，都會被記錄下來。 自我註冊檔案的建立與刪除都會被記錄下來。 您也可以暫停並恢復自我註冊。

您可以新增、啟用、停用、暫停或恢復外部設定檔，而新增、刪除、暫停或恢復則可自行註冊。 CSV 上傳也會被擷取。

1. 選擇  **[!UICONTROL Report > Excel report > User Trail]**。 使用者稽核追蹤對話方塊會出現。
1. 使用者稽核追蹤對話方塊會出現。 從快顯選單中選擇日期範圍。 您可以選擇產生最近一週、過去一個月的報告，或選擇自訂日期。

   ![](assets/user-audit-trail.png)
   *使用者稽核軌跡*

1. 點擊 **[!UICONTROL Generate]** 以產生報告。

對話框中有兩個篩選條件 **[!UICONTROL User Audit Trail Report]** 。

**日期憤怒篩選器：** 選擇您想要產生報告的日期範圍。 有三種選擇：

* 過去一週
* 過去一個月
* 自訂日期

選取學習者篩選條件：搜尋使用者或使用者群組。

匯出的報告將包含符合指定搜尋條件的使用者資料。

![](assets/user-audit-trail.png)
*使用者稽核軌跡*

>[!NOTE]
>
>當技能被指派或移除時，該技能可在使用者審核報告中追蹤，無論是已指派或移除。

### 擴充功能設定報告

本報告提供所有新增原生擴充功能的設定細節，包括其啟用狀態。 了解如何下載擴充功能報告，請參閱 [下載擴充功能報告](native-extensibility.md#download-extension-report)。

### xAPI 活動報告

此報告提供在 xAPI 活動模組期間記錄並產生的所有 xAPI 陳述式資料。

要下載此報告，請依照以下步驟操作：

1. 選擇  **[!UICONTROL Report > Excel report > xAPI Activity Report]**。 會出現 xAPI 活動報告對話方塊。
1. 從快顯選單中選擇日期範圍。 您可以選擇產生最近一週、過去一個月的報告，或選擇自訂日期。
1. 從下拉選單中選擇學習者與活動。
1. 選取 **[!UICONTROL Generate]** 以產生報告。

### 遊戲化報告 {#gamification}

管理員可以下載 CSV 格式的遊戲化文字稿。 您可以下載個別使用者或使用者群組的報告。 使用者名稱、使用者電子郵件、使用者的 UUID、總使用者得分、累積分數的分布、使用者所參與的群組名稱、經理姓名以及活動欄位值，都會在報告中取得。 管理員可以使用此報告評估並理解組織層級或特定群組的使用者排名。

1. 選取 Excel 報告> >遊戲化報告。

   ![](assets/gamification.png)
   *遊戲化報告*

1. 遊戲化文字稿對話框隨即出現。 請使用學習者的姓名、個人資料、使用者群組、電子郵件 ID 或 UUID 來選擇學習者。

   ![](assets/gamification-transcriptsdialog.png)
   *遊戲化文字稿對話框*

1. 點擊  **[!UICONTROL Generate]** 以產生報告。

   在產生學習者的報告後，您必須能夠匯出帳戶中所有使用者（內部、外部或已刪除）的目前及達成程度的資訊。 您也可以查詢學習者達成的等級日期：

   * 銅牌達成日期
   * 銀牌達成日期
   * 金牌達成日期
   * 白金達成日期

   這些欄位記錄了首次達成該等級的日期。 該欄位 **[!UICONTROL Current Level]** 顯示學習者的當前等級。

   當管理員重置遊戲化時，學習者的所有積分也會相應重置。

### 遊戲化審計追蹤報告 {#gamification-audit-trail}

本報告包含學習者在每條規則下獲得遊戲化點數的歷史與原因。

>[!NOTE]
>
>此功能在 FedRAMP 授權的環境中無法使用。 詳情請參閱 [FedRAMP 環境中](/help/migrated/feature-availability-in-fedramp-authorized-environment.md) 的功能可用性。

### 下載報告

1. 選擇遊戲化稽核追蹤網址。
1. 在「遊戲化稽核軌跡&#x200B;**」彈出視窗中**，選擇日期範圍。
1. 選擇 **「**&#x200B;產生」。

報告會以 CSV 檔案下載。 檔案包含以下欄位：

* 名稱
* 電子郵件/UUID，
* 現況
* 動作
* 積分，
* 餘額點數
* 規則/任務
* 規則/任務子任務，
* 規則/任務詳細資料
* 類型，
* 姓名，
* 實例名稱達成日期（UTC 時區）
* 規則/任務開始時間
* 規則/任務結束時間

### 報名與退選報告 {#enrollmentandunenrollmentreport}

管理員與管理者可以擷取已註冊與退選學習者的報告。 作為管理員，您可以查看任何已從課程、學習計畫或認證實例中報名或取消註冊的學習者、管理員或經理，並匯出報告。 而作為經理，你只能取得團隊成員的報告。 作為經理，您無法在管理者應用程式中看到已刪除的學員或您自己的名字，無論是已註冊還是未註冊的學習者。

若要下載報告，請依照以下步驟操作：開啟  **[!UICONTROL Course/ Learning program/ Certification]** > **[!UICONTROL Learners]** > **[!UICONTROL Action]** > **[!UICONTROL Export report]**。

![](assets/unenrollment.png)
*退學報告*

### 回饋報告 {#feedback-report}

作為管理員，您現在可以在指定期間內，為選定的訓練取得學習者回饋（L1）和經理回饋（L3）。

請參閱 [回饋報告](/help/migrated/administrators/feature-summary/reports/feedback-report.md) 以取得更多資訊。

### 訓練報告 {#training-report}

Learning Manager 支援訓練報告，允許管理員下載訓練細節及其相關元資料，如作者、發佈日期、技能、目錄標籤等。

在系統管理應用程式中，點選 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Excel Reports]** > **[!UICONTROL Trainings Report]**。

您可以下載以下項目的報告：

* 精選訓練（限制 10）-從任一目錄中選擇一個或多個訓練（最多 10 個）
* 所選目錄中的培訓課程（限制 5 個）-（目錄選擇最多可選五個目錄）
* 所有訓練 - （帳戶內所有訓練）

![](assets/download-trainingreport.png)
*下載訓練報告*

在「進階選項」區段中，提供以下選項：

* 包含課程對應與學習計畫/認證相關的內容
* 包含模組層級資訊

選擇篩選條件並點選下載後，您將收到通知，要求您下載以 CSV 格式的報告。

報告將包含以下欄位：

*目錄名稱、訓練類型、訓練編號、訓練唯一識別碼、訓練名稱、子訓練、模組、訓練或模組時長、格式、訓練狀態、技能、作者、最後發布日期、最後完成日期、講師報名人數、開始人數、完成次數、平均 L1 分數、平均 L2 分數、平均 L3 分數、收到的 L1 回應數、收到的 L2 回應數、收到的 L3 回應數、目錄標籤與標籤。*

![](assets/more-options.png)
*其他選項*

### 課程摘要報告 {#session-summary-report}

課程摘要報告包含在指定日期內為學習者規劃的所有課程。

這允許管理員匯出所有屬於指定日期範圍內的虛擬及教室課程詳細資訊。 管理員也可以匯出針對特定訓練或講師的課程報告。

這也有助於管理員了解每月規劃的課程內容，並辨識講師的行程表及已完成的課程內容。

作為管理員，請點選 **[!UICONTROL Custom Reports]** > **[!UICONTROL Session Summary Report]**。

在接下來的對話方塊中，選擇日期範圍，以及訓練或講師之一以取得摘要。

![](assets/session-summary-report.png)
*課程摘要報告*

下載的 csv 包含以下欄位：

* 開始日期與時間
* 結束日期與時間

* 模組名稱
* 工作階段持續時間（以分鐘計）
* 座位數
* 位置
* 實例名稱
* 課程名稱
* 課程編號
* 講師姓名
* 講師電子郵件
* 入學人數
* 工作階段類型
* 候補名單限制
* 候補名單數量
* 等待名單使用者電子郵件
* 地點資訊
* 地點區域

### 講師使用率報告

這份報告記錄了講師每日教授指定課程所花費的時間（以分鐘計）。 報告可從所選開始日期起三個月內下載。

若要下載報告，請點擊 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Instructor Utilization Report]**。

選擇一位或多位講師，以及日期範圍。

![下載講師使用率報告](assets/utilization-report.png)
*下載講師使用率報告*

下載的報告包含以下欄位：

* 講師姓名
* 講師編號
* 能力等級
* 日期以欄位形式呈現。 若有指定日期使用講師，則會列出課程次數。 如果某天沒有使用該講師，該值會顯示為零。

報告包含所選月份起三個月的紀錄。

若要取得所有講師的紀錄，請將講師欄位留空。

此外，具有產生報告權限的自訂管理員也能取得此報告。

### 使用者稽核追蹤報告

此報告記錄了切換實例的學習者資訊，從實例切換到「實例」，並依時間、日期等方式切換。

選擇學習者或使用者群組。

若要下載報告，請點擊 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL User Audit Trail Report]**。

![下載使用者稽核追蹤報告](assets/user-audit-report.png)

*下載使用者稽核追蹤報告*

### 學習計畫報告

此報告包含帳戶中所有學習計畫的詳細資訊，例如相關使用者群組、狀態及觸發條件資訊。

報告包含以下內容：

* 學習計畫名稱
* 類型（發生於何時）
* 訓練（已完成）
* 技能（已達成）
* 日期（日期）
* 動作
* 狀態，由創建者
* 創建日期
* 最後修改日期
* 使用者群組（適用於）
* 使用者群組（新增至）
* 報名後
* 學習元素類型
* 學習元素
* 學習元素實例
* 學習元素
* 完工日期
* 學習元素提醒
* 範圍-目錄
* Scope-Usergroup

### 自訂角色的稽核追蹤

管理員可以下載自訂角色稽核報告，以追蹤對自訂角色所做的所有變更，包括建立、修改與刪除自訂角色及其相關功能存取。

要下載報告，請依照以下步驟操作：

1. 以管理員身份登入。
2. 選取「報告」>「自訂報告」。
3. 選取自訂角色稽核軌跡並選擇日期範圍
4. 選擇「產生」以下載報告。

自訂角色稽核軌跡報告包含以下欄位：

* 角色識別碼
* 角色名稱
* 活動類型
* 修改類型
* 說明
* 參考的物件類型
* 參考物件 ID
* 參考的物件名稱
* 參考物件電子郵件
* 依使用者名稱修改
* 由使用者 UUID 修改
* 由使用者電子郵件修改
* 修改日期（UTC時區）
* 資料來源

## 電子郵件訂閱 {#emailsubscriptions}

訂閱你喜歡的報告，就能透過電子郵件收到它們。

### 設定電子郵件訂閱

>[!INFO]
>
>在本訓練中，您將學習如何設定儀表板報告的電子郵件訂閱。<br><br>[![按鈕](assets/launch-training-button.png)](https://content.adobelearningmanageracademy.com/app/learner?accountId=98632#/course/8318927)</br></br>


如果您無法啟動訓練，請寫入 <almacademy@adobe.com>。

在頁面中 **[!UICONTROL Reports]** ，點選標籤  **[!UICONTROL Subscription]** 。 報告訂閱頁面會出現。

若要從下拉清單中選擇報表名稱，請先在「報表」欄位輸入報表名稱。 從下拉選單中選擇電子郵件的頻率。 您可以新增電子郵件主旨並提供替代電子郵件地址。

您可以編輯和刪除訂閱。

## 歷史報告

Adobe Learning Manager（ALM）中的歷史報告指的是擷取學習平台內歷史資料與活動的報告。 這些報告提供過去學習者活動、訓練內容、使用者群組表現及其他相關資料的洞見。 歷史報告讓管理者能夠追蹤、監控並分析學習計畫隨時間的進展與成效。

### 課程使用報告

課程存取報告提供每門課程重訪的相關資訊。

要下載此報告，請依照以下步驟操作：

1. 去 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Historic Reports]**。
1. 選擇 **[!UICONTROL Course Access Report]**。 「產生報告請求」對話框隨即開啟。
1. 從下拉選單中選擇年份和季度。
1. 選擇 **[!UICONTROL Generate]**。

### 登入/存取報告

登入/存取報告提供使用者登入與存取資訊。 您可以一次產生包含三個月資料的報告。

要下載此報告，請依照以下步驟操作：

1. 去 **[!UICONTROL Reports]** > **[!UICONTROL Custom Reports]** > **[!UICONTROL Historic Reports]**。
1. 選擇 **[!UICONTROL Login/Access report]**。 「產生報告請求」對話框隨即開啟。
1. 從下拉選單中選擇年份和季度。
1. 選擇 **[!UICONTROL Generate]**。

## 建立儀表板 {#createadashboard}

1. 若要開始建立您自己的看板，請點擊頁面右側的「新增儀表板」。

   ![](assets/add-dashboards.png)
   *新增儀表板*

1. 請提供儀表板的名稱與描述。
1. 如果您想與任何管理員共享儀表板，請在欄位中 **[!UICONTROL Share With]** 選擇他們。 您可以在此操作中使用任何一般的選擇條件。
1. 點擊 **[!UICONTROL Save]。**

您可以在標籤 **[!UICONTROL Dashboard Reports]** 中查看最近建立的看板。

若要將報告新增至看板，請點選看板視窗右上角的下拉選單，然後點選 **[!UICONTROL Add Report]**。 您以此方式建立的報告會與您的儀表板相關聯。

>[!NOTE]
>
>您點擊報告頁面右上角「新增」所建立的報告，會被加入您的預設儀表板。

## 共用儀表板 {#shareddashboards}

共用看板是組織內其他使用者與您分享的報告集合。 您新增至共用看板的任何報告，都會自動與有權限存取該看板的其他使用者共享。

您可以透過以下兩種方式分享看板：

* 在與他們共享儀表板的欄位中輸入使用者 **[!UICONTROL Share With]** 。
* 在下拉清單中選擇「編輯看板」，並輸入使用者資訊以分享儀表板。

>[!NOTE]
>
>經理只能從共用儀表板查看其團隊成員的報告。

## 下載 {#downloads}

匯出的儀表板報告表提供詳細資訊，而非報告摘要。 下載的報告格式與學習者成績單相同。

## 建立報告 {#report}

1. 點選左側窗格的「報告」。 報告摘要頁面會出現。

   >[!NOTE]
   >
   >預設情況下，範例看板標籤中至少會出現三份範例報告。 您只能查看範例報告，以了解如何建立和自訂它們。

1. 在頁面右上角，按一下 **[!UICONTROL Add]**。
1. 在 **[!UICONTROL Add Report]** 對話方塊的「類型」下拉選單中，您可以選擇預先定義的報表之一，或選擇 **[!UICONTROL Custom]**。 如果您選擇預先定義的報表，可以看到表單已預先填入。 您可以進一步修改部分欄位並點擊 **[!UICONTROL Save]**。 這會將報告新增至您的預設儀表板。

   ![](assets/create-report.png)
   *建立報告*

   在 **[!UICONTROL Report Type]**&#x200B;中，您可以選擇預先定義的報表集合或自訂值。 您可以將下列報告視為預先定義的報告集的一部分：

   * 分配與達成的技能
   * 已報名並完成的課程
   * 課程的成效
   * 已報名並完成的學習課程
   * 每門課程的學習時間
   * 每季學習時間
   * 認證完成

1. 從下拉式選項中選擇您的報告。**[!UICONTROL Y-axis]**&#x200B;對於部分已選條件，您可以從「州」選項中選擇一個或多個州。 例如，作為課程註冊統計的主要標準，州數可以是填補、未完成和已註冊。 主要範圍資料以長條圖形式呈現於報告中。

   ![](assets/axes-for-reports.png)
   *報告軸*

1. 從下拉選單中選擇報告的次要 **[!UICONTROL Y-axis]** 條件/範圍。 例如，對於學習計畫報名選項，請從「州」下拉選單中選擇一個或多個州。 次要範圍資料以折線圖的形式呈現。
1. 從下拉式選項中選擇適合您報告的 X 軸** 條件。 若選擇 x 軸作為日期，則可依日期、月份、季度及年份將 x 軸條件分組。
1. 在「時間跨度」區段中，從下拉選單中選擇適當的選項。 可用的選項包括：

   * 最後一個月
   * 四分之一
   * 年份
   * QTD（過去90天）
   * 年初至今（過去 365 天）
   * 日期範圍。 在 [日期] **[!UICONTROL From]** **[!UICONTROL To]** 欄位中提供數值。

   ![](assets/time-filter-for-report.png)

1. **篩選器區段**

   篩選器會根據您所選擇的報告類型，出現在底部的「新增報告」對話框中。 以下列出一些主要的濾波器。

   * **經理：** 你可以根據階層結構選擇任一位經理。 對某些經理而言，可能有下屬經理，且每位下屬經理有多名員工向其報告。
   * **個人資料：** 選擇您員工的職稱。 這有助於根據員工的個人檔案或職稱查看報告。 例如，電腦科學家、工程師。
   * **使用者群組：** 選擇您想要篩選報告的使用者群組。 Learning Manager 會從使用者功能中擷取為您的帳戶定義的使用者群組。
   * **內容：** 你可以從下拉選單中選擇任何課程，篩選報告。

   展開此區段並選擇所需的篩選條件。

   ![](assets/choose-filters.png)
   *選擇篩選器*

1. 點擊 **[!UICONTROL Save]** 以完成報告建立。

   ![](assets/sample-report.png)
   *範例報告*

## 編輯報告 {#editareport}

在報告中，點選下拉箭頭，然後選擇選項 **[!UICONTROL Edit Report]**。

![](assets/edit-a-report-1.png)
*編輯報告*

對報告進行必要的變更。 若要儲存變更，請點選 **[!UICONTROL Save]**。

## 將報告移至儀表板 {#moveareporttoadashboard}

選擇此選項以將目前報告移至現有儀表板。 若要移動報表，請點選選項 **[!UICONTROL Move to Dashboard]**。

![](assets/move-a-report.png)
*將報告移至儀表板*

選擇您希望報告移動到的儀表板，然後點擊 **[!UICONTROL Move]**。

## 建立報告副本 {#createacopyofareport}

若要建立報表副本，請選取選項 **[!UICONTROL Create a Copy]**。

![](assets/copy-a-report.png)
*建立報告副本*

選擇您想要複製報告的儀表板。 要開始複製，請點擊 **[!UICONTROL Copy]**。

## 刪除報告 {#deleteareport}

若要刪除報告，請選擇選項 **[!UICONTROL Delete Report]**。 刪除報告後，無法還原報告。 這個過程是不可逆的。 刪除報告時請謹慎操作。

![](assets/delete-a-report.png)
*刪除報告*

## 下載報告 {#downloadareport}

若要下載報告，請選擇選項 **[!UICONTROL Download Report]**。

![](assets/download-a-report.png)
*下載報告*

## 調整報表大小 {#resizeareport}

您可以將報表調整為 1×1（中）和 1×2（大）大小。 這讓你有更好的空間來檢視你的報告。 此外，你還能輕鬆平移或縮放這些報表。

## 篩選器 {#filters}

篩選器會根據您所選擇的報告類型，出現 **[!UICONTROL Add]** 在報表對話框底部。 以下列出一些主要的濾波器。

**經理** ：您可以依階層結構選擇任一位經理。 對某些經理而言，可能有下屬經理，且每位下屬經理有多名員工向其報告。

**個人資料** 選擇您員工的職稱。 這有助於根據員工的個人檔案或職稱查看報告。 例如，電腦科學家、工程師。

**使用者群組** 選擇您想要篩選報告的使用者群組。 Learning Manager 會從使用者功能中擷取為您的帳戶定義的使用者群組。

**課程** 您可以從下拉選單中選擇任何課程來篩選報告。

![](assets/sample-report-admin.png)
*篩選報告*

在圖表圖例上方，可以看到一個縮放框。 將游標移到該圖上，點擊並拖曳橫線至縮放框圖形區域的任意區域，以放大。

您可以以橫跨圖表條的線條形式查看次要 y 軸值。 例如，在上述範例中，你可以在圖表上以灰線顯示效能的數值。

## 使用者群組報告 {#user-group-reporting}

追蹤各使用者群組（如部門、外部合作夥伴及角色）與其他使用者群組或在其他學習目標上的表現。

### 使用者群組 {#usergroups}

若要根據使用者群組產生報告，請在下方截圖所示的下拉選項清單中選擇 **[!UICONTROL User Group]** x軸。

![](assets/user-group-reports.png)
*使用者群組報告*

若要選擇使用者群組，請輸入該群組的名稱。 您可以看到根據您輸入的字串顯示的建議群組。 當您看到群組清單後，選擇所需的使用者群組。

您也可以利用預先打字搜尋的方式，選擇多個使用者群組。

儲存並產生此報告後，若您選擇多個使用者群組，報告將以橫條圖中並排呈現所有使用者群組。

這份使用者群組報告讓您能比較一個部門/部門/角色與另一個部門的表現，以評估他們的學習成果。

### 自訂使用者群組/使用者屬性 {#customusergroupsuserattributes}

您也可以使用 Learning Manager 中的新增使用者/使用者群組功能建立自訂使用者群組。 建立使用者群組後，您可以利用位置、分支等屬性清單，為這些自訂使用者群組產生報告。

在 x 軸中，選擇使用者屬性選項，並從 **旁邊的選擇** 下拉選單中選取該屬性。 若要根據這些屬性建立自訂的使用者群組報告，您也必須在篩選器中選擇適當的使用者群組。

## 檢視報告 {#viewingreports}

在「報告」頁面，您可以檢視所有報告。 您可以點擊報告右上角的減號（-）圖示來最小化每份報告。 點擊 （+） 圖示以再次檢視您的報告。

## 快速檢視不同日期 {#quickviewwithdifferentdates}

您可以變更任何報告的日期範圍/值，並快速查看不同日期，無需修改並儲存報告。 點擊日期範圍旁的編輯圖示（如下方快照中以箭頭顯示），例如過去一年的 QTD。 若要確認變更，請從快顯選單中選擇新值，然後點擊勾選號。 您可以點擊 X 標記來取消變更。

>[!NOTE]
>
>您用來檢視報告的日期值是暫時性的。 當您選擇下載選項時，此報告檢視不會被下載。 此視角僅為暫時視角。

![](assets/learner-count-report.png)
*檢視學習者人數*

## 快速瀏覽不同經理 {#quickviewwithdifferentmanagers}

如果有多位經理向你報告，你可以快速查看每位經理的報告。 若要為每個經理顯示唯一的報告，請從下拉清單中選擇管理員名稱。

>[!NOTE]
>
>您用來檢視報告的管理者值是暫時性的。 當您選擇下載選項時，此報告檢視不會被下載。 此視角僅為暫時視角。

## 查看課程報告 {#viewcoursereports}

您可以依照以下步驟查看每門課程的專屬報告：

1. 在報告頁面的「我的儀表板」標籤中點擊 **[!UICONTROL View course reports]** 連結。\
   會出現一個彈出視窗。 會出現一個文字輸入欄位，您可以輸入所需課程，建議的課程名稱會顯示在下拉清單中。 從所示清單中選擇課程。

   ![](assets/view-course-report-300x117.png)

   *查看課程報告*

1. 從下拉清單中選擇您選擇的課程，然後點選「顯示」。
1. 您將被導向至所選課程的測驗成績結果頁面，以查看該課程專屬報告。

**編輯/移動到看板/建立複製/刪除/調整報表大小**

若要將下拉選項顯示為「編輯/移至儀表板/建立複本/刪除/調整大小」，請點擊每個報表右上角的下拉箭頭。

![](assets/edit-options-dashboard-300x126.png)

*編輯/移動至看板/建立副本/刪除/調整報表大小*

**[!UICONTROL Edit]** 若要在修改資料時回到初始值，請按一下「重設」。 修改數值後，點選「儲存」。

**[!UICONTROL Move to Dashboard]** 您可以將目前的報表移至另一個儀表板，該儀表板會從儀表板清單中選取。

**[!UICONTROL Create a Copy]** 您可以將報告複製到同一個或另一個儀表板，從儀表板清單中選擇。

**[!UICONTROL Delete]** 點擊「刪除」以移除報告。 在您可以刪除報告之前，會出現警告/確認訊息。

**[!UICONTROL Resize]** 您可以將報表調整為 1×1（中）和 2×2（較大）大小。

## 為同儕帳戶產生並檢視報告 {#generateandviewreportsforpeeraccount}

作為管理員，除了為您的帳戶產生報告外，您也可以為已設定的同儕帳戶產生並檢視報告。

當您已與另一位使用者建立同儕帳戶後，您可以從 **[!UICONTROL Reports]** 頁面檢視該同儕帳戶的報告。 當您建立報表時，您會找到該 **[!UICONTROL Select Account]** 欄位。 從下拉清單中，該清單列出您所關聯的所有同儕帳戶，選擇您想要檢視共用報告的帳戶。

建立節點帳戶時，若未選擇「共享目錄」選項，您將無法在此清單中查看該節點帳戶。

![](assets/acc1-jpg.png)
*管理同儕帳戶的報告*

1. 選取此報告的 x 軸與 y 軸，並選擇此報告的日期。
1. 請注意篩選欄位，共享目錄按鈕已自動啟用。 這是強制性的。 如果未啟用「共用目錄」，表示您無法為該同儕帳戶產生或檢視報告。
1. 從「共用目錄」下方的下拉清單中，選擇您想要檢視報告的共用目錄。
1. 點擊 [!UICONTROL **「儲存**]」。

   ![](assets/acc2.png)
   *為同儕帳戶選擇「共用目錄」*

1. 點擊 **[!UICONTROL Save]**&#x200B;後，您可以在預設儀表板中查看報告的圖形呈現。 在此儀表板中，您可以進一步篩選經理針對特定同儕帳戶的報告。
1. 若您這邊對目錄有任何變更，變更會立即反映在同儕產生的報告與儀表板中。 然而，當同儕修改目錄時，變更不會自動顯示在您的儀表板中。
1. 如果您希望儀表板自動更新，您的同儕必須向您發送新的對等節點請求。

   >[!NOTE]
   >
   >管理者無法查看同儕報告。

## 常見問題 {#frequentlyaskedquestions}

+++如何與經理分享自訂儀表板？

建立儀表板時，請輸入名稱與描述。 若要與經理分享，請在 **[!UICONTROL Share With]** 欄位中輸入經理的姓名。

![](assets/share-dashboard-manager.png)
*分享儀表板*
+++

## 管理員稽核追蹤報告 {#adminaudittrailreport}

產生一份針對您帳戶基礎、進階及整合設定所做的設定變更報告——包括每項變更是誰、何時進行，以及前後的數值。

### 報告所捕捉的是什麼

管理員稽核追蹤報告會提供您設定變更的歷史紀錄，讓您能判斷：

- 是誰做出了改變
- 變更發生的時間
- 改動前的設定是什麼
- 變更後的設定是什麼

本報告涵蓋了以下事項的變更：

- **基本** 設定
- **進階** 設定
- **整合設定**

若要查看每個類別下的完整設定清單及其詳細資訊，您可以在產生報告前出現的「管理員稽核軌跡」彈出視窗中選擇 **「下載設定清單**  」連結。

以下是每個類別下可用的選項：

**基礎**

* 基本資訊
* 課程管理
* 討論區
* 多次嘗試
* 技能、標籤、產品與角色的可見性
* 啟用→唯一學習物件 ID
* 顯示篩選面板
* 預設檢視（學習者角色）→清單檢視
* 講師管理
* 模組預覽
* 啟用課程/學習路徑/認證的定價
* 啟用多商品 SKU 購物車
* 玩家設定
* 經理可以標記完成
* 自動註冊使用者
* 自動刪除內部使用者（若他們在（可設定的天數）內未存取系統）
* 顯示目錄標籤
* 自訂合規類型
* 學習者可以查看自己的分數
* 摘要電子郵件
* 啟用課程/學習路徑/認證/工作援助卡圖示
* 頁尾連結
* 報告時區
* Badgr 整合
* 節目收視率
* 在播放器中顯示星級評分彈出視窗
* 產品術語
* 模組版本更新
* 退休（課程、學習路徑或認證）
* 自動退休（課程、學習路徑或認證）
* 在搜尋結果中顯示所有已報名課程
* 技能導入
* 成績簿（學習者可見性）
* 自動清除已刪除的使用者
* 製作人員
* 替代課程/路徑
* 外部學習

**整合**

* 登入方式（內部與外部）
* 單一登入（SSO）設定
* 資料來源 — （資料來源 + 同步設定）
* 新增對等節點資訊

**進階**

* 目錄標籤→所有目錄標籤
* 目錄標籤→設定（值存取）
* 內容資料夾
* 教室地點→清單與編輯器
* 教室位置→作者權限（設定）
* 教室地點→大量匯入
* 教室地點 → 地點格式遷移
* 假期行事曆
* 報告 — 設定（合規與群組成功儀表板）

報告僅為加法：新的變更紀錄會隨時間新增，且先前記錄的紀錄永遠不會被刪除。 這讓您能檢視設定在多次變更中的完整歷史，而非僅檢視其當前值。

任何具有報告權限的使用者都可以取得此報告。 這包括已獲授予報告存取權限的完整管理員與自訂管理員，而不僅限於帳戶擁有者。

### 紀錄與變動 {#recordschanges}

* 紀錄自 2026 年 9 月更新 112 起開放。 本次更新之前所做的變更不會包含在報告中。 請參閱 [更新說明](/help/migrated/release-note/release-notes.md) 112。
* 對任何設定所做的變更可能需要最多一小時才能反映在報告中。

### 為何這份報告對合規很重要

在受規範產業中運作的組織，經常需要證明處理電子紀錄的系統配置變更會被追蹤、歸屬並被保留。 管理員稽核追蹤報告透過識別每次變更的人員、設定、時間及前後值來支援這些需求。

>[!NOTE]
>
>此報告支援貴組織的合規活動。 它本身並不證明符合任何特定法規或標準。

### 產生管理員稽核追蹤報告

1. 以管理員身份登入 Adobe Learning Manager。
2. 在左側導覽欄中，選擇&#x200B;**「管理**>**報告**>**自訂報告」。**

   ![](/help/migrated/administrators/feature-summary/assets/audit-trail-report1.png)

3. 向下捲動並選擇 **「管理員稽核軌跡**」。

   ![](/help/migrated/administrators/feature-summary/assets/audit-trail-report2.png)

4. **選擇範圍**：選擇要報告的期間——**過去一週**、過去一個月&#x200B;**，**&#x200B;或&#x200B;**選擇日期**。若選擇 **「選擇日期」**，請輸入 **「起始** 日期」和「 **結束** 日期」。
5. **選擇設定類型**：選擇 **「全部**&#x200B;選取」、「 **基本設定**」、「 **整合」**&#x200B;或 **「進階**」。 當您選擇 **「全部選取」**&#x200B;時， **「所有值** 」會出現在「選取設定類型」欄位中。

   若要查看本報告在基礎、整合及進階中追蹤的完整設定清單，請選擇 **「下載設定**&#x200B;清單」。

   ![](/help/migrated/administrators/feature-summary/assets/audit-trail-report6.png)

   ![](/help/migrated/administrators/feature-summary/assets/audit-trail-report3.png)

6. 選擇 **「**&#x200B;產生」。

   ![](/help/migrated/administrators/feature-summary/assets/audit-trail-report4.png)

   ![](/help/migrated/administrators/feature-summary/assets/audit-trail-report5.png)

`.csv`包含變更的檔案會下載到您的瀏覽器的 Downloads 資料夾。報告產生可能需要幾分鐘——您可以在 Adobe Learning Manager 處理期間繼續使用。 如果您在報告準備好前關閉瀏覽器視窗，下載會在下次登入時開始。

### 本報告的常見用途

- **調查一個意外的設定變更** ——確認是什麼、何時、誰做了更改，而非依賴假設。
- **檢視多位管理員** 所做的變更 — 產生特定期間內基礎、整合及進階設定的所有設定活動的整合檢視，而非逐一聯絡每位管理員。
- **確認已核准的設定變更** — 確認預期的管理員在預期時間內完成變更，且新值與核准內容相符。
- **比較設定在多次變更** 中的歷史——使用 **修訂** 欄查看特定設定變更了多少次，並依序檢視每個記錄值，包括後續變更是否還原了先前的變更。
- **支援合規審查** — 將該期間的報告產生為您的行政及合規紀錄的一部分。
- **在政策變更** 後檢視設定 — 確認預期的組態更新是否一致套用，並找出任何意外發生的變更。
- **維護歷史管理紀錄** — 依照您組織的記錄管理實務下載並保留報告。

### 報告欄位參考

下載的 `.csv` 檔案包含以下欄位。

| 柱子 | 說明 |
|---|---|
| **事件識別碼** | 此特定變更記錄的唯一識別碼。 |
| **時間戳記（UTC）** | 變更的日期與時間，以協調世界時計。 |
| **電子郵件** | 進行變更的管理員的電子郵件地址。 |
| **UUID** | 進行變更的管理員的唯一識別碼。 僅在帳戶層級啟用 UUID 時才會填入。 |
| **管理員名稱** | 進行變更的管理員的顯示名稱。 |
| **事件類型** | 記錄的事件類別——例如設定變更。 |
| **動作類型** | 對設定執行的動作類型——例如、 `CREATE_SETTING`、 `UPDATE_SETTING`、或 `DELETE_SETTING`。 |
| **物件類型** | 已變更的設定類型或設定物件。 |
| **物件識別碼** | 已變更的特定設定或設定物件的唯一識別碼。 |
| **上一值** | 變更前設定的值。 對於已刪除的設定，此會顯示刪除前存在的值。 |
| **新值** | 變更後設定的值。 對於已刪除的設定，此欄位為空白。 |
| **修訂** | 此特定物件 ID 被變更的次數。 物件的首次記錄變化從 1 開始。 |

>[!TIP]
>
>若要找出某段期間內被刪除的所有設定，請篩選已下載的檔案，其中動作 **類型** 為 `DELETE_SETTING`。

### 以程式方式存取此報告

您可以使用 Jobs API 程式化方式擷取管理員稽核追蹤報告，而非從管理應用程式手動產生。 如果您想排程定期匯出或將報告送入下游監控或警示系統，這很有用。 進一步了解 [管理員稽核追蹤報告](/help/migrated/api-changes-sep-2026.md#job-api-for-admin-audit-trail-report)的職務 API。

### 限制

- **在地化**：報告內容未進行本地化。 報告會以預設帳戶語言產生，不論您帳戶設定的語系為何。
- **變更**&#x200B;原因：報告未說明變更的原因。 任何相關的變更請求、核准或業務理由，請另行保留。

### 最佳實務

- 請選擇涵蓋懷疑或計畫變更的日期範圍。
- 當受影響的設定區域未知時，選擇&#x200B;**「全選」。**
- 比較 **每個項目的「上一個值** 」與 **「新值** 」欄位。
- 使用 **管理員名稱** 與 **時間戳** 記欄位將變更與已核准的工作或內部紀錄關聯起來。
- 當您的組織需要變更的書面說明時，請將相關的變更請求、核准或業務理由分開保存。

### 疑難排解

**我沒看到任何在某個日期之前的紀錄**&#x200B;紀錄僅自更新 112（2026 年 9 月）起提供。 在該更新之前所做的變更不會包含在報告中。 請參閱 [發行說明](/help/migrated/release-note/release-notes.md)

**我沒看到我幾分鐘前所做的修改在報告中有所反映**&#x200B;請參見上方「紀錄與變更[&#128279;](#recordschanges)」下的第二個重點。

**UUID 欄位中部分或全部記錄為空**&#x200B;只有當帳戶層級啟用 UUID 時，UUID 欄位才會被填入。 若未啟用，則此欄位將不存在。

**我有一個自訂的管理員角色，但找不到這份報告**&#x200B;確認您的自訂角色已獲得報告權限。 如有需要，請聯絡您的帳戶擁有者或正式管理員申請此存取權限。