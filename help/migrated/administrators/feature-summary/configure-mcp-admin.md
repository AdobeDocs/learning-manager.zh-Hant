---
description: 在 Adobe Learning Manager 中建立、管理並退役模型情境協定伺服器，讓 AI 用戶端能安全地存取您的學習者訓練內容。
jcr-language: en_us
title: 設定模型上下文協定伺服器
exl-id: 3130c36d-e63e-4cd6-b0ed-561371b9b261
source-git-commit: 7e1fc94ef04248d9fe863ceedd7c9b2b4d9e5e97
workflow-type: tm+mt
source-wordcount: '740'
ht-degree: 0%
---

# 設定模型上下文協定伺服器

## 概觀

每台 MCP 伺服器都會註冊一個 OAuth 2.0 用戶端應用程式，授權 AI 用戶端代表您的學習者行事。 作為管理員，你建立伺服器並複製其憑證，然後交給 AI 客戶端管理員，由他完成連線。 您可以隨時回訪伺服器，編輯它、精細工具描述、複製其憑證或刪除它。

>[!NOTE]
>
>伺服器僅對具有學習者角色的使用者提供讀取權限。

## 建立 MCP 伺服器

1. 以管理員身分登入 Adobe Learning Manager。
2. 在 MCP **伺服器**&#x200B;學習> **AI**&#x200B;課程。
3. 選擇「 **新增 MCP 伺服器**」。
4. 輸入伺服器詳細資訊，包括描述。

   * **伺服器名稱：** 輸入最多 50 個字元的名稱。
   * **說明：** 輸入最多 150 個字元的簡短描述。
   * **URL：** 輸入您的公司或應用程式 URL。
   * **重新導向網域：** 輸入每個將連接的 AI 用戶端的 HTTPS 網域，每行輸入一個網域。 例如，輸入 https://chatgpt.com 或 https://claude.ai。 只輸入網域，不輸入完整的回調 URL，且不包含路徑或查詢參數。 此欄位為必填欄位。

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image1.png)

5. 選擇「 **下一步**」。
6. 在「可用工具&#x200B;**」**&#x200B;頁面，檢視伺服器所提供的學習工具。為 MCP 工具提供詳細、具情境性且具目的性的描述。為每個工具提供詳細且具情境性的描述。 精確的描述有助於 MCP 相容的用戶端選擇並呼叫適當的工具。 請說明工具的用途、支援的任務、預期輸入及典型使用情境。

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image2.png)

   為每個工具選擇「 **檢視** 」，以查看判斷工具何時被選取及工具反應的指示。

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image3.png)

7. 在左側導覽窗格中選擇 **用戶端認證** 。
8. 複製 **MCP 端點 URL**、 **用戶端 ID** 及 **祕密金鑰**。 在每個值旁選擇 **「複製** 」。

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image4.png)

9. 選擇 **「關閉**」。

>[!NOTE]
>
>伺服器僅對具有學習者角色的使用者提供讀取權限。

將端點 URL、用戶端 ID 和秘密金鑰提供給你的 AI 用戶端管理員。

## 編輯工具描述

工具說明會告訴 AI 客戶端何時選擇該工具，以及工具會如何回應。 您也可以新增範例提示。 撰寫良好的工具說明有助於相容 MCP 的用戶端更準確地發現並調用適當的工具。 包含工具的用途、支援的任務、預期輸入及典型使用情境。

1. 在「可用工具&#x200B;**」**&#x200B;頁面上，選擇&#x200B;**工具的「動作**」選單。
2. 選擇 **MCP 工具配置** \> **編輯**。

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image5.png)

3. 在 **「編輯工具** 」對話框中，更新 **「說明/說明**」。

   ![](/help/migrated/administrators/feature-summary/assets/2_Administrator--Configure-MCP-image6.png)

4. 在「範例提示」**下**，編輯提示。若要新增提示，請選擇 **「新增另一個範例**」。
5. 選擇「 **儲存**」。

若要將工具恢復原始文字，請選取 **該工具的「動作** 」選單，然後選擇 **MCP 工具設定** > **「重設**」。

## 編輯 MCP 伺服器

1. 在學習&#x200B;**>** MCP 伺服器&#x200B;**中選擇** AI。
2. 選擇伺服器名稱。
3. 選擇 **「編輯**」。
4. 更新應用程式詳細資料&#x200B;**頁面上的**&#x200B;欄位，然後儲存您的變更。

## 刪除 MCP 伺服器

1. 在學習&#x200B;**>** MCP 伺服器&#x200B;**中選擇** AI。
2. 在伺服器列中，選擇 **「動作** 」選單。
3. 選擇 **「刪除**」。
4. 在確認對話框中，選擇 **「刪除**」。

>[!WARNING]
>
>刪除伺服器會移除其所有連接 AI 應用工具的存取權。 目前的會話可能會立即停止運作，且你無法還原刪除。

## 疑難排解

**刀具變更不會立刻顯示。**
對工具描述的編輯需要一些時間才能生效。 等一下再試一次。

**在伺服器被刪除後，一個 AI 客戶端停止運作。**
建立一台新伺服器，並將新的憑證提供給你的 AI 客戶端管理員。

**AI 客戶端使用了錯誤的工具。**
檢視您更改的任何工具描述。 選擇 **「重設」** 以還原原始文字。

**在安裝過程中選擇「下一步」會回傳「不要提供任何路徑或查詢參數」。**
在應用程式詳細資料頁面勾選&#x200B;**「重新導向網域」。**&#x200B;將任何完整的回調 URL 替換為其 HTTPS 網域。 例如，將 https://claude.ai/api/mcp/auth_callback 替換為 https://claude.ai。 移除所有查詢參數，然後繼續安裝。

## 最佳實務

* 除非有特定理由要更改，否則請保留原始工具說明。
* 編輯工具時，請寫出具體且明確的工具描述和範例提示。
* 請妥善儲存秘密金鑰，並只與您的 AI 客戶端管理員分享。
* 為每個 AI 應用程式建立獨立伺服器，這樣你可以撤銷其中一個而不會影響其他應用程式。
* 在刪除伺服器之前，請確認沒有任何 AI 應用程式依賴該伺服器。
