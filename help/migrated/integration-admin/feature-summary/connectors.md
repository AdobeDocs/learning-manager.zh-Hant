---
description: 每個 ALM 支援連接器的概覽
jcr-language: en_us
title: Adobe Learning Manager 中連接器概覽
contentowner: mmanuel
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: 881f7084eee643e8f3e91f89961332e310a6252b
workflow-type: tm+mt
source-wordcount: '1457'
ht-degree: 0%
---

# Adobe Learning Manager 連接器

## 簡介

Adobe Learning Manager（ALM）提供一套完整的連接器套件，使得與第三方應用程式及企業系統無縫整合。 這些連接器作為您的學習管理系統與外部平台之間的橋樑，促進自動資料同步、使用者管理、內容匯入及學習紀錄匯出。

本文件是您理解並選擇適合您組織學習生態系統的連接器的完整參考指南。 無論你是想整合人資系統、電子商務平台、虛擬會議工具，還是商業智慧解決方案。

如需 Adobe Learning Manager 支援的完整連接器清單，請參閱左側目錄中本文正下方巢狀的連接器文章。

>[!NOTE]
>
>此功能在 FedRAMP 授權的環境中部分可用。 詳情請參閱 [FedRAMP 環境中](/help/migrated/feature-availability-in-fedramp-authorized-environment.md) 的功能可用性。

>[!NOTE]
>
>隨著 Adobe Learning Manager 2022 年 11 月版本的發布，Zoom 已於 2023[&#128279;](https://developers.zoom.us/docs/internal-apps/s2s-oauth/) 年 6 月停止使用 JWT 驗證。因此，搭配 JWT 的 Zoom 連接器將持續運作至上述日期，但我們建議使用者建立伺服器對伺服器的 OAuth 應用程式，以取代帳戶中的此功能。 任何新連線預設都會啟用 Zoom OAuth 驗證。

## 連接器類別

Adobe Learning Manager 連接器可依其主要用途及整合能力，分為多個功能類別：

| 類別 | 目的 | 連接器範例 |
|---------|--------|-------------------|
| 資料傳輸 | 基於檔案的資料交換與大量作業 | FTP、自訂 FTP、盒子 |
| 虛擬教室 | 現場訓練與會議整合 | Microsoft Teams、Zoom、Adobe Connect |
| 企業系統 | 人力資源與業務系統整合 | Workday、Salesforce、ADFS |
| 內容平台 | 外部學習內容整合 | LinkedIn Learning、Harvard ManageMentor、getAbstract |
| 分析與商業智慧 | 報告與資料視覺化 | Power BI，訓練資料存取 |
| Authentication | 身份管理與安全性 | ADFS（單一點登入功能） |
| 電子商務與行銷 | 銷售與行銷整合 | Adobe Commerce、Marketo Engage |

## 資料傳輸與檔案管理連接器

這些連接器透過檔案傳輸協定促進資料的自動化交換，使大量作業與系統間通訊成為可能。

### Adobe Learning Manager FTP 連接器

FTP 連接器讓組織能利用廣泛採用的檔案傳輸協定，自動化 Adobe Learning Manager 與外部系統之間的資料同步。 此連接器支援安全版本，包括 SFTP（SSH 檔案傳輸協定）與 FTPS（FTP Secure），以提升安全性。

#### 主要功能：

- 可在 Adobe Learning Manager 與遠端伺服器之間上傳與下載檔案。
- 自動化資料交換，用於使用者資訊與訓練紀錄。
- 支援安全檔案傳輸協定（SFTP、FTPS）。
- 大量資料集的批次處理。

如需更多資訊，請參閱 [FTP 連接器](/help/migrated/integration-admin/feature-summary/ftp-connector.md)。

### 客製化 FTP 連接器

自訂 FTP 連接器提供更先進的檔案傳輸功能，支援結構化資料格式及 xAPI 語句交換。 此連接器專為需要對資料交換流程進行更細緻控制的組織設計。

#### 主要功能：

- 透過結構化 CSV 檔案匯入與匯出使用者資料。
- 處理學習記錄與 xAPI 語句。
- 從指定 FTP 資料夾自動處理檔案。
- 強化的安全功能以傳輸敏感資料。

如需更多資訊，請參閱 [自訂 FTP 連接器](/help/migrated/integration-admin/feature-summary/custom-ftp-connector.md)。

### 盒子連接器

Box 連接器利用 Box 的雲端儲存平台，促進外部系統與 Adobe Learning Manager 之間的無縫資料同步。 此連接器對於已使用 Box 進行檔案管理的組織特別有用。

#### 主要功能：

- 雲端檔案儲存與同步。
- 自動化 CSV 資料處理。
- 與現有 Box 工作流程整合。
- 來自指定資料夾的即時資料更新。

如需更多資訊，請參閱 [「盒子連接器](/help/migrated/integration-admin/feature-summary/box-connector.md)」。

## 虛擬教室與會議連接器

這些連接器將 Adobe Learning Manager 與熱門的視訊會議及虛擬會議平台整合，實現無縫的線上培訓課程。

### Microsoft Teams 連接器

Microsoft Teams 連接器透過與 Teams 的會議功能直接整合，將 Adobe Learning Manager 轉型為完整的虛擬教室解決方案。 此連接器對於使用 Microsoft 365 生態系統的組織來說至關重要。

#### 主要功能：

- 直接從 Adobe Learning Manager 排程虛擬教室課程。
- 自動建立與管理團隊會議。
- 無需獨立會議連結，學習者可無縫存取。

如需更多資訊，請參閱 [MS Teams 連接器](/help/migrated/integration-admin/feature-summary/install-microsoft-teams-connector.md)。

### Zoom 連接器

Zoom 連接器讓組織能直接在其 Adobe Learning Manager 環境中運用 Zoom 強大的視訊會議功能，為講師與學習者提供無縫的體驗。

#### 主要功能：

- 透過 Adobe Learning Manager 直接安排 Zoom 會議。
- 自動化會議連結產生與分發。
- 即時出勤監控。
- 錄音管理與播放整合。
- 支援互動式分組討論室。

欲了解更多資訊，請參閱 [Zoom 連接器](/help/migrated/integration-admin/feature-summary/zoom-connector.md)。

### Adobe Connect 連接器

Adobe Connect 連接器與 Adobe 自家的虛擬教室平台提供深度整合，提供進階功能以促進互動式線上學習體驗。

#### 主要功能：

- 進階互動功能（投票、測驗、分組討論）。
- 高品質的螢幕分享與簡報工具。
- 完整的會話錄音與播放功能。
- 行動裝置優化的虛擬教室體驗。

如需更多資訊，請參閱 [Adobe Connect 連接器](/help/migrated/integration-admin/feature-summary/adobe-connect-connector.md)。

## 企業系統整合連接器

這些連接器讓 Adobe Learning Manager 能與核心業務系統整合，促進自動化使用者管理與組織資料同步。

### Workday 連接器

Workday 連接器在您的人力資源系統與學習管理平台之間建立無縫橋樑，確保員工紀錄、組織架構及角色分配在兩系統間保持同步。

#### 主要功能：

- Workday 自動使用者配置。
- 即時員工資料同步。
- 組織階層架構映射。
- 基於角色的學習指派自動化。

欲了解更多資訊，請參閱 [Workday 連接器](/help/migrated/integration-admin/feature-summary/workday-connector.md)。

### Salesforce 連接器

Salesforce 連接器讓組織能將客戶關係管理系統與學習計畫整合，創造銷售訓練、客戶教育及績效追蹤的機會。

#### 主要功能：

- 從 Salesforce 自動匯入使用者。
- 自訂資料欄位對應。
- 學習記錄匯出至 Salesforce。
- 銷售績效與培訓完成度的相關性。
- 客戶教育計畫管理。

欲了解更多資訊，請參閱 [Salesforce 連接器](/help/migrated/integration-admin/feature-summary/salesforce-connector.md)。

### ADFS（Active Directory 聯邦服務）連接器

ADFS 連接器讓組織能實作企業級的驗證與授權，讓使用者能使用現有的 Active Directory 憑證存取 Adobe Learning Manager。

#### 主要功能：

- 單一登入（SSO）實作
- 企業安全合規
- 無縫使用者驗證
- 自動使用者匯入
- 排程能力
- 篩選功能

欲了解更多資訊，請參閱 [ADFS 連接器](/help/migrated/integration-admin/feature-summary/adfs-connector.md)。

## 內容與學習平台連接器

這些連接器透過整合外部內容庫與專業學習平台，擴展您的學習目錄。

### LinkedIn Learning 連接器

LinkedIn Learning 連接器提供存取 LinkedIn 豐富專業發展課程庫的存取權，讓組織能以業界領先的外部內容補充內部訓練。

#### 主要功能：

- 存取 LinkedIn Learning 的完整課程目錄。
- 自動化課程發現與匯入。
- Adobe Learning Manager 內的學習進度追蹤。

欲了解更多資訊，請參閱 [LinkedIn 連接器](/help/migrated/integration-admin/feature-summary/linkedin-learning-connector.md)。

### 哈佛 ManageMentor 連接器

Harvard ManageMentor 連接器將世界級的領導力與管理培訓內容直接帶入您的 Adobe Learning Manager 環境，讓您能使用哈佛商學院知名的教育資源。

#### 主要功能：

- 哈佛商學院高級內容存取權。
- 管理與領導力發展模組。
- 無縫匯入與整理內容。

欲了解更多資訊，請參閱 [Harvard ManageMentor 連接器](/help/migrated/integration-admin/feature-summary/harvard-managementor-connector.md)。

### getAbstract 連接器

getAbstract 連接器提供簡潔的商業書籍摘要與專業見解，使組織能透過易於理解的內容格式提供持續學習。

#### 主要功能：

- 取得商業書籍摘要與洞見。
- 使用資料追蹤與報告。
- 自動建立完成紀錄。

欲了解更多資訊，請參閱 [getAbstract 連接器](/help/migrated/integration-admin/feature-summary/getabstract-connector.md)。

## 商業智慧與分析連接器

這些連接器透過將學習資料與外部分析平台整合，實現進階報告、資料視覺化與商業智慧功能。

### Power BI 連接器

Power BI 連接器能將您的學習資料轉化為可執行的商業洞察，透過自動同步學習指標與 Microsoft 強大的商業智慧平台。

#### 主要功能：

- 即時學習資料同步。
- 自訂儀表板建立與管理。
- 先進的資料視覺化與報告。
- 學習者成績單與技能報告整合。

如需更多資訊，請參閱 [Power BI 連接器](/help/migrated/integration-admin/feature-summary/power-bi-connector.md)。

### 訓練資料存取連接器

訓練資料存取連接器讓組織能透過提供訓練資料與課程資訊的 API 存取權限，建立自訂的學習介面與無頭學習體驗。

**主要功能：**

- 公開 API 存取課程與學習路徑資料。
- 支援自訂使用者介面開發。
- 無頭學習體驗創造。
- 進階搜尋與篩選功能。

>[!NOTE]
> 
> 自 2026 年 12 月的 M47 版本起，訓練資料存取（TDA）連接器將被淘汰。 管理員必須透過啟用公開目錄設定，啟用非登入狀態下的訓練中繼資料存取權。

欲了解更多資訊，請參閱 [啟用公開目錄](../../administrators/feature-summary/non-logged-in-experience.md)。

## 電子商務與行銷連接器

這些連接器使學習內容的變現以及與行銷自動化平台的整合成為可能。

### Adobe Commerce 連接器

Adobe Commerce 連接器將 Adobe Learning Manager 轉型為一個完整的學習商務平台，讓組織能透過完整整合的電子商務體驗銷售課程、認證與訓練計畫。

**主要功能：**

- 無縫整合電子商務平台。
- 課程目錄與價格管理。
- 自動化付款處理與註冊。

如需更多資訊，請參閱 [Adobe Commerce 連接器](/help/migrated/integration-admin/feature-summary/adobe-commerce-connector.md)。

### Marketo Engage 連接器

Marketo Engage 連接器在學習活動與行銷活動之間創造強大的協同效應，使組織能利用教育互動進行潛在客戶培育與客戶開發。

#### 主要功能：

- 自動化潛在客戶建立與更新。
- 學習活動追蹤以提供行銷洞察。
- 課程報名與完成事件觸發。

如需更多資訊，請參閱 [Marketo Engage 連接器](/help/migrated/integration-admin/feature-summary/marketo-engage-connector.md)。
