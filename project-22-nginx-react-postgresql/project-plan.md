# Project 22: 客戶關係管理系統 - Nginx + React + PostgreSQL

## 專案背景與目標

**主題領域：** 客戶關係管理、銷售自動化
**專案特色：** 全方位客戶關係管理平台，支援銷售管道、客戶服務和行銷自動化。

**專案目標：**

- 建立完整的客戶生命週期管理系統
- 實現銷售流程自動化和管道管理
- 提供客戶服務和支援票務系統
- 支援行銷活動和客戶分析功能

## 技術棧詳細規格

```
前端層：React + Redux + Material-UI + Chart.js
後端層：Node.js + Express + Socket.io
資料層：PostgreSQL + Redis (Session/Cache)
即時通訊：Socket.io + WebRTC
文件處理：Multer + Sharp
報表系統：Chart.js + ExcelJS
測試：Jest + React Testing Library + Cypress
監控：Prometheus + Grafana + Sentry
CI/CD：GitHub Actions + Docker
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React CRM      │◄──►│     Nginx       │◄──►│ Express Server  │
│  + Material-UI  │    │  (Load Balancer)│    │  + Socket.io    │
│  + Real-time    │    │                 │    │  + REST API     │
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
                                             │  Redis Cluster  │◄─────┘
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
    subscription_plan VARCHAR(50) DEFAULT 'professional',
    max_users INTEGER DEFAULT 100,
    max_customers INTEGER DEFAULT 10000,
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
    role VARCHAR(20) DEFAULT 'sales_rep', -- admin, manager, sales_rep, support_agent
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, pending
    email_verified BOOLEAN DEFAULT false,
    phone_verified BOOLEAN DEFAULT false,
    two_factor_enabled BOOLEAN DEFAULT false,
    two_factor_secret VARCHAR(100),
    last_login_at TIMESTAMP,
    preferences JSONB,
    notification_settings JSONB,
    sales_quota DECIMAL(15,2),
    commission_rate DECIMAL(5,2),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_users_org (organization_id),
    INDEX idx_users_email (email),
    INDEX idx_users_role (role),
    INDEX idx_users_status (status)
);

-- 客戶資料表
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_number VARCHAR(50) UNIQUE NOT NULL,
    customer_type VARCHAR(20) DEFAULT 'individual', -- individual, business, government
    company_name VARCHAR(200),
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    display_name VARCHAR(200),
    email VARCHAR(100),
    phone VARCHAR(20),
    mobile_phone VARCHAR(20),
    fax VARCHAR(20),
    website VARCHAR(255),
    industry VARCHAR(100),
    company_size VARCHAR(20), -- startup, small, medium, large, enterprise
    annual_revenue DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    tax_id VARCHAR(50),
    registration_number VARCHAR(50),
    address JSON,
    billing_address JSON,
    shipping_address JSON,
    primary_contact_id INTEGER,
    account_manager_id INTEGER,
    sales_rep_id INTEGER,
    lead_source VARCHAR(50), -- website, referral, cold_call, social_media, etc.
    lead_status VARCHAR(20) DEFAULT 'new', -- new, contacted, qualified, proposal, negotiation, closed_won, closed_lost
    customer_status VARCHAR(20) DEFAULT 'active', -- active, inactive, suspended, vip
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high, vip
    rating DECIMAL(3,2) CHECK (rating >= 0 AND rating <= 5),
    credit_limit DECIMAL(15,2),
    payment_terms VARCHAR(100),
    notes TEXT,
    tags JSON,
    custom_fields JSON,
    total_revenue DECIMAL(15,2) DEFAULT 0,
    total_orders INTEGER DEFAULT 0,
    last_order_date DATE,
    next_follow_up_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (primary_contact_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_manager_id) REFERENCES users(user_id),
    FOREIGN KEY (sales_rep_id) REFERENCES users(user_id),
    INDEX idx_customers_org (organization_id),
    INDEX idx_customers_type (customer_type),
    INDEX idx_customers_status (customer_status),
    INDEX idx_customers_manager (account_manager_id),
    INDEX idx_customers_rep (sales_rep_id)
);

-- 客戶聯絡人資料表
CREATE TABLE customer_contacts (
    contact_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    title VARCHAR(100),
    department VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(20),
    mobile_phone VARCHAR(20),
    is_primary BOOLEAN DEFAULT false,
    is_decision_maker BOOLEAN DEFAULT false,
    birthday DATE,
    anniversary DATE,
    notes TEXT,
    social_profiles JSON,
    preferences JSON,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    INDEX idx_contacts_customer (customer_id),
    INDEX idx_contacts_email (email),
    INDEX idx_contacts_primary (is_primary)
);

-- 銷售機會資料表
CREATE TABLE opportunities (
    opportunity_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    opportunity_number VARCHAR(50) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    opportunity_type VARCHAR(50), -- new_business, existing_business, upsell, cross_sell
    stage VARCHAR(50) DEFAULT 'prospecting', -- prospecting, qualification, proposal, negotiation, closed_won, closed_lost
    probability DECIMAL(5,2) DEFAULT 0, -- 0-100 percentage
    amount DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    expected_close_date DATE,
    actual_close_date DATE,
    lead_source VARCHAR(50),
    campaign_source VARCHAR(100),
    assigned_to INTEGER,
    created_by INTEGER,
    primary_contact_id INTEGER,
    next_step VARCHAR(200),
    next_step_date DATE,
    competitors JSON,
    strengths TEXT,
    weaknesses TEXT,
    risks TEXT,
    notes TEXT,
    custom_fields JSON,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (assigned_to) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (primary_contact_id) REFERENCES customer_contacts(contact_id),
    INDEX idx_opportunities_org (organization_id),
    INDEX idx_opportunities_customer (customer_id),
    INDEX idx_opportunities_assigned (assigned_to),
    INDEX idx_opportunities_stage (stage),
    INDEX idx_opportunities_close_date (expected_close_date)
);

-- 銷售活動資料表
CREATE TABLE activities (
    activity_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    related_type VARCHAR(20) NOT NULL, -- customer, opportunity, contact, account
    related_id INTEGER NOT NULL,
    activity_type VARCHAR(50) NOT NULL, -- call, email, meeting, demo, proposal, etc.
    subject VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'scheduled', -- scheduled, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high
    start_time TIMESTAMP,
    end_time TIMESTAMP,
    duration_minutes INTEGER,
    location VARCHAR(255),
    meeting_link VARCHAR(255),
    assigned_to INTEGER,
    created_by INTEGER,
    outcome VARCHAR(50), -- successful, unsuccessful, rescheduled, no_answer
    notes TEXT,
    attachments JSON,
    follow_up_required BOOLEAN DEFAULT false,
    follow_up_date DATE,
    is_all_day BOOLEAN DEFAULT false,
    reminder_minutes INTEGER DEFAULT 15,
    is_recurring BOOLEAN DEFAULT false,
    recurrence_rule JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (assigned_to) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_activities_org (organization_id, created_at),
    INDEX idx_activities_related (related_type, related_id),
    INDEX idx_activities_assigned (assigned_to),
    INDEX idx_activities_type (activity_type),
    INDEX idx_activities_start (start_time)
);

-- 產品目錄資料表
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    product_code VARCHAR(50) UNIQUE NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    description TEXT,
    product_type VARCHAR(50), -- product, service, subscription
    category_id INTEGER,
    brand VARCHAR(100),
    sku VARCHAR(100),
    unit_price DECIMAL(15,2) NOT NULL,
    cost_price DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    tax_class VARCHAR(50),
    is_taxable BOOLEAN DEFAULT true,
    is_active BOOLEAN DEFAULT true,
    inventory_quantity INTEGER DEFAULT 0,
    reorder_point INTEGER DEFAULT 0,
    track_inventory BOOLEAN DEFAULT false,
    weight DECIMAL(10,3),
    dimensions JSON,
    images JSON,
    attributes JSON,
    tags JSON,
    seo_title VARCHAR(200),
    seo_description TEXT,
    seo_keywords JSON,
    is_featured BOOLEAN DEFAULT false,
    is_digital BOOLEAN DEFAULT false,
    download_limit INTEGER,
    expiry_days INTEGER,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (category_id) REFERENCES product_categories(category_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_products_org (organization_id),
    INDEX idx_products_category (category_id),
    INDEX idx_products_type (product_type),
    INDEX idx_products_active (is_active)
);

-- 產品類別資料表
CREATE TABLE product_categories (
    category_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_category_id INTEGER,
    category_name VARCHAR(100) NOT NULL,
    description TEXT,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_category_id) REFERENCES product_categories(category_id),
    INDEX idx_categories_org (organization_id),
    INDEX idx_categories_parent (parent_category_id)
);

-- 報價單資料表
CREATE TABLE quotes (
    quote_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    quote_number VARCHAR(50) UNIQUE NOT NULL,
    quote_date DATE NOT NULL,
    expiry_date DATE,
    status VARCHAR(20) DEFAULT 'draft', -- draft, sent, viewed, accepted, rejected, expired
    subtotal DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    shipping_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    payment_terms VARCHAR(100),
    notes TEXT,
    internal_notes TEXT,
    valid_until DATE,
    created_by INTEGER NOT NULL,
    approved_by INTEGER,
    approved_at TIMESTAMP,
    sent_at TIMESTAMP,
    viewed_at TIMESTAMP,
    accepted_at TIMESTAMP,
    rejected_at TIMESTAMP,
    rejection_reason TEXT,
    template_id INTEGER,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (approved_by) REFERENCES users(user_id),
    FOREIGN KEY (template_id) REFERENCES quote_templates(template_id),
    INDEX idx_quotes_org (organization_id, quote_date),
    INDEX idx_quotes_customer (customer_id),
    INDEX idx_quotes_status (status),
    INDEX idx_quotes_expiry (expiry_date)
);

-- 報價單項目資料表
CREATE TABLE quote_items (
    item_id SERIAL PRIMARY KEY,
    quote_id INTEGER NOT NULL,
    product_id INTEGER,
    item_name VARCHAR(200) NOT NULL,
    description TEXT,
    quantity DECIMAL(10,2) NOT NULL,
    unit_price DECIMAL(15,2) NOT NULL,
    discount_percentage DECIMAL(5,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    sort_order INTEGER DEFAULT 0,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (quote_id) REFERENCES quotes(quote_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    INDEX idx_quote_items_quote (quote_id),
    INDEX idx_quote_items_product (product_id)
);

-- 訂單資料表
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    order_date DATE NOT NULL,
    required_date DATE,
    shipped_date DATE,
    status VARCHAR(20) DEFAULT 'draft', -- draft, confirmed, processing, shipped, delivered, cancelled
    order_type VARCHAR(20) DEFAULT 'sales_order', -- sales_order, purchase_order, return_order
    subtotal DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    shipping_amount DECIMAL(15,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    payment_status VARCHAR(20) DEFAULT 'pending', -- pending, paid, partially_paid, refunded
    fulfillment_status VARCHAR(20) DEFAULT 'unfulfilled', -- unfulfilled, partially_fulfilled, fulfilled
    payment_terms VARCHAR(100),
    shipping_method VARCHAR(50),
    tracking_number VARCHAR(100),
    notes TEXT,
    internal_notes TEXT,
    created_by INTEGER NOT NULL,
    sales_rep_id INTEGER,
    billing_address JSON,
    shipping_address JSON,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (sales_rep_id) REFERENCES users(user_id),
    INDEX idx_orders_org (organization_id, order_date),
    INDEX idx_orders_customer (customer_id),
    INDEX idx_orders_status (status),
    INDEX idx_orders_sales_rep (sales_rep_id)
);

-- 訂單項目資料表
CREATE TABLE order_items (
    item_id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL,
    product_id INTEGER,
    item_name VARCHAR(200) NOT NULL,
    description TEXT,
    quantity DECIMAL(10,2) NOT NULL,
    unit_price DECIMAL(15,2) NOT NULL,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    quantity_shipped DECIMAL(10,2) DEFAULT 0,
    quantity_delivered DECIMAL(10,2) DEFAULT 0,
    sort_order INTEGER DEFAULT 0,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    INDEX idx_order_items_order (order_id),
    INDEX idx_order_items_product (product_id)
);

-- 支援票務資料表
CREATE TABLE support_tickets (
    ticket_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_id INTEGER,
    contact_id INTEGER,
    ticket_number VARCHAR(50) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high, urgent
    status VARCHAR(20) DEFAULT 'open', -- open, in_progress, waiting_for_customer, resolved, closed
    category VARCHAR(50), -- technical, billing, feature_request, bug_report
    subcategory VARCHAR(50),
    product_id INTEGER,
    assigned_to INTEGER,
    created_by INTEGER,
    resolved_by INTEGER,
    resolved_at TIMESTAMP,
    closed_at TIMESTAMP,
    due_date TIMESTAMP,
    satisfaction_rating DECIMAL(3,2) CHECK (satisfaction_rating >= 0 AND satisfaction_rating <= 5),
    satisfaction_comment TEXT,
    first_response_time INTERVAL,
    resolution_time INTERVAL,
    tags JSON,
    attachments JSON,
    custom_fields JSON,
    is_escalated BOOLEAN DEFAULT false,
    escalated_at TIMESTAMP,
    escalated_by INTEGER,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (contact_id) REFERENCES customer_contacts(contact_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (assigned_to) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (resolved_by) REFERENCES users(user_id),
    FOREIGN KEY (escalated_by) REFERENCES users(user_id),
    INDEX idx_tickets_org (organization_id),
    INDEX idx_tickets_customer (customer_id),
    INDEX idx_tickets_assigned (assigned_to),
    INDEX idx_tickets_status (status),
    INDEX idx_tickets_priority (priority)
);

-- 票務評論資料表
CREATE TABLE ticket_comments (
    comment_id SERIAL PRIMARY KEY,
    ticket_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    customer_id INTEGER,
    comment_type VARCHAR(20) DEFAULT 'internal', -- internal, customer_facing, system
    is_public BOOLEAN DEFAULT false,
    content TEXT NOT NULL,
    attachments JSON,
    is_resolution BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (ticket_id) REFERENCES support_tickets(ticket_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    INDEX idx_ticket_comments_ticket (ticket_id, created_at),
    INDEX idx_ticket_comments_user (user_id),
    INDEX idx_ticket_comments_public (is_public, created_at)
);

-- 行銷活動資料表
CREATE TABLE campaigns (
    campaign_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    campaign_name VARCHAR(200) NOT NULL,
    description TEXT,
    campaign_type VARCHAR(50), -- email, social_media, content_marketing, event, webinar
    status VARCHAR(20) DEFAULT 'draft', -- draft, scheduled, active, paused, completed, cancelled
    start_date DATE,
    end_date DATE,
    budget DECIMAL(15,2),
    spent_amount DECIMAL(15,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    target_audience VARCHAR(50), -- all_customers, prospects, segment
    target_segment_id INTEGER,
    expected_reach INTEGER,
    actual_reach INTEGER DEFAULT 0,
    expected_conversions INTEGER,
    actual_conversions INTEGER DEFAULT 0,
    conversion_rate DECIMAL(5,2) DEFAULT 0,
    roi DECIMAL(8,2),
    created_by INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (target_segment_id) REFERENCES customer_segments(segment_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_campaigns_org (organization_id),
    INDEX idx_campaigns_type (campaign_type),
    INDEX idx_campaigns_status (status)
);

-- 客戶區段資料表
CREATE TABLE customer_segments (
    segment_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    segment_name VARCHAR(100) NOT NULL,
    description TEXT,
    segment_type VARCHAR(20) DEFAULT 'dynamic', -- static, dynamic
    criteria JSON NOT NULL, -- Segmentation criteria
    customer_count INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_segments_org (organization_id),
    INDEX idx_segments_type (segment_type)
);

-- 客戶區段關聯資料表
CREATE TABLE customer_segment_associations (
    association_id SERIAL PRIMARY KEY,
    segment_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    added_by VARCHAR(50), -- system, manual, import
    FOREIGN KEY (segment_id) REFERENCES customer_segments(segment_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    UNIQUE KEY uk_segment_customers (segment_id, customer_id),
    INDEX idx_segment_associations_segment (segment_id),
    INDEX idx_segment_associations_customer (customer_id)
);

-- 合約資料表
CREATE TABLE contracts (
    contract_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    contract_number VARCHAR(50) UNIQUE NOT NULL,
    contract_name VARCHAR(200) NOT NULL,
    contract_type VARCHAR(50), -- service_agreement, license, maintenance, consulting
    status VARCHAR(20) DEFAULT 'draft', -- draft, sent, signed, active, expired, terminated
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    auto_renew BOOLEAN DEFAULT false,
    renewal_period_months INTEGER,
    value DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    payment_terms VARCHAR(100),
    description TEXT,
    terms_and_conditions TEXT,
    signed_date DATE,
    signed_by_customer VARCHAR(200),
    signed_by_company VARCHAR(200),
    contract_manager_id INTEGER,
    renewal_reminder_days INTEGER DEFAULT 30,
    next_renewal_date DATE,
    termination_date DATE,
    termination_reason TEXT,
    attachments JSON,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (contract_manager_id) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_contracts_org (organization_id),
    INDEX idx_contracts_customer (customer_id),
    INDEX idx_contracts_status (status),
    INDEX idx_contracts_end_date (end_date)
);

-- 銷售管道資料表
CREATE TABLE sales_pipelines (
    pipeline_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    pipeline_name VARCHAR(100) NOT NULL,
    description TEXT,
    stages JSON NOT NULL, -- Array of pipeline stages
    is_default BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_pipelines_org (organization_id),
    INDEX idx_pipelines_default (is_default)
);

-- 銷售預測資料表
CREATE TABLE sales_forecasts (
    forecast_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    forecast_period VARCHAR(20) NOT NULL, -- monthly, quarterly, yearly
    forecast_year INTEGER NOT NULL,
    forecast_month INTEGER,
    forecast_quarter INTEGER,
    total_forecast DECIMAL(15,2) NOT NULL,
    weighted_forecast DECIMAL(15,2) NOT NULL,
    actual_amount DECIMAL(15,2) DEFAULT 0,
    variance DECIMAL(15,2),
    variance_percentage DECIMAL(5,2),
    status VARCHAR(20) DEFAULT 'draft', -- draft, submitted, approved, closed
    submitted_at TIMESTAMP,
    approved_by INTEGER,
    approved_at TIMESTAMP,
    notes TEXT,
    breakdown JSON, -- Forecast breakdown by product/customer
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (approved_by) REFERENCES users(user_id),
    INDEX idx_forecasts_org (organization_id, forecast_period),
    INDEX idx_forecasts_user (user_id),
    INDEX idx_forecasts_status (status)
);

-- 客戶互動資料表
CREATE TABLE customer_interactions (
    interaction_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    interaction_type VARCHAR(50) NOT NULL, -- call, email, meeting, demo, support
    subject VARCHAR(200) NOT NULL,
    description TEXT,
    interaction_date TIMESTAMP NOT NULL,
    duration_minutes INTEGER,
    outcome VARCHAR(50), -- successful, unsuccessful, follow_up_required
    next_action VARCHAR(200),
    next_action_date DATE,
    assigned_to INTEGER,
    created_by INTEGER NOT NULL,
    sentiment VARCHAR(20), -- positive, neutral, negative
    tags JSON,
    attachments JSON,
    is_important BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (assigned_to) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_interactions_org (organization_id, interaction_date),
    INDEX idx_interactions_customer (customer_id, interaction_date),
    INDEX idx_interactions_type (interaction_type),
    INDEX idx_interactions_assigned (assigned_to)
);

-- 知識庫資料表
CREATE TABLE knowledge_base (
    article_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    category_id INTEGER,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    summary TEXT,
    article_type VARCHAR(20) DEFAULT 'article', -- article, faq, tutorial, policy
    status VARCHAR(20) DEFAULT 'draft', -- draft, published, archived
    visibility VARCHAR(20) DEFAULT 'internal', -- internal, public, restricted
    author_id INTEGER NOT NULL,
    reviewer_id INTEGER,
    reviewed_at TIMESTAMP,
    published_at TIMESTAMP,
    views_count INTEGER DEFAULT 0,
    helpful_votes INTEGER DEFAULT 0,
    not_helpful_votes INTEGER DEFAULT 0,
    tags JSON,
    attachments JSON,
    seo_title VARCHAR(200),
    seo_description TEXT,
    seo_keywords JSON,
    is_featured BOOLEAN DEFAULT false,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (category_id) REFERENCES knowledge_categories(category_id),
    FOREIGN KEY (author_id) REFERENCES users(user_id),
    FOREIGN KEY (reviewer_id) REFERENCES users(user_id),
    INDEX idx_kb_org (organization_id),
    INDEX idx_kb_category (category_id),
    INDEX idx_kb_type (article_type),
    INDEX idx_kb_status (status)
);

-- 知識庫類別資料表
CREATE TABLE knowledge_categories (
    category_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_category_id INTEGER,
    category_name VARCHAR(100) NOT NULL,
    description TEXT,
    sort_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_category_id) REFERENCES knowledge_categories(category_id),
    INDEX idx_kb_categories_org (organization_id),
    INDEX idx_kb_categories_parent (parent_category_id)
);

-- 報價單範本資料表
CREATE TABLE quote_templates (
    template_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    template_name VARCHAR(100) NOT NULL,
    description TEXT,
    template_data JSON NOT NULL,
    is_default BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_templates_org (organization_id),
    INDEX idx_templates_default (is_default)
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

-- 即時連線資料表 (Redis)
{
  userId: 'user-123',
  connections: [{
    connectionId: 'conn-456',
    customerId: 'customer-789',
    opportunityId: 'opp-101',
    connectedAt: Date,
    lastPing: Date,
    deviceInfo: {
      type: 'desktop',
      os: 'Windows',
      browser: 'Chrome'
    }
  }]
}

// 客戶統計快取 (Redis)
{
  key: 'customer:{customerId}:stats',
  value: {
    customerId: 'customer-123',
    totalRevenue: 50000,
    totalOrders: 15,
    averageOrderValue: 3333.33,
    lastOrderDate: '2023-01-01',
    nextFollowUp: '2023-01-15',
    interactionCount: 25,
    lastUpdated: Date
  },
  ttl: 1800 // 30 minutes
}

// 銷售統計快取 (Redis)
{
  key: 'sales:{userId}:stats',
  value: {
    userId: 'user-123',
    period: 'monthly',
    quota: 100000,
    achieved: 75000,
    achievementRate: 75,
    opportunities: 12,
    closedWon: 8,
    conversionRate: 66.67,
    lastUpdated: Date
  },
  ttl: 1800 // 30 minutes
}

// 組織統計快取 (Redis)
{
  key: 'organization:{orgId}:stats',
  value: {
    orgId: 'org-123',
    totalCustomers: 500,
    activeCustomers: 450,
    newCustomersThisMonth: 25,
    totalRevenue: 2500000,
    monthlyRecurringRevenue: 150000,
    churnRate: 0.05,
    customerSatisfaction: 4.2,
    lastUpdated: Date
  },
  ttl: 1800 // 30 minutes
}
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定客戶關係管理系統需求和功能範圍（客戶管理、銷售機會、支援票務、行銷活動）
- [ ] 設計 PostgreSQL 資料結構和客戶關係模型
- [ ] 初始化 Node.js 專案與環境設置
- [ ] 配置開發環境（Node.js, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Express 基礎架構

- [ ] 設置 Express 伺服器和客戶管理路由系統
- [ ] 配置 PostgreSQL 和 Sequelize ORM
- [ ] 設置 Socket.io 即時客戶通訊
- [ ] 配置 Redis 快取和會話管理
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與組織管理

- [ ] 實現多組織架構和用戶管理系統
- [ ] 創建角色權限和部門管理功能
- [ ] 實現用戶認證和授權機制
- [ ] 添加組織設定和系統參數管理
- [ ] 測試用戶和組織功能

### Day 4: 客戶管理系統

- [ ] 實現客戶資料和聯絡人管理
- [ ] 創建客戶區段和標籤系統
- [ ] 添加客戶互動歷史和追蹤
- [ ] 實現客戶匯入和匯出功能
- [ ] 測試客戶管理功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Material-UI 組件庫和主題
- [ ] 實現登入和認證表單
- [ ] 創建客戶儀表板和導航結構
- [ ] 連接前端與 Express API

### Day 6: 銷售機會管理

- [ ] 實現銷售機會創建和管道管理
- [ ] 創建機會階段和機率追蹤
- [ ] 添加銷售活動和任務管理
- [ ] 實現銷售預測和報表功能
- [ ] 測試銷售機會功能

### Day 7: 報價與訂單系統

- [ ] 實現報價單創建和範本系統
- [ ] 創建訂單處理和狀態管理
- [ ] 添加產品目錄和價格管理
- [ ] 實現訂單履行和發票系統
- [ ] 測試報價和訂單功能

### Day 8: 支援票務系統

- [ ] 實現支援票務創建和指派系統
- [ ] 創建票務狀態和優先級管理
- [ ] 添加票務評論和解決追蹤
- [ ] 實現服務水準協議管理
- [ ] 測試支援票務功能

### Day 9: 行銷活動系統

- [ ] 實現行銷活動規劃和執行
- [ ] 創建客戶區段和目標定位
- [ ] 添加活動成效追蹤和分析
- [ ] 實現行銷自動化和工作流程
- [ ] 測試行銷活動功能

### Day 10: 合約管理系統

- [ ] 實現合約創建和範本系統
- [ ] 創建合約審核和簽署流程
- [ ] 添加續約提醒和終止管理
- [ ] 實現合約價值和條款追蹤
- [ ] 測試合約管理功能

### Day 11: 知識庫系統

- [ ] 實現知識庫文章管理系統
- [ ] 創建文章分類和搜尋功能
- [ ] 添加文章評價和反饋機制
- [ ] 實現知識庫統計和分析
- [ ] 測試知識庫系統功能

### Day 12: 測試與品質保證

- [ ] 編寫 Jest 和 React Testing Library 測試
- [ ] 實現 Cypress 端對端測試
- [ ] 進行效能和負載測試
- [ ] 修復發現的錯誤和問題
- [ ] 程式碼品質檢查和優化

### Day 13: 部署準備

- [ ] 配置生產環境設定和環境變數
- [ ] 設置 Docker 容器化和協調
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

- JWT Token 機制和安全會話管理
- 多組織租戶隔離和訪問控制
- 基於客戶和角色的細粒度權限管理
- 安全的客戶資料保護和隱私控制

### 資料安全

- 輸入驗證和 SQL 注入防護機制
- 敏感資料加密儲存（客戶資訊、財務資料）
- 安全的檔案上傳和病毒掃描機制
- 資料備份和災難恢復策略實施

### 網路安全

- HTTPS 強制使用和安全標頭配置
- WebSocket 連線加密和驗證機制
- DDoS 攻擊防護和速率限制機制
- 安全的即時通訊協議保護

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置方案
- Redis Cluster 水平擴展策略實施
- 應用程式伺服器自動擴展機制

### 功能擴展性

- 外掛系統架構設計和擴展介面
- 第三方服務整合介面（電子郵件、簡訊、支付系統）
- 多組織和多語言支援系統
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化環境
- 本地 PostgreSQL 和 Redis 環境設定
- 熱重載開發環境和調試支援

### 生產環境

- AWS 或雲端容器服務部署方案
- Kubernetes 容器協調管理系統
- 持續整合與交付管道建設
- 藍綠部署和滾動更新策略實施

### 監控與維護

- 應用程式效能監控和指標收集系統
- PostgreSQL 和 Redis 監控工具配置
- 客戶關係管理系統日誌聚合分析
- 備份策略和災難恢復計劃制定

## 專案特色功能

1. **360 度客戶視圖** - 完整客戶生命週期和互動歷史追蹤
2. **智慧銷售管道** - 可自訂銷售階段和自動化工作流程
3. **多渠道支援系統** - 整合電話、郵件、聊天和社群媒體支援
4. **進階分析引擎** - 銷售預測、客戶行為和轉換分析
5. **自動化行銷工具** - 客戶區段和個人化行銷活動管理
6. **企業整合能力** - ERP、會計和電子商務系統無縫整合

## 風險評估與應對策略

### 技術風險

- **資料一致性挑戰** - 實施交易管理和衝突解決機制
- **效能擴展需求** - 使用快取策略和非同步處理機制
- **整合複雜性** - 模組化設計和標準化介面降低整合風險

### 業務風險

- **資料隱私保護** - 嚴格遵守資料保護法規和隱私政策
- **系統可用性要求** - 高可用性架構和災難恢復計劃實施
- **使用者體驗品質** - 持續監測和優化客戶關係管理體驗

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
