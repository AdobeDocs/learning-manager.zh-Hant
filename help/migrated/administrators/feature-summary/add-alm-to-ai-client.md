---
description: 請將 Adobe Learning Manager MCP 伺服器註冊為企業 AI 用戶端的連接器，讓組織中的學習者能夠連線並查詢學習內容。
jcr-language: en_us
title: 將 Adobe Learning Manager 新增至您的企業 AI 客戶端
exl-id: d893efb7-dc0d-4a3a-88d6-b315340e5daa
source-git-commit: 89aa1b5ab02eed8a61507ab162fcbbd384e6c5fc
workflow-type: tm+mt
source-wordcount: '215'
ht-degree: 0%
---

# 將 Adobe Learning Manager 新增至您的企業 AI 客戶端

## 概觀

你需要在 AI 客戶端擁有管理員權限。 開始前，請向 Adobe Learning Manager 管理員取得 MCP 端點 URL、用戶端 ID 及祕密金鑰。 了解更多關於 [設定模型上下文協定伺服器](/help/migrated/administrators/feature-summary/configure-mcp-admin.md)的資訊。

## 新增連接器

1. 以管理員身分登入您的企業 AI 用戶端。
2. 開啟連接器的管理員設定。
3. 新增一個使用模型上下文協定的自訂連接器。
4. 輸入 Adobe Learning Manager MCP 端點網址。
5. 輸入您的 Adobe Learning Manager 管理員提供的客戶 ID 與祕密金鑰。
6. 儲存連接器。
7. 讓您的學習者可以使用該連接器。

>[!NOTE]
>
>AI 客戶端介面經常變動。 如果這些步驟與您的客戶端不符，請參考您 AI 客戶端供應商的文件，了解如何新增遠端連接器。

## 疑難排解

**學習者看不到這個連結點。**
確認該連接器已為學習者的工作區或群組啟用。

**當學習者選擇「連線」時，授權會失敗。**
確認用戶端 ID 與秘密金鑰與 Adobe Learning Manager 伺服器用戶端憑證&#x200B;**頁面上的**&#x200B;數值相符。
