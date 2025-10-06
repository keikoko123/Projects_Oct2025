# Project 12: 社群媒體分析平台 - Apache + Rails + PostgreSQL

## 專案背景與目標

**主題領域：** 社群媒體、數據分析
**專案特色：** 社群媒體監測工具，支援輿情分析、影響者追蹤和內容策略建議。

**專案目標：**

- 建立全面的社群媒體監測系統
- 實現即時輿情分析和趨勢追蹤
- 提供影響者識別和關係網路分析
- 支援內容策略優化和效果評估

## 技術棧詳細規格

```
前端層：React + D3.js + Chart.js
後端層：Ruby on Rails + Sidekiq
資料層：PostgreSQL + Redis (Cache)
背景任務：Sidekiq + Redis
資料分析：Pandas + NumPy (Python服務)
API整合：Twitter API + Facebook Graph API
視覺化：Chart.js + D3.js
機器學習：Scikit-learn (Python服務)
測試：RSpec + Capybara
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React Dashboard│◄──►│    Apache       │◄──►│ Rails API       │
│  + D3.js Charts │    │  (Passenger)    │    │  + Sidekiq      │
│  + Real-time    │    │                 │    │  + ActionCable  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                        ┌─────────────────┐
                        │  PostgreSQL     │
                        │  + PostGIS      │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │  Redis Cluster  │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │ Python ML       │
                        │  + Scikit-learn │
                        └─────────────────┘
```

## 資料庫架構設計

```sql
-- 用戶資料表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    encrypted_password VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    avatar_url VARCHAR(255),
    role VARCHAR(20) DEFAULT 'user',
    organization_id INTEGER,
    api_key VARCHAR(100) UNIQUE,
    api_rate_limit INTEGER DEFAULT 1000,
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id)
);

-- 組織資料表
CREATE TABLE organizations (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    website VARCHAR(255),
    logo_url VARCHAR(255),
    subscription_plan VARCHAR(50) DEFAULT 'basic',
    api_calls_this_month INTEGER DEFAULT 0,
    max_api_calls INTEGER DEFAULT 10000,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 社群媒體帳戶資料表
CREATE TABLE social_accounts (
    id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    platform VARCHAR(20) NOT NULL, -- twitter, facebook, instagram, linkedin, youtube
    account_id VARCHAR(100) NOT NULL, -- Platform-specific account ID
    username VARCHAR(100) NOT NULL,
    display_name VARCHAR(200),
    avatar_url VARCHAR(255),
    access_token_encrypted TEXT,
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMP,
    follower_count INTEGER DEFAULT 0,
    following_count INTEGER DEFAULT 0,
    post_count INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id),
    UNIQUE KEY uk_social_accounts_org_platform (organization_id, platform, account_id),
    INDEX idx_social_accounts_platform (platform),
    INDEX idx_social_accounts_active (is_active)
);

-- 貼文資料表
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    social_account_id INTEGER NOT NULL,
    platform_post_id VARCHAR(100) NOT NULL,
    content TEXT,
    post_type VARCHAR(50), -- text, image, video, link, etc.
    published_at TIMESTAMP NOT NULL,
    url VARCHAR(500),
    media_urls JSONB, -- Array of media URLs
    hashtags JSONB, -- Array of hashtags
    mentions JSONB, -- Array of mentioned users
    location JSONB, -- Geographic location data
    engagement_metrics JSONB, -- likes, shares, comments, etc.
    sentiment_score DECIMAL(3,2), -- -1.0 to 1.0
    sentiment_label VARCHAR(20), -- positive, negative, neutral
    language VARCHAR(10),
    is_original BOOLEAN DEFAULT true,
    parent_post_id INTEGER, -- For replies/retweets
    thread_id INTEGER, -- For grouping related posts
    is_analyzed BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (social_account_id) REFERENCES social_accounts(id),
    FOREIGN KEY (parent_post_id) REFERENCES posts(id),
    INDEX idx_posts_account (social_account_id, published_at),
    INDEX idx_posts_sentiment (sentiment_score),
    INDEX idx_posts_hashtags (USING GIN (hashtags)),
    INDEX idx_posts_published (published_at)
);

-- 影響者資料表
CREATE TABLE influencers (
    id SERIAL PRIMARY KEY,
    social_account_id INTEGER NOT NULL,
    platform VARCHAR(20) NOT NULL,
    username VARCHAR(100) NOT NULL,
    display_name VARCHAR(200),
    avatar_url VARCHAR(255),
    bio TEXT,
    location VARCHAR(100),
    website VARCHAR(255),
    is_verified BOOLEAN DEFAULT false,
    follower_count INTEGER DEFAULT 0,
    following_count INTEGER DEFAULT 0,
    post_count INTEGER DEFAULT 0,
    engagement_rate DECIMAL(5,4), -- Percentage
    influence_score DECIMAL(5,2), -- Calculated influence score
    categories JSONB, -- Array of content categories
    collaboration_rate DECIMAL(10,2), -- Historical collaboration rate
    avg_post_performance JSONB, -- Average performance metrics
    demographics JSONB, -- Age, gender, location distribution
    last_activity_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (social_account_id) REFERENCES social_accounts(id),
    INDEX idx_influencers_platform (platform),
    INDEX idx_influencers_score (influence_score),
    INDEX idx_influencers_followers (follower_count)
);

-- 影響者關係資料表
CREATE TABLE influencer_relationships (
    id SERIAL PRIMARY KEY,
    influencer_id INTEGER NOT NULL,
    related_influencer_id INTEGER NOT NULL,
    relationship_type VARCHAR(50), -- collaboration, mention, similar_audience
    strength_score DECIMAL(3,2), -- 0.0 to 1.0
    interaction_count INTEGER DEFAULT 0,
    last_interaction_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (influencer_id) REFERENCES influencers(id),
    FOREIGN KEY (related_influencer_id) REFERENCES influencers(id),
    UNIQUE KEY uk_influencer_relationships (influencer_id, related_influencer_id),
    CHECK (influencer_id != related_influencer_id)
);

-- 品牌提及資料表
CREATE TABLE brand_mentions (
    id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    post_id INTEGER NOT NULL,
    brand_name VARCHAR(100) NOT NULL,
    sentiment_score DECIMAL(3,2),
    sentiment_label VARCHAR(20),
    context TEXT, -- Surrounding context
    reach INTEGER, -- Potential reach of the mention
    influence_score DECIMAL(5,2), -- Influence of the mentioning account
    is_crisis BOOLEAN DEFAULT false,
    priority VARCHAR(20) DEFAULT 'normal', -- low, normal, high, critical
    assigned_to INTEGER,
    status VARCHAR(20) DEFAULT 'new', -- new, reviewing, responded, resolved
    response TEXT,
    responded_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id),
    FOREIGN KEY (post_id) REFERENCES posts(id),
    FOREIGN KEY (assigned_to) REFERENCES users(id),
    INDEX idx_mentions_organization (organization_id, created_at),
    INDEX idx_mentions_brand (brand_name),
    INDEX idx_mentions_sentiment (sentiment_score),
    INDEX idx_mentions_status (status)
);

-- 競品監測資料表
CREATE TABLE competitor_monitoring (
    id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    competitor_name VARCHAR(100) NOT NULL,
    social_account_id INTEGER,
    keywords JSONB, -- Keywords to monitor
    alert_thresholds JSONB, -- Thresholds for alerts
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id),
    FOREIGN KEY (social_account_id) REFERENCES social_accounts(id),
    INDEX idx_competitor_org (organization_id),
    INDEX idx_competitor_active (is_active)
);

-- 內容分析資料表
CREATE TABLE content_analysis (
    id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL,
    content_category VARCHAR(50), -- news, promotion, engagement, etc.
    topics JSONB, -- Extracted topics
    entities JSONB, -- Named entities (people, organizations, locations)
    keywords JSONB, -- Important keywords
    readability_score DECIMAL(5,2),
    tone VARCHAR(20), -- formal, casual, professional, etc.
    language_complexity VARCHAR(20), -- simple, moderate, complex
    call_to_action BOOLEAN DEFAULT false,
    has_questions BOOLEAN DEFAULT false,
    has_emojis BOOLEAN DEFAULT false,
    has_hashtags BOOLEAN DEFAULT false,
    has_mentions BOOLEAN DEFAULT false,
    media_count INTEGER DEFAULT 0,
    link_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id),
    INDEX idx_analysis_post (post_id),
    INDEX idx_analysis_category (content_category)
);

-- 趨勢分析資料表
CREATE TABLE trends (
    id SERIAL PRIMARY KEY,
    keyword VARCHAR(100) NOT NULL,
    platform VARCHAR(20) NOT NULL,
    trend_score DECIMAL(5,2) NOT NULL,
    mention_count INTEGER NOT NULL,
    unique_authors INTEGER DEFAULT 0,
    sentiment_distribution JSONB, -- positive, negative, neutral counts
    peak_date DATE,
    trend_direction VARCHAR(10), -- rising, falling, stable
    related_keywords JSONB,
    demographics JSONB, -- Age and gender distribution
    geographic_distribution JSONB,
    started_at TIMESTAMP,
    ended_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_trends_keyword (keyword, platform),
    INDEX idx_trends_score (trend_score),
    INDEX idx_trends_active (is_active)
);

-- 報告資料表
CREATE TABLE reports (
    id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    report_type VARCHAR(50) NOT NULL, -- daily, weekly, monthly, custom
    title VARCHAR(200) NOT NULL,
    date_range_start DATE NOT NULL,
    date_range_end DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'generating', -- generating, completed, failed
    file_path VARCHAR(255),
    file_size INTEGER,
    download_count INTEGER DEFAULT 0,
    parameters JSONB, -- Report parameters
    generated_by INTEGER,
    generated_at TIMESTAMP,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id),
    FOREIGN KEY (generated_by) REFERENCES users(id),
    INDEX idx_reports_organization (organization_id, created_at),
    INDEX idx_reports_type (report_type),
    INDEX idx_reports_status (status)
);

-- 機器學習模型資料表
CREATE TABLE ml_models (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    model_type VARCHAR(50) NOT NULL, -- sentiment, topic, influence, etc.
    version VARCHAR(20) NOT NULL,
    algorithm VARCHAR(50),
    training_data_size INTEGER,
    accuracy DECIMAL(5,4),
    precision DECIMAL(5,4),
    recall DECIMAL(5,4),
    f1_score DECIMAL(5,4),
    parameters JSONB,
    model_file_path VARCHAR(255),
    is_active BOOLEAN DEFAULT true,
    trained_by INTEGER,
    trained_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (trained_by) REFERENCES users(id),
    INDEX idx_models_type (model_type),
    INDEX idx_models_active (is_active)
);

-- 預測結果資料表
CREATE TABLE predictions (
    id SERIAL PRIMARY KEY,
    model_id INTEGER NOT NULL,
    target_type VARCHAR(50) NOT NULL, -- post, trend, influencer, etc.
    target_id INTEGER NOT NULL,
    prediction_value DECIMAL(10,4),
    confidence_score DECIMAL(3,2),
    prediction_date DATE,
    actual_value DECIMAL(10,4),
    is_correct BOOLEAN,
    evaluated_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (model_id) REFERENCES ml_models(id),
    INDEX idx_predictions_model (model_id, created_at),
    INDEX idx_predictions_target (target_type, target_id)
);

-- API 使用記錄資料表
CREATE TABLE api_usage_logs (
    id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    user_id INTEGER,
    endpoint VARCHAR(255) NOT NULL,
    method VARCHAR(10) NOT NULL,
    response_code INTEGER,
    response_time_ms INTEGER,
    request_size_bytes INTEGER,
    response_size_bytes INTEGER,
    ip_address INET,
    user_agent TEXT,
    requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_usage_org (organization_id, requested_at),
    INDEX idx_usage_endpoint (endpoint),
    INDEX idx_usage_date (requested_at)
);

-- 警報規則資料表
CREATE TABLE alert_rules (
    id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    rule_type VARCHAR(50) NOT NULL, -- keyword, sentiment, volume, influencer
    conditions JSONB NOT NULL,
    actions JSONB NOT NULL, -- email, webhook, dashboard notification
    is_active BOOLEAN DEFAULT true,
    last_triggered_at TIMESTAMP,
    trigger_count INTEGER DEFAULT 0,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(id),
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_alerts_org (organization_id),
    INDEX idx_alerts_active (is_active)
);

-- 警報記錄資料表
CREATE TABLE alert_logs (
    id SERIAL PRIMARY KEY,
    alert_rule_id INTEGER NOT NULL,
    triggered_by_type VARCHAR(50), -- post, trend, mention, etc.
    triggered_by_id INTEGER,
    alert_data JSONB,
    notification_sent BOOLEAN DEFAULT false,
    resolved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (alert_rule_id) REFERENCES alert_rules(id),
    INDEX idx_alert_logs_rule (alert_rule_id, created_at)
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定社群媒體分析系統需求和功能範圍（監測、分析、報告、警報）
- [ ] 設計 PostgreSQL 資料結構和分析模型
- [ ] 初始化 Ruby on Rails 專案與環境設置
- [ ] 配置開發環境（Ruby, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Rails 基礎架構

- [ ] 設置 Rails 專案結構和 MVC 架構
- [ ] 配置 PostgreSQL 和 ActiveRecord
- [ ] 設置 Devise 認證系統
- [ ] 配置 Sidekiq 背景任務處理
- [ ] 設置 ActionCable 即時通訊

### Day 3: 用戶與組織管理

- [ ] 實現多組織架構和用戶管理
- [ ] 創建組織設定和權限系統
- [ ] 實現 API 金鑰管理和速率限制
- [ ] 添加組織統計和使用量追蹤
- [ ] 測試用戶和組織功能

### Day 4: 社群媒體整合系統

- [ ] 實現社群媒體 API 整合（Twitter, Facebook）
- [ ] 創建帳戶連線和權杖管理
- [ ] 實現資料擷取和同步機制
- [ ] 添加錯誤處理和重試邏輯
- [ ] 測試社群媒體整合

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 D3.js 和 Chart.js 視覺化庫
- [ ] 實現登入和認證表單
- [ ] 創建儀表板和導航結構
- [ ] 連接前端與 Rails API

### Day 6: 資料收集與處理系統

- [ ] 實現貼文資料收集和儲存
- [ ] 創建資料清理和標準化處理
- [ ] 添加即時資料串流處理
- [ ] 實現資料快取和效能優化
- [ ] 測試資料收集系統

### Day 7: 情感分析系統

- [ ] 實現情感分析演算法整合
- [ ] 創建情感標註和訓練資料管理
- [ ] 添加情感趨勢分析和視覺化
- [ ] 實現情感警報和危機監測
- [ ] 測試情感分析功能

### Day 8: 影響者分析系統

- [ ] 實現影響者識別和評分演算法
- [ ] 創建影響者關係網路分析
- [ ] 添加影響者合作機會識別
- [ ] 實現影響者成效追蹤和報告
- [ ] 測試影響者分析功能

### Day 9: 趨勢分析系統

- [ ] 實現趨勢偵測和追蹤演算法
- [ ] 創建趨勢視覺化和預測功能
- [ ] 添加主題分析和內容分類
- [ ] 實現趨勢警報和通知系統
- [ ] 測試趨勢分析功能

### Day 10: 報告與視覺化系統

- [ ] 實現自動報告生成系統
- [ ] 創建互動式圖表和儀表板
- [ ] 添加報告排程和訂閱功能
- [ ] 實現報告匯出和分享功能
- [ ] 測試報告系統

### Day 11: 機器學習整合系統

- [ ] 整合 Python ML 服務和模型
- [ ] 實現預測分析和建議系統
- [ ] 創建模型訓練和評估工具
- [ ] 添加智慧警報和異常偵測
- [ ] 測試機器學習功能

### Day 12: 測試與品質保證

- [ ] 編寫 RSpec 單元測試和整合測試
- [ ] 實現 Capybara 瀏覽器測試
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

- Devise 認證系統整合
- API 金鑰驗證和速率限制
- 多組織資料隔離和訪問控制
- 安全的 OAuth 整合和權杖管理

### 資料安全

- 輸入驗證和 SQL 注入防護
- 敏感資料加密儲存（API 權杖、使用者資料）
- 資料備份和災難恢復策略
- 稽核日誌和資料訪問追蹤

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- API 濫用防護和監測

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置
- Redis Cluster 水平擴展策略
- 機器學習服務獨立擴展

### 功能擴展性

- 外掛系統架構設計
- 多社群媒體平台支援擴展
- 進階分析演算法整合介面
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- 本地 PostgreSQL 和 Redis 環境
- 開發工具和熱重載配置

### 生產環境

- AWS EC2 和 RDS 雲端部署
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- PostgreSQL 和 Redis 監控工具
- 機器學習服務監控和日誌
- 備份策略和災難恢復計劃

## 專案特色功能

1. **即時輿情監測** - 多平台社群媒體即時監測和警報系統
2. **智慧影響者分析** - AI 驅動的影響者識別和關係網路分析
3. **預測趨勢分析** - 機器學習預測熱門趨勢和內容機會
4. **危機管理工具** - 即時危機偵測和回應建議系統
5. **跨平台整合分析** - 多社群媒體平台的統一分析視圖
6. **自訂報告系統** - 彈性報告產生器和自動化排程功能

## 風險評估與應對策略

### 技術風險

- **API 速率限制** - 實施智慧佇列和批次處理機制
- **資料品質問題** - 多重驗證和資料清理演算法
- **機器學習準確性** - 持續模型訓練和驗證機制

### 業務風險

- **資料隱私合規** - 嚴格遵守社群媒體平台政策和資料法規
- **系統可用性** - 實施高可用性架構和備份恢復計劃
- **用戶資料安全** - 多層安全防護和加密機制

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
