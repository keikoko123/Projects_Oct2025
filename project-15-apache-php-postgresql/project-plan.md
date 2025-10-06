# Project 15: 企業資源規劃系統 - Apache + PHP + PostgreSQL

## 專案背景與目標

**主題領域：** 企業管理、資源規劃
**專案特色：** 整合式 ERP 解決方案，支援財務管理、人力資源、供應鏈和生產製造。

**專案目標：**

- 建立全面的企業資源管理生態系統
- 實現跨部門業務流程整合和自動化
- 提供即時商業智慧和決策支援
- 支援多公司、多貨幣、多語言企業運營

## 技術棧詳細規格

```
前端層：Vue.js + Element Plus + Chart.js
後端層：PHP + Laravel + PostgreSQL
資料層：PostgreSQL + PostGIS
商業智慧：Metabase + Power BI
文件管理：OnlyOffice + Nextcloud
工作流程：Laravel Workflow + Camunda
報表系統：JasperReports + PHPJasper
測試：PHPUnit + Selenium
API整合：RESTful + GraphQL
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Vue.js ERP     │◄──►│    Apache       │◄──►│ PHP Laravel     │
│  + Element Plus │    │  (Load Balancer)│    │  + PostgreSQL   │
│  + Real-time    │    │                 │    │  + Redis Cache  │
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
-- 組織架構資料表
CREATE TABLE organizations (
    organization_id SERIAL PRIMARY KEY,
    parent_organization_id INTEGER,
    organization_code VARCHAR(20) UNIQUE NOT NULL,
    organization_name VARCHAR(200) NOT NULL,
    organization_type VARCHAR(50), -- holding, subsidiary, division, etc.
    industry VARCHAR(100),
    legal_entity VARCHAR(200),
    tax_id VARCHAR(50),
    registration_number VARCHAR(50),
    address JSONB,
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    logo_url VARCHAR(255),
    currency VARCHAR(3) DEFAULT 'USD',
    timezone VARCHAR(50) DEFAULT 'UTC',
    language VARCHAR(10) DEFAULT 'en',
    fiscal_year_start DATE,
    status VARCHAR(20) DEFAULT 'active',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_organization_id) REFERENCES organizations(organization_id)
);

-- 部門資料表
CREATE TABLE departments (
    department_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_department_id INTEGER,
    department_code VARCHAR(20) NOT NULL,
    department_name VARCHAR(100) NOT NULL,
    department_head_id INTEGER,
    cost_center VARCHAR(20),
    budget_amount DECIMAL(15,2),
    location VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(100),
    description TEXT,
    status VARCHAR(20) DEFAULT 'active',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_department_id) REFERENCES departments(department_id),
    FOREIGN KEY (department_head_id) REFERENCES employees(employee_id),
    INDEX idx_departments_org (organization_id),
    INDEX idx_departments_parent (parent_department_id)
);

-- 員工資料表
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    department_id INTEGER,
    employee_number VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    middle_name VARCHAR(50),
    preferred_name VARCHAR(50),
    title VARCHAR(100) NOT NULL,
    position VARCHAR(100),
    grade VARCHAR(20),
    employment_type VARCHAR(20), -- full_time, part_time, contract, intern
    employment_status VARCHAR(20) DEFAULT 'active', -- active, terminated, retired, etc.
    hire_date DATE NOT NULL,
    termination_date DATE,
    probation_end_date DATE,
    manager_id INTEGER,
    work_email VARCHAR(100) UNIQUE,
    personal_email VARCHAR(100),
    work_phone VARCHAR(20),
    personal_phone VARCHAR(20),
    emergency_contact JSONB,
    address JSONB,
    date_of_birth DATE,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    citizenship VARCHAR(50),
    marital_status VARCHAR(20),
    identification_number VARCHAR(50),
    passport_number VARCHAR(50),
    tax_id VARCHAR(50),
    social_security_number_encrypted VARCHAR(255),
    bank_account_details JSONB,
    salary DECIMAL(15,2),
    hourly_rate DECIMAL(10,2),
    pay_frequency VARCHAR(20), -- weekly, biweekly, monthly
    benefits JSONB, -- Health insurance, retirement, etc.
    skills JSONB, -- Array of skills and competencies
    certifications JSONB, -- Professional certifications
    education JSONB, -- Educational background
    work_experience JSONB, -- Previous work experience
    performance_reviews JSONB, -- Performance review history
    goals JSONB, -- Current goals and objectives
    training_records JSONB, -- Training and development records
    leave_balance JSONB, -- Vacation, sick leave balances
    access_level VARCHAR(20), -- employee, supervisor, manager, admin
    security_clearance VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_employees_org (organization_id),
    INDEX idx_employees_dept (department_id),
    INDEX idx_employees_manager (manager_id),
    INDEX idx_employees_status (employment_status)
);

-- 財務會計資料表
CREATE TABLE chart_of_accounts (
    account_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    account_code VARCHAR(20) UNIQUE NOT NULL,
    account_name VARCHAR(100) NOT NULL,
    account_type VARCHAR(20) NOT NULL, -- asset, liability, equity, income, expense
    account_subtype VARCHAR(50),
    parent_account_id INTEGER,
    normal_balance VARCHAR(10), -- debit, credit
    is_active BOOLEAN DEFAULT true,
    is_system BOOLEAN DEFAULT false,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_account_id) REFERENCES chart_of_accounts(account_id),
    INDEX idx_accounts_org (organization_id),
    INDEX idx_accounts_type (account_type),
    INDEX idx_accounts_parent (parent_account_id)
);

-- 財務交易資料表
CREATE TABLE financial_transactions (
    transaction_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    transaction_number VARCHAR(50) UNIQUE NOT NULL,
    transaction_date DATE NOT NULL,
    posting_date DATE NOT NULL,
    transaction_type VARCHAR(50) NOT NULL, -- journal, invoice, payment, etc.
    description TEXT,
    reference_number VARCHAR(100),
    source_document VARCHAR(50), -- invoice, receipt, etc.
    source_id INTEGER, -- Reference to source document
    debit_account_id INTEGER,
    credit_account_id INTEGER,
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    exchange_rate DECIMAL(12,6),
    base_amount DECIMAL(15,2),
    department_id INTEGER,
    project_id INTEGER,
    cost_center VARCHAR(20),
    approved_by INTEGER,
    approval_date DATE,
    posted_by INTEGER,
    posting_reference VARCHAR(100),
    reversal_of_transaction_id INTEGER,
    is_reversal BOOLEAN DEFAULT false,
    is_adjustment BOOLEAN DEFAULT false,
    adjustment_reason TEXT,
    status VARCHAR(20) DEFAULT 'draft', -- draft, approved, posted, cancelled
    notes TEXT,
    attachments JSONB,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (debit_account_id) REFERENCES chart_of_accounts(account_id),
    FOREIGN KEY (credit_account_id) REFERENCES chart_of_accounts(account_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    FOREIGN KEY (posted_by) REFERENCES employees(employee_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    FOREIGN KEY (reversal_of_transaction_id) REFERENCES financial_transactions(transaction_id),
    INDEX idx_transactions_org (organization_id, transaction_date),
    INDEX idx_transactions_date (transaction_date),
    INDEX idx_transactions_type (transaction_type),
    INDEX idx_transactions_status (status)
);

-- 供應商資料表
CREATE TABLE suppliers (
    supplier_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    supplier_code VARCHAR(20) UNIQUE NOT NULL,
    supplier_name VARCHAR(200) NOT NULL,
    supplier_type VARCHAR(50), -- manufacturer, distributor, service_provider
    tax_id VARCHAR(50),
    registration_number VARCHAR(50),
    contact_person VARCHAR(100),
    primary_email VARCHAR(100),
    secondary_email VARCHAR(100),
    primary_phone VARCHAR(20),
    secondary_phone VARCHAR(20),
    fax VARCHAR(20),
    website VARCHAR(255),
    address JSONB,
    billing_address JSONB,
    shipping_address JSONB,
    payment_terms VARCHAR(100),
    credit_limit DECIMAL(15,2),
    payment_method VARCHAR(50),
    bank_details JSONB,
    lead_time_days INTEGER DEFAULT 0,
    minimum_order_amount DECIMAL(15,2),
    rating DECIMAL(3,2) CHECK (rating >= 0 AND rating <= 5),
    is_preferred BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    notes TEXT,
    attachments JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_suppliers_org (organization_id),
    INDEX idx_suppliers_active (is_active)
);

-- 客戶資料表
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    customer_code VARCHAR(20) UNIQUE NOT NULL,
    customer_name VARCHAR(200) NOT NULL,
    customer_type VARCHAR(20), -- individual, business, government
    tax_id VARCHAR(50),
    industry VARCHAR(100),
    contact_person VARCHAR(100),
    primary_email VARCHAR(100),
    secondary_email VARCHAR(100),
    primary_phone VARCHAR(20),
    secondary_phone VARCHAR(20),
    fax VARCHAR(20),
    website VARCHAR(255),
    address JSONB,
    billing_address JSONB,
    shipping_address JSONB,
    payment_terms VARCHAR(100),
    credit_limit DECIMAL(15,2),
    payment_method VARCHAR(50),
    bank_details JSONB,
    sales_person_id INTEGER,
    territory VARCHAR(50),
    customer_since DATE,
    rating DECIMAL(3,2) CHECK (rating >= 0 AND rating <= 5),
    is_active BOOLEAN DEFAULT true,
    notes TEXT,
    attachments JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (sales_person_id) REFERENCES employees(employee_id),
    INDEX idx_customers_org (organization_id),
    INDEX idx_customers_active (is_active)
);

-- 產品目錄資料表
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    product_code VARCHAR(50) UNIQUE NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    product_type VARCHAR(50), -- goods, service, digital
    category_id INTEGER,
    brand VARCHAR(100),
    description TEXT,
    short_description VARCHAR(500),
    unit_of_measure VARCHAR(20),
    weight DECIMAL(10,3),
    dimensions JSONB, -- length, width, height
    barcode VARCHAR(100),
    sku VARCHAR(100),
    upc VARCHAR(100),
    standard_cost DECIMAL(15,2),
    average_cost DECIMAL(15,2),
    last_cost DECIMAL(15,2),
    sales_price DECIMAL(15,2),
    minimum_price DECIMAL(15,2),
    list_price DECIMAL(15,2),
    tax_class VARCHAR(50),
    is_taxable BOOLEAN DEFAULT true,
    is_serialized BOOLEAN DEFAULT false,
    is_lot_tracked BOOLEAN DEFAULT false,
    shelf_life_days INTEGER,
    reorder_point INTEGER DEFAULT 0,
    reorder_quantity INTEGER DEFAULT 0,
    maximum_stock INTEGER,
    minimum_stock INTEGER DEFAULT 0,
    lead_time_days INTEGER DEFAULT 0,
    supplier_id INTEGER,
    preferred_supplier_id INTEGER,
    images JSONB,
    documents JSONB,
    attributes JSONB, -- Custom product attributes
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, obsolete
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (category_id) REFERENCES product_categories(category_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id),
    FOREIGN KEY (preferred_supplier_id) REFERENCES suppliers(supplier_id),
    INDEX idx_products_org (organization_id),
    INDEX idx_products_category (category_id),
    INDEX idx_products_status (status)
);

-- 產品類別資料表
CREATE TABLE product_categories (
    category_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_category_id INTEGER,
    category_code VARCHAR(20) NOT NULL,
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

-- 庫存資料表
CREATE TABLE inventory (
    inventory_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    warehouse_id INTEGER,
    location_id INTEGER,
    lot_number VARCHAR(50),
    serial_number VARCHAR(100),
    quantity_on_hand DECIMAL(15,3) DEFAULT 0,
    quantity_allocated DECIMAL(15,3) DEFAULT 0,
    quantity_available DECIMAL(15,3) DEFAULT 0,
    quantity_on_order DECIMAL(15,3) DEFAULT 0,
    unit_cost DECIMAL(15,2),
    extended_cost DECIMAL(15,2),
    last_count_date DATE,
    last_count_quantity DECIMAL(15,3),
    next_count_date DATE,
    bin_location VARCHAR(50),
    expiry_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(warehouse_id),
    FOREIGN KEY (location_id) REFERENCES warehouse_locations(location_id),
    INDEX idx_inventory_org (organization_id),
    INDEX idx_inventory_product (product_id),
    INDEX idx_inventory_warehouse (warehouse_id)
);

-- 倉庫資料表
CREATE TABLE warehouses (
    warehouse_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    warehouse_code VARCHAR(20) UNIQUE NOT NULL,
    warehouse_name VARCHAR(100) NOT NULL,
    warehouse_type VARCHAR(50), -- main, distribution, fulfillment
    address JSONB,
    phone VARCHAR(20),
    email VARCHAR(100),
    manager_id INTEGER,
    capacity DECIMAL(15,2), -- Total capacity in cubic meters
    used_capacity DECIMAL(15,2) DEFAULT 0,
    temperature_controlled BOOLEAN DEFAULT false,
    security_level VARCHAR(20), -- standard, high, maximum
    operating_hours JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_warehouses_org (organization_id),
    INDEX idx_warehouses_active (is_active)
);

-- 倉庫位置資料表
CREATE TABLE warehouse_locations (
    location_id SERIAL PRIMARY KEY,
    warehouse_id INTEGER NOT NULL,
    location_code VARCHAR(20) NOT NULL,
    location_name VARCHAR(100),
    location_type VARCHAR(50), -- zone, aisle, bin, shelf
    parent_location_id INTEGER,
    coordinates GEOMETRY(POINT, 4326),
    capacity DECIMAL(15,2),
    used_capacity DECIMAL(15,2) DEFAULT 0,
    temperature_zone VARCHAR(20),
    security_zone VARCHAR(20),
    picking_sequence INTEGER,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(warehouse_id),
    FOREIGN KEY (parent_location_id) REFERENCES warehouse_locations(location_id),
    INDEX idx_locations_warehouse (warehouse_id),
    INDEX idx_locations_parent (parent_location_id)
);

-- 採購訂單資料表
CREATE TABLE purchase_orders (
    purchase_order_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    po_number VARCHAR(50) UNIQUE NOT NULL,
    supplier_id INTEGER NOT NULL,
    order_date DATE NOT NULL,
    required_date DATE,
    promised_date DATE,
    ship_to_warehouse_id INTEGER,
    ship_to_location_id INTEGER,
    shipping_address JSONB,
    billing_address JSONB,
    payment_terms VARCHAR(100),
    shipping_method VARCHAR(50),
    freight_terms VARCHAR(50),
    subtotal DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    shipping_amount DECIMAL(15,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    exchange_rate DECIMAL(12,6),
    status VARCHAR(20) DEFAULT 'draft', -- draft, approved, sent, partial, complete, cancelled
    priority VARCHAR(20) DEFAULT 'normal', -- low, normal, high, urgent
    requested_by INTEGER,
    approved_by INTEGER,
    approval_date DATE,
    notes TEXT,
    attachments JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id),
    FOREIGN KEY (ship_to_warehouse_id) REFERENCES warehouses(warehouse_id),
    FOREIGN KEY (ship_to_location_id) REFERENCES warehouse_locations(location_id),
    FOREIGN KEY (requested_by) REFERENCES employees(employee_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    INDEX idx_po_org (organization_id, order_date),
    INDEX idx_po_supplier (supplier_id),
    INDEX idx_po_status (status)
);

-- 採購訂單明細資料表
CREATE TABLE purchase_order_lines (
    line_id SERIAL PRIMARY KEY,
    purchase_order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    line_number INTEGER NOT NULL,
    quantity_ordered DECIMAL(15,3) NOT NULL,
    quantity_received DECIMAL(15,3) DEFAULT 0,
    quantity_cancelled DECIMAL(15,3) DEFAULT 0,
    unit_price DECIMAL(15,2) NOT NULL,
    discount_percentage DECIMAL(5,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    line_total DECIMAL(15,2) NOT NULL,
    required_date DATE,
    promised_date DATE,
    status VARCHAR(20) DEFAULT 'open', -- open, partial, complete, cancelled
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (purchase_order_id) REFERENCES purchase_orders(purchase_order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    INDEX idx_po_lines_po (purchase_order_id),
    INDEX idx_po_lines_product (product_id)
);

-- 銷售訂單資料表
CREATE TABLE sales_orders (
    sales_order_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    so_number VARCHAR(50) UNIQUE NOT NULL,
    customer_id INTEGER NOT NULL,
    order_date DATE NOT NULL,
    required_date DATE,
    promised_date DATE,
    ship_from_warehouse_id INTEGER,
    shipping_address JSONB,
    billing_address JSONB,
    payment_terms VARCHAR(100),
    shipping_method VARCHAR(50),
    freight_terms VARCHAR(50),
    subtotal DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    shipping_amount DECIMAL(15,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    exchange_rate DECIMAL(12,6),
    status VARCHAR(20) DEFAULT 'draft', -- draft, approved, picking, packed, shipped, delivered, cancelled
    priority VARCHAR(20) DEFAULT 'normal',
    sales_person_id INTEGER,
    taken_by INTEGER,
    approved_by INTEGER,
    approval_date DATE,
    notes TEXT,
    attachments JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (ship_from_warehouse_id) REFERENCES warehouses(warehouse_id),
    FOREIGN KEY (sales_person_id) REFERENCES employees(employee_id),
    FOREIGN KEY (taken_by) REFERENCES employees(employee_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    INDEX idx_so_org (organization_id, order_date),
    INDEX idx_so_customer (customer_id),
    INDEX idx_so_status (status)
);

-- 銷售訂單明細資料表
CREATE TABLE sales_order_lines (
    line_id SERIAL PRIMARY KEY,
    sales_order_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    line_number INTEGER NOT NULL,
    quantity_ordered DECIMAL(15,3) NOT NULL,
    quantity_shipped DECIMAL(15,3) DEFAULT 0,
    quantity_cancelled DECIMAL(15,3) DEFAULT 0,
    quantity_backordered DECIMAL(15,3) DEFAULT 0,
    unit_price DECIMAL(15,2) NOT NULL,
    discount_percentage DECIMAL(5,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    line_total DECIMAL(15,2) NOT NULL,
    required_date DATE,
    promised_date DATE,
    status VARCHAR(20) DEFAULT 'open', -- open, picking, packed, shipped, delivered, cancelled
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sales_order_id) REFERENCES sales_orders(sales_order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    INDEX idx_so_lines_so (sales_order_id),
    INDEX idx_so_lines_product (product_id)
);

-- 製造訂單資料表
CREATE TABLE manufacturing_orders (
    mo_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    mo_number VARCHAR(50) UNIQUE NOT NULL,
    product_id INTEGER NOT NULL,
    bom_version VARCHAR(20),
    quantity_to_produce DECIMAL(15,3) NOT NULL,
    quantity_produced DECIMAL(15,3) DEFAULT 0,
    quantity_scrapped DECIMAL(15,3) DEFAULT 0,
    start_date DATE,
    due_date DATE,
    completion_date DATE,
    production_line VARCHAR(50),
    work_center VARCHAR(50),
    priority VARCHAR(20) DEFAULT 'normal',
    status VARCHAR(20) DEFAULT 'planned', -- planned, released, in_progress, completed, cancelled
    estimated_cost DECIMAL(15,2),
    actual_cost DECIMAL(15,2) DEFAULT 0,
    estimated_hours DECIMAL(10,2),
    actual_hours DECIMAL(10,2) DEFAULT 0,
    notes TEXT,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_mo_org (organization_id, created_at),
    INDEX idx_mo_product (product_id),
    INDEX idx_mo_status (status)
);

-- 物料清單資料表
CREATE TABLE bill_of_materials (
    bom_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_product_id INTEGER NOT NULL,
    component_product_id INTEGER NOT NULL,
    quantity_required DECIMAL(15,3) NOT NULL,
    unit_of_measure VARCHAR(20),
    operation_sequence INTEGER,
    effective_start_date DATE,
    effective_end_date DATE,
    scrap_percentage DECIMAL(5,2) DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_product_id) REFERENCES products(product_id),
    FOREIGN KEY (component_product_id) REFERENCES products(product_id),
    INDEX idx_bom_org (organization_id),
    INDEX idx_bom_parent (parent_product_id),
    INDEX idx_bom_component (component_product_id)
);

-- 專案資料表
CREATE TABLE projects (
    project_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    project_code VARCHAR(20) UNIQUE NOT NULL,
    project_name VARCHAR(200) NOT NULL,
    project_manager_id INTEGER,
    customer_id INTEGER,
    project_type VARCHAR(50), -- internal, customer, research
    status VARCHAR(20) DEFAULT 'planning', -- planning, active, on_hold, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium',
    start_date DATE,
    end_date DATE,
    budget_amount DECIMAL(15,2),
    actual_cost DECIMAL(15,2) DEFAULT 0,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    description TEXT,
    objectives TEXT,
    deliverables TEXT,
    milestones JSONB,
    risks JSONB,
    resources JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (project_manager_id) REFERENCES employees(employee_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    INDEX idx_projects_org (organization_id),
    INDEX idx_projects_manager (project_manager_id),
    INDEX idx_projects_status (status)
);

-- 專案任務資料表
CREATE TABLE project_tasks (
    task_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    parent_task_id INTEGER,
    task_code VARCHAR(20) NOT NULL,
    task_name VARCHAR(200) NOT NULL,
    description TEXT,
    assigned_to INTEGER,
    status VARCHAR(20) DEFAULT 'not_started', -- not_started, in_progress, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium',
    start_date DATE,
    due_date DATE,
    completion_date DATE,
    estimated_hours DECIMAL(10,2),
    actual_hours DECIMAL(10,2) DEFAULT 0,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    dependencies JSONB, -- Array of dependent task IDs
    predecessors JSONB,
    successors JSONB,
    resources JSONB,
    deliverables JSONB,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (parent_task_id) REFERENCES project_tasks(task_id),
    FOREIGN KEY (assigned_to) REFERENCES employees(employee_id),
    INDEX idx_tasks_project (project_id),
    INDEX idx_tasks_assigned (assigned_to),
    INDEX idx_tasks_status (status)
);

-- 資產資料表
CREATE TABLE assets (
    asset_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    asset_tag VARCHAR(50) UNIQUE NOT NULL,
    asset_name VARCHAR(200) NOT NULL,
    asset_type VARCHAR(50), -- equipment, vehicle, building, software, etc.
    category_id INTEGER,
    manufacturer VARCHAR(100),
    model VARCHAR(100),
    serial_number VARCHAR(100),
    location_id INTEGER,
    custodian_id INTEGER,
    purchase_date DATE,
    purchase_price DECIMAL(15,2),
    current_value DECIMAL(15,2),
    depreciation_method VARCHAR(20), -- straight_line, declining_balance, etc.
    useful_life_years INTEGER,
    salvage_value DECIMAL(15,2),
    accumulated_depreciation DECIMAL(15,2) DEFAULT 0,
    net_book_value DECIMAL(15,2),
    warranty_expiry_date DATE,
    maintenance_schedule JSONB,
    last_maintenance_date DATE,
    next_maintenance_date DATE,
    insurance_policy VARCHAR(100),
    insurance_expiry_date DATE,
    status VARCHAR(20) DEFAULT 'active', -- active, maintenance, retired, disposed
    is_active BOOLEAN DEFAULT true,
    notes TEXT,
    attachments JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (category_id) REFERENCES asset_categories(category_id),
    FOREIGN KEY (location_id) REFERENCES warehouse_locations(location_id),
    FOREIGN KEY (custodian_id) REFERENCES employees(employee_id),
    INDEX idx_assets_org (organization_id),
    INDEX idx_assets_custodian (custodian_id),
    INDEX idx_assets_status (status)
);

-- 資產類別資料表
CREATE TABLE asset_categories (
    category_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_category_id INTEGER,
    category_code VARCHAR(20) NOT NULL,
    category_name VARCHAR(100) NOT NULL,
    depreciation_method VARCHAR(20),
    useful_life_years INTEGER,
    description TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_category_id) REFERENCES asset_categories(category_id),
    INDEX idx_asset_categories_org (organization_id)
);

-- 預算資料表
CREATE TABLE budgets (
    budget_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    budget_year INTEGER NOT NULL,
    budget_type VARCHAR(50), -- operating, capital, project
    department_id INTEGER,
    project_id INTEGER,
    account_id INTEGER,
    budget_amount DECIMAL(15,2) NOT NULL,
    revised_amount DECIMAL(15,2),
    committed_amount DECIMAL(15,2) DEFAULT 0,
    actual_amount DECIMAL(15,2) DEFAULT 0,
    available_amount DECIMAL(15,2),
    status VARCHAR(20) DEFAULT 'draft', -- draft, approved, active, closed
    approved_by INTEGER,
    approval_date DATE,
    notes TEXT,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (account_id) REFERENCES chart_of_accounts(account_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_budgets_org (organization_id, budget_year),
    INDEX idx_budgets_dept (department_id, budget_year),
    INDEX idx_budgets_status (status)
);

-- 工作流程資料表
CREATE TABLE workflows (
    workflow_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    workflow_name VARCHAR(100) NOT NULL,
    workflow_type VARCHAR(50) NOT NULL, -- approval, review, notification
    entity_type VARCHAR(50), -- purchase_order, sales_order, expense, etc.
    is_active BOOLEAN DEFAULT true,
    definition JSONB, -- Workflow definition in JSON format
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_workflows_org (organization_id),
    INDEX idx_workflows_type (workflow_type)
);

-- 工作流程執行個體資料表
CREATE TABLE workflow_instances (
    instance_id SERIAL PRIMARY KEY,
    workflow_id INTEGER NOT NULL,
    entity_type VARCHAR(50) NOT NULL,
    entity_id INTEGER NOT NULL,
    current_step VARCHAR(100),
    status VARCHAR(20) DEFAULT 'running', -- running, completed, cancelled, error
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    context JSONB, -- Workflow context data
    created_by INTEGER,
    FOREIGN KEY (workflow_id) REFERENCES workflows(workflow_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_workflow_instances_workflow (workflow_id),
    INDEX idx_workflow_instances_entity (entity_type, entity_id)
);

-- 文件管理資料表
CREATE TABLE documents (
    document_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    folder_id INTEGER,
    document_name VARCHAR(255) NOT NULL,
    document_type VARCHAR(50), -- contract, invoice, report, etc.
    file_path VARCHAR(500) NOT NULL,
    file_size BIGINT,
    mime_type VARCHAR(100),
    file_hash VARCHAR(255),
    uploaded_by INTEGER,
    version INTEGER DEFAULT 1,
    is_latest_version BOOLEAN DEFAULT true,
    parent_document_id INTEGER, -- For version control
    access_level VARCHAR(20) DEFAULT 'internal', -- public, internal, confidential
    tags JSONB,
    metadata JSONB,
    expiry_date DATE,
    retention_period INTEGER, -- Days to retain
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (folder_id) REFERENCES document_folders(folder_id),
    FOREIGN KEY (uploaded_by) REFERENCES employees(employee_id),
    FOREIGN KEY (parent_document_id) REFERENCES documents(document_id),
    INDEX idx_documents_org (organization_id),
    INDEX idx_documents_folder (folder_id),
    INDEX idx_documents_type (document_type)
);

-- 文件資料夾資料表
CREATE TABLE document_folders (
    folder_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    parent_folder_id INTEGER,
    folder_name VARCHAR(100) NOT NULL,
    folder_path VARCHAR(500),
    access_level VARCHAR(20) DEFAULT 'internal',
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_folder_id) REFERENCES document_folders(folder_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_folders_org (organization_id),
    INDEX idx_folders_parent (parent_folder_id)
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
    validation_rules JSONB,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    UNIQUE KEY uk_settings_org_group_name (organization_id, setting_group, setting_name)
);

-- 稽核日誌資料表
CREATE TABLE audit_logs (
    log_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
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
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (changed_by) REFERENCES employees(employee_id),
    INDEX idx_audit_org (organization_id, changed_at),
    INDEX idx_audit_table (table_name, record_id),
    INDEX idx_audit_user (changed_by, changed_at)
);

-- 報表資料表
CREATE TABLE reports (
    report_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    report_name VARCHAR(100) NOT NULL,
    report_type VARCHAR(50) NOT NULL, -- financial, operational, analytical
    report_category VARCHAR(50),
    description TEXT,
    query_sql TEXT,
    parameters JSONB,
    schedule_type VARCHAR(20), -- manual, daily, weekly, monthly
    next_run_date DATE,
    last_run_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_reports_org (organization_id),
    INDEX idx_reports_type (report_type),
    INDEX idx_reports_active (is_active)
);

-- 儀表板資料表
CREATE TABLE dashboards (
    dashboard_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    dashboard_name VARCHAR(100) NOT NULL,
    dashboard_type VARCHAR(50), -- executive, operational, departmental
    layout JSONB, -- Dashboard layout configuration
    widgets JSONB, -- Array of dashboard widgets
    refresh_interval INTEGER DEFAULT 300, -- Seconds
    is_public BOOLEAN DEFAULT false,
    is_default BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_dashboards_org (organization_id),
    INDEX idx_dashboards_type (dashboard_type)
);

-- 商業智慧資料表
CREATE TABLE business_intelligence (
    bi_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    metric_name VARCHAR(100) NOT NULL,
    metric_value DECIMAL(15,2) NOT NULL,
    metric_unit VARCHAR(20),
    metric_category VARCHAR(50), -- financial, operational, customer, etc.
    period_type VARCHAR(20), -- daily, weekly, monthly, quarterly, yearly
    period_date DATE NOT NULL,
    dimensions JSONB, -- Additional dimensions like department, region, etc.
    calculated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_bi_org (organization_id, period_date),
    INDEX idx_bi_metric (metric_name, period_date),
    INDEX idx_bi_category (metric_category, period_date)
);

-- 整合介面資料表
CREATE TABLE integrations (
    integration_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    integration_name VARCHAR(100) NOT NULL,
    integration_type VARCHAR(50) NOT NULL, -- api, database, file, webhook
    provider VARCHAR(50), -- stripe, paypal, quickbooks, etc.
    configuration JSONB,
    credentials_encrypted JSONB,
    status VARCHAR(20) DEFAULT 'inactive', -- active, inactive, error
    last_sync_at TIMESTAMP,
    sync_frequency VARCHAR(20), -- realtime, hourly, daily, weekly
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_integrations_org (organization_id),
    INDEX idx_integrations_type (integration_type),
    INDEX idx_integrations_status (status)
);

-- 通知資料表
CREATE TABLE notifications (
    notification_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    recipient_id INTEGER NOT NULL,
    notification_type VARCHAR(50) NOT NULL, -- info, warning, error, success
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    priority VARCHAR(20) DEFAULT 'normal', -- low, normal, high, urgent
    channel VARCHAR(20) DEFAULT 'dashboard', -- dashboard, email, sms, push
    is_read BOOLEAN DEFAULT false,
    read_at TIMESTAMP,
    action_url VARCHAR(255),
    action_label VARCHAR(50),
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (recipient_id) REFERENCES employees(employee_id),
    INDEX idx_notifications_recipient (recipient_id, created_at),
    INDEX idx_notifications_type (notification_type),
    INDEX idx_notifications_unread (is_read, created_at)
);

-- 系統作業資料表
CREATE TABLE system_jobs (
    job_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    job_name VARCHAR(100) NOT NULL,
    job_type VARCHAR(50) NOT NULL, -- import, export, calculation, cleanup
    status VARCHAR(20) DEFAULT 'pending', -- pending, running, completed, failed
    priority INTEGER DEFAULT 5,
    parameters JSONB,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    scheduled_at TIMESTAMP,
    created_by INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_jobs_org (organization_id, status),
    INDEX idx_jobs_type (job_type),
    INDEX idx_jobs_status (status)
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定 ERP 系統需求和功能範圍（財務、人力資源、供應鏈、製造）
- [ ] 設計 PostgreSQL 資料結構和企業模型
- [ ] 初始化 PHP Laravel 專案與環境設置
- [ ] 配置開發環境（PHP, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Laravel 基礎架構

- [ ] 設置 Laravel 專案結構和模組劃分
- [ ] 配置 PostgreSQL 和 Eloquent ORM
- [ ] 設置認證和授權系統
- [ ] 配置 Redis 快取和佇列系統
- [ ] 設置自動 API 文檔生成

### Day 3: 組織與員工管理

- [ ] 實現多組織架構和部門管理
- [ ] 創建員工資料和人力資源系統
- [ ] 實現員工權限和角色管理
- [ ] 添加組織設定和系統參數管理
- [ ] 測試組織和員工功能

### Day 4: 財務會計系統

- [ ] 實現會計科目表和財務結構
- [ ] 創建財務交易處理引擎
- [ ] 添加財務報表和預算管理
- [ ] 實現財務審核和稽核追蹤
- [ ] 測試財務會計功能

### Day 5: 前端基礎設置

- [ ] 設置 Vue.js 應用結構和路由系統
- [ ] 配置 Element Plus UI 組件庫
- [ ] 實現登入和認證表單
- [ ] 創建儀表板和導航結構
- [ ] 連接前端與 Laravel API

### Day 6: 供應鏈管理系統

- [ ] 實現供應商和客戶管理系統
- [ ] 創建採購訂單處理流程
- [ ] 添加銷售訂單和客戶服務功能
- [ ] 實現供應鏈追蹤和報告系統
- [ ] 測試供應鏈管理功能

### Day 7: 庫存管理系統

- [ ] 實現產品目錄和庫存追蹤
- [ ] 創建倉庫和庫位管理系統
- [ ] 添加庫存調整和盤點功能
- [ ] 實現庫存警報和補貨建議
- [ ] 測試庫存管理功能

### Day 8: 製造管理系統

- [ ] 實現製造訂單和生產規劃
- [ ] 創建物料清單和配方管理
- [ ] 添加生產追蹤和品質控制
- [ ] 實現製造成本和效率分析
- [ ] 測試製造管理功能

### Day 9: 專案管理系統

- [ ] 實現專案創建和任務分配
- [ ] 創建專案追蹤和進度監測
- [ ] 添加資源分配和時間管理
- [ ] 實現專案報告和分析功能
- [ ] 測試專案管理功能

### Day 10: 商業智慧系統

- [ ] 實現資料倉儲和 ETL 處理
- [ ] 創建商業智慧儀表板和視覺化
- [ ] 添加報表產生和排程系統
- [ ] 實現關鍵績效指標追蹤
- [ ] 測試商業智慧功能

### Day 11: 工作流程系統

- [ ] 實現工作流程引擎和規則設定
- [ ] 創建審核和批准流程自動化
- [ ] 添加通知和提醒系統
- [ ] 實現文件和文檔工作流程
- [ ] 測試工作流程系統

### Day 12: 測試與品質保證

- [ ] 編寫 PHPUnit 單元測試和整合測試
- [ ] 實現 Selenium 瀏覽器測試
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

- Laravel Sanctum API 認證系統
- 多組織資料隔離和訪問控制
- 基於角色的細粒度權限管理
- 安全的會話管理和逾時控制

### 資料安全

- 輸入驗證和 SQL 注入防護
- 敏感資料加密儲存（財務資料、個人資訊）
- 安全的檔案上傳和病毒掃描
- 資料備份和災難恢復策略

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- 安全的 API 金鑰管理和驗證

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置
- Redis Cluster 水平擴展策略
- 負載均衡和自動擴展機制

### 功能擴展性

- 外掛系統架構設計
- 第三方服務整合介面（會計軟體、銀行系統）
- 多公司和多貨幣支援
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- 本地 PostgreSQL 和 Redis 環境
- 熱重載開發環境配置

### 生產環境

- AWS 或企業私有雲端部署
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- PostgreSQL 和 Redis 監控工具
- 商業智慧和報表監控系統
- 備份策略和災難恢復計劃

## 專案特色功能

1. **整合式企業管理** - 財務、HR、供應鏈、製造單一平台整合管理
2. **智慧商業智慧** - 即時商業分析和預測性商業智慧功能
3. **彈性工作流程引擎** - 自訂業務流程和自動化審核機制
4. **多組織架構支援** - 支援企業集團和多公司運營管理
5. **行動企業應用** - 完整的行動辦公室和現場作業支援
6. **進階報表系統** - 自訂報表產生器和自動化報表排程

## 風險評估與應對策略

### 技術風險

- **資料一致性** - 實施分散式事務和補償機制確保資料完整性
- **效能瓶頸** - 使用快取和非同步處理優化系統效能
- **整合複雜性** - 模組化設計和標準化介面降低整合風險

### 業務風險

- **業務連續性** - 高可用性架構和災難恢復計劃確保業務持續運作
- **資料準確性** - 多重驗證和稽核機制確保企業資料品質
- **系統安全性** - 多層安全防護和持續監測保護企業資產

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
