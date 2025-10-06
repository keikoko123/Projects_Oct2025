# Project 4: 個人財務追蹤應用 - Nginx + Flask + MySQL

## 專案背景與目標

**主題領域：** 個人理財、金融科技
**專案特色：** 輕量級財務管理工具，支援多帳戶管理、預算規劃和投資組合追蹤。

**專案目標：**

- 提供直觀的財務資料記錄和追蹤介面
- 實現智慧型預算規劃和支出分析
- 支援多帳戶管理和財務報表生成
- 提供投資組合追蹤和風險分析功能

## 技術棧詳細規格

```
前端層：React + Context API + Chart.js
後端層：Flask + SQLAlchemy + Flask-JWT-Extended
資料層：MySQL + Redis (Session Cache)
圖表視覺化：Chart.js + D3.js
匯出功能：Pandas + OpenPyXL
API設計：Flask-RESTX
測試：pytest + Flask-Testing
文件：Flask-Autodoc
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React PWA      │◄──►│     Nginx       │◄──►│   Flask API     │
│  + Chart.js     │    │  (Reverse Proxy)│    │  + SQLAlchemy   │
│  + Service Worker│   │                 │    │  + JWT Auth     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                └───────────────────────┼─────────────────┐
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │    MySQL        │      │
                                             │  + InnoDB       │      │
                                             └─────────────────┘      │
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │  Redis Session  │◄─────┘
                                             └─────────────────┘
```

## 資料庫架構設計

```sql
-- 用戶資料表
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    avatar_url VARCHAR(255),
    timezone VARCHAR(50) DEFAULT 'UTC',
    currency VARCHAR(3) DEFAULT 'USD',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- 帳戶資料表
CREATE TABLE accounts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    type ENUM('checking', 'savings', 'credit_card', 'investment', 'cash') NOT NULL,
    balance DECIMAL(15,2) NOT NULL DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    institution VARCHAR(100),
    account_number_encrypted VARCHAR(255),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_accounts (user_id, is_active)
);

-- 交易分類表
CREATE TABLE categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    type ENUM('income', 'expense', 'transfer') NOT NULL,
    color VARCHAR(7) DEFAULT '#6B7280', -- Hex color code
    icon VARCHAR(50),
    parent_id INT, -- For subcategories
    is_system BOOLEAN DEFAULT false, -- System default categories
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE SET NULL,
    INDEX idx_user_categories (user_id, type)
);

-- 交易記錄表
CREATE TABLE transactions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    account_id INT NOT NULL,
    category_id INT,
    amount DECIMAL(15,2) NOT NULL,
    description TEXT,
    notes TEXT,
    transaction_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (account_id) REFERENCES accounts(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE SET NULL,
    INDEX idx_user_transactions (user_id, transaction_date),
    INDEX idx_account_transactions (account_id, transaction_date)
);

-- 預算資料表
CREATE TABLE budgets (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    category_id INT NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    period ENUM('weekly', 'monthly', 'yearly') NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE,
    alert_threshold DECIMAL(3,2) DEFAULT 0.80, -- Alert when 80% spent
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id) ON DELETE CASCADE,
    INDEX idx_user_budgets (user_id, is_active)
);

-- 投資組合表
CREATE TABLE investments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    name VARCHAR(100) NOT NULL,
    type ENUM('stock', 'bond', 'etf', 'mutual_fund', 'crypto', 'other') NOT NULL,
    quantity DECIMAL(15,8) NOT NULL,
    avg_cost_price DECIMAL(15,2) NOT NULL,
    current_price DECIMAL(15,2),
    broker VARCHAR(100),
    purchase_date DATE NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_investments (user_id, is_active)
);

-- 財務目標表
CREATE TABLE financial_goals (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    target_amount DECIMAL(15,2) NOT NULL,
    current_amount DECIMAL(15,2) DEFAULT 0,
    target_date DATE NOT NULL,
    category ENUM('savings', 'debt_payoff', 'investment', 'purchase', 'other') NOT NULL,
    priority ENUM('low', 'medium', 'high') DEFAULT 'medium',
    is_achieved BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定財務應用需求和功能範圍（帳戶管理、交易記錄、預算、投資追蹤）
- [ ] 設計 MySQL 資料庫結構和關係模型
- [ ] 初始化 Flask 專案與虛擬環境設置
- [ ] 配置開發環境（Python, MySQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Flask 基礎架構

- [ ] 設置 Flask 專案結構和藍圖劃分
- [ ] 配置 SQLAlchemy ORM 和資料庫連線
- [ ] 設置 Flask-JWT-Extended 認證系統
- [ ] 配置 Redis 會話快取
- [ ] 設置 Flask-RESTX API 文檔

### Day 3: 用戶與帳戶管理

- [ ] 實現用戶註冊、登入和個人資料管理
- [ ] 創建帳戶管理 API（銀行帳戶、信用卡、投資帳戶）
- [ ] 實現帳戶餘額自動計算和更新機制
- [ ] 添加帳戶類型和機構管理功能
- [ ] 測試用戶和帳戶基本功能

### Day 4: 交易記錄系統

- [ ] 實現交易記錄 API（收入、支出、轉帳）
- [ ] 創建交易分類系統和自定義分類功能
- [ ] 實現交易匯入功能（CSV、OFX、QFX 格式）
- [ ] 添加交易標籤和搜尋功能
- [ ] 測試交易記錄功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Context API 狀態管理
- [ ] 實現登入和認證表單
- [ ] 創建儀表板和導航結構
- [ ] 連接前端與 Flask API

### Day 6: 帳戶與交易介面

- [ ] 實現帳戶列表和餘額顯示
- [ ] 創建交易記錄表單和編輯功能
- [ ] 添加交易分類和標籤管理介面
- [ ] 實現交易搜尋和過濾功能
- [ ] 測試帳戶和交易介面

### Day 7: 預算管理系統

- [ ] 實現預算設定和編輯功能
- [ ] 添加預算追蹤和進度視覺化
- [ ] 實現預算警報和通知機制
- [ ] 添加預算分析和建議功能
- [ ] 測試預算管理系統

### Day 8: 圖表與視覺化

- [ ] 整合 Chart.js 和 D3.js 圖表庫
- [ ] 實現支出趨勢和收入分析圖表
- [ ] 添加帳戶餘額走勢圖
- [ ] 實現預算達成率視覺化
- [ ] 測試圖表功能

### Day 9: 投資組合追蹤

- [ ] 實現投資組合管理功能
- [ ] 添加股票、基金等投資產品追蹤
- [ ] 實現投資收益計算和風險分析
- [ ] 添加投資目標設定和進度追蹤
- [ ] 測試投資功能

### Day 10: 報告與匯出系統

- [ ] 實現財務報告生成（月報、年報）
- [ ] 添加 PDF 和 Excel 匯出功能
- [ ] 實現稅務相關報告功能
- [ ] 添加自定義報告範本
- [ ] 測試報告系統

### Day 11: PWA 功能與離線支援

- [ ] 實現 Service Worker 和快取策略
- [ ] 添加離線交易記錄功能
- [ ] 實現推送通知和提醒功能
- [ ] 添加資料同步機制
- [ ] 測試 PWA 功能

### Day 12: 測試與品質保證

- [ ] 編寫單元測試和整合測試
- [ ] 實現自動化測試管道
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

- Flask-JWT-Extended Token 機制
- 密碼強度驗證和加密儲存（Werkzeug Security）
- API 速率限制和防暴力破解保護
- 安全的會話管理和 Cookie 設定

### 資料安全

- 輸入驗證和 SQL 注入防護
- 敏感資料加密儲存（帳戶號碼、財務資料）
- XSS 和 CSRF 攻擊防護機制
- 資料備份和恢復策略

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- 安全的 API 金鑰管理

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- MySQL 讀寫分離和集群配置方案
- Redis Cluster 擴展策略
- 負載均衡和自動擴展機制

### 功能擴展性

- 外掛系統架構設計
- 第三方服務整合介面（銀行 API、投資平台）
- 多貨幣支援和匯率轉換
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- 熱重載開發環境配置
- 開發工具和調試支援

### 生產環境

- Docker 容器化部署方案
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- 分散式追蹤和日誌聚合
- 錯誤追蹤和警報機制
- 備份策略和災難恢復計劃

## 專案特色功能

1. **智慧型預算管理** - 自動預算建議和智慧支出分析
2. **多帳戶整合管理** - 支援銀行帳戶、信用卡、投資帳戶統一管理
3. **視覺化財務報表** - 豐富的圖表和趨勢分析視覺化展示
4. **投資組合追蹤** - 即時投資收益計算和風險評估
5. **離線財務記錄** - PWA 技術支援離線交易記錄和同步
6. **財務目標追蹤** - 個人財務目標設定和達成進度監控

## 風險評估與應對策略

### 技術風險

- **財務資料準確性** - 實施雙重驗證和稽核機制
- **即時資料同步** - 使用快取策略和優化演算法
- **擴展挑戰** - 採用漸進式擴展和監控機制

### 業務風險

- **資料隱私保護** - 嚴格遵守金融資料保護法規
- **系統穩定性** - 實施高可用性架構和災難恢復計劃
- **用戶體驗** - 提供直觀介面和完整使用文檔

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
