---
title: 管理學習物件的搜尋元資料
description: 編輯 meta 標題與 meta 描述，以控制課程、學習路徑與認證在 Adobe Learning Manager 的搜尋引擎與 AI 助理中呈現的樣貌。
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# 管理學習物件的搜尋元資料

Adobe Learning Manager 允許作者管理課程、學習路徑及認證的元資料，藉由搜尋引擎與 AI 助理提升其可被發現性。 這有助於潛在學習者發掘相關的學習機會。

作為作者，您可以管理學習物件的中繼標題與中繼描述，以控制其資訊在搜尋結果中的呈現方式。

>[!NOTE]
> 
> 學習物件只有在管理員啟用公開目錄並將其相關目錄公開時才會公開發現。 自訂元資料編輯需要管理員設定。 搜尋與 AI 發現功能僅適用於擁有自訂網域的帳戶。

## 編輯學習物件的搜尋與 AI 元資料

當管理員啟用自動產生元資料時，Adobe Learning Manager 會自動產生課程、學習路徑與證照的元資料，包括元標題、元描述與結構化資料。 搜尋引擎與 AI 助理利用這些資訊來發現並顯示學習物件的詳細資訊。 他們不會接收模組內容。

**搜尋與 AI 元資料**&#x200B;頁面僅適用於已發佈課程、學習路徑及證書，當管理員在公開目錄&#x200B;**設定中**&#x200B;為每個學習物件&#x200B;**啟用**「作者」填補時。若未啟用此選項，Adobe Learning Manager 將使用自動產生的元資料。

作者可以提供課程、學習路徑與認證的元標題與元描述。 以下是預設值：

- **Meta 標題**：使用學習物件標題。

- **Meta 描述**：使用學習物件的簡短描述。

若要自訂已發佈課程的中繼資料：

1. 前往 **課程目錄** 頁面。

2. 開啟您想要編輯元資料的課程。

   ![課程搜尋中繼資料頁面](./assets/course-search-metadata-page.png)

3. 選擇「 **搜尋中繼資料**」。

   這會開啟 **課程的搜尋元資料** 頁面，包含以下詳細資訊：

   1. **Meta title**：顯示學習物件標題。

   2. **Meta 描述**：顯示學習物件的簡短描述。

4. 選擇 **「編輯**」。

   ![編輯課程搜尋的中繼資料](./assets/edit-course-search-metadata.png)

5. 輸入 **課程的 Meta 標題** 與 **Meta 描述** 。

6. 選擇「 **儲存**」。

   搜尋引擎和 AI 助理會使用自訂值，而不是自動產生的欄位值。 如果您只自訂元標題或元描述，另一個欄位會保留其自動產生的值。

### 常見問題

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ 為什麼作者無法新增或編輯搜尋元資料？

編輯 meta 標題與 meta 描述的選項僅在學習物件發佈後才會開放。 作者必須在新增或編輯其搜尋元資料前發佈學習物件。

+++
