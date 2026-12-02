---
description: ALM 中的 API 變更
jcr-language: en_us
title: Adobe Learning Manager 2026 年 8 月版本中的 API 變更
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: f00d2be7e631c4c16cde39f504897731a12acd37
workflow-type: tm+mt
source-wordcount: '4879'
ht-degree: 0%
---

# Adobe Learning Manager 2026 年 8 月版本中的 API 變更

## Adobe Learning Manager 中的使用者群組管理 API

此版本新增三個以管理員範疇為範疇的公開 API 端點，用於程式化管理自訂使用者群組。 您可以在不使用管理應用程式的情況下建立、重新命名及刪除自訂使用者群組，讓您能將群組管理自動化納入身份識別或配置工作流程的一部分。

這些端點僅適用於自訂使用者群組。 系統管理群組，例如「所有使用者」群組與自動產生的使用者群組，API 回應中的 readOnly： 為真，且無法透過這些端點修改或刪除。

關於 API 驗證要求，請參閱 [Adobe Learning Manager API 驗證。](https://experienceleague.adobe.com/zh-hant/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20)

### 使用者群組 API 端點

這三個端點都需要具備寫入權限（ROLE_ADMIN）的管理員存取權杖。

| **方法** | **路徑** | **運作** | **成功代碼** |
|---|---|---|---|
| POST（後文） | /primeapi/v2/userGroups | 建立自訂使用者群組 | 創建 201 |
| 賣權 | /primeapi/v2/userGroups/{id} | 更新群組名稱或描述 | 200 OK |
| 刪除 | /primeapi/v2/userGroups/{id} | 刪除自訂使用者群組 | 204 無內容 |

### **常見的請求標頭**

這三個端點都需要以下標頭。

```
Authorization: Bearer \<access-token\>
X-acap-user: \<user-id\>
X-acap-account: \<account-id\>
X-acap-caller-role: ROLE_ADMIN
Content-Type: application/vnd.api+json
Accept: application/vnd.api+json
```

### **建立使用者群組**

```
POST /primeapi/v2/userGroups
```

建立一個新的自訂使用者群組，並包含初始成員清單。 該群組立即可在管理員應用程式中使用。

#### **請求機構**

```
{
  "name": "Marketing Team",
  "description": "Custom user group for marketing onboarding",
  "data": [
    { "type": "user", "id": "11282373" },
    { "type": "user", "id": "11282374" }
  ]
}
```

#### **請求參數**

| **參數** | **必需** | **類型** | **描述** |
|---------------|--------------|----------|-------------------------------------------------------------------------------------|
| 名稱 | 是的 | string | 群組的顯示名稱。 不得為空白或僅留白。 |
| 描述 | 不 | string | 群組目的的可選說明。 |
| 資料 | 是的 | 陣列 | 初始成員名單。 最少1件，最多100件。 |
| data.type[] | 是的 | string | 一定是「使用者」。 不接受其他資源類型。 |
| data.id[] | 是的 | string | 數值使用者 ID 字串。 使用者必須屬於該帳戶並擁有 ACTIVE 狀態。 |

>[!NOTE]
>
>資料陣列僅在建立時用於設定初始成員清單。 若要在建立後新增或移除成員，請使用現有的使用者群組成員資格端點。

#### **回應 201 已建立**

```
{
  "links": {
    "self": "https://<host>/primeapi/v2/userGroups"
  },
  "data": {
    "id": "2769204",
    "type": "userGroup",
    "attributes": {
      "dateCreated": "2026-06-04T14:19:53.000Z",
      "description": "Custom user group for marketing onboarding",
      "name": "Marketing Team",
      "readOnly": false,
      "userCount": 2
    }
  }
}
```

#### **驗證規則 POST**

| **#** | **驗證** | **錯誤代碼** | **觸發點** |
|-------|-------------------------------------------------------|----------------------------------------------------------|------------------------------------------------|
| 1 | 名稱存在且非空白 | USERGROUP_CREATE_NAME_REQUIRED | 名稱省略或僅留白 |
| 2 | 資料至少包含 1 位使用者 | USERGROUP_CREATE_USERS_REQUIRED | 資料缺失或空陣列 |
| 3 | 資料包含 100 名或以下使用者 | USERGROUP_USERS_MAX_LIMIT_EXCEEDED | 超過 100 個資料條目[] |
| 4 | 所有使用者 ID 皆為數字字串 | INVALID_USER_IDS | data.id 中[]發現的非數字字串 |
| 5 | 所有使用者都存在於帳戶中，且狀態為 ACTIVE（活躍） | INVALID_USER_IDS / USERGROUP_CREATE_USERS_NOT_IN_ACCOUNT | 找不到使用者或未啟用 |
| 6 | 帳戶尚未達到自訂群組限制 | 400 | 自訂群組的帳戶層級限制已超過。 |

### **更新使用者群組**

```
PUT /primeapi/v2/userGroups/{id}
```

更新現有自訂使用者群組的名稱和/或描述。 此端點無法新增或移除群組成員。

任一欄位都可以省略;省略欄位則保持其當前值不變。 將描述設定為 null 即可清除。 傳入空白字串作為名稱會被拒絕。

#### **請求機構**

```json
{
  "name": "Updated Group Name",
  "description": "Updated description text"
}
```

#### **請求參數**

| **參數** | **必需** | **類型** | **描述** |
|---------------|--------------|----------|---------------------------------------------------------------------------|
| 名稱 | 是的 | string | 新的顯示名稱。 若有提供，不得為空白。 省略保留不變。 |
| 描述 | 不 | string | 新描述。 傳入 null 以清除。 省略保留不變。 |

#### **回應 200 OK**

```
{
  "data": {
    "type": "userGroup",
    "id": "2767870",
    "attributes": {
      "name": "Updated Group Name",
      "description": "Updated description text",
      "readOnly": false,
      "state": "Active",
      "userCount": 3
    }
  }
}
```

#### **驗證規則 PUT**

| **#** | **驗證** | **錯誤代碼** | **觸發點** |
|-------|-------------------------------------|----------------------------------------|----------------------------------------------------------|
| 1 | 資料為空或缺失 | USERGROUP_UPDATE_USERS_NOT_ALLOWED | 呼叫者傳遞非空資料並嘗試變更成員資格 |
| 2 | 若提供名稱，則不會為空白 | USERGROUP_UPDATE_NAME_BLANK | 名稱以僅含空白字串的方式傳送 |
| 3 | 此帳戶中有群組存在 | INVALID_USER_GROUP_ID | 未知 {id} 路徑參數 |
| 4 | 群組尚未被刪除 | DELETED_USERGROUP | 群組先前已被刪除 |
| 5 | 群組唯讀為假 | READ_ONLY_USERGROUP | 系統管理群組 |
| 6 | 群組是自訂（非系統）類型 | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | 系統內部群組類型 |

### **刪除使用者群組**

```
DELETE /primeapi/v2/userGroups/{id}
```

將指定的自訂使用者群組標記為已刪除。 群組記錄並不會被永久移除——其狀態會被設定為 DELETED，這會讓它在管理應用程式中不可見，也無法在新的設定中使用。 群組 ID 無法重複使用。

#### **請求範例**

```
DELETE /primeapi/v2/userGroups/2767870
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_ADMIN
```

#### **回應 204 無內容**

回應主體為空。

>[!NOTE]
>
>DELETE 並非冪等。 向同一群組 ID 發送第二個 DELETE 請求時，會回傳 400 錯誤，並以 DELETED_USERGROUP 代碼為錯誤，而非 204。 將收到 400 個 DELETED_USERGROUP 回覆視為該群組已被刪除的確認。 不支援批量刪除;每個群組都需要獨立的 DELETE 請求。

#### **驗證規則 DELETE**

| **#** | **驗證** | **錯誤代碼** | **觸發點** |
|-------|-------------------------------------|----------------------------------------|---------------------------------------------------|
| 1 | 此帳戶中有群組存在 | INVALID_USER_GROUP_ID | 未知 {id} 路徑參數 |
| 2 | 群組尚未被刪除 | DELETED_USERGROUP | 對已處於 DELETED 狀態的群組重複 DELETE |
| 3 | 群組唯讀為假 | READ_ONLY_USERGROUP | 系統管理群組 |
| 4 | 群組是自訂（非系統）類型 | USERGROUP_UPDATE_OPERATION_NOT_ALLOWED | 系統內部群組類型 |

## Adobe Learning Manager 中的外部學習 API

此版本新增五個針對學習者範疇的外部學習 API 端點。 這些端點讓學習者能夠以程式化方式建立、檢索及更新外部學習提交，例如從行動應用程式、整合式人力資源系統或自訂學習入口網站。

透過 API 進行的外部學習工作流程與 Learner 應用程式中的工作流程相呼應：學習者提交訓練細節與可選的校樣文件，其直屬主管會收到通知以審核提交，經核准後，該紀錄會顯示在學習者的成績單中。

所有五個端點皆為學習者範疇。 學習者只能存取自己的提交——若學習者嘗試存取另一位學習者的資料，API 會回傳錯誤。

關於 API 驗證要求，請參閱 [Adobe Learning Manager API 驗證。](https://experienceleague.adobe.com/zh-hant/docs/learning-manager/using/integration/developer-manual#authentication-using-oauth-20)

### 外部學習 API 端點

所有端點都需要學習者存取權杖（ROLE_LEARNER）。

| **方法** | **路徑** | **運作** | **成功代碼** |
|------------|---------------------------------------|----------------------------------|------------------|
| 取得 | /primeapi/v2/externalLearningSettings | Fetch 帳戶表單設定 | 200 OK |
| 取得 | /primeapi/v2/externalLearnings | 列出來電者提交的訊息 | 200 OK |
| 取得 | /primeapi/v2/externalLearnings/{id} | 擷取單一提交 | 200 OK |
| POST（後文） | /primeapi/v2/externalLearnings | 建立新的提交 | 創建 201 |
| 賣權 | /primeapi/v2/externalLearnings/{id} | 更新待提交 | 200 OK |

### 常見的請求標頭

```
Authorization: Bearer <access-token>
X-acap-user: <user-id>
X-acap-account: <account-id>
X-acap-caller-role: ROLE_LEARNER
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json (POST and PUT only)
```

### 提交狀態生命週期

| **現況** | **設定** | **意義** | **學習者可以更新嗎？** |
|------------|------------------|-----------------------------------------|-----------------------------|
| 待定 | 建立時的系統 | 等待經理審查 | 是的——透過 PUT |
| 已核准 | 經理 | 已接受;出現在學習者成績單中 | 否 - 投降投降稅權（PUT）退還409 |
| 已拒絕 | 經理 | 拒絕;附上評論評論 | 否 - 建立新的提交 |

APPROVED 和 REJECTED 是末期狀態。 被拒絕的提交無法重新開啟;學習者必須重新建立一份新的提交。

### Fetch 帳戶表單設定

```
GET /primeapi/v2/externalLearningSettings
```

回傳帳戶層級表單設定。 在呈現提交表單前呼叫此端點。 回應定義要顯示哪些欄位、哪些欄位為必填、其資料類型，以及管理員設定的任何自訂欄位。

在繼續之前請檢查頂層啟用屬性，若為 false，表示此帳戶的外部學習功能未啟用，提交端點將回傳錯誤。

#### 回應 200 OK

```
{
  "data": {
    "id": "8627",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-06-05T06:51:20.000Z",
      "coreFields": [
        { "id": "title", "type": "TEXT", "mandatory": true, "editable": false, "order": 0 },
        { "id": "description_notes", "type": "TEXT", "mandatory": false, "editable": true, "order": 1 },
        { "id": "date", "type": "TIMESTAMP", "mandatory": false, "editable": true, "order": 2 },
        { "id": "score", "type": "NUMBER", "mandatory": true, "editable": true, "order": 3 },
        { "id": "duration", "type": "TEXT", "mandatory": false, "editable": true, "order": 4 },
        { "id": "attachments", "type": "FILE_UPLOAD", "mandatory": true, "editable": true, "order": 5 }
      ],
      "customFields": [
        {
          "id": "960369b2-...",
          "type": "NUMBER",
          "mandatory": true,
          "order": 0,
          "label": { "en_US": "Employee Code" }
        },
        {
          "id": "3c6cc6d9-...",
          "type": "DROPDOWN",
          "mandatory": true,
          "order": 1,
          "label": { "en_US": "Department" },
          "options": [
            { "option_id": "opt_1", "label": { "en_US": "IT" } },
            { "option_id": "opt_2", "label": { "en_US": "HR" } },
            { "option_id": "opt_3", "label": { "en_US": "FIN" } }
          ]
        }
      ]
    }
  }
}
```

#### 核心實地參考

| **欄位識別碼** | **類型** | **預設為必填** | **註釋** |
|-------------------|-------------|-----------------------|----------------------------------------------------------------------------------------------------------|
| 標題 | 文本 | 是的 | 訓練名稱。 永遠在場。 管理員無法停用此功能。 |
| description_notes | 文本 | 不 | 自由文字描述或註解。 |
| 日期 | 時間戳記 | 不 | 日期範圍。 數值形狀：{ “start_date”： ”<ISO-Z>「」、「end_date」：<ISO-Z>&quot; }. 任一值都可能是空值。 |
| 分數 | 編號 | 是的 | 值形狀：{ “achieved_score”： <number>，「max_score」： <number> }. 兩個值都必須是數值。  max_score不能是負面的。 |
| 持續時間 | 目的 | 不 | 例如，{ “timeSpan”： 8， “period”： “HOURS” }。 |
| 附件 | FILE_UPLOAD | 是的 | 完成證明。 **不** 在欄位[] 內傳遞 — 請改用頂層的 submissionUrl 屬性。 |

自訂欄位由管理員定義，並以 customFields[] 回傳。 它們的 ID、類型、強制標記、標籤和下拉選單選項會依帳戶設定而異。

### 清單提交

```
GET /primeapi/v2/externalLearnings
```

回傳經驗證學習者自己提交的分頁清單，依 modifiedAt 降序排序（最近修改順序為先）。

#### **查詢參數**

| **參數** | **預設** | **最大值** | **描述** |
|---------------|-------------|-------------|-------------------------------------------------------------------------------------------------------|
| 頁面[偏移] | 0 | 5000 | 零基紀錄偏移。 |
| 頁數[限制] | 10 | 100 | 每頁記錄數。 超過 100 的數值會被靜默夾在 100。 |
| ls_qp_status | — | — | 依狀態篩選。 所有結果都省略。 有效值：PENDING、APPROVED、REJECTED（不區分大小寫）。 |

#### **回應 200 OK**

```
{
  "links": {
    "next": "/primeapi/v2/externalLearnings?page[offset]=10&page[limit]=10"
  },
  "data": [
    { "id": "1001", "type": "externalLearning", "attributes": { "status": "PENDING", ... } },
    { "id": "1002", "type": "externalLearning", "attributes": { "status": "APPROVED", ... } }
  ]
}
```

### 取提交

```
GET /primeapi/v2/externalLearnings/{id}
```

回傳屬於已驗證學習者的單一提交的完整紀錄。

#### **回應 200 OK

```
{
  "data": {
    "id": "1001",
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://<cdn-url>/cert.pdf",
      "title": "Java Fundamentals Certification",
      "status": "PENDING",
      "creationSource": "LEARNER",
      "createdAt": "2026-04-14T08:30:00.000Z",
      "modifiedAt": "2026-04-16T11:45:00.000Z",
      "fields": [ "...resolved against live settings..." ]
    },
    "relationships": {
      "reviewerUser": { "data": null }
    }
  }
}
```

### 建立提交

```
POST /primeapi/v2/externalLearnings
```

建立一個處於待處理狀態的新外部學習提交。 帳戶設定中定義的所有必填欄位必須包含。 成功完成 POST 後，學習者的主管會收到平台內通知，以進行審核提交。

### **檔案上傳**

附件欄位與其他欄位分開處理。 不要把它放進欄位[]裡。 取而代之的是：

&#x200B;1. 從 ALM 檔案上傳端點取得預先簽署的 S3 上傳 URL。

&#x200B;2. 將檔案上傳到該網址。

&#x200B;3. 將產生的 URL 作為 POST 請求中的頂層 submissionUrl 屬性傳入。

#### **請求機構**

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<pre-signed-upload-url>",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals Certification" },
        { "id": "description_notes", "type": "TEXT", "value": "Completed via online course platform." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": "2026-05-01T00:00:00.000Z", "end_date": "2026-05-15T00:00:00.000Z" } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 88, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "40 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1225" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_3" }
      ]
    }
  }
}
```

#### 欄位值形狀

| **欄位類型** | **數值形狀** | **範例** |
|----------------|---------------------------------------------------------|----------------------------------------------------------------|
| 文本 | String | 「Java 基礎」 |
| 編號 | 具有achieved_score與max_score的物件 | { “achieved_score”： 88， “max_score”： 100 } |
| 時間戳記 | 具有 start_date 與 end_date（ISO 8601，或 null）的物件 | { “start_date”： “2026-05-01T00:00:00.000Z”， “end_date”： null } |
| 下拉選單 | option_id帳戶設定中的字串 | 「opt_3」 |
| FILE_UPLOAD | 不允許欄位內[] 出現 — 請使用 submissionUrl | — |

#### 驗證規則 POST

| **#** | **驗證** | **觸發點** |
|-------|-----------------------------------------------------------------|----------------------------------------------------------|
| 1 | 帳戶已啟用外部學習功能 | 功能標記已停用 |
| 2 | 所有必填欄位均包含於欄位中[] | 省略必填欄位 |
| 3 | 每個欄位 ID、類型與值形狀都符合帳戶設定 | 類型錯誤或數值物件格式錯誤 |
| 4 | 欄位內不存在FILE_UPLOAD類型[] | 附件置於欄位[] 內，而非 submissionUrl |
| 5 | submissionUrl 是一個有效的 S3 預簽 URL | 建立時拒絕的 CDN URL 與非 S3 URL |
| 6 | 當 attachments.mandatory 為 true 時，submissionUrl 存在 | 附件是必填的，但缺少 submissionUrl |

### 更新提交

```
PUT /primeapi/v2/externalLearnings/{id}
```

更新現有的待處理提交。 只有待處理的提交才能更新。 嘗試輸入已批准或拒絕的提交會回傳 409 錯誤。

**此端點使用完全替換語意。** 在每個 PUT 請求中提供完整的欄位[] 陣列，而非僅僅變更的欄位。 陣列中省略的欄位會被清除。

#### 學習者可更新的欄位

| **欄位 / 屬性** | **學習者可以更新** | **註釋** |
|-----------------------|------------------------|----------------------------------------------------------------------------|
| 欄位[] | 是的 | 完全替換 — 包含所有欄位，而非僅變更欄位 |
| submissionUrl | 是的 | PUT上接受CDN URL;S3預簽網址僅在POST上是必需的 |
| reviewerUserId | 不 | 由管理者動作設定;唯讀給學習者 |
| 評論於 | 不 | 由管理者動作設定;唯讀給學習者 |
| 評論者評論 | 不 | 由管理者動作設定;唯讀給學習者 |
| 現況 | 不 | 由經理控制：待審核→核准或拒絕 |
| 創作來源 | 不 | API 建立的提交始終為 LEARNER |
| createdAt | 不 | 於建立時設定;不可變 |

#### 請求機構

```
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "<cdn-url>/cert-v2.pdf",
      "fields": [
        { "id": "title", "type": "TEXT", "value": "Java Fundamentals — Updated" },
        { "id": "description_notes", "type": "TEXT", "value": "Updated notes." },
        { "id": "date", "type": "TIMESTAMP", "value": { "start_date": null, "end_date": null } },
        { "id": "score", "type": "NUMBER", "value": { "achieved_score": 92, "max_score": 100 } },
        { "id": "duration", "type": "TEXT", "value": "42 hours" },
        { "id": "960369b2-...", "type": "NUMBER", "value": "1227" },
        { "id": "3c6cc6d9-...", "type": "DROPDOWN", "value": "opt_2" }
      ]
    }
  }
}
```

## LT 中學習者相關認證 ID 與根認證 ID 的 API

當定期認證續期時，Adobe Learning Manager 會建立新版本的認證，並自動將正在進行的學習者報名。 如果您的整合直接查詢認證資料，而非依賴 Adobe Learning Manager 學習者體驗，您可以利用此 API 精確判斷某個重複認證版本在任何時間點對特定學習者有關聯。

### API 的目的

定期認證每次續期都會產生新的認證 ID。 在原生的 Adobe Learning Manager 學習者體驗中，只會顯示與每位學習者相關的版本。 舊版本在學習者切換到新版本後會自動隱藏。

如果您的整合會獨立擷取認證資料，例如在外部入口網站上顯示認證資訊，則可能不會自動套用此篩選。 若無此認證，學習者可能會看到所有歷史版本的重複認證，包括已不再相關版本，卻無法判斷該依據哪一個作為。

這個 API 就填補了這個缺口。 給定根認證 ID，它會回傳適用於特定學習者的特定認證版本，並考慮其註冊歷史及任何重複認證。

### 了解認證重複性

當認證設定為重複時，每次續期都會建立一個具有獨特 ID 的新認證版本。 所有版本都追溯到單一 **根憑證 ID，即** 原始憑證創建時的 ID。

例如，每月重複的認證可能會隨時間產生一連串版本，當達到重複間隔時，每個新版本會自動產生。 當重複發生時，積極註冊的學習者將自動註冊至新版本。

由於每個版本都有不同的 ID，學習者的相關版本會依其個別報名時間軸而定：

- 在重複出現前註冊並在下一次重複發生前完成認證的學習者，將隨著時間經歷多個版本。

- 在重複循環中途註冊的學習者，將直接註冊至其註冊時所使用的最新版本。

### 確定相關的認證版本

使用認證版本 API 來識別某個重複認證的版本與特定學習者相關。

請將 **根憑證 ID** 作為輸入。 API 會評估學習者的註冊歷史，並根據下列規則回傳適當的版本：

| **學習者狀態** | **API 回傳的內容** |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| 學習者尚未報名認證 | 最新可取得的認證版本 |
| 學習者目前已註冊 | 學習者目前所註冊的特定版本，並考慮自其原始註冊以來發生的任何重複事件 |

這表示兩位學習者在同一時間查詢相同的根認證 ID，可能會根據每位學習者的個別註冊歷史，獲得不同的結果。

>[!NOTE]
>
>在重複過程中，在建立新版本及遷移註冊期間，可能會有一段短暫的視窗，API 可能會回傳即將被取代的版本，而非新建立的版本。

**範例**

考慮一項每月重複的認證，由於連續重複，已建立四個版本：

- 在第一個版本註冊並依次重複進行的學習者，將被返回其目前活躍的版本，該版本反映其完成與重複的歷史，不一定是現存的最新版本。

- 尚未註冊的學習者將被退回最近建立的版本，因為新註冊者應加入該版本。

這讓整合能隨時引導學習者前往與其相關的認證版本，而非顯示所有歷史版本或猜測適用哪一個版本。

### API 參考

**取得相關的根認證認證**

```
GET /primeapi/v2/learningObjects/{loId}/applicableCertification
```

解析適用於目前學習者的認證版本，前提是根據根憑證的 ID。 對於已註冊的學習者，此會回傳他們目前所註冊的版本。 對於尚未註冊的學習者，此會回傳最新的有效版本。

| **物業** | **價值** |
|----------------------------------------------------------|--------------------------|
| **適用範圍** | 學習者讀取權限 |
| **速率限制（標準學習者通話）** | 每分鐘 70 次請求 |
| **速率限制（提升或管理員層級 API 憑證）** | 每小時 500 筆請求 |
| **回應格式** | application/vnd.api+json |

>[!NOTE]
>
>此 API 會一次傳回單一學習者的版本資訊。 它不會回傳所有版本認證的清單。

**路徑參數**

| **參數** | **必需** | **類型** | **描述** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| loId（低音） | 是的 | string | 學習物件的 ID，特別是正在請求適用版本的根憑證。 此需符合標準存取權限。 |

**查詢參數**

| **參數** | **必需** | **類型** | **描述** |
|---------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 包括 | 不 | string | 與已解決認證一同包含的相關模型（如 subLOs 或註冊）的逗號分隔清單。 採用與其他 Adobe Learning Manager 學習物件端點相同的 include 語法。 |

**範例請求**

```
GET /primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs
Accept: application/vnd.api+json
Authorization: oauth <access-token>
```

```
curl -X GET --header 'Accept: application/vnd.api+json' \
--header 'Authorization: oauth <access-token>' \
'https://<host>/primeapi/v2/learningObjects/certification%3A167658/applicableCertification?include=subLOs'
```

**注意**：loId 值必須以 URL 編碼。 認證 ID 中的冒號（例如 certification：167658）會被編碼為 %3A。

**範例回應 200 OK**

回應使用與標準學習物件回應相同的結構，回傳已解析的認證。

>[!IMPORTANT]
>
>回應中的 ID 欄位是 **已解決** 認證的 ID，也就是適用於該學習者的具體版本。 它通常會和你傳入的 root 認證 ID 不一樣，因為這個 API 的整個目的就是把 root ID 轉換成正確的當前版本。

```
{
  "data": {
    "id": "string",
    "type": "string",
    "attributes": {
      "authorNames": [
        "string"
      ],
      "bannerUrl": "string",
      "catalogs": [
        ...
      ]
    }
  }
}
```

**回應代碼**

| **現況** | **意義** |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200 | 相關認證已成功解決，並以回覆方式退回。 |
| 400 | 所提供的 loId 要麼不是認證，要麼不是根認證。 將原始認證的 ID（而非重複版本）傳給 loId。 |
| 401 / 403 | 請求缺少有效的學習者憑證，或憑證未具備所需的存取權限。 |
| 404 | 無法解決此根認證的有效認證問題。 例如，因為鏈中每個版本都已被淘汰或刪除，或是該認證完全沒有記錄的根憑證參考。 如果某個版本成功解析，但呼叫的學習者沒有該版本的目錄存取權，也可能會發生 404。 |
| 500 | 在解析憑證時發生了意外的伺服器錯誤。 重試該請求;如果錯誤持續，請聯絡客服。 |

**錯誤回應範例**

```
{
  "meta": {
    "error": "string",
    "detail": "string"
  }
}
```

>[!NOTE]
>
>此 API 會解析每個呼叫中一位學習者的版本。 它不會回傳根憑證所有版本的清單。

**重要點**

* **非重複認證：**&#x200B;如果你通過的 loID 認證沒有設定為重複，API 會直接回傳該認證。
* **跳過中間版本：**&#x200B;如果學習者的有效註冊直接從較早版本移到較新的版本，且中間沒有有效註冊，API 仍會正確解析為學習者目前的實際版本。 即使有學習者未積極參與的中間版本，並不會影響答案。
* **已刪除與已停用認證：** 已刪除的認證版本將完全排除在解析之外。 已退役的認證仍可能依其狀態被考慮;若您依賴某個特定版本仍可解決，請確認其現狀，而非僅憑退休就將該認證排除在考慮之外。
* **解決方案是確定性的：** 如果學習者的註冊資料處於不一致狀態（例如，有多個註冊被標記為「最新」），API 會解析到最近建立的版本，而不是回傳不可預測的結果或錯誤。

>[!NOTE]
>
>目前尚無管理員權限的 API 對應版本，目前正評估未來版本的推出。

### 在你的整合中使用這個 API

常見的使用情境是外部頁面或入口網站，列出學習者可取得的認證。 而不是直接連結到特定的認證 ID，因為該 ID 在重複驗證後可能會過時。 使用根憑證 ID 連結，並在學習者選擇正確版本時解析正確版本。

* 在 **整合中使用根憑證 ID（** 憑證最初建立時的 ID）儲存或參考憑證，避免重複驗證。
* 當學習者選擇要檢視或執行某項認證時，請呼叫 GET /primeapi/v2/learningObjects/{loId}/applicableCertification，並將根認證 ID 傳入 loId。
* 使用回應中回傳的認證版本，引導學習者前往正確的目的地，無論是報名操作或目前進度檢視。
* 這確保學習者即使認證會隨時間重複並產生新版本，也能選擇與其實際報名及進度相符的認證版本。

## 報告：學習者成績單中的根訓練 ID

**「根訓練 ID**」欄位預設在所有帳戶的學習者成績單中可用。

| **列類型** | **根訓練 ID 值** |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------|
| 已設定為重複執行的認證 | 此版本可追溯至的根憑證 ID |
| 認證未設定為重複執行 | 與該列訓練 ID 相同的值 |
| 嵌入於認證中的課程 | 父認證的根憑證 ID，而非課程自身的 ID |
| 不屬於任何認證的課程或學習路徑 | 與該列的訓練 ID 或嵌入課程 ID 相同的值 |

>[!NOTE]
>
>對於擁有大量認證的大型帳戶，學員成績單中的根訓練 ID 值會以批次方式解析。 這不會改變資料的準確性，但非常龐大的逐字稿產生時間可能會更長。

此欄位讓您能將學習者在每個重複認證版本中的完整歷史分組並報告，而非將每次重複視為無關且獨立的紀錄。 每次重複仍會以獨立一列的形式出現在學習者成績單中。 根訓練 ID 欄位僅用來識別哪些列屬於同一底層認證。

>[!NOTE]
>
>當您需要追蹤學習者在重複認證中的完整參與歷史時，請使用根訓練 ID 欄位。

## 增量使用者報告（工作 API） {#incremental-user-report}

### 概觀

Adobe Learning Manager 的增量使用者報告是一項新的工作 API 功能，允許管理員與整合開發者匯出在指定日期時間期間內資料變更的使用者。 您可以不必每次都拉取完整使用者清單，而是可以請求一個只涵蓋新用戶或已修改使用者的目標切片。

本文件涵蓋：

- 為何存在增量報告以及何時使用它
- 此功能的運作方式——包括變更追蹤模型
- 新增用於增量使用者報告（payload、參數、分頁）的 Job API。
- 如何處理大型帳戶（5,00,000+ 用戶）
- 追蹤欄位與非追蹤欄位
- 限制與非目標

### 為什麼要使用增量報告

本節說明此功能的動機，並協助您判斷增量匯出還是完整匯出最適合您的整合。

### 完整使用者匯出的問題

目前的完整使用者匯出（generateUsers 工作類型）會在每次執行時回傳帳戶中的每一位使用者。 對大型企業帳戶而言，這造成兩個重大問題：

| 客戶 | 使用者卷 |
|----------|-------------|
| 客戶 A | 210萬用戶 |
| 客戶B | 700萬用戶 |
| 客戶C | 100萬+用戶 |
| 客戶D | 770萬用戶（遷移） |

* 在這些規模下，匯出管線在擷取、處理及儲存資料時，CPU 使用率約為 90%。
* 下游儀表板（PowerBI、Salesforce、自訂整合）會在每次執行時重新匯入未變更的使用者紀錄，浪費頻寬與處理時間。
* 沒有辦法問「自從我上次匯出後，哪些使用者有變動？」 使用目前的 API。

### 何時使用增量報告

當您需要讓外部系統與 Adobe Learning Manager 使用者資料保持同步時，請使用增量匯出。 典型使用情境：

* 讓企業儀表板（PowerBI、Tableau、SFDC）隨時掌握使用者設定檔變更的最新狀況。
* 將角色、狀態或元資料變更餵入下游身份管理系統。
* 執行每晚或每小時的 delta-sync 管線，而不是完全重新載入。
* 降低擁有數百萬用戶帳戶的 API 負載與資料傳輸成本。

當你需要權威基準時使用完整匯出（generateUsers），例如首次設定時或長時間間隔同步後。

| 匯出模式 | 使用時... |
|-------------|-----------|
| 完整匯出（產生使用者） | 初始啟動;用戶數少於 5 萬的帳戶;錯過同步視窗後的恢復。 |
| 增量匯出（產生 UserIncrementalReport） | 定期的 delta-sync;大型帳戶;只需變更紀錄的管線 |

### 目前完整使用者報告

（generateUsers）本節記錄現有的 Job API 使用者報告以供參考。 如果你已經熟悉它，請直接跳到下一節。

### 運作原理

目前的使用者 CSV 報告會透過 Jobs API 以工作形式提交。 Snaplogic 管線會接手此任務，對 CAPTIVATE 資料庫（使用者、使用者群組、usergroup_user資料表）執行 MySQL 查詢，並產生 CSV 檔案。

### 可用篩選條件

有效載荷支援三種可選濾波器：

* `expandMetadata` – 將 true 傳入以匯出元資料作為獨立欄位。
* `fetchActiveUsers` – 傳入 true 以僅匯出活躍使用者。
* `peerAccountId` – 為同儕帳號產生使用者報告。

### CSV 欄位

匯出的 CSV 包含以下欄位：

```
internalUserID, userEmail, customerDefinedUniqueUserId, name, managerEmail,

userType, state, excludedFromGamification, pointsEarned, profile, roles,

dateCreated, lastLoginDate, dateDeleted, uiLocale, contentLocale,

timeZoneCode, userSource, group, AF_location, AF_login, AF_externalaf,

lastSocialActivityDate
```

### 請求有效載荷

工作類型：生成使用者。 僅限管理員角色。

```
{

  "data": {

    "type": "job",

    "attributes": {

      "description": "<description of your choice>",

      "jobType": "generateUsers",

      "payload": {

        "expandMetadata": "<true to export metadata as separate column>",

        "fetchActiveUsers": "<true to export ACTIVE users only>",

        "peerAccountId": "<peerAccountId for peer account report>"

      }

    }

  }

}
```

### 限制

* 不需基於日期的篩選——每次執行都會匯出所有使用者。
* 大型帳戶不可行——用戶數超過 ~100 萬，管線資源耗盡。
* 沒有增量或增量功能。

### 增量使用者報告（生成 UserIncrementalReport）

本節說明新推出的功能——增量用戶報告功能。

### 什麼是增量匯出？

增量匯出僅回傳在指定開始與結束日期時間視窗內已變更追蹤資料的使用者。 後端會為每個使用者的追蹤欄位儲存最後修改的時間戳。 當您為特定視窗請求報告時，只有最近變更落在該視窗內的使用者才會被納入。

### 變更追蹤模型的運作方式

Adobe Learning Manager 維護一個最後修改的時間戳，當使用者的追蹤欄位變更時，時間戳記會即時更新。

當您請求帶有start_date_time與end_date_time的增量報告時，系統會回傳其最後修改時間戳記落在 [start_date_time、end_date_time] 之內的使用者。 如果使用者在視窗內及之後都被修改（也就是說，他們在end_date_time後又被修改），該使用者就不會被包含在報告中——因為他們最後修改的時間戳現在已經超出視窗範圍。

>[!NOTE]
>
>這表示增量匯出會捕捉最近變更發生在指定視窗內的使用者——而非所有在視窗中任何時間點被觸及的使用者。

### 追蹤變更欄位

若下列任何欄位變更，該使用者將包含在增量報告中：

| 場地 | 筆記 |
|---|---|
| userEmail | 使用者的電子郵件地址 |
| 名稱 | 使用者的名字 |
| managerId | 使用者資料表儲存 managerId。 如果 managerId 變更，該欄位會被標記為已變更。 如果只有經理的電子郵件變更（相同 managerId），此欄位不會被視為變更。 |
| 類型 | 內部或外部使用者分類 |
| 州 | 啟用或已刪除 |
| 簡介 | 使用者設定檔指派 |
| 角色 | 新增或刪除角色 |
| uiLocale | 使用者介面語系 |
| 內容地點 | 內容地區 |
| timeZoneCode | 使用者時區 |
| 活動欄位（AF_*） | 所有已設定的活動欄位，例如 AF_location、AF_login |
| 元資料 | 所有已設定的元資料欄位 |

### 未追蹤變更欄位

以下欄位會出現在 CSV 輸出中，但當它們變更時，不會觸發增量匯出中的包含：

* 排除於遊戲化之外
* 積分 獲得
* lastLoginDate
* dateDeleted
* dateCreated
* userSource
* lastSocialActivityDate

### 輸出格式

增量 CSV 報告與完整使用者 CSV 報告具有相同的欄位與格式。 所有欄位以相同順序顯示，包括所有啟用欄位與元資料欄位——不論匯出使用者的欄位有何變更。

>[!NOTE]
>
>如果新增啟用欄位或移除現有欄位，所有受該變更影響的使用者都會在下一次增量匯出中出現。 來自新啟用欄位的新欄位會附加在報表末尾，以避免以欄位位置為關鍵的現有整合功能失效。

### 新增增量使用者報告工作 API

增量使用者報告使用 Job API 產生一個 CSV 檔案，其中包含在指定日期與時間視窗內追蹤資料變更的使用者。 對於大型結果集，請使用本文件稍後所述的分頁模型：在每個請求中提交相同的日期視窗，並將上一個回應中最後收到的 userId 傳入 fromUserId，以取得下一個區塊。

### 工作類型

工作類型：generateUserIncrementalReport

### 請求有效載荷

```
{

    "data": {

        "type": "job",

        "attributes": {

            "description": "description of your choice",

            "jobType": "generateUserIncrementalReport",

            "payload":{

                 "fullExport": <Pass true to export all users. If fullExport is true, fromDate and toDate are ignored>,

                 "expandMetadata": <Pass true to export metadata as separate columns>,

                 "fromDate": <Start of the change window in ISO format, for example 2020-01-01T18:30:00.000Z>,

                 "toDate": <End of the change window in ISO format, for example 2020-01-31T18:30:00.000Z>,

                 "fromUserId": <For paginated requests, pass the last userId received in the previous response>

            }

        }

   }

}
```

### 有效載荷參數

| 參數 | 類型 | 說明 |
|---|---|---|
| fromDate | 字串（ISO 8601） | 增量匯出所需。 變更視窗開始。 請使用 ISO 8601 格式。 |
| 迄今 | 字串（ISO 8601） | 增量匯出所需。 變更視窗結束。 請使用 ISO 8601 格式。 |
| fromUserId | String | 選填。 對於分頁請求，請將上一個回應中最後收到的使用者 ID 傳入 fromUserId。 在第一個請求中省略此參數。 |
| 擴展元資料 | 布林 | 選填。 如果為 true，則將中繼資料匯出為獨立欄位。 |

對於增量匯出，請傳入 `fromDate` 並 `toDate` 定義變更視窗。 如果結果集大於一個區塊，則繼續分頁，傳送相同 `fromDate` 區塊，並將 `toDate` 前一個回應的最後 `userId` 一個傳入為 `fromUserId`。 如果 fullExport 為真，則會忽略日期視窗，API 會產生完整的使用者匯出。

### 處理大型帳戶（50萬+用戶）

使用者報告透過資料平台管道產生，輸出以區塊形式回傳，以支援大型帳戶。 如果增量匯出涵蓋超過 500,000 名使用者，報告會分頁。

### 分頁模型

若要取得大型增量匯出所需的所有頁面，請在每個請求中傳入相同的 startDateTime 與 endDateTime，並額外將前一個區塊中最後一個使用者的使用者 ID 傳入 fromUserId。 API 將回傳下一組最多 500,000 名使用者，其使用者 ID 大於傳遞的 fromUserId。

### 分頁工作流程

步驟 1：在不包含 fromUserID 的情況下提交第一個請求。

```
// First request – no fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z"

  }

}
```

步驟 2：接收第一個區塊（最多 500,000 名使用者）。 請注意回應中最後一個使用者 ID。

步驟 3：提交下一個請求，並傳遞相同日期視窗及上一回應中最後一個使用者 ID，即 fromUserId。

```
// Subsequent request – pass last userId from previous response as fromUserId

{

  "payload": {

    "startDateTime": "2026-05-01T00:00:00Z",

    "endDateTime": "2026-05-31T23:59:59Z",

    "fromUserId": "<last userId from previous response>"

  }

}
```

步驟 4：重複此步驟，直到回應回傳少於 500,000 筆記錄，表示您已到達最後一頁。

| 請求 | fromUserId 參數 |
|---|---|
| 第一頁 | 省略 fromUserId |
| 第二頁 | 將第一頁的最後一個使用者 ID 傳入 fromUserId |
| 第三頁 | 將第二頁的最後一個使用者 ID 傳入 fromUserId |
| …（繼續） | … |
| 最後一頁 | 回應包含少於 500,000 筆記錄 |

>[!NOTE]
>
>確保所有`startDateTime`&#x200B;`endDateTime`分頁請求在單一匯出執行時保持一致。在分頁中途更改日期視窗會導致結果不一致。

### 限制

增量使用者報告是刻意設定範圍的。 以下功能不在適用範圍內：

* 不是使用者稽核報告——它沒有列出哪些特定欄位被更改。
* 不進行舊值/新值比較——報表僅顯示目前欄位值。
* 不需每次變更的時間戳記——個別欄位修改的時間不會顯示。
* 沒有顯示變更次數——匯出時，使用者修改一次與修改十次的使用者呈現相同。
* 現有報告格式未變——CSV 欄位結構與完整使用者報告相同。

### 連接器整合

增量使用者報告設計用於 Adobe Learning Manager 連接器（PowerBI、Salesforce 等），作為常規同步流程中完整使用者報告的即時替代。 這讓目前使用 generateUsers 的連接器能在不變更下游資料結構的情況下遷移至增量模型。

連接器可利用增量報告進行差異同步，並回退至完整報告以進行啟動或復原。
