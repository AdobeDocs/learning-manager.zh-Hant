---
description: 說明管理員如何為匿名訪客發佈面向公開的學習頁面與目錄，包括關鍵功能、支援的小工具、先決條件（訓練資料存取連接器）、限制，以及設定、擴充性與從舊版非登入首頁遷移的指引。
jcr-language: en_us
title: 設定與管理未登入頁面
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2944'
ht-degree: 0%
---

# Adobe Learning Manager 中的非登入學習

Adobe Learning Manager 的非登入體驗讓組織能讓訪客無需登入即可存取其學習內容與入口網站頁面。 這有助於組織接觸外部受眾、推廣培訓計畫，並為潛在學習者、客戶及合作夥伴提供公開可用的學習資源。

管理員可以透過拖放介面建立並自訂面向公開的頁面。 他們能透過支援的小工具展示課程、學習路徑、分類及促銷內容。 品牌與在地化選項幫助組織依據品牌識別與受眾需求量身打造學習體驗。

訪客可以瀏覽公開目錄、搜尋與篩選學習內容，並瀏覽課程、學習路徑與認證的概覽頁面。

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

在「設定」下，「公開目錄」頁面允許管理員選擇哪些目錄對外開放，並管理搜尋引擎與 AI 助理如何發現公開學習頁面。 管理員也可以設定頁面元資料，並設定資料傳遞，以提供客製化或無頭學習體驗。

>[!NOTE]
>
> 在管理員設定下的公開目錄中的功能，會取代先前在整合管理中提供的訓練資料存取（TDA）連接器。 對現有客戶，設定會被保留，且先前啟用的目錄會在公開目錄設定中自動選取。

## 非登入體驗的實際應用案例

- **行銷與推廣**：組織可以透過公開課程目錄與課程細節，向外部受眾推廣其培訓計畫，例如潛在客戶、合作夥伴或求職者。
- **企業培訓入口網站**：公司可以提供面向公眾的合規或入職資訊入口，讓新進員工或承包商在取得資格認證前，先了解可用的培訓內容。
- **活動或活動登陸頁**：執行學習活動或活動的組織可以建立專屬的公開頁面，突出重點課程、課程表或資源，提升能見度與互動度。
- **搜尋與 AI 可**&#x200B;被發現性：讓公開學習頁面能被支援的搜尋引擎與 AI 助理發現。
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## 非登錄體驗的關鍵概念

未登入體驗允許您公開展示學習內容與入口網站頁面，讓訪客無需登入即可瀏覽。

- **設定公開目錄：** 從 **「公共目錄** 」>設定中啟用公開目錄，並選擇您希望公開存取的目錄。
- **自訂面向公開的頁面：** 建立頁面與選單、新增支援的小工具、設定品牌與在地化，並預覽已登入與未登入的體驗。 小工具的可見性會根據訪客的登入狀態調整。
- **啟用學習內容發現：** 允許訪客在不登入的情況下瀏覽公開目錄、搜尋及篩選學習內容，並檢視課程、學習路徑及認證的概覽頁面。
- **設定搜尋與 AI 可被發現性：** 控制搜尋引擎與 AI 助理如何發現公開學習頁面。 設定預設及個別學習物件的元資料以支援可探索性。
- **設定資料傳遞：** 管理允許清單中的網域與服務端點，以提供自訂或無頭學習體驗。 <!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## 原生 ALM 的非登入體驗

### 未登入經驗的先決條件

在設定 Adobe Learning Manager 的非登入體驗之前，請確保以下事項：

- 您擁有 Adobe Learning Manager 的管理員權限。
- 您希望讓未登入訪客可存取的目錄會被設定為公開目錄。
- 如果您想透過搜尋引擎和 AI 助理啟用公開可被發現的資訊，您的 Adobe Learning Manager 帳戶已設定為自訂網域。

### 訪客在不登入的情況下可以做什麼

根據公開目錄的配置，訪客可以：

- 瀏覽公開目錄並篩選可用的學習物件。
- 搜尋公開可用的學習內容。
- 檢視課程、學習路徑及認證的概覽頁面。
- 在公開頁面上探索促銷內容、橫幅及支援的小工具。
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- 訪客必須登入才能註冊學習物件或使用需要驗證使用者的新功能。

### 未登入無法使用的項目

在未登入的網站上，訪客無法存取需要使用者驗證的功能或內容。 他們無法報名訓練、開始或修讀課程，或使用個人化小工具，例如我的學習、行事曆、合規、排行榜或社交學習。 這些小工具依賴使用者專屬資料，且僅在登入後可用。

### 未登入模式下支援的小工具

在非登入模式下，僅支援不需要使用者特定資料的小工具。 這些包括：

- 分類小工具，顯示可用的訓練分類。
- 課程與路徑小工具，顯示來自公開目錄的課程與學習路徑。
- 內容方塊，用於新增靜態文字、圖片或促銷內容。
- HTML 元件，用於嵌入自訂 HTML 內容。
- Iframe 小工具，用於在頁面內顯示外部網站、影片或工具。
- 需要使用者情境說明的小工具，如「我的學習」、行事曆、合規、排行榜及「社交學習」，在非登入模式下無法使用。

需要使用者情境說明的小工具，如「我的學習」、行事曆、合規、排行榜及「社交學習」，在非登入模式下無法使用。

### 啟動首頁選項

在 Adobe Learning Manager 首頁，選擇 **「品牌塑造**」。 然後，在左側窗格選擇「未登入首頁」。

![首頁選項](assets/non-logged-in-homepage.png)

*選擇「未登入首頁」選項*

### 新增橫幅

為任何行銷公告或當天熱門話題加掛橫幅。 選取 **新增橫幅**。

![橫幅](assets/add-banner-image.png)

*新增橫幅*

瀏覽至要用作橫幅的圖片位置。 接著在橫幅圖片上提供連結作為動作按鈕。

### 新增分類

此元件可用於依標籤、技能及目錄篩選目錄。 本節包含每個類別的標題與說明。 點擊後，使用者會被重新導向到已套用篩選條件的目錄頁面。

選擇 **[!UICONTROL Add category]**。 接著輸入該類別的詳細資訊。

![新增類別](assets/add-category.png)

*新增分類*

儲存分類。 分類會被加入到該區段中。

### 新增目錄

為未登入使用者新增目錄，讓他們能瀏覽平台上的所有訓練內容。

![新增目錄](assets/add-catalog.png)

*新增目錄*

所有外來訓練都會在場。

## 在 Adobe Learning Manager 中啟用公開目錄 {#activate-public-catalog}

**公開目錄**&#x200B;設定取代了先前在整合管理&#x200B;**中提供的** TDA 連接器，該連接器是為了讓未登入訪客也能存取學習內容所必須的。您現在可以直接從 **「設定** 」> **「公開目錄** 」管理學習內容的公開存取，無需設定獨立連接器。

>[!NOTE]
>
> 自 2026 年 12 月版本起，TDA 連接器已不再在整合管理&#x200B;**中**&#x200B;提供。對現有客戶，設定會被保留，且先前啟用的目錄會在公開目錄&#x200B;**設定中**&#x200B;自動選取。

啟用前， **公開目錄** 頁面會顯示帶有 **「啟用公開目錄** 」按鈕的橫幅。 橫幅下方的設定在您啟用公開目錄之前將無法使用。 啟用後，您可以設定目錄存取、 <!--content playback --> 搜尋與 AI 可探索性、頁面元資料概覽，以及資料傳遞。

啟用 **公開目錄**&#x200B;的方法如下：

1. 以管理員&#x200B;**身份登入 Adobe Learning Manager**。

2. 從左側導覽窗格選擇 **「設定** 」。

   ![管理員設定導覽](./assets/administrator-settings-navigation.png)

3. 選擇 **「公開目錄**」。

   **公開目錄**&#x200B;頁面開啟。

   ![公開目錄設定頁面](./assets/public-catalog-settings-page.png)

4. 選擇 **啟用公開目錄**。

   **「啟用公開目錄**」彈出視窗會出現。

   >[!NOTE]
   > 
   > 為帳戶啟用公開目錄無法被撤銷。

   ![啟用公開目錄確認](./assets/activate-public-catalog-confirmation.png)

5. 選擇 **「繼續**」。

   會出現確認訊息，表示 **公開目錄** 已啟用。 您現在可以設定 **公開目錄** 設定。

   ![公開目錄啟用成功](./assets/public-catalog-activation-success.png)

公開目錄&#x200B;**頁面也會顯示**&#x200B;先前在整合管理&#x200B;**中可用的**&#x200B;訓練資料存取（TDA）**連接器設定，包括資料傳送**&#x200B;區段中允許的網域與服務 URL **。**&#x200B;查看 [資料傳送](#update-training-data-access-integrations-for-public-catalog) 以獲取更多資訊。

## 選擇可供公開存取的目錄

選擇訪客可以瀏覽的目錄。 只有這些目錄中的學習對象會公開顯示，並可供搜尋引擎與 AI 助理使用。 只有啟用的目錄才有資格進行未登入體驗。

啟用目錄存取的方法如下：

1. 從&#x200B;**目錄存取**&#x200B;中選擇&#x200B;**「編輯目錄」。**

   **會出現「選擇公開目錄」**&#x200B;對話方塊。

   ![選擇公開目錄對話方塊](./assets/select-public-catalogs-dialog.png)

2. 請使用以下選項選擇您想要公開的目錄：

   | 選項 | 說明 |
   | --- | --- |
   | 搜尋目錄 | 依名稱搜尋特定目錄。 |
   | 將所有目錄公開 | 將所有啟用的目錄設為公開。 之後新增或啟用的任何目錄都會自動公開。 |
   | 全選 | 選取對話方塊中目前列出的所有目錄。 |
   | 選擇個別目錄 | 勾選您想公開的目錄旁的核取方塊。 <br> **注意**：對於新帳戶，所有目錄預設都會取消選取。 對於現有帳戶，先前啟用的目錄會自動被選取。 |

3. 選擇 **「**&#x200B;套用」。

   從所選目錄中的學習物件會顯示在公開網站上。

   ![公開目錄選書摘要](./assets/public-catalog-selection-summary.png)

4. 選擇「 **儲存**」。

## 設定公開課程探索

搜尋與 AI 發現設定適用於由 Adobe Learning Manager（又稱原生學院）所主辦的學院，並需要自訂網域。 無頭學院在自己的前端管理渲染與爬取，並使用 Adobe Learning Manager 透過公開 API 提供的元資料。

Adobe Learning Manager 可以讓你的課程、學習路徑與認證的公開課程頁面，讓搜尋引擎和 AI 助理都能找到。 作為管理員，您可以選擇哪些爬蟲可以存取您的公開頁面，以及它們顯示哪些標題和描述。

### 關於公開課程發現

搜尋引擎和 AI 助理使用自動化程式，稱為爬蟲程式，來閱讀網頁。 Adobe Learning Manager 允許您允許或封鎖兩組已公開的目錄的爬蟲群組。 對於每門公開課程，Adobe Learning Manager 會根據課程名稱產生一個中繼標題、從簡短描述產生一個中介描述，以及結構化資料。

當爬蟲造訪時，Adobe Learning Manager 會提供預先渲染的頁面版本，包含標題、描述、課程細節及模組清單。 Adobe Learning Manager 也會根據您的設定，為每個學院產生網站地圖和 robots.txt 檔案。 網站地圖僅列出您所選目錄中的課程，並使用包含課程名稱的可讀網址。

爬蟲只能看到訪客在不登入的情況下能看到的內容。 允許爬蟲並不保證搜尋引擎或 AI 助理一定會索引、排名或引用你的頁面。

>[!NOTE]
> 
> 啟用 **公開可探索** 性後，AI 爬蟲可讀取課程中繼資料，如標題、描述、課程 ID、學習類型、時長、技能及完成資訊。 爬蟲不會接收模組內容。

為了讓公開可被發現：

1. 啟用 **公開可**&#x200B;被發現性。

   **「允許爬蟲**」與&#x200B;**「預設頁面中繼資料**」選項會出現。

   >[!NOTE]
   > 
   > 只有擁有自訂網域的帳戶才能啟用公開可搜尋性。

   ![公開可探索性設定](./assets/public-discoverability-settings.png)

2. 從 **允許的**&#x200B;爬蟲中選擇一種或兩種爬蟲類型：

   1. **搜尋爬蟲**：允許 Googlebot、Bingbot 及其他搜尋爬蟲等搜尋引擎發現公開課程頁面。

   2. **AI 爬蟲**：允許 OAI-SearchBot、Claude-SearchBot、PerplexityBot 等 AI 助手發現並參考公開課程。

   >[!NOTE]
   > 
   > Adobe Learning Manager 會根據您的爬蟲選擇更新 **robots.txt** 檔案。 當 **公開可搜尋** 功能被停用時，公開頁面仍可透過直接連結存取，但受這些設定控制的爬蟲無法存取。

3. 在預設頁面的元資料&#x200B;**中**&#x200B;輸入下列內容：

   1. **元標題**：輸入搜尋結果中作為標題的標題。 您最多可輸入 60 個字元。

   2. **Meta Description**：輸入搜尋結果標題下方的描述。 您最多可輸入 160 個字元。

      Adobe Learning Manager 將這些元資料用於目錄與搜尋頁面，以及作為沒有產生或作者指定元資料的學習物件的備用方案。

4. 選擇「 **儲存**」。

### 控制個別學習物件的中繼資料

**「概覽」頁面的「元資料**」區段允許您為個別學習物件設定元資料，例如元標題與元描述。您可以選擇讓 Adobe Learning Manager 自動產生元資料，或允許作者為每門課程、學習路徑及證照提供元資料。

設定概覽頁面的元資料：

1. 如果啟用公開可探索性，請啟用 **「每個學習物件」的元資料** ，以使用課程、學習路徑及認證的個別元資料。 若停用，所有總覽頁面都會使用預設的頁面元資料。

   **注意：** Adobe Learning Manager 會自動產生結構化資料（JSON-LD），不論中繼資料設定為何。 這些元資料可透過公開 API 取得，適用於 Adobe 託管與無頭學院。

   ![概覽頁面的中繼資料設定](./assets/overview-page-metadata-settings.png)

2. 選擇下列選項之一：

   | **選項** | **描述** |
   |----|----|
   | **自動為每個學習物件產生** | Learning Manager 會根據每個課程、學習路徑及認證的內容撰寫中繼資料。 |
   | **作者會為每個學習物件填寫** | 作者撰寫元標題與元描述。 |

   >[!NOTE]
   > 
   > Adobe Learning Manager 會自動產生結構化資料（JSON-LD），無論頁面元資料是自動產生還是由作者手動輸入。 它將 JSON-LD 加入頁面的 HTML 標題區塊，幫助搜尋引擎及其他爬蟲了解公開學習頁面的內容與結構。
   >
   > 當管理員啟用選項時，作者可以提供元資料，例如元標題與描述，但無需手動建立 JSON-LD。

3. 選擇「 **儲存**」。

   >[!NOTE]
   > 
   > 課程名稱、課程描述、元標題或元說明的變更會在未登入的網站上約 10 到 15 分鐘內顯示。

## 更新 Training Data Access 整合以支援公開目錄

資料 **傳遞** 區段允許您設定服務端點及允許的網域，透過自訂或無頭前端傳送與搜尋公開學習內容。

如果您先前使用訓練資料存取（TDA）連接器透過無頭網站或非登入體驗傳送學習內容，Adobe Learning Manager 現在會根據公開目錄&#x200B;**設定決定要公開**&#x200B;哪些目錄。驗證您所選的目錄、允許的網域及服務端點，以確保您現有的公開學習體驗持續運作。

### 驗證目錄以進行整合

**資料傳遞**&#x200B;區段提供在自訂或無頭前端交付與搜尋公開目錄內容所需的檢索與搜尋端點。當您啟用 **公開目錄**&#x200B;時，Adobe Learning Manager 會自動產生這些端點。 使用產生的端點來設定您的整合。

針對您的公開體驗所使用的每個目錄完成以下步驟：

1. 在端點&#x200B;**下的**「允許列入網域」**中**&#x200B;輸入網域。**允許列出的網域** 指定允許呼叫端點的網域。 此欄位適用於客製化或無頭前端。 否則，則為可選。

   ![資料傳遞端點設定](./assets/data-delivery-endpoints-settings.png)

2. 選擇 **「複製」** 以複製您想使用的服務 URL：

   1. **資料擷取服務 URL**：將訓練內容與資產傳送至前端的 CDN 端點。

   2. **搜尋服務 URL**：一個端點，負責在您的公開目錄上進行搜尋與篩選。

3. 選擇「 **儲存**」。

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### 了解變更何時會在公開網站上出現

Adobe Learning Manager 中學習物件、目錄及公開目錄設定的變更可能需要一段時間才能顯示在公開網站上。 下表列出每項變更生效的預期時間。

| **行動** | **變更的處理方式** | **該出場了** |
|----|----|----|
| 建立、更新或刪除學習物件 | 同步每 15 分鐘執行一次，接著是 1 到 5 分鐘的處理時間。 | 15 到 20 分鐘 |
| 從目錄中新增或移除學習物件 | 同步每 15 分鐘執行一次，接著是 1 到 5 分鐘的處理時間。 | 15 到 20 分鐘 |
| 在「設定&#x200B;**」>**「公開目錄&#x200B;**」>**「編輯目錄」下&#x200B;**新增或移除目錄** | 同步每 30 分鐘執行一次，接著是 5 到 30 分鐘的處理。 請允許變更出現最多一天。 | 最多 1 天 |
| 啟用或停用公開可探索性 | 變更每日套用一次。 | 最多 1 天 |

## 在 AEM 網站中使用公開目錄內容

了解如何使用 Adobe Learning Manager 的公開目錄功能，讓 Adobe Experience Manager（AEM）網站上的匿名訪客使用學習物件與課程模組。

Adobe Learning Manager 將公開目錄功能擴展至支援的 AEM 學習體驗。 匿名訪客可以發現與公開目錄相關的學習物件。 <!-- and access eligible course modules that authors have enabled for public consumption. -->

### 公開目錄可見性

AEM 尊重 Adobe Learning Manager 中的公開目錄設定。 為支援 AEM 學習體驗：

- 只有設定為公開的目錄才對匿名訪客開放。
- 匿名訪客只能查看與公開目錄相關的課程與學習路徑。
- 未與公開目錄相關聯的學習物件不會顯示給尚未登入的訪客。

管理員可透過 Adobe Learning Manager 中「**公開目錄**&#x200B;設定&#x200B;**」來管理公開目錄的可見性>**。

>[!NOTE]
>
> 在支援的 AEM 學習體驗中，只有與公開目錄相關聯的學習物件才會對匿名訪客開放。

### 存取 AEM 網站上的學習內容

匿名訪客可在不登入 Adobe Learning Manager 的情況下瀏覽公開目錄並查看相關學習物件的詳細資訊。

在 AEM 的學習物件頁面上：

- 訪客可在不登入的情況下查看學習物件的詳細資訊及可用模組。
- 訪客必須登入才能啟動模組並存取學習內容。

組織可以將學習物件資訊公開，同時限制已登入的學習者存取學習內容。

>[!NOTE]
>
> 將目錄設為公開讓訪客可以發現相關的學習物件，但不會授予存取底層學習內容的權限。

## 常見問題

+++ 為什麼學習對象的變更不會立即反映在公開網站上？

學習物件及其相關元資料的變更可能需要一些時間才能在非登入體驗中顯現。 與先前每日匯出週期相比，更新時間約為 10 到 15 分鐘。

如果公開網站上未顯示近期變更，管理員與作者必須等待同步程序完成後再進行檢查。

>[!NOTE]
>
>在功能示範期間觀察到10到15分鐘的同步間隔。 請參閱已發布的 Adobe Learning Manager 同步服務等級協議（SLA）以了解支援的生產時間範圍。

+++

+++ 為什麼管理員無法啟用爬蟲存取？

為了讓公眾可被發現，要取得爬蟲存取權，Adobe Learning Manager 帳戶必須使用自訂網域。 管理員必須先確認帳戶已設定自訂網域，才能啟用爬蟲存取權限。

+++
