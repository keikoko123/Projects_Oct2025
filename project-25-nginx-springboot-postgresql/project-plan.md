# Project 25: 銀行業務管理系統 - Nginx + Spring Boot + PostgreSQL

## 專案背景與目標

**主題領域：** 金融服務、銀行業務管理
**專案特色：** 企業級銀行業務管理平台，支援核心銀行業務和風險管理。

**專案目標：**

- 建立完整的銀行業務管理生態系統
- 實現核心銀行業務處理和帳戶管理
- 提供風險管理和合規監控功能
- 支援多分支機構和多貨幣管理

## 技術棧詳細規格

```
前端層：React + Redux + Material-UI + Chart.js
後端層：Java + Spring Boot + Spring Security
資料層：PostgreSQL + Redis (Cache/Session)
訊息佇列：Apache Kafka + RabbitMQ
文件處理：Apache POI + iText
報表系統：JasperReports + BIRT
測試：JUnit 5 + Testcontainers + Selenium
監控：Prometheus + Grafana + ELK Stack
CI/CD：Jenkins + Docker + Kubernetes
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React Admin    │◄──►│     Nginx       │◄──►│ Spring Boot     │
│  + Material-UI  │    │  (Load Balancer)│    │  + REST API     │
│  + Banking UI   │    │                 │    │  + Security     │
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
-- 銀行機構資料表
CREATE TABLE banks (
    bank_id SERIAL PRIMARY KEY,
    bank_code VARCHAR(20) UNIQUE NOT NULL,
    bank_name VARCHAR(200) NOT NULL,
    bank_type VARCHAR(50), -- commercial, investment, central, cooperative
    license_number VARCHAR(100),
    registration_number VARCHAR(100),
    tax_id VARCHAR(50),
    headquarters_address JSON,
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    logo_url VARCHAR(255),
    swift_code VARCHAR(11),
    routing_number VARCHAR(20),
    established_date DATE,
    total_assets DECIMAL(20,2),
    total_liabilities DECIMAL(20,2),
    net_worth DECIMAL(20,2),
    currency VARCHAR(3) DEFAULT 'USD',
    timezone VARCHAR(50) DEFAULT 'UTC',
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, suspended, liquidated
    regulatory_status VARCHAR(20) DEFAULT 'compliant', -- compliant, under_review, non_compliant
    settings JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_banks_code (bank_code),
    INDEX idx_banks_type (bank_type),
    INDEX idx_banks_status (status)
);

-- 分支機構資料表
CREATE TABLE branches (
    branch_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_code VARCHAR(20) NOT NULL,
    branch_name VARCHAR(200) NOT NULL,
    branch_type VARCHAR(50), -- headquarters, main_branch, regional, sub_branch
    manager_id INTEGER,
    address JSON NOT NULL,
    phone VARCHAR(20),
    email VARCHAR(100),
    fax VARCHAR(20),
    location GEOMETRY(POINT, 4326),
    timezone VARCHAR(50),
    operating_hours JSON,
    services JSON, -- Array of services offered
    employee_count INTEGER DEFAULT 0,
    customer_count INTEGER DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, under_renovation, closed
    is_headquarters BOOLEAN DEFAULT false,
    regulatory_id VARCHAR(100),
    settings JSONB,
    is_active BOOLEAN DEFAULT true,
    opened_date DATE,
    closed_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_branches_bank (bank_id),
    INDEX idx_branches_code (branch_code),
    INDEX idx_branches_location (USING GIST (location))
);

-- 客戶資料表
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_id INTEGER,
    customer_number VARCHAR(50) UNIQUE NOT NULL,
    customer_type VARCHAR(20) DEFAULT 'individual', -- individual, business, corporate, government
    title VARCHAR(20), -- Mr, Mrs, Ms, Dr, etc.
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    company_name VARCHAR(200),
    date_of_birth DATE,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    citizenship VARCHAR(50),
    marital_status VARCHAR(20),
    identification_type VARCHAR(50), -- passport, national_id, driving_license
    identification_number VARCHAR(100),
    tax_id VARCHAR(50),
    social_security_number_encrypted VARCHAR(255),
    occupation VARCHAR(100),
    employer VARCHAR(200),
    annual_income DECIMAL(15,2),
    net_worth DECIMAL(15,2),
    risk_tolerance VARCHAR(20), -- conservative, moderate, aggressive
    investment_objective VARCHAR(100),
    address JSON,
    mailing_address JSON,
    phone VARCHAR(20),
    mobile_phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    preferred_language VARCHAR(10) DEFAULT 'en',
    marketing_consent BOOLEAN DEFAULT false,
    credit_score INTEGER,
    credit_rating VARCHAR(10), -- AAA, AA, A, BBB, etc.
    relationship_manager_id INTEGER,
    vip_level VARCHAR(20) DEFAULT 'standard', -- standard, silver, gold, platinum, diamond
    total_assets DECIMAL(15,2) DEFAULT 0,
    total_liabilities DECIMAL(15,2) DEFAULT 0,
    net_worth DECIMAL(15,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, suspended, closed
    kyc_status VARCHAR(20) DEFAULT 'pending', -- pending, in_progress, approved, rejected
    kyc_completed_at TIMESTAMP,
    last_review_date DATE,
    next_review_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    INDEX idx_customers_bank (bank_id),
    INDEX idx_customers_branch (branch_id),
    INDEX idx_customers_type (customer_type),
    INDEX idx_customers_status (status),
    INDEX idx_customers_kyc (kyc_status)
);

-- 帳戶資料表
CREATE TABLE accounts (
    account_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_id INTEGER,
    customer_id INTEGER NOT NULL,
    account_number VARCHAR(50) UNIQUE NOT NULL,
    account_type VARCHAR(50) NOT NULL, -- checking, savings, cd, loan, credit_card, investment
    product_id INTEGER,
    currency VARCHAR(3) DEFAULT 'USD',
    balance DECIMAL(15,2) DEFAULT 0,
    available_balance DECIMAL(15,2) DEFAULT 0,
    hold_amount DECIMAL(15,2) DEFAULT 0,
    interest_rate DECIMAL(8,4),
    minimum_balance DECIMAL(15,2),
    monthly_fee DECIMAL(15,2),
    overdraft_limit DECIMAL(15,2),
    overdraft_protection BOOLEAN DEFAULT false,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, frozen, closed, dormant
    open_date DATE NOT NULL,
    close_date DATE,
    maturity_date DATE, -- For CDs and term deposits
    relationship_manager_id INTEGER,
    joint_owners JSON, -- Array of customer IDs for joint accounts
    authorized_signers JSON,
    statement_frequency VARCHAR(20) DEFAULT 'monthly', -- monthly, quarterly, annually
    last_statement_date DATE,
    next_statement_date DATE,
    e_statement BOOLEAN DEFAULT true,
    paper_statement BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    INDEX idx_accounts_bank (bank_id),
    INDEX idx_accounts_customer (customer_id),
    INDEX idx_accounts_type (account_type),
    INDEX idx_accounts_status (status),
    INDEX idx_accounts_number (account_number)
);

-- 交易資料表
CREATE TABLE transactions (
    transaction_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    account_id INTEGER NOT NULL,
    transaction_number VARCHAR(100) UNIQUE NOT NULL,
    transaction_type VARCHAR(50) NOT NULL, -- deposit, withdrawal, transfer, payment, fee, interest, adjustment
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    exchange_rate DECIMAL(12,6),
    original_amount DECIMAL(15,2),
    original_currency VARCHAR(3),
    balance_before DECIMAL(15,2),
    balance_after DECIMAL(15,2),
    fee_amount DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    description TEXT,
    reference_number VARCHAR(100),
    counterparty_account VARCHAR(50),
    counterparty_name VARCHAR(200),
    counterparty_bank VARCHAR(100),
    transaction_date TIMESTAMP NOT NULL,
    value_date DATE,
    posting_date DATE,
    channel VARCHAR(50), -- branch, atm, online, mobile, phone, wire
    location VARCHAR(255),
    ip_address VARCHAR(45),
    device_info JSON,
    authorization_code VARCHAR(50),
    approval_required BOOLEAN DEFAULT false,
    approved_by INTEGER,
    approved_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'completed', -- pending, completed, failed, cancelled, reversed
    reversal_of_transaction_id INTEGER,
    related_transactions JSON, -- Array of related transaction IDs
    category VARCHAR(50), -- groceries, utilities, entertainment, etc.
    tags JSON,
    notes TEXT,
    attachments JSON,
    is_reconciled BOOLEAN DEFAULT false,
    reconciled_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    FOREIGN KEY (reversal_of_transaction_id) REFERENCES transactions(transaction_id),
    INDEX idx_transactions_bank (bank_id, transaction_date),
    INDEX idx_transactions_account (account_id, transaction_date),
    INDEX idx_transactions_type (transaction_type),
    INDEX idx_transactions_date (transaction_date),
    INDEX idx_transactions_status (status)
);

-- 貸款資料表
CREATE TABLE loans (
    loan_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    branch_id INTEGER,
    customer_id INTEGER NOT NULL,
    account_id INTEGER, -- Associated loan account
    loan_number VARCHAR(50) UNIQUE NOT NULL,
    loan_type VARCHAR(50) NOT NULL, -- personal, mortgage, auto, business, student
    product_id INTEGER,
    principal_amount DECIMAL(15,2) NOT NULL,
    interest_rate DECIMAL(8,4) NOT NULL,
    term_months INTEGER NOT NULL,
    payment_frequency VARCHAR(20) DEFAULT 'monthly', -- weekly, biweekly, monthly
    monthly_payment DECIMAL(15,2),
    origination_date DATE NOT NULL,
    first_payment_date DATE,
    maturity_date DATE,
    current_balance DECIMAL(15,2) NOT NULL,
    accrued_interest DECIMAL(15,2) DEFAULT 0,
    late_fees DECIMAL(15,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, paid_off, defaulted, charged_off, sold
    risk_rating VARCHAR(20), -- low, medium, high
    collateral JSON, -- Collateral information
    guarantors JSON, -- Array of guarantor customer IDs
    loan_officer_id INTEGER,
    relationship_manager_id INTEGER,
    credit_score_at_origination INTEGER,
    debt_to_income_ratio DECIMAL(5,2),
    loan_to_value_ratio DECIMAL(5,2),
    payment_history JSON, -- Array of payment records
    next_payment_date DATE,
    next_payment_amount DECIMAL(15,2),
    days_past_due INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (loan_officer_id) REFERENCES employees(employee_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    INDEX idx_loans_bank (bank_id),
    INDEX idx_loans_customer (customer_id),
    INDEX idx_loans_type (loan_type),
    INDEX idx_loans_status (status)
);

-- 貸款還款資料表
CREATE TABLE loan_payments (
    payment_id SERIAL PRIMARY KEY,
    loan_id INTEGER NOT NULL,
    transaction_id INTEGER NOT NULL,
    payment_date DATE NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    principal_amount DECIMAL(15,2) NOT NULL,
    interest_amount DECIMAL(15,2) NOT NULL,
    fee_amount DECIMAL(15,2) DEFAULT 0,
    escrow_amount DECIMAL(15,2) DEFAULT 0,
    payment_method VARCHAR(50), -- check, ach, wire, cash
    payment_status VARCHAR(20) DEFAULT 'completed', -- pending, completed, failed, returned
    late_fee DECIMAL(15,2) DEFAULT 0,
    is_late BOOLEAN DEFAULT false,
    days_late INTEGER DEFAULT 0,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (loan_id) REFERENCES loans(loan_id),
    FOREIGN KEY (transaction_id) REFERENCES transactions(transaction_id),
    INDEX idx_loan_payments_loan (loan_id, payment_date),
    INDEX idx_loan_payments_date (payment_date),
    INDEX idx_loan_payments_status (payment_status)
);

-- 信用卡資料表
CREATE TABLE credit_cards (
    card_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    account_id INTEGER NOT NULL,
    card_number_encrypted VARCHAR(255) NOT NULL,
    card_type VARCHAR(50), -- debit, credit, prepaid
    card_brand VARCHAR(20), -- visa, mastercard, amex, discover
    expiry_month INTEGER NOT NULL,
    expiry_year INTEGER NOT NULL,
    cvv_encrypted VARCHAR(255),
    credit_limit DECIMAL(15,2),
    available_credit DECIMAL(15,2),
    current_balance DECIMAL(15,2),
    minimum_payment DECIMAL(15,2),
    payment_due_date DATE,
    last_payment_date DATE,
    last_payment_amount DECIMAL(15,2),
    interest_rate DECIMAL(8,4),
    cash_advance_limit DECIMAL(15,2),
    cash_advance_balance DECIMAL(15,2),
    points_balance INTEGER DEFAULT 0,
    rewards_earned DECIMAL(15,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, blocked, expired, cancelled, lost_stolen
    card_status_reason VARCHAR(100),
    activated_at TIMESTAMP,
    blocked_at TIMESTAMP,
    blocked_reason VARCHAR(100),
    pin_attempts INTEGER DEFAULT 0,
    pin_blocked BOOLEAN DEFAULT false,
    contactless_enabled BOOLEAN DEFAULT true,
    international_usage BOOLEAN DEFAULT true,
    online_usage BOOLEAN DEFAULT true,
    atm_usage BOOLEAN DEFAULT true,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (account_id) REFERENCES accounts(account_id),
    INDEX idx_credit_cards_bank (bank_id),
    INDEX idx_credit_cards_customer (customer_id),
    INDEX idx_credit_cards_account (account_id),
    INDEX idx_credit_cards_status (status)
);

-- 投資產品資料表
CREATE TABLE investment_products (
    product_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    product_code VARCHAR(50) UNIQUE NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    product_type VARCHAR(50) NOT NULL, -- mutual_fund, etf, stock, bond, cd, annuity
    category VARCHAR(50), -- equity, fixed_income, balanced, alternative
    risk_level VARCHAR(20), -- low, medium, high
    minimum_investment DECIMAL(15,2),
    management_fee DECIMAL(8,4),
    performance_fee DECIMAL(8,4),
    expense_ratio DECIMAL(8,4),
    currency VARCHAR(3) DEFAULT 'USD',
    isin VARCHAR(12), -- International Securities Identification Number
    cusip VARCHAR(9), -- Committee on Uniform Securities Identification Procedures
    sedol VARCHAR(7), -- Stock Exchange Daily Official List
    bloomberg_ticker VARCHAR(20),
    yahoo_ticker VARCHAR(20),
    description TEXT,
    investment_objective TEXT,
    strategy TEXT,
    benchmark VARCHAR(100),
    inception_date DATE,
    aum DECIMAL(20,2), -- Assets Under Management
    nav DECIMAL(15,4), -- Net Asset Value
    nav_date DATE,
    yield DECIMAL(8,4),
    distribution_frequency VARCHAR(20), -- monthly, quarterly, annually
    is_active BOOLEAN DEFAULT true,
    is_available BOOLEAN DEFAULT true,
    restrictions JSON,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_investment_products_bank (bank_id),
    INDEX idx_investment_products_type (product_type),
    INDEX idx_investment_products_risk (risk_level)
);

-- 投資帳戶資料表
CREATE TABLE investment_accounts (
    account_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    account_number VARCHAR(50) UNIQUE NOT NULL,
    account_type VARCHAR(50) NOT NULL, -- brokerage, retirement, education, trust
    currency VARCHAR(3) DEFAULT 'USD',
    total_value DECIMAL(15,2) DEFAULT 0,
    cash_balance DECIMAL(15,2) DEFAULT 0,
    invested_amount DECIMAL(15,2) DEFAULT 0,
    unrealized_gains_losses DECIMAL(15,2) DEFAULT 0,
    realized_gains_losses DECIMAL(15,2) DEFAULT 0,
    dividends_earned DECIMAL(15,2) DEFAULT 0,
    interest_earned DECIMAL(15,2) DEFAULT 0,
    fees_paid DECIMAL(15,2) DEFAULT 0,
    tax_year_gains_losses DECIMAL(15,2) DEFAULT 0,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, restricted, closed
    investment_objective VARCHAR(100),
    risk_tolerance VARCHAR(20),
    time_horizon VARCHAR(20), -- short_term, medium_term, long_term
    investment_manager_id INTEGER,
    relationship_manager_id INTEGER,
    is_retirement_account BOOLEAN DEFAULT false,
    retirement_type VARCHAR(20), -- ira, 401k, roth_ira, pension
    contribution_limit DECIMAL(15,2),
    employer_match DECIMAL(8,4),
    vesting_schedule JSON,
    required_minimum_distribution DECIMAL(15,2),
    is_active BOOLEAN DEFAULT true,
    opened_date DATE NOT NULL,
    closed_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (investment_manager_id) REFERENCES employees(employee_id),
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id),
    INDEX idx_investment_accounts_bank (bank_id),
    INDEX idx_investment_accounts_customer (customer_id),
    INDEX idx_investment_accounts_type (account_type)
);

-- 投資持有資料表
CREATE TABLE investment_holdings (
    holding_id SERIAL PRIMARY KEY,
    investment_account_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    symbol VARCHAR(20),
    quantity DECIMAL(15,8) NOT NULL,
    average_cost_basis DECIMAL(15,4),
    current_price DECIMAL(15,4),
    market_value DECIMAL(15,2),
    unrealized_gain_loss DECIMAL(15,2),
    unrealized_gain_loss_percentage DECIMAL(8,4),
    purchase_date DATE NOT NULL,
    last_updated TIMESTAMP,
    asset_allocation_percentage DECIMAL(5,2),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (investment_account_id) REFERENCES investment_accounts(account_id),
    FOREIGN KEY (product_id) REFERENCES investment_products(product_id),
    INDEX idx_holdings_account (investment_account_id),
    INDEX idx_holdings_product (product_id),
    INDEX idx_holdings_symbol (symbol)
);

-- 投資交易資料表
CREATE TABLE investment_transactions (
    transaction_id SERIAL PRIMARY KEY,
    investment_account_id INTEGER NOT NULL,
    product_id INTEGER,
    transaction_type VARCHAR(50) NOT NULL, -- buy, sell, dividend, interest, split, merger
    symbol VARCHAR(20),
    quantity DECIMAL(15,8),
    price DECIMAL(15,4),
    amount DECIMAL(15,2),
    fees DECIMAL(15,2) DEFAULT 0,
    transaction_date DATE NOT NULL,
    settlement_date DATE,
    counterparty VARCHAR(100),
    broker VARCHAR(100),
    notes TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (investment_account_id) REFERENCES investment_accounts(account_id),
    FOREIGN KEY (product_id) REFERENCES investment_products(product_id),
    INDEX idx_investment_transactions_account (investment_account_id, transaction_date),
    INDEX idx_investment_transactions_type (transaction_type),
    INDEX idx_investment_transactions_symbol (symbol)
);

-- 風險評估資料表
CREATE TABLE risk_assessments (
    assessment_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    assessment_type VARCHAR(50) NOT NULL, -- kyc, credit, investment, operational
    assessment_date DATE NOT NULL,
    next_assessment_date DATE,
    risk_score INTEGER, -- 1-100, higher is riskier
    risk_level VARCHAR(20), -- low, medium, high, critical
    risk_factors JSON,
    mitigation_measures JSON,
    assessment_criteria JSON,
    conducted_by INTEGER NOT NULL,
    reviewed_by INTEGER,
    reviewed_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'completed', -- draft, in_progress, completed, expired
    is_current BOOLEAN DEFAULT true,
    notes TEXT,
    attachments JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (conducted_by) REFERENCES employees(employee_id),
    FOREIGN KEY (reviewed_by) REFERENCES employees(employee_id),
    INDEX idx_risk_assessments_customer (customer_id, assessment_date),
    INDEX idx_risk_assessments_type (assessment_type),
    INDEX idx_risk_assessments_risk_level (risk_level)
);

-- 合規檢查資料表
CREATE TABLE compliance_checks (
    check_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    entity_type VARCHAR(20) NOT NULL, -- customer, account, transaction, employee
    entity_id INTEGER NOT NULL,
    check_type VARCHAR(50) NOT NULL, -- aml, kyc, sanctions, pep, adverse_media
    check_date DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'pending', -- pending, passed, failed, requires_review
    risk_score INTEGER, -- 1-100
    risk_level VARCHAR(20), -- low, medium, high, critical
    findings JSON,
    recommendations JSON,
    conducted_by VARCHAR(50), -- system, manual, third_party
    reviewed_by INTEGER,
    reviewed_at TIMESTAMP,
    clearance_expires_at DATE,
    is_cleared BOOLEAN DEFAULT false,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (reviewed_by) REFERENCES employees(employee_id),
    INDEX idx_compliance_checks_bank (bank_id, check_date),
    INDEX idx_compliance_checks_entity (entity_type, entity_id),
    INDEX idx_compliance_checks_type (check_type),
    INDEX idx_compliance_checks_status (status)
);

-- 銀行產品資料表
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    product_code VARCHAR(50) UNIQUE NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    product_type VARCHAR(50) NOT NULL, -- account, loan, credit_card, investment, insurance
    category VARCHAR(50),
    description TEXT,
    features JSON,
    benefits JSON,
    requirements JSON,
    fees JSON,
    interest_rates JSON,
    terms_and_conditions TEXT,
    target_customer_segment VARCHAR(50), -- retail, business, corporate, private_banking
    minimum_age INTEGER,
    maximum_age INTEGER,
    minimum_income DECIMAL(15,2),
    minimum_deposit DECIMAL(15,2),
    is_active BOOLEAN DEFAULT true,
    is_featured BOOLEAN DEFAULT false,
    sort_order INTEGER DEFAULT 0,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_products_bank (bank_id),
    INDEX idx_products_type (product_type),
    INDEX idx_products_category (category)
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
    title VARCHAR(100) NOT NULL,
    department VARCHAR(100),
    division VARCHAR(100),
    hire_date DATE NOT NULL,
    termination_date DATE,
    manager_id INTEGER,
    work_email VARCHAR(100) UNIQUE,
    personal_email VARCHAR(100),
    work_phone VARCHAR(20),
    mobile_phone VARCHAR(20),
    emergency_contact JSON,
    address JSON,
    date_of_birth DATE,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    identification_number VARCHAR(50),
    tax_id VARCHAR(50),
    salary DECIMAL(15,2),
    pay_frequency VARCHAR(20) DEFAULT 'monthly',
    benefits JSON,
    skills JSON,
    certifications JSON,
    licenses JSON, -- Banking licenses and certifications
    access_level VARCHAR(20) DEFAULT 'teller', -- teller, supervisor, manager, executive, admin
    permissions JSON,
    security_clearance VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_employees_bank (bank_id),
    INDEX idx_employees_branch (branch_id),
    INDEX idx_employees_department (department)
);

-- 稽核日誌資料表
CREATE TABLE audit_logs (
    log_id SERIAL PRIMARY KEY,
    bank_id INTEGER NOT NULL,
    user_id INTEGER,
    table_name VARCHAR(100) NOT NULL,
    record_id INTEGER NOT NULL,
    operation VARCHAR(10) NOT NULL, -- INSERT, UPDATE, DELETE, SELECT
    old_values JSON,
    new_values JSON,
    ip_address VARCHAR(45),
    user_agent TEXT,
    session_id VARCHAR(255),
    business_justification TEXT,
    risk_assessment VARCHAR(20), -- low, medium, high
    compliance_check BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (user_id) REFERENCES employees(employee_id),
    INDEX idx_audit_bank (bank_id, created_at),
    INDEX idx_audit_user (user_id, created_at),
    INDEX idx_audit_table (table_name, record_id),
    INDEX idx_audit_operation (operation)
);

-- 系統設定資料表
CREATE TABLE system_settings (
    setting_id SERIAL PRIMARY KEY,
    bank_id INTEGER,
    setting_group VARCHAR(50) NOT NULL,
    setting_name VARCHAR(100) NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(20) DEFAULT 'string', -- string, number, boolean, json
    description TEXT,
    is_system BOOLEAN DEFAULT false, -- System-wide vs bank-specific
    is_editable BOOLEAN DEFAULT true,
    validation_rules JSON,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bank_id) REFERENCES banks(bank_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    UNIQUE KEY uk_settings_bank_group_name (bank_id, setting_group, setting_name)
);

-- 快取資料結構 (Redis)
{
  key: 'account:{accountId}:balance',
  value: {
    accountId: 'acc-123',
    balance: 15000.00,
    availableBalance: 14800.00,
    lastUpdated: Date,
    currency: 'USD'
  },
  ttl: 300 // 5 minutes
}

// 客戶統計快取 (Redis)
{
  key: 'customer:{customerId}:summary',
  value: {
    customerId: 'cust-123',
    totalAssets: 250000,
    totalLiabilities: 180000,
    netWorth: 70000,
    accountCount: 5,
    lastTransaction: Date,
    riskScore: 25,
    vipLevel: 'gold'
  },
  ttl: 1800 // 30 minutes
}

// 銀行統計快取 (Redis)
{
  key: 'bank:{bankId}:stats',
  value: {
    bankId: 'bank-123',
    totalCustomers: 50000,
    totalAccounts: 75000,
    totalDeposits: 2500000000,
    totalLoans: 1800000000,
    netIncome: 45000000,
    roe: 0.125, // Return on Equity
    roa: 0.015, // Return on Assets
    lastUpdated: Date
  },
  ttl: 3600 // 1 hour
}
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定銀行業務管理系統需求和功能範圍（帳戶管理、交易處理、貸款管理、風險控制）
- [ ] 設計 PostgreSQL 資料結構和銀行業務模型
- [ ] 初始化 Spring Boot 專案與環境設置
- [ ] 配置開發環境（Java, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Spring Boot 基礎架構

- [ ] 設置 Spring Boot 專案結構和模組劃分
- [ ] 配置 PostgreSQL 和 JPA/Hibernate
- [ ] 設置 Spring Security 和認證系統
- [ ] 配置 Redis 快取和會話管理
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與機構管理

- [ ] 實現多銀行機構和分支管理系統
- [ ] 創建客戶資料和 KYC 管理功能
- [ ] 實現員工權限和角色管理系統
- [ ] 添加系統設定和參數管理功能
- [ ] 測試機構和用戶功能

### Day 4: 帳戶管理系統

- [ ] 實現帳戶創建和類型管理系統
- [ ] 創建帳戶餘額和狀態追蹤功能
- [ ] 添加帳戶關聯和聯合帳戶管理
- [ ] 實現帳戶報表和對帳單系統
- [ ] 測試帳戶管理功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Material-UI 組件庫和主題
- [ ] 實現登入和認證表單系統
- [ ] 創建銀行業務儀表板和導航結構
- [ ] 連接前端與 Spring Boot API

### Day 6: 交易處理系統

- [ ] 實現交易記錄和處理引擎系統
- [ ] 創建交易驗證和授權機制
- [ ] 添加交易沖正和調整功能
- [ ] 實現交易分類和標籤管理系統
- [ ] 測試交易處理功能

### Day 7: 貸款管理系統

- [ ] 實現貸款申請和審核工作流程
- [ ] 創建貸款還款和利息計算系統
- [ ] 添加貸款擔保和抵押品管理功能
- [ ] 實現貸款風險評估和監控系統
- [ ] 測試貸款管理功能

### Day 8: 信用卡系統開發

- [ ] 實現信用卡申請和核發系統
- [ ] 創建信用卡交易和授權機制
- [ ] 添加信用卡還款和費用管理功能
- [ ] 實現信用卡詐欺偵測和預警系統
- [ ] 測試信用卡系統功能

### Day 9: 投資管理系統

- [ ] 實現投資產品目錄和交易系統
- [ ] 創建投資組合追蹤和分析功能
- [ ] 添加投資風險評估和建議系統
- [ ] 實現投資報表和稅務申報功能
- [ ] 測試投資管理功能

### Day 10: 風險管理系統

- [ ] 實現風險評估和信用評分系統
- [ ] 創建合規檢查和監控機制
- [ ] 添加風險預警和報告系統
- [ ] 實現風險緩解和控制措施管理
- [ ] 測試風險管理功能

### Day 11: 合規監控系統

- [ ] 實現 AML 和 KYC 合規檢查系統
- [ ] 創建監管報告和申報機制
- [ ] 添加內部稽核和控制系統
- [ ] 實現合規違規偵測和處理功能
- [ ] 測試合規監控功能

### Day 12: 測試與品質保證

- [ ] 編寫 JUnit 5 單元測試和整合測試
- [ ] 實現 Selenium 瀏覽器測試系統
- [ ] 進行效能和負載測試
- [ ] 修復發現的錯誤和問題
- [ ] 程式碼品質檢查和優化

### Day 13: 部署準備

- [ ] 配置生產環境設定和環境變數
- [ ] 設置 Nginx 伺服器優化和配置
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

- Spring Security 企業級認證系統
- 多銀行租戶隔離和資料訪問控制
- 基於角色和資源的細粒度權限管理
- 安全的金融資料保護和隱私控制

### 資料安全

- 輸入驗證和 SQL 注入防護機制
- 敏感資料加密儲存（帳戶資訊、金融資料）
- 安全的交易處理和驗證機制
- 資料備份和災難恢復策略實施

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置機制
- DDoS 攻擊防護和速率限制機制
- 安全的金融交易協議保護

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置方案
- Redis Cluster 快取水平擴展策略實施
- 應用程式伺服器自動擴展機制

### 功能擴展性

- 外掛系統架構設計和擴展介面
- 第三方服務整合介面（支付系統、信用機構）
- 多貨幣和多語言支援系統
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化環境
- 本地 PostgreSQL 和 Redis 環境設定
- 熱重載開發環境和調試支援

### 生產環境

- AWS 或企業私有雲端部署方案
- Kubernetes 容器協調管理系統
- 持續整合與交付管道建設
- 藍綠部署和滾動更新策略實施

### 監控與維護

- 應用程式效能監控和指標收集系統
- PostgreSQL 和 Redis 監控工具配置
- 銀行業務系統日誌聚合分析
- 備份策略和災難恢復計劃制定

## 專案特色功能

1. **核心銀行業務** - 完整的帳戶和交易管理系統
2. **風險管理平台** - 信用評估和風險監控整合系統
3. **合規自動化** - AML/KYC 自動化和監管報告系統
4. **投資銀行服務** - 證券交易和投資組合管理功能
5. **數位銀行體驗** - 現代化使用者介面和行動銀行服務
6. **企業級整合** - 多系統整合和企業服務匯流排架構

## 風險評估與應對策略

### 技術風險

- **金融資料安全性** - 多層加密和訪問控制確保資料安全
- **交易處理準確性** - 多重驗證和稽核機制確保交易正確性
- **系統可用性要求** - 高可用性架構和災難恢復計劃實施

### 業務風險

- **法規合規要求** - 嚴格遵守金融法規和監管要求機制
- **作業風險管控** - 內部控制和稽核機制降低作業風險
- **市場風險監測** - 即時風險監測和預警系統應對市場變化

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
