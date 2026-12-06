---
description: 查詢學習者使用 Adobe Learning Manager 模型情境協定伺服器可以做些什麼，以及哪些工具支援各項功能。
jcr-language: en_us
title: 模型上下文協定伺服器的學習工具
exl-id: 4509b984-d0ba-4b7e-a0bb-803aa235fd1e
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '469'
ht-degree: 0%
---

# 模型上下文協定伺服器的學習工具

## 概觀

所有功能在學習者連線後，都會以已登入的學習者身份執行。 請求只會回傳該學習者在 Adobe Learning Manager 中能存取的內容。 欲了解更多資訊，請參閱 [「Connect your AI Client](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md) 」。

## 學習者能力

| **能力** | **學習者能做什麼** | **範例請求** |
|----|----|----|
| 搜尋學習內容 | 尋找課程、認證與學習路徑 | 有哪些領導力課程可供選擇？ |
| 查看報名資料 | 檢查報名人數及應有的學習情況 | 我的哪些課程快到期了？ |
| 提出學習問題 | 從學習內容中獲得答案 | 在 FedRAMP 中，供應鏈風險管理是什麼意思？ |
| 生成學習路徑 | 建立個人化學習路徑 | 幫我找課程，提升專案管理技能。 |
| 儲存學習路徑 | 儲存已產生的學習路徑 | 保存這條學習路徑。 |

## 支援的 MCP 工具

Adobe Learning Manager MCP 伺服器提供以下學習工具。

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 84%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>工具名稱</strong></p></th>
<th style="text-align: center;"><p><strong>說明</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>search_learning_items</p></td>
<td><p>在目錄中搜尋課程、學習路徑、證照、工作輔助工具、徽章、技能、目錄及標籤。 依學習者狀態、技能、標籤、目錄、授課格式、價格及語言篩選。 主題問題請使用answer_learning_content_question。 範例：「初學者 Python 課程」。</p></td>
</tr>
<tr>
<td><p>list_my_learning_enrollments</p></td>
<td><p>列出學習者已註冊、進行中及已完成的課程、學習路徑、證照及工作輔助資料，並附上州別、進度及截止日期。 依學習物件類型或完成狀態篩選。 結果會先顯示最近的登記人數。 舉例：「什麼快到期？」</p></td>
</tr>
<tr>
<td><p>get_learning_object</p></td>
<td><p>透過 ID 取得課程、學習路徑、認證或工作輔助的完整細節，並可選擇包含實例、技能及子學習物件。 從search_learning_items或list_my_learning_enrollments取得身份證。</p></td>
</tr>
<tr>
<td><p>get_my_learning_profile</p></td>
<td><p>取得學習者的個人資料，包括帳戶與經理的詳細資料。 報名與進度請使用list_my_learning_enrollments。</p></td>
</tr>
<tr>
<td><p>answer_learning_content_question</p></td>
<td><p>回答關於學習內容的問題，並以學習材料為基礎，並引用原始學習物件。 總結一個學習對象，或將兩個並列比較內容、深度、先決條件與受眾。 要尋找或列出內容，請使用 search_learning_items 或 list_my_learning_enrollments。 範例：「請解釋我在網路課程中涵蓋的 TCP 與 UDP 的區別。」</p>
<p>AI 客戶端會根據工具的回應組合出顯示的答案。 它的語言模型、你的偏好、專案說明以及問題的措辭，都會影響答案的措辭、格式與細節程度。 因此，Claude 或 ChatGPT 中的答案在呈現方式上，可能與 Adobe Learning Manager 學習助理中對同一問題的回答有所不同。 這是預期中的行為;Adobe Learning Manager 並不控制 AI 客戶端的最終簡報。</p></td>
</tr>
<tr>
<td><p>personalized_learning_path</p></td>
<td><p>推薦符合學習者目標、主題與需求的課程。 儲存已核准的路徑至學習者帳戶。 列出已儲存的路徑，或依 ID 取得該路徑的詳細資訊與路徑。</p></td>
</tr>
</tbody>
</table>

>[!IMPORTANT]
>
>工具名稱僅供參考，且會依客戶實作而有所不同。
