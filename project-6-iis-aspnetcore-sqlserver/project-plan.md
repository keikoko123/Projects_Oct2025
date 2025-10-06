# Project 6: 醫療資訊管理系統 - IIS + ASP.NET Core + SQL Server

## 專案背景與目標

**主題領域：** 醫療保健、醫院管理
**專案特色：** 病患資料管理系統，支援電子病歷、預約排程和醫療資源分配。

**專案目標：**

- 建立完整的病患生命週期管理系統
- 實現醫療資源的智慧分配和排程
- 提供安全的電子病歷管理系統
- 支援醫療團隊協作和溝通

## 技術棧詳細規格

```
前端層：Blazor Server + MudBlazor
後端層：ASP.NET Core + Entity Framework Core
資料層：SQL Server + Azure SQL
認證授權：ASP.NET Core Identity
API設計：ASP.NET Core Web API
即時通訊：SignalR
報表：RDLC + Telerik Reporting
測試：xUnit + Selenium WebDriver
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Blazor App     │◄──►│      IIS        │◄──►│ ASP.NET Core API│
│  + SignalR      │    │  (Windows Auth) │    │  + Entity Framework│
│  + MudBlazor    │    │                 │    │  + SignalR Hub  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                └───────────────────────┼─────────────────┐
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │  SQL Server     │      │
                                             │  + AlwaysOn AG  │      │
                                             └─────────────────┘      │
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │ Azure Storage   │◄─────┘
                                             └─────────────────┘
```

## 資料庫架構設計

```sql
-- 病患資料表
CREATE TABLE Patients (
    PatientID INT IDENTITY(1,1) PRIMARY KEY,
    MRN VARCHAR(20) UNIQUE NOT NULL, -- Medical Record Number
    FirstName NVARCHAR(50) NOT NULL,
    LastName NVARCHAR(50) NOT NULL,
    DateOfBirth DATE NOT NULL,
    Gender CHAR(1) CHECK (Gender IN ('M', 'F', 'O')),
    SSN_Encrypted VARBINARY(256), -- Encrypted Social Security Number
    Phone NVARCHAR(20),
    Email NVARCHAR(100),
    Address NVARCHAR(255),
    EmergencyContact NVARCHAR(100),
    EmergencyPhone NVARCHAR(20),
    BloodType VARCHAR(5),
    Allergies NVARCHAR(MAX),
    CurrentMedications NVARCHAR(MAX),
    InsuranceProvider NVARCHAR(100),
    InsuranceID NVARCHAR(50),
    IsActive BIT DEFAULT 1,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    ModifiedDate DATETIME2 DEFAULT GETUTCDATE(),
    CreatedBy INT,
    ModifiedBy INT,
    INDEX IX_Patients_MRN (MRN),
    INDEX IX_Patients_LastName (LastName)
);

-- 醫療人員資料表
CREATE TABLE MedicalStaff (
    StaffID INT IDENTITY(1,1) PRIMARY KEY,
    EmployeeID VARCHAR(20) UNIQUE NOT NULL,
    FirstName NVARCHAR(50) NOT NULL,
    LastName NVARCHAR(50) NOT NULL,
    Title NVARCHAR(100) NOT NULL,
    DepartmentID INT,
    Specialty NVARCHAR(100),
    LicenseNumber NVARCHAR(50),
    LicenseExpiry DATE,
    Phone NVARCHAR(20),
    Email NVARCHAR(100),
    IsActive BIT DEFAULT 1,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    ModifiedDate DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

-- 部門資料表
CREATE TABLE Departments (
    DepartmentID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Code VARCHAR(20) UNIQUE NOT NULL,
    HeadID INT,
    Location NVARCHAR(100),
    Phone NVARCHAR(20),
    IsActive BIT DEFAULT 1,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (HeadID) REFERENCES MedicalStaff(StaffID)
);

-- 預約資料表
CREATE TABLE Appointments (
    AppointmentID INT IDENTITY(1,1) PRIMARY KEY,
    PatientID INT NOT NULL,
    ProviderID INT NOT NULL,
    AppointmentTypeID INT NOT NULL,
    ScheduledDateTime DATETIME2 NOT NULL,
    DurationMinutes INT NOT NULL,
    Status VARCHAR(20) DEFAULT 'Scheduled',
    Notes NVARCHAR(MAX),
    ChiefComplaint NVARCHAR(255),
    VitalSigns NVARCHAR(MAX), -- JSON format
    IsVirtual BIT DEFAULT 0,
    MeetingLink NVARCHAR(255),
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    ModifiedDate DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (ProviderID) REFERENCES MedicalStaff(StaffID),
    FOREIGN KEY (AppointmentTypeID) REFERENCES AppointmentTypes(AppointmentTypeID),
    INDEX IX_Appointments_Patient (PatientID, ScheduledDateTime),
    INDEX IX_Appointments_Provider (ProviderID, ScheduledDateTime)
);

-- 預約類型資料表
CREATE TABLE AppointmentTypes (
    AppointmentTypeID INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Description NVARCHAR(255),
    DurationMinutes INT NOT NULL,
    Color VARCHAR(7), -- Hex color for calendar
    IsActive BIT DEFAULT 1,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE()
);

-- 電子病歷資料表
CREATE TABLE MedicalRecords (
    RecordID INT IDENTITY(1,1) PRIMARY KEY,
    PatientID INT NOT NULL,
    ProviderID INT NOT NULL,
    VisitDate DATETIME2 NOT NULL,
    RecordType VARCHAR(50) NOT NULL,
    Subjective NVARCHAR(MAX), -- Patient's description
    Objective NVARCHAR(MAX), -- Clinical findings
    Assessment NVARCHAR(MAX), -- Diagnosis
    Plan NVARCHAR(MAX), -- Treatment plan
    ICDCodes NVARCHAR(MAX), -- JSON array of ICD-10 codes
    CPTCodes NVARCHAR(MAX), -- JSON array of CPT codes
    VitalSigns NVARCHAR(MAX), -- JSON format
    Attachments NVARCHAR(MAX), -- JSON array of file references
    IsConfidential BIT DEFAULT 0,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    ModifiedDate DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (ProviderID) REFERENCES MedicalStaff(StaffID),
    INDEX IX_MedicalRecords_Patient (PatientID, VisitDate)
);

-- 處方資料表
CREATE TABLE Prescriptions (
    PrescriptionID INT IDENTITY(1,1) PRIMARY KEY,
    PatientID INT NOT NULL,
    ProviderID INT NOT NULL,
    MedicationName NVARCHAR(200) NOT NULL,
    Dosage NVARCHAR(100) NOT NULL,
    Frequency NVARCHAR(100) NOT NULL,
    Duration NVARCHAR(100),
    Quantity INT NOT NULL,
    Refills INT DEFAULT 0,
    Instructions NVARCHAR(MAX),
    IsActive BIT DEFAULT 1,
    PrescribedDate DATETIME2 DEFAULT GETUTCDATE(),
    StartDate DATE,
    EndDate DATE,
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (ProviderID) REFERENCES MedicalStaff(StaffID)
);

-- 檢查結果資料表
CREATE TABLE LabResults (
    LabResultID INT IDENTITY(1,1) PRIMARY KEY,
    PatientID INT NOT NULL,
    ProviderID INT NOT NULL,
    OrderID INT NOT NULL,
    TestName NVARCHAR(200) NOT NULL,
    TestDate DATETIME2 NOT NULL,
    ResultValue NVARCHAR(500),
    NormalRange NVARCHAR(100),
    Units NVARCHAR(50),
    Status VARCHAR(20) DEFAULT 'Pending',
    Notes NVARCHAR(MAX),
    IsAbnormal BIT DEFAULT 0,
    ReviewedBy INT,
    ReviewedDate DATETIME2,
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    FOREIGN KEY (ProviderID) REFERENCES MedicalStaff(StaffID),
    FOREIGN KEY (ReviewedBy) REFERENCES MedicalStaff(StaffID)
);

-- 醫療影像資料表
CREATE TABLE MedicalImages (
    ImageID INT IDENTITY(1,1) PRIMARY KEY,
    PatientID INT NOT NULL,
    StudyID VARCHAR(50) NOT NULL,
    Modality VARCHAR(20) NOT NULL, -- X-Ray, MRI, CT, etc.
    BodyPart NVARCHAR(100),
    ImageDate DATETIME2 NOT NULL,
    FilePath NVARCHAR(500) NOT NULL,
    ThumbnailPath NVARCHAR(500),
    FileSize BIGINT,
    MimeType VARCHAR(100),
    IsActive BIT DEFAULT 1,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (PatientID) REFERENCES Patients(PatientID),
    INDEX IX_MedicalImages_Patient (PatientID, ImageDate)
);

-- 系統使用者資料表
CREATE TABLE SystemUsers (
    UserID INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(50) UNIQUE NOT NULL,
    Email NVARCHAR(100) UNIQUE NOT NULL,
    PasswordHash NVARCHAR(255) NOT NULL,
    Role NVARCHAR(50) NOT NULL,
    StaffID INT, -- Reference to MedicalStaff if applicable
    IsActive BIT DEFAULT 1,
    LastLogin DATETIME2,
    PasswordExpiry DATETIME2,
    MustChangePassword BIT DEFAULT 0,
    CreatedDate DATETIME2 DEFAULT GETUTCDATE(),
    ModifiedDate DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (StaffID) REFERENCES MedicalStaff(StaffID)
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定醫療系統需求和功能範圍（病患管理、預約、電子病歷、醫療影像）
- [ ] 設計 SQL Server 資料庫結構和關係模型
- [ ] 初始化 ASP.NET Core 專案與解決方案設置
- [ ] 配置開發環境（Windows IIS, SQL Server, Azure）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: ASP.NET Core 基礎架構

- [ ] 設置 ASP.NET Core 專案結構和層次劃分
- [ ] 配置 Entity Framework Core 和資料庫連線
- [ ] 設置 ASP.NET Core Identity 認證系統
- [ ] 配置 SignalR 即時通訊服務
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與認證系統

- [ ] 實現 ASP.NET Core Identity 用戶管理
- [ ] 創建醫療人員和系統用戶關聯
- [ ] 實現基於角色的訪問控制（RBAC）
- [ ] 添加雙因素認證支援
- [ ] 測試認證和授權功能

### Day 4: 病患管理系統

- [ ] 實現病患資料管理 API（增刪改查）
- [ ] 創建病患搜尋和篩選功能
- [ ] 實現病患資料匯入和匯出
- [ ] 添加病患醫療歷史追蹤
- [ ] 測試病患管理功能

### Day 5: 前端基礎設置

- [ ] 設置 Blazor Server 應用結構
- [ ] 配置 MudBlazor UI 組件庫
- [ ] 實現登入和認證表單
- [ ] 創建病患列表和詳情頁面
- [ ] 連接前端與 ASP.NET Core API

### Day 6: 預約排程系統

- [ ] 實現預約類型和時段管理
- [ ] 創建預約排程和預約功能
- [ ] 添加預約衝突檢測和提醒
- [ ] 實現預約行事曆視覺化
- [ ] 測試預約系統功能

### Day 7: 電子病歷系統

- [ ] 實現電子病歷創建和編輯
- [ ] 添加 SOAP 格式記錄支援
- [ ] 實現病歷模板和巨集功能
- [ ] 添加病歷搜尋和檢索功能
- [ ] 測試電子病歷功能

### Day 8: 處方管理系統

- [ ] 實現電子處方開立和管理
- [ ] 添加藥物資料庫和互動檢查
- [ ] 實現處方歷史追蹤和統計
- [ ] 添加處方列印和電子傳送
- [ ] 測試處方管理功能

### Day 9: 檢查結果管理

- [ ] 實現檢查結果記錄和檢視
- [ ] 添加結果趨勢分析和圖表
- [ ] 實現異常結果標記和通知
- [ ] 添加檢查結果報告生成
- [ ] 測試檢查結果功能

### Day 10: 醫療影像系統

- [ ] 實現醫療影像上傳和儲存
- [ ] 添加影像檢視器和標註工具
- [ ] 實現影像系列和比較功能
- [ ] 添加 DICOM 格式支援
- [ ] 測試醫療影像功能

### Day 11: 即時通訊與通知

- [ ] 實現 SignalR 即時通訊服務
- [ ] 添加醫療團隊內部訊息系統
- [ ] 實現預約提醒和結果通知
- [ ] 添加緊急呼叫和警報系統
- [ ] 測試通訊功能

### Day 12: 測試與品質保證

- [ ] 編寫 xUnit 單元測試和整合測試
- [ ] 實現 Selenium WebDriver 自動化測試
- [ ] 進行效能和安全性測試
- [ ] 修復發現的錯誤和問題
- [ ] 程式碼品質檢查和優化

### Day 13: 部署準備

- [ ] 配置生產環境設定和環境變數
- [ ] 設置 CI/CD 管道和自動部署
- [ ] 準備部署文檔和運行指南
- [ ] 進行最終整合測試
- [ ] 準備上線檢查清單

### Day 14: 上線與監控

- [ ] 部署到生產環境並驗證功能
- [ ] 設置應用程式監控和日誌系統
- [ ] 配置錯誤追蹤和效能監測
- [ ] 準備用戶文檔和使用指南
- [ ] 專案總結與回顧會議

## 安全性設計

### 認證與授權

- ASP.NET Core Identity 整合
- Windows Authentication 支援
- 多因素認證和生物辨識支援
- 基於角色的詳細權限控制（RBAC）

### 資料安全

- 資料加密儲存（病患資料、醫療記錄）
- HIPAA 合規性和稽核追蹤
- 安全的資料備份和災難恢復
- 資料訪問日誌和監控

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- SignalR 連線安全驗證

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- SQL Server AlwaysOn 可用性群組
- Azure 服務整合和擴展策略
- 負載均衡和自動擴展機制

### 功能擴展性

- 模組化設計支援功能擴展
- 第三方醫療系統整合介面
- HL7 FHIR 標準支援
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Windows IIS Express 開發環境
- SQL Server Developer Edition
- 本地開發和測試環境配置

### 生產環境

- Windows Server IIS 部署方案
- SQL Server AlwaysOn 高可用性
- Azure 雲端服務整合
- 持續整合與交付管道

### 監控與維護

- 應用程式效能監控和指標收集
- Windows 事件日誌和效能計數器
- 錯誤追蹤和警報機制
- 備份策略和災難恢復計劃

## 專案特色功能

1. **完整的病患生命週期管理** - 從掛號到出院到追蹤的完整流程
2. **智慧型預約排程** - 自動衝突檢測和最佳化資源分配
3. **安全的電子病歷系統** - HIPAA 合規的病歷管理和存儲
4. **醫療影像整合管理** - DICOM 標準支援和進階檢視工具
5. **即時團隊協作** - 醫療團隊內部即時通訊和協作平台
6. **行動醫療支援** - 醫護人員行動設備存取和操作支援

## 風險評估與應對策略

### 技術風險

- **資料庫效能** - 實施讀寫分離和查詢優化
- **即時通訊延遲** - 使用 SignalR 和優化網路設定
- **擴展挑戰** - 採用漸進式擴展和監控機制

### 業務風險

- **醫療資料隱私** - 嚴格遵守 HIPAA 和相關法規
- **系統可用性** - 實施高可用性架構和災難恢復計劃
- **用戶培訓** - 提供完整的使用文檔和培訓支援

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
