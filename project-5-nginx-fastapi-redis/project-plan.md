# Project 5: 即時股票交易模擬平台 - Nginx + FastAPI + Redis

## 專案背景與目標

**主題領域：** 金融教育、模擬交易
**專案特色：** 高頻交易模擬系統，利用 Redis 快取實現即時市場數據更新和快速訂單處理。

**專案目標：**

- 提供逼真的股票交易模擬環境
- 實現高頻即時市場數據更新
- 支援複雜的交易策略和風險管理
- 提供詳細的交易分析和績效報告

## 技術棧詳細規格

```
前端層：React + Redux Toolkit + TradingView
後端層：FastAPI + AsyncPG + Redis
即時資料：WebSocket + Redis Pub/Sub
非同步任務：Celery + Redis Broker
資料序列化：Pydantic + orjson
API文件：FastAPI自動生成
監控：Prometheus + Grafana
測試：pytest-asyncio + httpx
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React Client   │◄──►│     Nginx       │◄──►│  FastAPI Server │
│  + WebSocket    │    │  (Load Balancer)│    │  + WebSocket    │
│  + TradingView  │    │                 │    │  + Async Endpoints│
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                        ┌─────────────────┐
                        │ Redis Cluster   │
                        │  + Pub/Sub      │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │  PostgreSQL     │
                        │  + TimescaleDB  │
                        └─────────────────┘
```

## 資料庫架構設計

```sql
-- 用戶資料表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    avatar_url VARCHAR(255),
    account_balance DECIMAL(15,2) DEFAULT 100000.00, -- 模擬帳戶餘額
    total_pnl DECIMAL(15,2) DEFAULT 0.00,
    risk_tolerance ENUM('low', 'medium', 'high') DEFAULT 'medium',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 股票資料表
CREATE TABLE stocks (
    id SERIAL PRIMARY KEY,
    symbol VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    sector VARCHAR(100),
    industry VARCHAR(100),
    market_cap BIGINT,
    current_price DECIMAL(15,2) NOT NULL,
    previous_close DECIMAL(15,2),
    volume BIGINT DEFAULT 0,
    average_volume BIGINT,
    bid_price DECIMAL(15,2),
    ask_price DECIMAL(15,2),
    bid_size INTEGER,
    ask_size INTEGER,
    price_change DECIMAL(15,2),
    price_change_percent DECIMAL(8,4),
    day_high DECIMAL(15,2),
    day_low DECIMAL(15,2),
    year_high DECIMAL(15,2),
    year_low DECIMAL(15,2),
    pe_ratio DECIMAL(10,2),
    dividend_yield DECIMAL(6,4),
    beta DECIMAL(6,4),
    is_active BOOLEAN DEFAULT true,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_symbol (symbol),
    INDEX idx_sector (sector)
);

-- 訂單資料表
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    stock_id INTEGER NOT NULL,
    order_type ENUM('market', 'limit', 'stop', 'stop_limit') NOT NULL,
    side ENUM('buy', 'sell') NOT NULL,
    quantity INTEGER NOT NULL,
    price DECIMAL(15,2), -- NULL for market orders
    stop_price DECIMAL(15,2), -- For stop orders
    limit_price DECIMAL(15,2), -- For limit orders
    status ENUM('pending', 'partial', 'filled', 'cancelled', 'rejected') DEFAULT 'pending',
    filled_quantity INTEGER DEFAULT 0,
    remaining_quantity INTEGER NOT NULL,
    average_fill_price DECIMAL(15,2),
    fees DECIMAL(10,2) DEFAULT 0,
    order_date TIMESTAMP NOT NULL,
    executed_date TIMESTAMP,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (stock_id) REFERENCES stocks(id) ON DELETE CASCADE,
    INDEX idx_user_orders (user_id, status),
    INDEX idx_stock_orders (stock_id, order_date)
);

-- 交易記錄表
CREATE TABLE trades (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    order_id INTEGER NOT NULL,
    stock_id INTEGER NOT NULL,
    side ENUM('buy', 'sell') NOT NULL,
    quantity INTEGER NOT NULL,
    price DECIMAL(15,2) NOT NULL,
    fees DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    trade_date TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (stock_id) REFERENCES stocks(id) ON DELETE CASCADE,
    INDEX idx_user_trades (user_id, trade_date),
    INDEX idx_stock_trades (stock_id, trade_date)
);

-- 投資組合資料表
CREATE TABLE portfolios (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    stock_id INTEGER NOT NULL,
    quantity INTEGER NOT NULL,
    average_cost DECIMAL(15,2) NOT NULL,
    current_price DECIMAL(15,2) NOT NULL,
    total_cost DECIMAL(15,2) NOT NULL,
    market_value DECIMAL(15,2) NOT NULL,
    unrealized_pnl DECIMAL(15,2) NOT NULL,
    realized_pnl DECIMAL(15,2) DEFAULT 0,
    total_return DECIMAL(15,2) NOT NULL,
    total_return_percent DECIMAL(8,4) NOT NULL,
    as_of_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (stock_id) REFERENCES stocks(id) ON DELETE CASCADE,
    INDEX idx_user_portfolio (user_id, as_of_date),
    UNIQUE KEY unique_user_stock_date (user_id, stock_id, as_of_date)
);

-- 市場價格歷史表 (TimescaleDB)
CREATE TABLE stock_prices (
    time TIMESTAMPTZ NOT NULL,
    stock_id INTEGER NOT NULL,
    symbol VARCHAR(20) NOT NULL,
    price DECIMAL(15,2) NOT NULL,
    volume INTEGER NOT NULL,
    bid_price DECIMAL(15,2),
    ask_price DECIMAL(15,2),
    spread DECIMAL(15,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
-- 將時間設為超級表分割鍵
SELECT create_hypertable('stock_prices', 'time');

-- 市場數據快取表 (Redis)
-- 用於存儲即時市場數據和快速查詢
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定交易平台需求和功能範圍（即時數據、高頻交易、風險管理）
- [ ] 設計 PostgreSQL + TimescaleDB 資料庫結構
- [ ] 初始化 FastAPI 專案與虛擬環境設置
- [ ] 配置開發環境（Python, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: FastAPI 基礎架構

- [ ] 設置 FastAPI 專案結構和非同步配置
- [ ] 配置 SQLAlchemy Async 和資料庫連線
- [ ] 設置 Pydantic 模型和資料驗證
- [ ] 配置 Redis 和即時數據快取
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與帳戶管理

- [ ] 實現用戶註冊、登入和個人資料管理
- [ ] 創建模擬帳戶和餘額管理系統
- [ ] 實現風險設定和交易限制功能
- [ ] 添加用戶權限和角色管理
- [ ] 測試用戶和帳戶基本功能

### Day 4: 市場數據系統

- [ ] 實現股票資料管理和即時更新
- [ ] 創建市場數據獲取和快取機制
- [ ] 實現價格歷史記錄和趨勢分析
- [ ] 添加市場新聞和公告整合
- [ ] 測試市場數據功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Redux Toolkit 狀態管理
- [ ] 整合 TradingView 圖表組件
- [ ] 實現即時 WebSocket 連線
- [ ] 連接前端與 FastAPI

### Day 6: 交易介面開發

- [ ] 實現股票搜尋和篩選功能
- [ ] 創建即時價格顯示和圖表
- [ ] 實現買賣訂單表單和驗證
- [ ] 添加訂單類型選擇（市價、限價、停損）
- [ ] 測試交易介面功能

### Day 7: 訂單處理系統

- [ ] 實現訂單創建和處理引擎
- [ ] 添加訂單匹配和執行邏輯
- [ ] 實現訂單狀態追蹤和通知
- [ ] 添加訂單歷史和查詢功能
- [ ] 測試訂單處理系統

### Day 8: 即時交易功能

- [ ] 實現 WebSocket 即時數據推送
- [ ] 添加即時訂單狀態更新
- [ ] 實現即時投資組合價值計算
- [ ] 添加市場深度和成交量顯示
- [ ] 測試即時交易功能

### Day 9: 風險管理系統

- [ ] 實現風險限制和警報機制
- [ ] 添加保證金計算和強制平倉
- [ ] 實現交易量限制和頻率控制
- [ ] 添加風險報告和分析功能
- [ ] 測試風險管理系統

### Day 10: 投資組合分析

- [ ] 實現投資組合追蹤和計算
- [ ] 添加盈虧分析和績效指標
- [ ] 實現投資組合視覺化和報告
- [ ] 添加投資策略回測功能
- [ ] 測試投資組合功能

### Day 11: 高級交易功能

- [ ] 實現進階訂單類型（停損、移動停損）
- [ ] 添加技術指標和圖表分析
- [ ] 實現交易策略自動化框架
- [ ] 添加市場情緒分析整合
- [ ] 測試高級交易功能

### Day 12: 測試與品質保證

- [ ] 編寫非同步單元測試和整合測試
- [ ] 實現自動化測試管道
- [ ] 進行效能和壓力測試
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

- JWT Token 非同步驗證機制
- 密碼強度驗證和加密儲存
- API 速率限制和防暴力破解保護
- 基於角色的交易權限控制

### 資料安全

- 輸入驗證和 SQL 注入防護
- 敏感資料加密儲存（交易記錄、帳戶資訊）
- XSS 和 CSRF 攻擊防護機制
- 交易資料完整性和稽核追蹤

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- WebSocket 連線安全驗證

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置
- Redis Cluster 水平擴展策略
- 非同步任務處理和訊息佇列

### 功能擴展性

- 外掛系統架構設計
- 第三方數據源整合介面
- 多市場和多貨幣支援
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

1. **高頻即時交易** - 亞秒級訂單處理和市場數據更新
2. **專業交易工具** - 整合 TradingView 圖表和技術指標
3. **智慧風險管理** - 即時風險監控和自動風險控制
4. **策略回測系統** - 歷史數據回測和策略優化工具
5. **社交交易功能** - 跟單交易和策略分享社區
6. **行動交易支援** - 響應式設計和移動端優化

## 風險評估與應對策略

### 技術風險

- **即時數據處理** - 使用 Redis 和優化演算法確保低延遲
- **交易資料一致性** - 實施分散式鎖和事務機制
- **擴展挑戰** - 採用事件驅動架構和自動擴展機制

### 業務風險

- **市場數據準確性** - 多數據源驗證和品質檢查機制
- **系統穩定性** - 實施高可用性架構和災難恢復計劃
- **監管合規** - 嚴格遵守金融監管要求和稽核標準

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
