# Project 7: 供應鏈管理平台 - Nginx + Spring Boot + Oracle Database

## 專案背景與目標

**主題領域：** 物流管理、供應鏈優化
**專案特色：** 企業級供應鏈追蹤系統，支援庫存管理、訂單追蹤和供應商評估。

**專案目標：**

- 建立端到端的供應鏈可視化系統
- 實現智慧庫存管理和補貨策略
- 提供供應商績效評估和風險管理
- 支援多層級供應鏈協作和資訊共享

## 技術棧詳細規格

```
前端層：Angular + NgRx + Angular Material
後端層：Spring Boot + Spring Data JPA
資料層：Oracle Database + Redis Cache
訊息佇列：Apache Kafka + Spring Kafka
安全性：Spring Security + OAuth2
監控：Spring Boot Actuator + Micrometer
測試：JUnit 5 + Testcontainers
文件：SpringDoc OpenAPI
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Angular SPA    │◄──►│     Nginx       │◄──►│ Spring Boot API │
│  + NgRx Store   │    │  (Reverse Proxy)│    │  + Spring Security│
│  + RxJS         │    │                 │    │  + Kafka Client │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                        ┌─────────────────┐
                        │ Oracle Database │
                        │  + RAC Cluster  │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │  Redis Cluster  │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │ Apache Kafka    │
                        └─────────────────┘
```

## 資料庫架構設計

```sql
-- 產品資料表
CREATE TABLE Products (
    ProductID NUMBER PRIMARY KEY,
    SKU VARCHAR2(50) UNIQUE NOT NULL,
    Name VARCHAR2(200) NOT NULL,
    Description CLOB,
    CategoryID NUMBER,
    UnitOfMeasure VARCHAR2(20),
    UnitPrice NUMBER(15,2),
    Currency VARCHAR2(3) DEFAULT 'USD',
    Weight NUMBER(10,3),
    Dimensions VARCHAR2(100), -- JSON format: {"length":10, "width":5, "height":3}
    MinimumStockLevel NUMBER DEFAULT 0,
    MaximumStockLevel NUMBER,
    ReorderPoint NUMBER DEFAULT 0,
    LeadTimeDays NUMBER DEFAULT 0,
    IsActive NUMBER(1) DEFAULT 1,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    CreatedBy VARCHAR2(50),
    ModifiedBy VARCHAR2(50)
);

-- 供應商資料表
CREATE TABLE Suppliers (
    SupplierID NUMBER PRIMARY KEY,
    Code VARCHAR2(20) UNIQUE NOT NULL,
    Name VARCHAR2(200) NOT NULL,
    ContactPerson VARCHAR2(100),
    Email VARCHAR2(100),
    Phone VARCHAR2(20),
    Address VARCHAR2(500),
    Country VARCHAR2(50),
    PaymentTerms VARCHAR2(100),
    LeadTimeDays NUMBER DEFAULT 0,
    Rating NUMBER(3,2) CHECK (Rating >= 0 AND Rating <= 5),
    IsPreferred NUMBER(1) DEFAULT 0,
    IsActive NUMBER(1) DEFAULT 1,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- 倉庫資料表
CREATE TABLE Warehouses (
    WarehouseID NUMBER PRIMARY KEY,
    Code VARCHAR2(20) UNIQUE NOT NULL,
    Name VARCHAR2(100) NOT NULL,
    Type VARCHAR2(50), -- Distribution Center, Fulfillment Center, etc.
    Address VARCHAR2(500),
    Country VARCHAR2(50),
    Region VARCHAR2(50),
    Manager VARCHAR2(100),
    Capacity NUMBER, -- Total capacity in cubic meters
    UsedCapacity NUMBER DEFAULT 0,
    IsActive NUMBER(1) DEFAULT 1,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- 庫存資料表
CREATE TABLE Inventory (
    InventoryID NUMBER PRIMARY KEY,
    ProductID NUMBER NOT NULL,
    WarehouseID NUMBER NOT NULL,
    Quantity NUMBER NOT NULL DEFAULT 0,
    ReservedQuantity NUMBER DEFAULT 0,
    AvailableQuantity NUMBER NOT NULL DEFAULT 0,
    UnitCost NUMBER(15,2),
    TotalValue NUMBER(15,2),
    LastStockInDate DATE,
    LastStockOutDate DATE,
    LastCountDate DATE,
    Location VARCHAR2(100), -- Specific location within warehouse
    BatchNumber VARCHAR2(50),
    ExpiryDate DATE,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    FOREIGN KEY (WarehouseID) REFERENCES Warehouses(WarehouseID),
    UNIQUE KEY UK_Inventory_Product_Warehouse (ProductID, WarehouseID)
);

-- 採購訂單資料表
CREATE TABLE PurchaseOrders (
    PurchaseOrderID NUMBER PRIMARY KEY,
    PONumber VARCHAR2(50) UNIQUE NOT NULL,
    SupplierID NUMBER NOT NULL,
    Status VARCHAR2(20) DEFAULT 'Draft',
    OrderDate DATE NOT NULL,
    ExpectedDeliveryDate DATE,
    ActualDeliveryDate DATE,
    TotalAmount NUMBER(15,2),
    Currency VARCHAR2(3) DEFAULT 'USD',
    PaymentTerms VARCHAR2(100),
    ShippingAddress VARCHAR2(500),
    Notes CLOB,
    CreatedBy VARCHAR2(50),
    ApprovedBy VARCHAR2(50),
    ApprovedDate DATE,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    FOREIGN KEY (SupplierID) REFERENCES Suppliers(SupplierID)
);

-- 採購訂單明細資料表
CREATE TABLE PurchaseOrderItems (
    PurchaseOrderItemID NUMBER PRIMARY KEY,
    PurchaseOrderID NUMBER NOT NULL,
    ProductID NUMBER NOT NULL,
    Quantity NUMBER NOT NULL,
    UnitPrice NUMBER(15,2) NOT NULL,
    TotalPrice NUMBER(15,2) NOT NULL,
    ReceivedQuantity NUMBER DEFAULT 0,
    Status VARCHAR2(20) DEFAULT 'Pending',
    ExpectedDeliveryDate DATE,
    ActualDeliveryDate DATE,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    FOREIGN KEY (PurchaseOrderID) REFERENCES PurchaseOrders(PurchaseOrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);

-- 銷售訂單資料表
CREATE TABLE SalesOrders (
    SalesOrderID NUMBER PRIMARY KEY,
    SONumber VARCHAR2(50) UNIQUE NOT NULL,
    CustomerID NUMBER,
    Status VARCHAR2(20) DEFAULT 'Pending',
    OrderDate DATE NOT NULL,
    RequiredDeliveryDate DATE,
    ActualDeliveryDate DATE,
    TotalAmount NUMBER(15,2),
    Currency VARCHAR2(3) DEFAULT 'USD',
    ShippingAddress VARCHAR2(500),
    BillingAddress VARCHAR2(500),
    PaymentStatus VARCHAR2(20) DEFAULT 'Pending',
    PaymentDate DATE,
    Notes CLOB,
    CreatedBy VARCHAR2(50),
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- 銷售訂單明細資料表
CREATE TABLE SalesOrderItems (
    SalesOrderItemID NUMBER PRIMARY KEY,
    SalesOrderID NUMBER NOT NULL,
    ProductID NUMBER NOT NULL,
    Quantity NUMBER NOT NULL,
    UnitPrice NUMBER(15,2) NOT NULL,
    DiscountAmount NUMBER(15,2) DEFAULT 0,
    TotalPrice NUMBER(15,2) NOT NULL,
    ShippedQuantity NUMBER DEFAULT 0,
    Status VARCHAR2(20) DEFAULT 'Pending',
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    FOREIGN KEY (SalesOrderID) REFERENCES SalesOrders(SalesOrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);

-- 客戶資料表
CREATE TABLE Customers (
    CustomerID NUMBER PRIMARY KEY,
    Code VARCHAR2(20) UNIQUE NOT NULL,
    Name VARCHAR2(200) NOT NULL,
    ContactPerson VARCHAR2(100),
    Email VARCHAR2(100),
    Phone VARCHAR2(20),
    Address VARCHAR2(500),
    Country VARCHAR2(50),
    CreditLimit NUMBER(15,2),
    PaymentTerms VARCHAR2(100),
    IsActive NUMBER(1) DEFAULT 1,
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP
);

-- 貨運資料表
CREATE TABLE Shipments (
    ShipmentID NUMBER PRIMARY KEY,
    ShipmentNumber VARCHAR2(50) UNIQUE NOT NULL,
    SalesOrderID NUMBER,
    PurchaseOrderID NUMBER,
    Carrier VARCHAR2(100),
    TrackingNumber VARCHAR2(100),
    Status VARCHAR2(20) DEFAULT 'Preparing',
    OriginWarehouseID NUMBER,
    DestinationAddress VARCHAR2(500),
    EstimatedDepartureDate DATE,
    ActualDepartureDate DATE,
    EstimatedArrivalDate DATE,
    ActualArrivalDate DATE,
    TotalWeight NUMBER(10,3),
    TotalVolume NUMBER(10,3),
    FreightCost NUMBER(15,2),
    InsuranceCost NUMBER(15,2),
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    FOREIGN KEY (SalesOrderID) REFERENCES SalesOrders(SalesOrderID),
    FOREIGN KEY (PurchaseOrderID) REFERENCES PurchaseOrders(PurchaseOrderID),
    FOREIGN KEY (OriginWarehouseID) REFERENCES Warehouses(WarehouseID)
);

-- 供應鏈事件資料表（用於追蹤）
CREATE TABLE SupplyChainEvents (
    EventID NUMBER PRIMARY KEY,
    EventType VARCHAR2(50) NOT NULL, -- Stock In, Stock Out, Order Placed, etc.
    ReferenceType VARCHAR2(20) NOT NULL, -- PurchaseOrder, SalesOrder, etc.
    ReferenceID NUMBER NOT NULL,
    ProductID NUMBER,
    WarehouseID NUMBER,
    Quantity NUMBER,
    UnitCost NUMBER(15,2),
    TotalValue NUMBER(15,2),
    EventDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    Notes CLOB,
    CreatedBy VARCHAR2(50),
    CreatedDate TIMESTAMP DEFAULT SYSTIMESTAMP,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID),
    FOREIGN KEY (WarehouseID) REFERENCES Warehouses(WarehouseID)
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定供應鏈系統需求和功能範圍（採購、庫存、销售、物流）
- [ ] 設計 Oracle 資料庫結構和關係模型
- [ ] 初始化 Spring Boot 專案與 Maven 配置
- [ ] 配置開發環境（Java, Oracle Database, Kafka）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Spring Boot 基礎架構

- [ ] 設置 Spring Boot 專案結構和多模組設計
- [ ] 配置 Spring Data JPA 和 Oracle 連線
- [ ] 設置 Spring Security 和 OAuth2 認證
- [ ] 配置 Apache Kafka 訊息佇列
- [ ] 設置自動 API 文檔生成

### Day 3: 產品與供應商管理

- [ ] 實現產品目錄管理系統
- [ ] 創建供應商資料庫和評估系統
- [ ] 實現供應商績效追蹤和評分
- [ ] 添加產品供應商關聯管理
- [ ] 測試產品和供應商功能

### Day 4: 庫存管理系統

- [ ] 實現庫存追蹤和倉庫管理
- [ ] 創建庫存水準監控和警報系統
- [ ] 實現庫存移動和調整功能
- [ ] 添加庫存盤點和週期計數
- [ ] 測試庫存管理功能

### Day 5: 前端基礎設置

- [ ] 設置 Angular 應用結構和路由系統
- [ ] 配置 NgRx 狀態管理和 Angular Material
- [ ] 實現登入和認證表單
- [ ] 創建儀表板和導航結構
- [ ] 連接前端與 Spring Boot API

### Day 6: 採購管理系統

- [ ] 實現採購訂單創建和審批流程
- [ ] 創建供應商選擇和報價系統
- [ ] 實現採購預算和成本控制
- [ ] 添加採購歷史和趨勢分析
- [ ] 測試採購管理功能

### Day 7: 銷售訂單系統

- [ ] 實現銷售訂單處理和客戶管理
- [ ] 創建訂單履行和出貨流程
- [ ] 實現訂單狀態追蹤和通知
- [ ] 添加銷售報表和業績分析
- [ ] 測試銷售訂單功能

### Day 8: 物流與貨運管理

- [ ] 實現貨運規劃和路線優化
- [ ] 創建承運商管理和評估系統
- [ ] 實現貨物追蹤和狀態更新
- [ ] 添加運輸成本計算和優化
- [ ] 測試物流管理功能

### Day 9: 供應鏈可視化

- [ ] 實現供應鏈網路拓撲圖
- [ ] 添加即時庫存狀態監控
- [ ] 實現供應鏈事件時間線
- [ ] 添加關鍵績效指標儀表板
- [ ] 測試可視化功能

### Day 10: 智慧補貨系統

- [ ] 實現需求預測和庫存優化
- [ ] 創建自動補貨建議系統
- [ ] 實現供應商績效評估演算法
- [ ] 添加庫存成本分析和優化
- [ ] 測試智慧補貨功能

### Day 11: 整合與訊息系統

- [ ] 實現企業系統整合介面（ERP、WMS）
- [ ] 添加供應鏈事件串流處理
- [ ] 實現供應商和客戶門戶
- [ ] 添加行動應用程式介面
- [ ] 測試整合功能

### Day 12: 測試與品質保證

- [ ] 編寫 JUnit 5 單元測試和整合測試
- [ ] 實現 Testcontainers 測試環境
- [ ] 進行效能和負載測試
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

- Spring Security OAuth2 整合
- JWT Token 機制和角色管理
- 多因素認證支援
- 基於部門和角色的資料訪問控制

### 資料安全

- Oracle 資料加密和透明資料加密（TDE）
- 敏感資料遮罩和稽核追蹤
- 安全的資料備份和災難恢復
- 資料訪問日誌和監控

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- API 金鑰管理和驗證

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- Oracle RAC 集群配置和負載均衡
- Redis Cluster 水平擴展策略
- Kafka 分區和消費者群組擴展

### 功能擴展性

- 模組化設計支援功能擴展
- 第三方物流服務整合介面
- 多公司和多貨幣支援
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- Oracle Database Express Edition
- 本地 Kafka 和 Redis 環境

### 生產環境

- Oracle Cloud Infrastructure (OCI)
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- Oracle Enterprise Manager 監控
- 分散式追蹤和日誌聚合
- 備份策略和災難恢復計劃

## 專案特色功能

1. **端到端供應鏈可視化** - 完整的供應鏈網路拓撲和即時狀態監控
2. **智慧庫存優化** - AI 驅動的需求預測和自動補貨建議
3. **供應商績效管理** - 多維度供應商評估和風險預警系統
4. **即時貨物追蹤** - 基於物聯網的貨物位置和狀態追蹤
5. **協作供應鏈平台** - 供應商和客戶實時協作和資訊共享
6. **行動供應鏈管理** - 移動設備存取和現場作業支援

## 風險評估與應對策略

### 技術風險

- **資料庫效能** - 實施分割區和查詢優化
- **訊息佇列可靠性** - 使用 Kafka 和監控機制確保資料一致性
- **擴展挑戰** - 採用漸進式擴展和自動擴展機制

### 業務風險

- **供應鏈中斷** - 多供應商策略和風險分散管理
- **資料準確性** - 實施雙重驗證和稽核機制
- **系統可用性** - 實施高可用性架構和災難恢復計劃

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
