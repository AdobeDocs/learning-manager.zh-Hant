---
description: 將 Adobe Learning Manager 擴展至 Claude、ChatGPT Enterprise 及自訂代理程式，讓學習者能找到課程、追蹤進度並獲得解答。
jcr-language: en_us
title: Adobe Learning Manager 模型情境協定伺服器
exl-id: 8d0a25a6-1301-4f68-8db7-e3b1d3ff6537
source-git-commit: 7e1fc94ef04248d9fe863ceedd7c9b2b4d9e5e97
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 0%
---

# Adobe Learning Manager 模型情境協定伺服器

## 概觀

模型上下文協議（MCP）是一項開放標準，讓 AI 客戶端能夠發現並調用外部工具。 Adobe Learning Manager MCP 伺服器將 Adobe Learning Manager 學習工具提供給任何相容 MCP 的用戶端，例如自訂企業代理程式、Claude 或 ChatGPT Enterprise。 學習者可從已使用的客戶中取得訓練與進度，而學習內容與紀錄則保留在 Adobe Learning Manager 中。

## 運作方式

* 學習者向 AI 客戶端發送自然語言請求。 用戶端選擇最相關的學習工具，並使用學習者的 OAuth 存取權杖呼叫 MCP 伺服器。 Adobe Learning Manager 以該學習者身份執行工具並回傳結果，客戶則撰寫最終回應。
* 每一通電話都承載學習者的身份。 因此，學習者只能擷取他們已被允許存取的內容與紀錄。
* AI 用戶端呼叫 MCP 伺服器，MCP 會將每個請求導向匹配的學習者工具。
* 對於學習內容的問題，客戶的模型與說明可能會改變顯示答案的措辭、格式及細節程度，與 Adobe Learning Manager 學習助理相比。

## 學習者能力

學習者在他們已經使用的 AI 客戶端中，以自然語言進行工作。 客戶會解讀每個請求，呼叫適當的 Adobe Learning Manager 學習者工具，並根據該學習者能存取的內容回傳回應。 學習者可以：

* 了解他們可參加的課程、認證與學習路徑。
* 追蹤他們的報名進度、進度與截止日期，包括即將到期的資訊。
* 在學習內容中獲得有根基的答案。
* 根據他們的目標生成個人化的學習路徑，並儲存下來。

完整清單請參閱[「學習者工具參考」。](/help/migrated/learners/feature-summary/learner-tools-reference.md)

## 客戶與合作夥伴教育

>[!IMPORTANT]
>
>自行建置企業代理程式的客戶也能連接伺服器。 例如，合作夥伴組織可以透過自己的代理人，為客戶提供學習服務。

客戶與合作夥伴教育是 MCP 伺服器的主要用途之一。 自行打造企業 AI 代理的組織，可以將這些代理程式與 Adobe Learning Manager 學習者工具連結。 他們的客戶與合作夥伴則可在他們已使用的助理中學習，無需切換到獨立的學習助理。

例如，Acme Inc. 自行打造企業級 AI 助理。 Acme Inc. 的合作夥伴拜訪助理，以了解 Acme Inc. 的產品。 助理透過 MCP 伺服器連接至 Acme Inc. Adobe Learning Manager 帳戶，並回傳與學習相關的回應。 合作夥伴從未離開 Acme Inc. 的經驗。

這種方法讓組織能夠：

* 在合作夥伴現有的 AI 體驗中提供學習。
* 使用 Adobe Learning Manager 學習工具擴充客製化企業代理程式。
* 將學習融入自身工作流程中。
* 將學習與企業級 AI 生態系統整合。

## 員工教育

已經使用 AI 客戶端（例如 Claude）的員工，也能在那裡取得學習資訊。 例如，員工可以檢查分配的學習、檢視報名、尋找主題課程或要求學習路徑，而無需切換到 Adobe Learning Manager。 如需範例請求，請參閱 [學習者](/help/migrated/learners/feature-summary/sample-prompts-for-learners.md)範例提示。

這種做法讓員工能夠：

* 繼續使用他們已經使用的工具。
* 無論他們在哪裡工作，都能觸及他們的學習。
* 使用任何相容 MCP 的 AI 客戶端作為進入 Adobe Learning Manager 的入口。
* 在不改變上下文的情況下擷取學習資訊。

## 同時支援兩種受眾的同一伺服器

客戶與合作夥伴教育與員工教育使用相同的學習工具與伺服器。 只有觀眾會改變。 選擇最適合你學習者的方式。

| **客群** | **範例** | **學習者工作地點** |
|----|----|----|
| 外部 | 客戶與合作夥伴 | 您組織自有的企業 AI 代理 |
| 內部 | 員工 | 企業級 AI 客戶端，例如 Claude 或 ChatGPT Enterprise |

## 設定角色

設定分為三個角色。

* **管理員：** 在 Adobe Learning Manager 中建立 MCP 用戶端應用程式並加以管理。 請參閱設定 [MCP 伺服器](/help/migrated/administrators/feature-summary/configure-mcp-admin.md)。
* **AI 用戶端管理員：** 將伺服器新增至組織的企業 AI 用戶端，例如 Claude 或 ChatGPT Enterprise。
* **學習者：** 在 AI 用戶端選擇 **Connect** ，驗證連線並提供其 Adobe Learning Manager 帳戶資料。

## 學習者請求的安全性

每位學習者都會驗證連線並提供其 Adobe Learning Manager 帳戶資料。 每個請求都以該學習者身份執行，因此 AI 用戶端只會回傳學習者在 Adobe Learning Manager 中可存取的資訊。 伺服器不會授予學習者額外的存取權限。

## 限制

* MCP 伺服器僅供 Adobe Learning Manager Ultimate 層級帳戶使用。
* 工具的可用性取決於你的 AI 客戶端支援什麼。
* 伺服器會將每個請求視為新的。 多回合對話只有在你的 AI 客戶端保留對話上下文時才有效。
