---
description: 尋找學習者可在 Claude 或 ChatGPT Enterprise 中詢問的範例提示，以搜尋課程、檢查報名情況並建立學習路徑
jcr-language: en_us
title: Adobe Learning Manager 學習者範例提示
exl-id: e5d64ac4-03e9-49bc-95d0-bb074d55987f
source-git-commit: 89aa1b5ab02eed8a61507ab162fcbbd384e6c5fc
workflow-type: tm+mt
source-wordcount: '181'
ht-degree: 0%
---

# Adobe Learning Manager 學習者範例提示

在 Claude 或 ChatGPT Enterprise 中使用這些提示來搜尋課程、查詢報名情況並建立學習路徑。

先連接您的 AI 客戶端。 了解更多關於將您的 [AI 客戶端與 Adobe Learning Manager](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md) 連接的方法。 每個提示都會對應到學習者工具參考[&#128279;](/help/migrated/learners/feature-summary/learner-tools-reference.md)中的某個工具。

>[!TIP]
>
>請列出你需要的資訊，例如主題、課程狀態或截止日期。 具體需求幫助 AI 客戶端選擇合適的工具。

## 招生人數

| **提示** | **工具** |
|------------------------------------------|------------------------------|
| 我修了哪些課程？ | list_my_learning_enrollments |
| 我的哪些課程快到期了？ | list_my_learning_enrollments |

## 搜尋

| **提示** | **工具** |
|-----------------------------------------|-----------------------|
| 有哪些領導力課程可供選擇？ | search_learning_items |
| 請顯示我可接受的安全訓練。 | search_learning_items |

## 知識

| **提示** | **工具** |
|----|----|
| 在 FedRAMP 中，供應鏈風險管理是什麼意思？ | answer_learning_content_question |
| 請說明我合規課程中的需求。 | answer_learning_content_question |

## 學習路徑

| **提示** | **工具** |
|----|----|
| 幫我找一組課程，讓我能提升專案管理技能。 | personalized_learning_path |
| 保存這條學習路徑。 | personalized_learning_path |
