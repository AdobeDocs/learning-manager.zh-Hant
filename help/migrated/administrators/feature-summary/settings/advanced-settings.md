---
description: 了解更多關於在 Adobe Learning Manager 中設定進階設定的資訊
jcr-language: en_us
title: Adobe Learning Manager 的進階設定
exl-id: 7047c89f-5f1c-4e0a-a908-20ef0eb9667d
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '2430'
ht-degree: 0%
---
# Adobe Learning Manager 的進階設定

## 目錄標籤

Adobe Learning Manager 中的目錄標籤用於為學習對象（課程、認證、學習路徑等）加標籤。 具有特定欄位與數值。 這些標籤幫助您和作者有效分類與組織內容，使過濾、追蹤與報告更為完善。

更多資訊請參閱 [Adobe Learning Manager](/help/migrated/administrators/feature-summary/catalog-labels.md) 中的目錄標籤。


>[!NOTE]
>
>* 必填標籤：您可以選擇在課程建立時，將目錄標籤設為作者的必備。
>* 作者工作流程：作者在建立或編輯課程時必須新增合規標籤，以確保分類正確。

## 內容資料夾

Adobe Learning Manager 中的內容資料夾控制作者能在內容庫中查看及存取哪些內容。 透過階層式內容資料夾，管理員可以將大型內容庫組織成最多三層巢狀的私有資料夾，讓內容更易於在組織內尋找、管理與重複使用。

### 什麼是內容資料夾

內容資料夾是一個容器，用來分組相關內容並決定誰可以存取該內容。 Adobe Learning Manager 中的每個內容檔案在任何時候都至少屬於一個資料夾。

內容資料夾有兩種類型：

**公開資料夾**——預設存在於每個帳戶中。 公用資料夾具有以下屬性：

* 帳戶中的所有作者皆可存取公開資料夾中的內容。
* 公開資料夾中的內容不能放在任何私人資料夾中。 反過來也成立。 私人資料夾中的內容不能放在公用資料夾中。
* 公用資料夾並非基於角色的存取設定的一部分。 將自訂角色限制於特定私人資料夾，並不限制對公用資料夾的存取。

**私人資料夾**——由管理員建立。 私人資料夾支援三層級階層，其存取透過角色設定受控。

**了解資料夾階層結構**

私人內容資料夾支援最多三層巢狀：

* **層級 1 資料夾**——位於內容庫根目錄的頂層資料夾

* **等級 2 資料夾**-巢狀於等級 1 資料夾內的子資料夾

* **等級 3 資料夾**-巢狀於等級 2 資料夾中的子資料夾

這種架構讓組織能夠靈活地依照現實世界的內容組織方式，依主題領域、傳遞類型、受眾或團隊來規劃，而不必在扁平清單中管理數千個檔案。

>[!NOTE]
>
>只有管理員可以在任何層級建立、編輯或刪除資料夾。 擁有任何根目錄層級資料夾存取權的自訂管理員，可以建立、編輯或刪除該根資料夾下的資料夾。


### 資料夾命名規則

資料夾名稱必須在同一層級、同一父資料夾內唯一。 具體來說：

| **劇情** | **允許？** |
|----------------------------------------------------------------------------------------------|--------------------------|
| 兩個同名的 Level 1 資料夾 | 不 |
| 同一個 Level 1 資料夾下、名稱相同且有兩個等級 2 資料夾 | 不 |
| 兩個位於不同層級 1 資料夾下且名稱相同的 Level 2 資料夾 | 是的 |
| 一個等級 2 資料夾與等級 3 資料夾，名稱相同 | 是的。 關卡各有特色 |
| 一個等級 3 資料夾，以及同一等級 2 資料夾下、同名的另一個等級 3 資料夾 | 不 |


### 資料夾路徑的呈現方式

內容庫會顯示每個內容檔案的完整資料夾路徑。 例如，**培訓計畫**/**入職/**&#x200B;**SCORM資產**。此路徑顯示內容的完整位置。

如果一個檔案存在於多個資料夾中，所有路徑都會以逗號分隔。 如果路徑很長，會從開頭以省略號截斷（...），且總是顯示最深的資料夾名稱。

### 基於角色的資料夾存取

私有資料夾的存取權限僅&#x200B;**在**&#x200B;等級 1 時被分配。當自訂角色獲得對 Level 1 資料夾的存取權時，該存取權會自動層級傳遞至該資料夾內所有 Level 2 與 Level 3 子資料夾。 沒有選項可以獨立授予子資料夾層級的存取權限。

下表說明每個角色可以如何運用資料夾階層結構。

| **角色** | **他們能做的事** |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 管理員 | 建立、重新命名及刪除等級 1、等級 2 與等級 3 的私人資料夾;為自訂角色設定等級 1 資料夾存取權限 |
| 自訂管理員 | 管理可存取的 Level 1 分支內的資料夾，並依其分配的權限而定 |
| 作者 | 瀏覽資料夾、依資料夾篩選內容、將內容加入資料夾、在資料夾間複製及移動內容、在課程新增模組時選擇內容 |
| 自訂作者 | 與作者相同，但僅限於透過其分配的 1 級權限存取的資料夾 |

### 資料夾結構限制

| **限制** | **價值** |
|---------------------------------------|-----------|
| 每個帳戶的等級 1 資料夾 | 無限 |
| 每個層級 1 資料夾的 2 級子資料夾 | 25 |
| 每個層級 2 資料夾的第 3 級子資料夾 | 25 |
| 最大資料夾深度 | 3 個關卡 |

### 何時使用階層式資料夾結構

當組織管理大量內容檔案，需要有結構的方式來導航、重複使用及控制存取時，階層式內容資料夾尤其有價值。

常見情境包括：

* **大型內容庫**：當你擁有數千個內容檔案時，三層級階層讓作者能直接找到所需內容，而不必在平面清單中捲動。

* **多個團隊或專案**：第一級資料夾可區分團隊或專案區域;第二級資料夾可依交付類型組織;第三級資料夾可容納個別資產。

* **基於角色的內容分離**：當不同作者團隊只存取與其工作相關的內容時，層級 1 資料夾存取指派會讓每個團隊的內容保持隱私。

### 階層式內容資料夾的實際應用情境

**使用情境 1-針對特定司法管轄區內容的合規訓練**

一個全球性組織會在多個區域執行強制性的合規訓練。 每個地區都有適用於所有人的核心模組，以及依法管轄區而異的法律附錄，例如資料隱私規範、當地勞動法、財務揭露要求，這些規定因國家或地區而異。

沒有階層式資料夾，所有合規資產都排在扁平清單中，使區域內容團隊難以判斷哪些檔案屬於哪個計畫或管轄區。

採用三層結構：

* 第一級：合規訓練

* 等級 2：EMEA / APAC / 美洲（每個區域一個子資料夾）

* 等級 3：特定模組或資產，依區域而定（隱私法規 PDF、本地政策簡報、評估檔案）

在區域作者的情況下，由於是自訂角色，在建立自訂角色時，只能選擇等級 1 資料夾。 選擇等級 2 資料夾不存在選項。 他們只能尋找、更新並重複使用與其管轄區相關的資產，而不會看到或意外修改其他地區的內容。

**使用案例二-具多重角色的大型入門計畫**

一個組織每年會招募數千名員工，涵蓋多種不同角色：個人貢獻者、經理、承包商及技術專家。 每個職位都有自己的入職流程，包含共享的基礎內容和專屬職務模組。

採用三層結構：

* 第一階段：入職

* 等級 2：角色（個人貢獻者/經理/承包商/技術專家）

* 等級 3：模組類型（SCORM 套件/ILT 簡報/活動指南/評量）

為每個角色建立課程的作者會直接跳到 Level 2，找到該方向的精確檔案。 當模組在不同角色間重複使用時，例如公司價值影片，可以複製或連結到多個資料夾，而不會產生重複。 內容保持單一來源，但會出現在所有相關分支中。

**使用情境三——擁有多組內容團隊的高量技術技能庫**

一家科技公司維護一個內部技能訓練庫，涵蓋產品線、雲端基礎架構、開發工具、資安與資料工程等數千個內容檔案。 多個作者團隊共同參與，每組負責一個產品領域。 課程模組每門課程可執行 40–60 個檔案。

沒有階層結構，成千上萬的檔案都集中在少數幾個頂層資料夾裡，不同團隊的作者經常選擇錯誤的檔案版本，或不小心覆蓋共享資產。

採用三層結構：

* 第一級：產品領域（雲端/開發工具/資安/資料工程）

* 第二級：課程名稱

* 等級 3：素材類型（影片/PDF/SCORM / 測驗）

每個產品團隊僅被授予存取其 Level 1 資料夾的權限。 要找到特定課程的測驗，就代表你要精確找到正確的 Level 3 資料夾，而不是在成千上萬個檔案裡搜尋。 當資安團隊更新 SCORM 套件時，他們知道該套件存在於 SCORM > > [課程名稱] 中，不會誤落到其他團隊分支。

### 以管理員身分管理內容資料夾

作為 Adobe Learning Manager 的管理員，您可以建立並維護內容資料夾階層，控制哪些自訂角色可以存取特定資料夾，並管理資料夾名稱與刪除。 作者可以在資料夾中新增內容並在階層結構中組織內容，但只有管理員能建立、重新命名或刪除資料夾。

#### 建立內容資料夾

>[!NOTE]
>
>同一父層下兩個資料夾不能共用名稱。 不同分支或不同層級允許使用相同名稱。

1. 以管理員身分登入 Adobe Learning Manager。
2. 在左側導覽中，選擇 **「設定** > **設定**」。
3. 在「 **進階** 」區段中，選擇 **「內容資料夾**」。
4. 在頁面右上角選取 **「新增** 」。 **「新增資料夾**」對話方塊隨即開啟。
5. 輸入資料夾名稱及可選描述。
6. 選擇「 **儲存**」。 資料夾已建立並顯示在資料夾清單中。


#### 建立子資料夾

1. 在 **「內容資料夾」** 頁面，找到父資料夾。
2. 在資料夾名稱旁選取 **「建立子資料夾** 」選項。
3. 輸入子資料夾的名稱及可選描述。
4. 選擇「 **儲存**」。 子資料夾會在資料夾清單中以其父資料夾下方縮排顯示。

>[!NOTE]
>
>每個資料夾最多可包含 25 個直接子資料夾。 3 級是最大深度。 您無法在等級 3 資料夾內建立子資料夾。

#### 重新命名資料夾

1. 在 **內容資料夾** 頁面，選取您想要重新命名的資料夾。 資料夾會以編輯模式開啟。
2. 更新資料夾名稱，如有需要，更新描述。
3. 選擇「 **儲存**」。 資料夾會以新名稱儲存。

#### 刪除資料夾

刪除前，請注意以下規則：

* 您可以在任何層級刪除空資料夾。
* 只有空資料夾才能被刪除。 包含內容的資料夾無法刪除，無論內容是否連結到其他資料夾。
* 刪除父資料夾會刪除其所有子資料夾，前提是該資料夾及其所有子資料夾皆為空。 選取父資料夾會自動選取其所有子資料夾。

#### 刪除父資料夾

1. 在 **「內容資料夾** 」頁面，勾選每個您想刪除的資料夾旁的核取方塊。
2. 在頁面右上角選取 **「動作** 」> **「刪除資料夾** 」。
3. 在提示時確認刪除。 父資料夾內的所有子資料夾也會被刪除。

#### 刪除子資料夾

1. 在 **內容資料夾** 頁面，勾選您想刪除的子資料夾旁的核取方塊。
2. 在頁面右上角選取 **「動作** 」> **「刪除資料夾** 」。
3. 在提示時確認刪除。 子資料夾已被刪除。

#### 設定自訂角色的資料夾存取權限

您可以將自訂角色限制為特定的第一級資料夾，讓擁有這些角色的自訂管理員與作者只看到與其相關的內容。

存取權限僅&#x200B;**設定在** Level 1 資料夾層級。當您授予自訂角色存取等級 1 資料夾時，該角色會自動取得該資料夾內所有等級 2 與等級 3 子資料夾的存取權。 您無法獨立在子資料夾層級指派存取權限。

1. 在左側導覽中，選取 **「使用者** > **自訂角色**」。
2. 開啟您想設定的自訂角色或建立新的角色。
3. 在「帳戶權限」**下**，找到「**內容資料夾」**&#x200B;區段。
4. 選擇 **「已選取資料夾**」。
5. 選擇此角色應有權限存取的第 1 級資料夾。
6. 選擇 **「確定**」。

具有此角色的使用者僅能看到所選 Level 1 資料夾及其子資料夾中的內容。 其他私人資料夾及公開資料夾中的內容對他們仍無法存取。

#### 最佳實務

以下做法有助於您建立一個可擴展且易於瀏覽的資料夾結構。

1. **在建立資料夾前先規劃您的結構。** 一旦內容被組織成階層結構，重組就需要移動大量內容。 在開始之前，先決定你的第一級類別，例如產品線、部門或培訓課程。

2. **使用三個層級來進行有意義的分組。** 常見的模式是：廣泛領域或計畫的等級 1，交付類型或團隊等級 2，個別資產等級 3。 例如：

   * 第一級：銷售訓練

   * 第二級：自學模組

   * 等級 3：PDF 資產

3. **名字要簡短、具描述性，且在父母中保持獨特。** 避免使用像「模組 1」或「內容」這類通用名稱。 使用讓瀏覽資料庫的作者容易理解的識別碼。

4. **僅在第一級指派自訂角色存取權限。** 由於存取會自動串接，僅在第一級指派即可，並讓存取管理更簡單。 新增 Level 2 或 Level 3 子資料夾時，不需要更新存取權限。

<!--

**Key points:**

A folder is a repository of content, which is a subset of the entire content library available in an account with the following properties:

* Only you (administrator) can create, edit, or delete a folder.
* You can control access to folders as part of defining roles only for custom administrators.
* Content must at all times be associated with at least one folder. To start with, all content will be associated with the public folder, which can later be changed.
* Content can be associated with multiple folders at the time of creation, which will also be possible by a copy operation
* All folder names must be unique within the account, otherwise there will be an error in naming a folder.

Folders only control visibility of content and don't create copies of content. Therefore, editing content will reflect in all the associated folders.

**Public folder**

A public folder is always present in an account and initially, all content will be part of this folder. Later, authors can move content out of this folder into other folders. A public folder has the following properties:

* All content associated with this folder will be accessible to all types of authors, by default.
* Any content that is a part of a public folder, cannot be part of any other folder. The converse also holds true.

This folder cannot be part of configurable role definition. Consequently, not having a public folder in configurable role definition doesn't restrict access to a public folder.

**Private folder**

Any folder created by you is a private folder.

**Add a content folder**

To add a content folder, follow the steps:

1. Select **[!UICONTROL Settings]** > **[!UICONTROL Content Folder]**.
2. Select **[!UICONTROL Add]** to create a new folder.
3. Type the name and description of the folder to be created.
 
    ![alt text](assets/advanced-settings-picture1.png)

4. Select **[!UICONTROL Save]** to create the folder.

**Folder operations**

* **[!UICONTROL Add a folder]**: To add a folder, select the folder, and then select **[!UICONTROL Add]** on the upper-right corner of the screen.
* **[!UICONTROL Delete a folder]**: To delete a folder, select the folder to delete, select the **[!UICONTROL Actions]** menu, and then select **[!UICONTROL Delete Folder]**.
-->

## 假期

**Adobe Learning Manager 中的「假期」**&#x200B;設定可讓您定義全組織的假期。假期會在講師行事曆上顯示為非工作日，影響講師排程直播時的可用性樞紐課程。

### 重點

假日是一組在帳戶層級維持的非工作日，具有以下屬性：

- 只有管理員可以新增、編輯或刪除假期。

- 假期適用於整個組織，並會在每位講師的行事曆上顯示為非工作日。

- 由於假日會將講師標示為無法出席，因此無法在這些日期安排 Live Hub 課程。

- 每個節日都需要一個日期和一個名字;描述則可選。

- 你可以一次新增一個假期，或使用 CSV 檔案一次匯入多個假期。

- 新增後，假期會出現在 **「假期」** 頁面上，您可以檢視、搜尋並管理它們。

請參閱 [「管理假期](../../../getting-started-with-live-hub/manage-holidays.md) 」以取得更多資訊。

## 教室地點

建立並管理實體或虛擬教室地點的資料庫。 這些地點可供作者與管理員使用，以設置講師主導的訓練（ILT）活動。 此功能確保教室細節，如座位限制與地點資訊，皆預先設定且易於存取。

請參閱 [「在 Adobe Learning Manager](/help/migrated/administrators/feature-summary/classroom.md) 中新增教室地點」以取得更多資訊。

## 公開目錄

Adobe Learning Manager 中的公開目錄設定讓管理員無需登入即可讓訪客取得學習內容。 管理員可以控制哪些目錄對外開放、設定搜尋引擎與 AI 助理如何發現公開學習頁面，並設定使用服務端點與允許網域進行自訂或無頭學習體驗的資料傳遞。

<!-- Administrators can control which catalogs are publicly available, enable content playback for eligible learning modules, and configure how search engines and AI assistants discover public learning pages.-->

**重點**

- 選擇特定目錄或將所有目錄設為公開存取。
- 允許訪客在不登入的情況下瀏覽課程、學習路徑及認證。
  <!-- Enable content playback for supported self-paced learning modules marked for public consumption by authors.-->
- 設定搜尋與 AI 爬蟲的公開可被發現性並控制存取權限。
- 設定預設及個別學習物件的中繼資料。
- 管理自訂或無頭學習體驗的資料傳遞設定。

請參閱 [Adobe Learning Manager](../non-logged-in-experience.md) 中的「非登入學習」以取得更多資訊。

## 報表

本區段允許您設定合規與群組成功儀表板。

![替代文字](assets/advanced-settings-picture2.png)

更多資訊請參閱以下內容：

* [合規儀表板](/help/migrated/administrators/feature-summary/reports.md#compliance-dashboard)
* [群組成功儀表板](/help/migrated/administrators/feature-summary/group-success-dashboard.md)
