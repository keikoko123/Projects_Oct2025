# Project 23: 社群媒體分析平台 - Apache + Rails + PostgreSQL

## 專案背景與目標

**主題領域：** 社群媒體分析、商業智慧
**專案特色：** 智慧社群媒體監測和分析平台，支援多平台資料收集和深入分析。

**專案目標：**

- 建立全面的社群媒體監測生態系統
- 實現多平台資料收集和整合分析
- 提供即時洞察和趨勢預測功能
- 支援品牌聲譽和競品分析管理

## 技術棧詳細規格

```
前端層：React + Redux + D3.js + Chart.js
後端層：Ruby + Rails + PostgreSQL
快取層：Redis + Memcached
搜尋功能：Elasticsearch + PostgreSQL Full-text
機器學習：Python + Scikit-learn + TensorFlow
資料視覺化：D3.js + Chart.js + Tableau
測試：RSpec + Capybara + Selenium
監控：Prometheus + Grafana + New Relic
CI/CD：GitHub Actions + Capistrano
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React Admin    │◄──►│    Apache       │◄──►│ Rails Server    │
│  + D3.js Charts │    │  (Load Balancer)│    │  + REST API     │
│  + Real-time    │    │                 │    │  + Background Jobs│
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                └───────────────────────┼─────────────────┐
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │  PostgreSQL     │      │
                                             │  + PostGIS      │      │
                                             └─────────────────┘      │
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │  Elasticsearch  │◄─────┘
                                             └─────────────────┘
```

## 資料庫架構設計

```sql
-- 組織資料表
CREATE TABLE organizations (
    organization_id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    website VARCHAR(255),
    logo_url VARCHAR(255),
    domain VARCHAR(100) UNIQUE,
    subscription_plan VARCHAR(50) DEFAULT 'enterprise',
    max_users INTEGER DEFAULT 50,
    max_monitored_accounts INTEGER DEFAULT 100,
    settings JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_orgs_slug (slug),
    INDEX idx_orgs_domain (domain)
);

-- 用戶資料表
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    display_name VARCHAR(100),
    avatar_url VARCHAR(255),
    bio TEXT,
    timezone VARCHAR(50) DEFAULT 'UTC',
    language VARCHAR(10) DEFAULT 'en',
    job_title VARCHAR(100),
    department VARCHAR(100),
    role VARCHAR(20) DEFAULT 'analyst', -- admin, manager, analyst, viewer
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, pending
    email_verified BOOLEAN DEFAULT false,
    phone_verified BOOLEAN DEFAULT false,
    two_factor_enabled BOOLEAN DEFAULT false,
    two_factor_secret VARCHAR(100),
    last_login_at TIMESTAMP,
    preferences JSONB,
    notification_settings JSONB,
    api_access_token VARCHAR(255),
    api_rate_limit INTEGER DEFAULT 1000,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_users_org (organization_id),
    INDEX idx_users_email (email),
    INDEX idx_users_role (role),
    INDEX idx_users_status (status)
);

-- 社群媒體帳戶資料表
CREATE TABLE social_accounts (
    account_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    platform VARCHAR(50) NOT NULL, -- twitter, facebook, instagram, linkedin, youtube, tiktok
    account_handle VARCHAR(100) NOT NULL,
    account_name VARCHAR(200),
    account_id_external VARCHAR(100), -- Platform-specific account ID
    access_token_encrypted VARCHAR(500),
    refresh_token_encrypted VARCHAR(500),
    token_expires_at TIMESTAMP,
    profile_image_url VARCHAR(255),
    follower_count INTEGER DEFAULT 0,
    following_count INTEGER DEFAULT 0,
    posts_count INTEGER DEFAULT 0,
    is_verified BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMP,
    sync_status VARCHAR(20) DEFAULT 'success', -- success, error, in_progress
    sync_error TEXT,
    settings JSONB,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_accounts_org (organization_id),
    INDEX idx_accounts_platform (platform),
    INDEX idx_accounts_handle (account_handle),
    INDEX idx_accounts_active (is_active)
);

-- 貼文資料表
CREATE TABLE posts (
    post_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    account_id INTEGER NOT NULL,
    post_id_external VARCHAR(100), -- Platform-specific post ID
    platform VARCHAR(50) NOT NULL,
    post_type VARCHAR(50), -- post, tweet, photo, video, story, reel
    content TEXT,
    media_urls JSON,
    media_type VARCHAR(50), -- image, video, carousel, album
    post_url VARCHAR(500),
    published_at TIMESTAMP,
    collected_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    likes_count INTEGER DEFAULT 0,
    comments_count INTEGER DEFAULT 0,
    shares_count INTEGER DEFAULT 0,
    reactions JSON, -- Platform-specific reactions
    hashtags JSON,
    mentions JSON,
    location JSON,
    language VARCHAR(10),
    sentiment_score DECIMAL(3,2), -- -1.0 to 1.0
    sentiment_label VARCHAR(20), -- positive, negative, neutral
    topics JSON, -- AI-extracted topics
    entities JSON, -- Named entities (people, organizations, locations)
    engagement_rate DECIMAL(8,4),
    reach INTEGER DEFAULT 0,
    impressions INTEGER DEFAULT 0,
    clicks INTEGER DEFAULT 0,
    is_analyzed BOOLEAN DEFAULT false,
    analyzed_at TIMESTAMP,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (account_id) REFERENCES social_accounts(account_id),
    INDEX idx_posts_org (organization_id, published_at),
    INDEX idx_posts_account (account_id, published_at),
    INDEX idx_posts_platform (platform),
    INDEX idx_posts_sentiment (sentiment_score),
    INDEX idx_posts_engagement (engagement_rate)
);

-- 評論資料表
CREATE TABLE comments (
    comment_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    post_id INTEGER NOT NULL,
    comment_id_external VARCHAR(100),
    platform VARCHAR(50) NOT NULL,
    author_handle VARCHAR(100),
    author_name VARCHAR(200),
    content TEXT NOT NULL,
    published_at TIMESTAMP,
    likes_count INTEGER DEFAULT 0,
    replies_count INTEGER DEFAULT 0,
    sentiment_score DECIMAL(3,2),
    sentiment_label VARCHAR(20),
    is_reply BOOLEAN DEFAULT false,
    parent_comment_id INTEGER,
    language VARCHAR(10),
    is_analyzed BOOLEAN DEFAULT false,
    analyzed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (post_id) REFERENCES posts(post_id),
    FOREIGN KEY (parent_comment_id) REFERENCES comments(comment_id),
    INDEX idx_comments_org (organization_id, published_at),
    INDEX idx_comments_post (post_id, published_at),
    INDEX idx_comments_sentiment (sentiment_score)
);

-- 社群媒體分析資料表
CREATE TABLE social_analytics (
    analytics_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    account_id INTEGER,
    analysis_date DATE NOT NULL,
    platform VARCHAR(50),
    metric_type VARCHAR(50) NOT NULL, -- followers, engagement, reach, impressions
    metric_value DECIMAL(15,2) NOT NULL,
    previous_value DECIMAL(15,2),
    change_percentage DECIMAL(8,2),
    change_direction VARCHAR(10), -- increase, decrease, stable
    metadata JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (account_id) REFERENCES social_accounts(account_id),
    INDEX idx_analytics_org (organization_id, analysis_date),
    INDEX idx_analytics_account (account_id, analysis_date),
    INDEX idx_analytics_metric (metric_type, analysis_date)
);

-- 品牌監測資料表
CREATE TABLE brand_monitoring (
    monitoring_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    brand_name VARCHAR(100) NOT NULL,
    keywords JSON NOT NULL, -- Array of keywords to monitor
    platforms JSON NOT NULL, -- Array of platforms to monitor
    is_active BOOLEAN DEFAULT true,
    alert_threshold INTEGER DEFAULT 10, -- Minimum mentions to trigger alert
    last_check_at TIMESTAMP,
    total_mentions INTEGER DEFAULT 0,
    positive_mentions INTEGER DEFAULT 0,
    negative_mentions INTEGER DEFAULT 0,
    neutral_mentions INTEGER DEFAULT 0,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_monitoring_org (organization_id),
    INDEX idx_monitoring_brand (brand_name),
    INDEX idx_monitoring_active (is_active)
);

-- 競品分析資料表
CREATE TABLE competitor_analysis (
    analysis_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    competitor_name VARCHAR(200) NOT NULL,
    competitor_website VARCHAR(255),
    social_accounts JSON, -- Array of competitor social accounts
    industry VARCHAR(100),
    company_size VARCHAR(20), -- startup, small, medium, large, enterprise
    analysis_frequency VARCHAR(20) DEFAULT 'daily', -- hourly, daily, weekly, monthly
    is_active BOOLEAN DEFAULT true,
    last_analysis_at TIMESTAMP,
    followers_growth DECIMAL(8,2),
    engagement_rate DECIMAL(8,4),
    content_strategy JSON,
    strengths JSON,
    weaknesses JSON,
    opportunities JSON,
    threats JSON,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_competitor_org (organization_id),
    INDEX idx_competitor_name (competitor_name)
);

-- 影響者資料表
CREATE TABLE influencers (
    influencer_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    platform VARCHAR(50) NOT NULL,
    handle VARCHAR(100) NOT NULL,
    display_name VARCHAR(200),
    profile_url VARCHAR(500),
    profile_image_url VARCHAR(255),
    follower_count INTEGER NOT NULL,
    following_count INTEGER,
    posts_count INTEGER,
    engagement_rate DECIMAL(8,4),
    category VARCHAR(100), -- fashion, tech, food, travel, etc.
    location VARCHAR(100),
    language VARCHAR(10),
    is_verified BOOLEAN DEFAULT false,
    collaboration_rate DECIMAL(15,2), -- Cost per collaboration
    contact_email VARCHAR(100),
    contact_phone VARCHAR(20),
    notes TEXT,
    tags JSON,
    relevance_score DECIMAL(3,2), -- 0.0 to 1.0
    is_active BOOLEAN DEFAULT true,
    last_updated TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_influencers_org (organization_id),
    INDEX idx_influencers_platform (platform),
    INDEX idx_influencers_category (category),
    INDEX idx_influencers_relevance (relevance_score)
);

-- 影響者活動資料表
CREATE TABLE influencer_activities (
    activity_id SERIAL PRIMARY KEY,
    influencer_id INTEGER NOT NULL,
    activity_type VARCHAR(50) NOT NULL, -- post, story, collaboration, mention
    platform VARCHAR(50) NOT NULL,
    content_url VARCHAR(500),
    content TEXT,
    published_at TIMESTAMP,
    engagement_metrics JSON,
    brand_mentions JSON,
    collaboration_value DECIMAL(15,2),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (influencer_id) REFERENCES influencers(influencer_id),
    INDEX idx_influencer_activities_influencer (influencer_id, published_at),
    INDEX idx_influencer_activities_type (activity_type),
    INDEX idx_influencer_activities_platform (platform)
);

-- 危機監測資料表
CREATE TABLE crisis_monitoring (
    crisis_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    crisis_name VARCHAR(200) NOT NULL,
    description TEXT,
    severity VARCHAR(20) DEFAULT 'medium', -- low, medium, high, critical
    status VARCHAR(20) DEFAULT 'monitoring', -- monitoring, active, resolved, false_alarm
    trigger_keywords JSON,
    affected_accounts JSON,
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    peak_mention_count INTEGER,
    total_negative_mentions INTEGER,
    response_strategy TEXT,
    response_actions JSON,
    resolution_notes TEXT,
    created_by INTEGER NOT NULL,
    resolved_by INTEGER,
    resolved_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (resolved_by) REFERENCES users(user_id),
    INDEX idx_crisis_org (organization_id),
    INDEX idx_crisis_severity (severity),
    INDEX idx_crisis_status (status)
);

-- 報告資料表
CREATE TABLE reports (
    report_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    report_name VARCHAR(200) NOT NULL,
    report_type VARCHAR(50) NOT NULL, -- overview, performance, competitor, influencer, crisis
    description TEXT,
    date_range_start DATE NOT NULL,
    date_range_end DATE NOT NULL,
    parameters JSON,
    data JSON, -- Report data and metrics
    charts JSON, -- Chart configurations
    status VARCHAR(20) DEFAULT 'generated', -- generated, scheduled, failed
    generated_at TIMESTAMP,
    generated_by INTEGER,
    file_url VARCHAR(255), -- PDF/Excel export URL
    is_scheduled BOOLEAN DEFAULT false,
    schedule_frequency VARCHAR(20), -- daily, weekly, monthly
    next_run_date DATE,
    recipients JSON, -- Email recipients for scheduled reports
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (generated_by) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_reports_org (organization_id),
    INDEX idx_reports_type (report_type),
    INDEX idx_reports_scheduled (is_scheduled, next_run_date)
);

-- 儀表板資料表
CREATE TABLE dashboards (
    dashboard_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    user_id INTEGER,
    dashboard_name VARCHAR(100) NOT NULL,
    dashboard_type VARCHAR(20) DEFAULT 'personal', -- personal, team, executive
    layout JSON, -- Widget positions and sizes
    widgets JSON, -- Array of dashboard widgets
    filters JSON, -- Default filters
    refresh_interval INTEGER DEFAULT 300, -- Seconds
    is_default BOOLEAN DEFAULT false,
    is_public BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_dashboards_org (organization_id),
    INDEX idx_dashboards_user (user_id),
    INDEX idx_dashboards_type (dashboard_type)
);

-- 儀表板小工具資料表
CREATE TABLE dashboard_widgets (
    widget_id SERIAL PRIMARY KEY,
    dashboard_id INTEGER NOT NULL,
    widget_type VARCHAR(50) NOT NULL, -- line_chart, bar_chart, pie_chart, metric_card, etc.
    widget_title VARCHAR(100) NOT NULL,
    data_source VARCHAR(50), -- posts, analytics, competitors, influencers
    configuration JSON, -- Widget-specific settings
    position_x INTEGER DEFAULT 0,
    position_y INTEGER DEFAULT 0,
    width INTEGER DEFAULT 4,
    height INTEGER DEFAULT 3,
    refresh_rate INTEGER DEFAULT 300, -- Seconds
    is_visible BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (dashboard_id) REFERENCES dashboards(dashboard_id),
    INDEX idx_widgets_dashboard (dashboard_id),
    INDEX idx_widgets_type (widget_type)
);

-- 情緒分析資料表
CREATE TABLE sentiment_analysis (
    analysis_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    content_type VARCHAR(20) NOT NULL, -- post, comment, mention
    content_id INTEGER NOT NULL,
    platform VARCHAR(50) NOT NULL,
    sentiment_score DECIMAL(3,2) NOT NULL, -- -1.0 to 1.0
    sentiment_label VARCHAR(20) NOT NULL, -- very_positive, positive, neutral, negative, very_negative
    confidence_score DECIMAL(3,2), -- 0.0 to 1.0
    emotions JSON, -- joy, anger, fear, sadness, etc.
    topics JSON, -- Main topics discussed
    entities JSON, -- Named entities mentioned
    analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    model_version VARCHAR(20),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_sentiment_org (organization_id, analyzed_at),
    INDEX idx_sentiment_content (content_type, content_id),
    INDEX idx_sentiment_score (sentiment_score),
    INDEX idx_sentiment_label (sentiment_label)
);

-- 主題分析資料表
CREATE TABLE topic_analysis (
    topic_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    topic_name VARCHAR(100) NOT NULL,
    topic_keywords JSON NOT NULL,
    platform VARCHAR(50),
    relevance_score DECIMAL(3,2), -- 0.0 to 1.0
    mention_count INTEGER DEFAULT 0,
    trend_direction VARCHAR(10), -- rising, falling, stable
    trend_strength DECIMAL(3,2), -- 0.0 to 1.0
    first_mentioned_at TIMESTAMP,
    last_mentioned_at TIMESTAMP,
    related_topics JSON,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_topics_org (organization_id),
    INDEX idx_topics_relevance (relevance_score),
    INDEX idx_topics_trend (trend_direction)
);

-- 內容分類資料表
CREATE TABLE content_categories (
    category_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    category_name VARCHAR(100) NOT NULL,
    parent_category_id INTEGER,
    description TEXT,
    color VARCHAR(7), -- Hex color for UI
    icon VARCHAR(50),
    keywords JSON,
    is_system BOOLEAN DEFAULT false, -- System vs user-defined
    usage_count INTEGER DEFAULT 0,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_category_id) REFERENCES content_categories(category_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_categories_org (organization_id),
    INDEX idx_categories_parent (parent_category_id)
);

-- 內容分類關聯資料表
CREATE TABLE content_category_associations (
    association_id SERIAL PRIMARY KEY,
    content_type VARCHAR(20) NOT NULL, -- post, comment, account
    content_id INTEGER NOT NULL,
    category_id INTEGER NOT NULL,
    confidence_score DECIMAL(3,2), -- AI confidence in classification
    assigned_by VARCHAR(20) DEFAULT 'system', -- system, manual
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES content_categories(category_id),
    INDEX idx_category_associations_content (content_type, content_id),
    INDEX idx_category_associations_category (category_id)
);

-- 警報規則資料表
CREATE TABLE alert_rules (
    rule_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    rule_name VARCHAR(100) NOT NULL,
    description TEXT,
    rule_type VARCHAR(50) NOT NULL, -- mention_spike, sentiment_change, competitor_activity, etc.
    platforms JSON,
    keywords JSON,
    conditions JSON, -- Alert trigger conditions
    threshold_value DECIMAL(15,2),
    threshold_operator VARCHAR(10), -- greater_than, less_than, equals
    time_window_minutes INTEGER DEFAULT 60,
    notification_channels JSON, -- email, slack, sms, in_app
    recipients JSON, -- User IDs or email addresses
    is_active BOOLEAN DEFAULT true,
    last_triggered_at TIMESTAMP,
    trigger_count INTEGER DEFAULT 0,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_alert_rules_org (organization_id),
    INDEX idx_alert_rules_type (rule_type),
    INDEX idx_alert_rules_active (is_active)
);

-- 警報記錄資料表
CREATE TABLE alert_logs (
    alert_id SERIAL PRIMARY KEY,
    rule_id INTEGER NOT NULL,
    organization_id INTEGER NOT NULL,
    alert_type VARCHAR(50) NOT NULL,
    severity VARCHAR(20) DEFAULT 'medium', -- low, medium, high, critical
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    trigger_data JSON,
    notification_sent BOOLEAN DEFAULT false,
    notification_channels JSON,
    recipients_notified JSON,
    acknowledged_by INTEGER,
    acknowledged_at TIMESTAMP,
    resolved_at TIMESTAMP,
    resolution_notes TEXT,
    is_false_positive BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (rule_id) REFERENCES alert_rules(rule_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (acknowledged_by) REFERENCES users(user_id),
    INDEX idx_alerts_org (organization_id, created_at),
    INDEX idx_alerts_rule (rule_id, created_at),
    INDEX idx_alerts_severity (severity),
    INDEX idx_alerts_acknowledged (acknowledged_at)
);

-- 社群媒體貼文標籤資料表
CREATE TABLE post_tags (
    tag_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    tag_name VARCHAR(100) NOT NULL,
    tag_type VARCHAR(20) DEFAULT 'manual', -- manual, auto, campaign
    color VARCHAR(7),
    description TEXT,
    usage_count INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_post_tags_org (organization_id),
    INDEX idx_post_tags_name (tag_name)
);

-- 貼文標籤關聯資料表
CREATE TABLE post_tag_associations (
    association_id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    assigned_by VARCHAR(20) DEFAULT 'manual', -- manual, auto, system
    confidence_score DECIMAL(3,2), -- For auto-assigned tags
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(post_id),
    FOREIGN KEY (tag_id) REFERENCES post_tags(tag_id),
    UNIQUE KEY uk_post_tags (post_id, tag_id),
    INDEX idx_post_tag_associations_post (post_id),
    INDEX idx_post_tag_associations_tag (tag_id)
);

-- 社群媒體活動資料表
CREATE TABLE social_campaigns (
    campaign_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    campaign_name VARCHAR(200) NOT NULL,
    description TEXT,
    campaign_type VARCHAR(50), -- brand_awareness, product_launch, event, crisis_response
    platforms JSON NOT NULL,
    target_audience VARCHAR(100),
    budget DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    start_date DATE,
    end_date DATE,
    status VARCHAR(20) DEFAULT 'planned', -- planned, active, completed, cancelled
    objectives JSON,
    kpis JSON, -- Key Performance Indicators
    total_reach INTEGER DEFAULT 0,
    total_engagement INTEGER DEFAULT 0,
    total_conversions INTEGER DEFAULT 0,
    roi DECIMAL(8,2),
    created_by INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_campaigns_org (organization_id),
    INDEX idx_campaigns_type (campaign_type),
    INDEX idx_campaigns_status (status)
);

-- 社群媒體貼文與活動關聯資料表
CREATE TABLE post_campaign_associations (
    association_id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL,
    campaign_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(post_id),
    FOREIGN KEY (campaign_id) REFERENCES social_campaigns(campaign_id),
    INDEX idx_post_campaign_post (post_id),
    INDEX idx_post_campaign_campaign (campaign_id)
);

-- 地理位置資料表
CREATE TABLE locations (
    location_id SERIAL PRIMARY KEY,
    country VARCHAR(100) NOT NULL,
    country_code VARCHAR(3) NOT NULL,
    region VARCHAR(100),
    city VARCHAR(100),
    coordinates GEOMETRY(POINT, 4326),
    timezone VARCHAR(50),
    population INTEGER,
    language VARCHAR(10),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_locations_country (country_code),
    INDEX idx_locations_coordinates (USING GIST (coordinates))
);

-- 貼文地理位置關聯資料表
CREATE TABLE post_locations (
    association_id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL,
    location_id INTEGER NOT NULL,
    confidence_score DECIMAL(3,2), -- Geolocation confidence
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(post_id),
    FOREIGN KEY (location_id) REFERENCES locations(location_id),
    INDEX idx_post_locations_post (post_id),
    INDEX idx_post_locations_location (location_id)
);

-- 系統設定資料表
CREATE TABLE system_settings (
    setting_id SERIAL PRIMARY KEY,
    organization_id INTEGER,
    setting_group VARCHAR(50) NOT NULL,
    setting_name VARCHAR(100) NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(20) DEFAULT 'string', -- string, number, boolean, json
    description TEXT,
    is_system BOOLEAN DEFAULT false, -- System-wide vs organization-specific
    is_editable BOOLEAN DEFAULT true,
    validation_rules JSON,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    UNIQUE KEY uk_settings_org_group_name (organization_id, setting_group, setting_name)
);

-- 資料收集任務資料表
CREATE TABLE data_collection_jobs (
    job_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    job_name VARCHAR(100) NOT NULL,
    job_type VARCHAR(50) NOT NULL, -- account_sync, historical_data, real_time_monitoring
    platforms JSON,
    accounts JSON,
    status VARCHAR(20) DEFAULT 'pending', -- pending, running, completed, failed, cancelled
    priority INTEGER DEFAULT 5, -- 1-10
    schedule_expression VARCHAR(100), -- Cron expression for scheduled jobs
    last_run_at TIMESTAMP,
    next_run_at TIMESTAMP,
    run_count INTEGER DEFAULT 0,
    success_count INTEGER DEFAULT 0,
    failure_count INTEGER DEFAULT 0,
    average_run_time_seconds INTEGER,
    last_error TEXT,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_collection_jobs_org (organization_id),
    INDEX idx_collection_jobs_type (job_type),
    INDEX idx_collection_jobs_status (status),
    INDEX idx_collection_jobs_next_run (next_run_at)
);

-- API 使用統計資料表
CREATE TABLE api_usage_stats (
    stat_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    user_id INTEGER,
    api_endpoint VARCHAR(200) NOT NULL,
    request_method VARCHAR(10) NOT NULL,
    response_status INTEGER,
    response_time_ms INTEGER,
    data_points INTEGER DEFAULT 0,
    request_size_bytes INTEGER,
    response_size_bytes INTEGER,
    ip_address VARCHAR(45),
    user_agent TEXT,
    requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_api_stats_org (organization_id, requested_at),
    INDEX idx_api_stats_endpoint (api_endpoint, requested_at),
    INDEX idx_api_stats_user (user_id, requested_at)
);

-- 快取資料結構 (Redis)
{
  key: 'platform:{platform}:trends',
  value: {
    platform: 'twitter',
    trends: [
      { topic: 'AI Technology', mentions: 15000, growth: 25.5 },
      { topic: 'Climate Change', mentions: 12000, growth: -5.2 }
    ],
    lastUpdated: Date,
    expiresAt: Date
  },
  ttl: 1800 // 30 minutes
}

// 即時統計快取 (Redis)
{
  key: 'realtime:{orgId}:stats',
  value: {
    orgId: 'org-123',
    totalMentions: 1250,
    positiveSentiment: 65,
    negativeSentiment: 15,
    neutralSentiment: 20,
    topPlatforms: ['twitter', 'facebook', 'instagram'],
    lastUpdated: Date
  },
  ttl: 60 // 1 minute
}

// 報告快取 (Redis)
{
  key: 'report:{reportId}:data',
  value: {
    reportId: 'report-123',
    data: {
      summary: Object,
      charts: Array,
      insights: Array
    },
    generatedAt: Date,
    expiresAt: Date
  },
  ttl: 3600 // 1 hour
}
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定社群媒體分析平台需求和功能範圍（資料收集、情緒分析、趨勢追蹤、競品分析）
- [ ] 設計 PostgreSQL 資料結構和分析模型
- [ ] 初始化 Rails 專案與環境設置
- [ ] 配置開發環境（Ruby, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Rails 基礎架構

- [ ] 設置 Rails 專案結構和模組劃分
- [ ] 配置 PostgreSQL 和 Active Record
- [ ] 設置認證和授權系統
- [ ] 配置 Elasticsearch 搜尋服務
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與組織管理

- [ ] 實現多組織架構和用戶管理系統
- [ ] 創建角色權限和部門管理功能
- [ ] 實現用戶認證和授權機制
- [ ] 添加組織設定和系統參數管理
- [ ] 測試用戶和組織功能

### Day 4: 社群媒體整合系統

- [ ] 實現社群媒體 API 整合（Twitter, Facebook, Instagram）
- [ ] 創建帳戶連線和權杖管理系統
- [ ] 添加資料收集和同步機制
- [ ] 實現平台特定資料處理邏輯
- [ ] 測試社群媒體整合功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 D3.js 和 Chart.js 視覺化庫
- [ ] 實現登入和認證表單
- [ ] 創建分析儀表板和導航結構
- [ ] 連接前端與 Rails API

### Day 6: 資料收集系統

- [ ] 實現即時資料收集和處理引擎
- [ ] 創建歷史資料匯入和備份系統
- [ ] 添加資料驗證和清理機制
- [ ] 實現資料快取和效能優化
- [ ] 測試資料收集功能

### Day 7: 情緒分析系統

- [ ] 實現情緒分析和情感分類功能
- [ ] 創建主題抽取和關鍵字分析
- [ ] 添加實體識別和關聯分析
- [ ] 實現分析結果視覺化和報告
- [ ] 測試情緒分析功能

### Day 8: 趨勢分析系統

- [ ] 實現趨勢偵測和預測演算法
- [ ] 創建主題趨勢追蹤和視覺化
- [ ] 添加即時趨勢監測和警報系統
- [ ] 實現趨勢比較和歷史分析
- [ ] 測試趨勢分析功能

### Day 9: 競品分析系統

- [ ] 實現競品監測和比較分析功能
- [ ] 創建競品社交媒體活動追蹤
- [ ] 添加市場佔有率和影響力分析
- [ ] 實現競品策略洞察和建議系統
- [ ] 測試競品分析功能

### Day 10: 影響者分析系統

- [ ] 實現影響者識別和評分系統
- [ ] 創建影響者活動追蹤和分析
- [ ] 添加影響者合作機會評估
- [ ] 實現影響者成效測量和報告
- [ ] 測試影響者分析功能

### Day 11: 危機監測系統

- [ ] 實現危機偵測和警報機制
- [ ] 創建危機回應和處理工作流程
- [ ] 添加危機影響評估和報告系統
- [ ] 實現危機預防和風險評估功能
- [ ] 測試危機監測功能

### Day 12: 測試與品質保證

- [ ] 編寫 RSpec 單元測試和整合測試
- [ ] 實現 Capybara 瀏覽器測試
- [ ] 進行效能和負載測試
- [ ] 修復發現的錯誤和問題
- [ ] 程式碼品質檢查和優化

### Day 13: 部署準備

- [ ] 配置生產環境設定和環境變數
- [ ] 設置 Apache 伺服器優化和配置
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

- Rails Devise 認證系統和 API 權杖管理
- 多組織租戶隔離和資料訪問控制
- 基於角色和資源的細粒度權限管理
- 安全的社群媒體 API 憑證保護

### 資料安全

- 輸入驗證和 SQL 注入防護機制
- 敏感資料加密儲存（API 金鑰、使用者憑證）
- 安全的資料傳輸和 API 通訊保護
- 資料備份和災難恢復策略實施

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置機制
- DDoS 攻擊防護和速率限制機制
- 安全的社群媒體資料收集保護

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置方案
- Elasticsearch 集群水平擴展策略實施
- Redis Cluster 快取擴展機制

### 功能擴展性

- 外掛系統架構設計和擴展介面
- 第三方服務整合介面（社群媒體平台、分析工具）
- 多語言和多區域支援系統
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化環境
- 本地 PostgreSQL 和 Elasticsearch 環境設定
- 熱重載開發環境和調試支援

### 生產環境

- AWS 或雲端容器服務部署方案
- Kubernetes 容器協調管理系統
- 持續整合與交付管道建設
- 藍綠部署和滾動更新策略實施

### 監控與維護

- 應用程式效能監控和指標收集系統
- PostgreSQL 和 Elasticsearch 監控工具配置
- 社群媒體分析系統日誌聚合分析
- 備份策略和災難恢復計劃制定

## 專案特色功能

1. **多平台資料整合** - 統一社群媒體資料收集和分析平台
2. **即時情緒分析** - 人工智慧驅動的情感和主題分析引擎
3. **智慧趨勢預測** - 機器學習趨勢偵測和預測分析系統
4. **競品智慧監測** - 自動化競品活動追蹤和策略分析
5. **影響者管理平台** - 影響者識別、評估和合作管理系統
6. **危機預警系統** - 即時危機偵測和回應管理機制

## 風險評估與應對策略

### 技術風險

- **資料收集穩定性** - 多重備援和錯誤處理機制確保資料收集連續性
- **分析準確性挑戰** - 持續模型訓練和驗證機制提升分析品質
- **效能擴展需求** - 實施快取策略和非同步處理機制

### 業務風險

- **資料隱私合規** - 嚴格遵守資料保護法規和平台使用政策
- **系統可用性要求** - 高可用性架構和災難恢復計劃實施
- **分析結果準確性** - 多重驗證和人工審核機制確保分析品質

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
