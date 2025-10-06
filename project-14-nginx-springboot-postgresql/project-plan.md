# Project 14: 銀行業務管理系統 - Nginx + Spring Boot + PostgreSQL

## 專案背景與目標

**主題領域：** 金融服務、銀行業務
**專案特色：** 企業級銀行業務管理系統，支援帳戶管理、交易處理和風險控制。

**專案目標：**

- 建立完整的銀行業務管理生態系統
- 實現安全的金融交易處理和帳戶管理
- 提供風險評估和監管合規性支援
- 支援多分支機構和多貨幣業務處理

## 技術棧詳細規格

```
前端層：React + Redux + Ant Design
後端層：Spring Boot + Spring Security
資料層：PostgreSQL + PostGIS
訊息佇列：Apache Kafka + Spring Kafka
支付處理：ISO 8583 + PCI DSS
報表系統：JasperReports + BIRT
文件管理：Alfresco + Camunda BPM
測試：JUnit 5 + Testcontainers
監控：Prometheus + Grafana
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React Banking  │◄──►│     Nginx       │◄──►│ Spring Boot API │
│  + Ant Design   │    │  (Load Balancer)│    │  + Spring Security│
│  + Real-time    │    │                 │    │  + Kafka Client │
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
                                             │ Apache Kafka    │◄─────┘
                                             └─────────────────┘
```

## 資料庫架構設計

```sql
-- 銀行機構資料表
CREATE TABLE banks (
    bank_id SERIAL PRIMARY KEY,
    bank_code VARCHAR(20) UNIQUE NOT NULL,
    bank_name VARCHAR(200) NOT NULL,
    bank_type VARCHAR(50), -- commercial, investment, central, etc.
    license_number VARCHAR(100),
    registration_number VARCHAR(100),
    address JSONB,
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    swift_code VARCHAR(20),
    routing_number VARCHAR(50),
    parent_bank_id INTEGER,
    headquarters_address JSONB,
    regulatory_body VARCHAR(100),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_bank_id) REFERENCES banks(bank_id)
);

-- 分支機構資料表
CREATE TABLE branches (
    branch_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_code VARCHAR(20) UNIQUE NOT NULL,
    branch_name VARCHAR(200) NOT NULL,
    branch_type VARCHAR(50), -- main, sub, atm, etc.
    manager_id INTEGER,
    address JSONB NOT NULL,
    phone VARCHAR(20),
    email VARCHAR(100),
    fax VARCHAR(20),
    operating_hours JSONB, -- Store operating hours
    services JSONB, -- Available services
    coordinates GEOMETRY(POINT, 4326), -- Geographic location
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_branches_bank (bank_id),
    INDEX idx_branches_location (USING GIST (coordinates))
);

-- 員工資料表
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_id INTEGER,
    employee_number VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    middle_name VARCHAR(50),
    position VARCHAR(100) NOT NULL,
    department VARCHAR(100),
    hire_date DATE NOT NULL,
    termination_date DATE,
    salary DECIMAL(15,2),
    employment_type VARCHAR(20), -- full_time, part_time, contract
    work_email VARCHAR(100) UNIQUE,
    personal_email VARCHAR(100),
    work_phone VARCHAR(20),
    personal_phone VARCHAR(20),
    emergency_contact JSONB,
    address JSONB,
    date_of_birth DATE,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    identification_number VARCHAR(50),
    tax_id VARCHAR(50),
    social_security_number_encrypted VARCHAR(255),
    bank_account_details JSONB, -- Encrypted bank details
    qualifications JSONB, -- Education and certifications
    certifications JSONB, -- Professional certifications
    security_clearance_level VARCHAR(20),
    access_level VARCHAR(20), -- teller, supervisor, manager, admin
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    password_changed_at TIMESTAMP,
    must_change_password BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    INDEX idx_employees_bank (bank_id),
    INDEX idx_employees_branch (branch_id),
    INDEX idx_employees_active (is_active)
);

-- 客戶資料表
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    customer_number VARCHAR(50) UNIQUE NOT NULL,
    customer_type VARCHAR(20), -- individual, corporate, government
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    middle_name VARCHAR(50),
    company_name VARCHAR(200), -- For corporate customers
    date_of_birth DATE,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    identification_type VARCHAR(20), -- passport, id_card, etc.
    identification_number_encrypted VARCHAR(255),
    tax_id_encrypted VARCHAR(255),
    occupation VARCHAR(100),
    employer VARCHAR(200),
    annual_income DECIMAL(15,2),
    net_worth DECIMAL(15,2),
    risk_tolerance VARCHAR(20), -- low, medium, high
    investment_objectives TEXT,
    primary_email VARCHAR(100),
    secondary_email VARCHAR(100),
    primary_phone VARCHAR(20),
    secondary_phone VARCHAR(20),
    address JSONB,
    mailing_address JSONB,
    preferred_language VARCHAR(10) DEFAULT 'en',
    preferred_contact_method VARCHAR(20), -- email, phone, sms, mail
    marketing_consent BOOLEAN DEFAULT false,
    kyc_status VARCHAR(20) DEFAULT 'pending', -- pending, approved, rejected
    kyc_completed_at TIMESTAMP,
    credit_score INTEGER,
    credit_rating VARCHAR(10),
    relationship_manager_id INTEGER,
    referral_source VARCHAR(100),
    referred_by_customer_id INTEGER,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    FOREIGN KEY (referred_by_customer_id) REFERENCES customers(customer_id),
    INDEX idx_customers_bank (bank_id),
    INDEX idx_customers_type (customer_type),
    INDEX idx_customers_kyc (kyc_status)
);

-- 帳戶資料表
CREATE TABLE accounts (
    account_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    account_number VARCHAR(50) UNIQUE NOT NULL,
    account_type VARCHAR(50) NOT NULL, -- checking, savings, cd, loan, etc.
    product_code VARCHAR(20),
    currency VARCHAR(3) DEFAULT 'USD',
    balance DECIMAL(15,2) DEFAULT 0,
    available_balance DECIMAL(15,2) DEFAULT 0,
    hold_amount DECIMAL(15,2) DEFAULT 0,
    interest_rate DECIMAL(7,4),
    minimum_balance DECIMAL(15,2) DEFAULT 0,
    monthly_fee DECIMAL(10,2) DEFAULT 0,
    overdraft_limit DECIMAL(15,2) DEFAULT 0,
    overdraft_protection BOOLEAN DEFAULT false,
    status VARCHAR(20) DEFAULT 'active', -- active, dormant, closed, frozen
    open_date DATE NOT NULL,
    close_date DATE,
    maturity_date DATE, -- For CDs and time deposits
    relationship_manager_id INTEGER,
    joint_account_holders JSONB, -- Array of customer IDs for joint accounts
    authorized_signers JSONB, -- Array of authorized signers
    account_preferences JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    INDEX idx_accounts_customer (customer_id),
    INDEX idx_accounts_number (account_number),
    INDEX idx_accounts_type (account_type),
    INDEX idx_accounts_status (status)
);

-- 交易資料表
CREATE TABLE transactions (
    transaction_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    account_id INTEGER NOT NULL,
    transaction_type VARCHAR(50) NOT NULL, -- deposit, withdrawal, transfer, payment, etc.
    transaction_subtype VARCHAR(50), -- wire, ach, check, atm, etc.
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    exchange_rate DECIMAL(12,6),
    fee_amount DECIMAL(10,2) DEFAULT 0,
    tax_amount DECIMAL(10,2) DEFAULT 0,
    description TEXT,
    reference_number VARCHAR(100),
    external_reference VARCHAR(100),
    counterparty_account VARCHAR(50),
    counterparty_name VARCHAR(200),
    counterparty_bank VARCHAR(100),
    routing_info JSONB, -- Routing information for transfers
    location JSONB, -- Transaction location (ATM, branch, online)
    channel VARCHAR(20), -- atm, branch, online, mobile, phone
    device_info JSONB, -- Device information for security
    ip_address INET,
    user_agent TEXT,
    teller_id INTEGER, -- Employee who processed the transaction
    approved_by INTEGER, -- Employee who approved the transaction
    status VARCHAR(20) DEFAULT 'completed', -- pending, completed, failed, cancelled
    posted_date TIMESTAMP NOT NULL,
    value_date DATE,
    reversal_of_transaction_id INTEGER,
    related_transaction_id INTEGER,
    compliance_flags JSONB, -- AML, KYC, sanctions flags
    risk_score DECIMAL(5,2),
    is_suspicious BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (teller_id) REFERENCES employees(employee_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    FOREIGN KEY (reversal_of_transaction_id) REFERENCES transactions(transaction_id),
    FOREIGN KEY (related_transaction_id) REFERENCES transactions(transaction_id),
    INDEX idx_transactions_account (account_id, posted_date),
    INDEX idx_transactions_type (transaction_type),
    INDEX idx_transactions_status (status),
    INDEX idx_transactions_date (posted_date)
);

-- 貸款資料表
CREATE TABLE loans (
    loan_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    account_id INTEGER, -- Associated account for loan payments
    loan_number VARCHAR(50) UNIQUE NOT NULL,
    loan_type VARCHAR(50) NOT NULL, -- personal, mortgage, business, auto, etc.
    principal_amount DECIMAL(15,2) NOT NULL,
    interest_rate DECIMAL(7,4) NOT NULL,
    term_months INTEGER NOT NULL,
    origination_date DATE NOT NULL,
    maturity_date DATE NOT NULL,
    payment_frequency VARCHAR(20), -- monthly, biweekly, weekly
    payment_amount DECIMAL(15,2),
    total_interest DECIMAL(15,2),
    total_payments DECIMAL(15,2),
    current_balance DECIMAL(15,2),
    next_payment_date DATE,
    next_payment_amount DECIMAL(15,2),
    days_past_due INTEGER DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, paid_off, defaulted, charged_off
    collateral JSONB, -- Collateral information
    guarantors JSONB, -- Guarantor information
    credit_score_at_origination INTEGER,
    debt_to_income_ratio DECIMAL(5,2),
    loan_to_value_ratio DECIMAL(5,2),
    purpose VARCHAR(255),
    risk_rating VARCHAR(20), -- low, medium, high
    relationship_manager_id INTEGER,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    INDEX idx_loans_customer (customer_id),
    INDEX idx_loans_status (status),
    INDEX idx_loans_maturity (maturity_date)
);

-- 貸款還款資料表
CREATE TABLE loan_payments (
    payment_id SERIAL PRIMARY KEY,
    loan_id INTEGER NOT NULL,
    transaction_id INTEGER NOT NULL,
    payment_date DATE NOT NULL,
    principal_amount DECIMAL(15,2) NOT NULL,
    interest_amount DECIMAL(15,2) NOT NULL,
    fee_amount DECIMAL(10,2) DEFAULT 0,
    late_fee_amount DECIMAL(10,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    payment_method VARCHAR(50),
    is_late BOOLEAN DEFAULT false,
    days_late INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (loan_id) REFERENCES loans(loan_id),
    FOREIGN KEY (transaction_id) REFERENCES transactions(transaction_id),
    INDEX idx_payments_loan (loan_id, payment_date)
);

-- 信用卡資料表
CREATE TABLE credit_cards (
    card_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    account_id INTEGER NOT NULL,
    card_number_encrypted VARCHAR(255) NOT NULL,
    card_type VARCHAR(50) NOT NULL, -- visa, mastercard, amex, etc.
    card_brand VARCHAR(50),
    expiry_month INTEGER NOT NULL,
    expiry_year INTEGER NOT NULL,
    cvv_encrypted VARCHAR(255),
    credit_limit DECIMAL(15,2) NOT NULL,
    available_credit DECIMAL(15,2) NOT NULL,
    current_balance DECIMAL(15,2) DEFAULT 0,
    minimum_payment DECIMAL(15,2),
    payment_due_date DATE,
    last_statement_date DATE,
    next_statement_date DATE,
    interest_rate DECIMAL(7,4),
    cash_advance_limit DECIMAL(15,2),
    cash_advance_balance DECIMAL(15,2) DEFAULT 0,
    points_balance INTEGER DEFAULT 0,
    rewards_earned_this_year DECIMAL(15,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, blocked, expired, cancelled
    is_lost_stolen BOOLEAN DEFAULT false,
    is_reported_lost BOOLEAN DEFAULT false,
    replacement_card_id INTEGER,
    activation_date DATE,
    cancellation_date DATE,
    reason_for_cancellation VARCHAR(255),
    embossed_name VARCHAR(100),
    card_design VARCHAR(50),
    contactless_enabled BOOLEAN DEFAULT true,
    international_usage BOOLEAN DEFAULT true,
    online_usage BOOLEAN DEFAULT true,
    atm_usage BOOLEAN DEFAULT true,
    pin_set BOOLEAN DEFAULT false,
    pin_changed_at TIMESTAMP,
    last_used_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (replacement_card_id) REFERENCES credit_cards(card_id),
    INDEX idx_cards_customer (customer_id),
    INDEX idx_cards_account (account_id),
    INDEX idx_cards_status (status)
);

-- 信用卡交易資料表
CREATE TABLE card_transactions (
    transaction_id SERIAL PRIMARY KEY,
    card_id INTEGER NOT NULL,
    merchant_id INTEGER,
    transaction_type VARCHAR(20) NOT NULL, -- purchase, cash_advance, balance_transfer, etc.
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    exchange_rate DECIMAL(12,6),
    fee_amount DECIMAL(10,2) DEFAULT 0,
    merchant_name VARCHAR(200),
    merchant_category VARCHAR(100),
    merchant_city VARCHAR(100),
    merchant_country VARCHAR(50),
    mcc_code VARCHAR(10), -- Merchant Category Code
    transaction_date TIMESTAMP NOT NULL,
    posting_date DATE,
    authorization_code VARCHAR(20),
    reference_number VARCHAR(100),
    approval_code VARCHAR(20),
    response_code VARCHAR(10),
    is_approved BOOLEAN,
    is_declined BOOLEAN,
    decline_reason VARCHAR(255),
    is_international BOOLEAN DEFAULT false,
    is_online BOOLEAN DEFAULT false,
    is_contactless BOOLEAN DEFAULT false,
    terminal_id VARCHAR(50),
    card_acceptor_id VARCHAR(50),
    acquirer_reference VARCHAR(100),
    network_reference VARCHAR(100),
    settlement_amount DECIMAL(15,2),
    settlement_currency VARCHAR(3),
    settlement_date DATE,
    interchange_fee DECIMAL(10,2),
    network_fee DECIMAL(10,2),
    status VARCHAR(20) DEFAULT 'completed', -- pending, completed, failed, disputed
    dispute_id INTEGER,
    fraud_score DECIMAL(5,2),
    is_suspicious BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (card_id) REFERENCES credit_cards(card_id),
    FOREIGN KEY (merchant_id) REFERENCES merchants(merchant_id),
    FOREIGN KEY (dispute_id) REFERENCES disputes(dispute_id),
    INDEX idx_card_transactions_card (card_id, transaction_date),
    INDEX idx_card_transactions_date (transaction_date),
    INDEX idx_card_transactions_status (status)
);

-- 商家資料表
CREATE TABLE merchants (
    merchant_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    merchant_number VARCHAR(50) UNIQUE NOT NULL,
    business_name VARCHAR(200) NOT NULL,
    dba_name VARCHAR(200), -- Doing Business As
    business_type VARCHAR(50),
    mcc_code VARCHAR(10),
    tax_id_encrypted VARCHAR(255),
    address JSONB,
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    contact_person VARCHAR(100),
    annual_volume DECIMAL(15,2),
    average_ticket DECIMAL(10,2),
    high_ticket DECIMAL(15,2),
    risk_score DECIMAL(5,2),
    status VARCHAR(20) DEFAULT 'active', -- active, suspended, terminated
    onboarding_date DATE,
    termination_date DATE,
    settlement_schedule VARCHAR(20), -- daily, weekly, monthly
    reserve_percentage DECIMAL(5,2) DEFAULT 0,
    current_reserve DECIMAL(15,2) DEFAULT 0,
    processing_limit DECIMAL(15,2),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    INDEX idx_merchants_bank (bank_id),
    INDEX idx_merchants_status (status)
);

-- 投資產品資料表
CREATE TABLE investment_products (
    product_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    product_code VARCHAR(20) UNIQUE NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    product_type VARCHAR(50) NOT NULL, -- mutual_fund, etf, bond, stock, etc.
    asset_class VARCHAR(50), -- equity, fixed_income, alternative, etc.
    risk_level VARCHAR(20), -- low, medium, high
    minimum_investment DECIMAL(15,2),
    management_fee DECIMAL(7,4),
    performance_fee DECIMAL(7,4),
    expense_ratio DECIMAL(7,4),
    benchmark_index VARCHAR(100),
    fund_manager VARCHAR(100),
    inception_date DATE,
    nav DECIMAL(15,4), -- Net Asset Value
    aum DECIMAL(15,2), -- Assets Under Management
    dividend_yield DECIMAL(7,4),
    year_to_date_return DECIMAL(7,4),
    one_year_return DECIMAL(7,4),
    three_year_return DECIMAL(7,4),
    five_year_return DECIMAL(7,4),
    volatility DECIMAL(7,4),
    sharpe_ratio DECIMAL(7,4),
    alpha DECIMAL(7,4),
    beta DECIMAL(7,4),
    r_squared DECIMAL(7,4),
    prospectus_url VARCHAR(255),
    fact_sheet_url VARCHAR(255),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    INDEX idx_products_bank (bank_id),
    INDEX idx_products_type (product_type),
    INDEX idx_products_active (is_active)
);

-- 投資帳戶資料表
CREATE TABLE investment_accounts (
    account_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    account_number VARCHAR(50) UNIQUE NOT NULL,
    account_type VARCHAR(50) NOT NULL, -- brokerage, retirement, education, etc.
    total_value DECIMAL(15,2) DEFAULT 0,
    cash_balance DECIMAL(15,2) DEFAULT 0,
    invested_amount DECIMAL(15,2) DEFAULT 0,
    unrealized_gains_losses DECIMAL(15,2) DEFAULT 0,
    realized_gains_losses DECIMAL(15,2) DEFAULT 0,
    dividends_earned DECIMAL(15,2) DEFAULT 0,
    fees_paid DECIMAL(15,2) DEFAULT 0,
    inception_date DATE NOT NULL,
    last_statement_date DATE,
    next_statement_date DATE,
    status VARCHAR(20) DEFAULT 'active',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    INDEX idx_investment_accounts_customer (customer_id),
    INDEX idx_investment_accounts_status (status)
);

-- 投資持有資料表
CREATE TABLE investment_holdings (
    holding_id SERIAL PRIMARY KEY,
    investment_account_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    quantity DECIMAL(15,8) NOT NULL,
    average_cost_basis DECIMAL(15,4),
    current_price DECIMAL(15,4),
    market_value DECIMAL(15,2),
    unrealized_gain_loss DECIMAL(15,2),
    percent_of_portfolio DECIMAL(5,2),
    acquisition_date DATE NOT NULL,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (investment_account_id) REFERENCES investment_accounts(account_id),
    FOREIGN KEY (product_id) REFERENCES investment_products(product_id),
    INDEX idx_holdings_account (investment_account_id),
    INDEX idx_holdings_product (product_id)
);

-- 投資交易資料表
CREATE TABLE investment_transactions (
    transaction_id SERIAL PRIMARY KEY,
    investment_account_id INTEGER NOT NULL,
    product_id INTEGER,
    transaction_type VARCHAR(20) NOT NULL, -- buy, sell, dividend, split, etc.
    quantity DECIMAL(15,8),
    price DECIMAL(15,4),
    amount DECIMAL(15,2) NOT NULL,
    fee DECIMAL(10,2) DEFAULT 0,
    transaction_date DATE NOT NULL,
    settlement_date DATE,
    broker VARCHAR(100),
    order_type VARCHAR(20), -- market, limit, stop, etc.
    time_in_force VARCHAR(20), -- day, gtc, ioc, fok
    status VARCHAR(20) DEFAULT 'completed',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (investment_account_id) REFERENCES investment_accounts(account_id),
    FOREIGN KEY (product_id) REFERENCES investment_products(product_id),
    INDEX idx_investment_transactions_account (investment_account_id, transaction_date),
    INDEX idx_investment_transactions_type (transaction_type)
);

-- 風險評估資料表
CREATE TABLE risk_assessments (
    assessment_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    assessment_type VARCHAR(50) NOT NULL, -- kyc, credit, investment, etc.
    risk_score DECIMAL(5,2),
    risk_category VARCHAR(20), -- low, medium, high, prohibited
    assessment_date DATE NOT NULL,
    next_assessment_date DATE,
    assessor_id INTEGER,
    assessment_data JSONB,
    recommendations TEXT,
    status VARCHAR(20) DEFAULT 'completed',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (assessor_id) REFERENCES employees(employee_id),
    INDEX idx_assessments_customer (customer_id, assessment_date),
    INDEX idx_assessments_type (assessment_type)
);

-- 合規事件資料表
CREATE TABLE compliance_events (
    event_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    event_type VARCHAR(50) NOT NULL, -- sar, ctr, fatca, etc.
    customer_id INTEGER,
    account_id INTEGER,
    employee_id INTEGER,
    transaction_id INTEGER,
    amount DECIMAL(15,2),
    currency VARCHAR(3),
    description TEXT,
    priority VARCHAR(20) DEFAULT 'medium',
    status VARCHAR(20) DEFAULT 'open',
    assigned_to INTEGER,
    due_date DATE,
    filed_date DATE,
    regulatory_reference VARCHAR(100),
    supporting_documents JSONB,
    resolution TEXT,
    resolved_by INTEGER,
    resolved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (transaction_id) REFERENCES transactions(transaction_id),
    FOREIGN KEY (assigned_to) REFERENCES employees(employee_id),
    FOREIGN KEY (resolved_by) REFERENCES employees(employee_id),
    INDEX idx_compliance_bank (bank_id, created_at),
    INDEX idx_compliance_type (event_type),
    INDEX idx_compliance_status (status)
);

-- 審計日誌資料表
CREATE TABLE audit_logs (
    log_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    table_name VARCHAR(100) NOT NULL,
    record_id INTEGER NOT NULL,
    operation VARCHAR(10) NOT NULL, -- INSERT, UPDATE, DELETE
    old_values JSONB,
    new_values JSONB,
    changed_by INTEGER,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    user_agent TEXT,
    session_id VARCHAR(255),
    reason_for_change TEXT,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (changed_by) REFERENCES users(user_id),
    INDEX idx_audit_bank (bank_id, changed_at),
    INDEX idx_audit_table (table_name, record_id),
    INDEX idx_audit_user (changed_by, changed_at)
);

-- 系統參數資料表
CREATE TABLE system_parameters (
    parameter_id SERIAL PRIMARY KEY,
    bank_id INTEGER,
    parameter_group VARCHAR(50) NOT NULL,
    parameter_name VARCHAR(100) NOT NULL,
    parameter_value TEXT,
    parameter_type VARCHAR(20) DEFAULT 'string', -- string, number, boolean, json
    description TEXT,
    is_system BOOLEAN DEFAULT false, -- System-wide vs bank-specific
    is_editable BOOLEAN DEFAULT true,
    validation_rules JSONB,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    UNIQUE KEY uk_parameters_bank_group_name (bank_id, parameter_group, parameter_name)
);

-- 批次處理作業資料表
CREATE TABLE batch_jobs (
    job_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    job_type VARCHAR(50) NOT NULL,
    job_name VARCHAR(100) NOT NULL,
    status VARCHAR(20) DEFAULT 'pending',
    priority INTEGER DEFAULT 5,
    scheduled_time TIMESTAMP,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    error_message TEXT,
    total_records INTEGER DEFAULT 0,
    processed_records INTEGER DEFAULT 0,
    failed_records INTEGER DEFAULT 0,
    parameters JSONB,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_jobs_bank (bank_id, status),
    INDEX idx_jobs_type (job_type),
    INDEX idx_jobs_status (status)
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定銀行系統需求和功能範圍（帳戶管理、交易處理、風險控制、合規）
- [ ] 設計 PostgreSQL 資料結構和金融模型
- [ ] 初始化 Spring Boot 專案與 Maven 配置
- [ ] 配置開發環境（Java, PostgreSQL, Kafka）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Spring Boot 基礎架構

- [ ] 設置 Spring Boot 專案結構和多模組設計
- [ ] 配置 Spring Data JPA 和 PostgreSQL 連線
- [ ] 設置 Spring Security 和認證系統
- [ ] 配置 Apache Kafka 訊息佇列
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與機構管理

- [ ] 實現銀行機構和分支管理系統
- [ ] 創建員工和角色權限管理
- [ ] 實現客戶資料和 KYC 系統
- [ ] 添加機構設定和參數管理
- [ ] 測試用戶和機構功能

### Day 4: 帳戶管理系統

- [ ] 實現帳戶創建和類型管理
- [ ] 創建帳戶餘額和狀態追蹤
- [ ] 實現帳戶關聯和聯合帳戶功能
- [ ] 添加帳戶權限和授權管理
- [ ] 測試帳戶管理功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Ant Design UI 組件庫
- [ ] 實現登入和認證表單
- [ ] 創建儀表板和導航結構
- [ ] 連接前端與 Spring Boot API

### Day 6: 交易處理系統

- [ ] 實現交易創建和處理引擎
- [ ] 創建交易驗證和授權機制
- [ ] 添加交易狀態追蹤和通知
- [ ] 實現交易沖正和調整功能
- [ ] 測試交易處理系統

### Day 7: 貸款管理系統

- [ ] 實現貸款產品和申請處理
- [ ] 創建貸款評估和批准流程
- [ ] 添加貸款還款和追蹤系統
- [ ] 實現貸款違約監測和處理
- [ ] 測試貸款管理功能

### Day 8: 信用卡系統開發

- [ ] 實現信用卡發行和激活系統
- [ ] 創建信用卡交易處理引擎
- [ ] 添加信用卡帳單和支付系統
- [ ] 實現信用卡欺詐監測和預警
- [ ] 測試信用卡功能

### Day 9: 投資管理系統

- [ ] 實現投資產品目錄管理
- [ ] 創建投資帳戶和持有追蹤
- [ ] 添加投資交易和結算系統
- [ ] 實現投資組合分析和報告
- [ ] 測試投資管理功能

### Day 10: 風險管理系統

- [ ] 實現風險評估和評分系統
- [ ] 創建風險監測和警報機制
- [ ] 添加風險報告和分析功能
- [ ] 實現風險緩解和控制措施
- [ ] 測試風險管理功能

### Day 11: 合規系統開發

- [ ] 實現 AML 和 KYC 合規檢查
- [ ] 創建監管報告和申報系統
- [ ] 添加審計追蹤和日誌系統
- [ ] 實現合規事件管理和追蹤
- [ ] 測試合規系統

### Day 12: 測試與品質保證

- [ ] 編寫 JUnit 5 單元測試和整合測試
- [ ] 實現 Testcontainers 測試環境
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

- Spring Security 企業級認證
- 多因素認證和生物辨識支援
- 基於角色的細粒度權限控制
- 安全的會話管理和逾時控制

### 資料安全

- 資料加密儲存（密碼、個人資訊、金融資料）
- PCI DSS 支付卡資料安全標準合規
- 安全的資料備份和災難恢復
- 資料訪問稽核和追蹤機制

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- 安全的 API 金鑰管理和驗證

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置
- Kafka 分區和消費者群組擴展
- 負載均衡和自動擴展機制

### 功能擴展性

- 外掛系統架構設計
- 第三方服務整合介面（核心銀行系統、支付閘道）
- 多機構和多貨幣支援
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- 本地 PostgreSQL 和 Kafka 環境
- 開發工具和熱重載配置

### 生產環境

- AWS 或私有雲端部署方案
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- PostgreSQL 和 Kafka 監控工具
- 金融交易監控和警報系統
- 備份策略和災難恢復計劃

## 專案特色功能

1. **企業級金融交易處理** - 高並發交易處理和即時帳戶更新
2. **智慧風險管理系統** - AI 驅動的風險評估和預警機制
3. **完整合規管理框架** - AML、KYC、監管報告自動化處理
4. **多渠道銀行服務** - 分支、ATM、線上、行動銀行整合服務
5. **即時通知系統** - 交易通知、帳戶警報、安全警示即時推送
6. **進階分析報表** - 客戶行為分析、產品績效、風險指標視覺化報表

## 風險評估與應對策略

### 技術風險

- **交易一致性** - 實施分散式事務和補償機制
- **效能瓶頸** - 使用快取和非同步處理優化效能
- **資料完整性** - 多重驗證和稽核機制確保資料準確性

### 業務風險

- **金融風險控制** - 實施多層風險評估和監控機制
- **監管合規風險** - 持續監測法規變化和自動化合規檢查
- **系統可用性風險** - 高可用性架構和災難恢復計劃

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
