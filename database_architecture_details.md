# 25 種技術棧專案資料庫詳細設計

## 資料庫設計原則

每個專案的資料庫設計遵循以下原則：

- **規範化**：消除資料冗餘，提高資料一致性
- **索引優化**：針對查詢模式設計合適的索引
- **關聯完整性**：定義明確的主外鍵關係
- **效能考量**：支援高併發讀寫操作
- **擴展性**：支援資料庫水平和垂直擴展

---

## 1. Nginx + Node.js + MongoDB - 即時協作白板應用

### MongoDB 文件結構設計

```javascript
// 使用者集合
{
  _id: ObjectId,
  email: String, // required, unique
  username: String, // required, unique
  displayName: String,
  avatar: String, // URL to avatar image
  preferences: {
    theme: String, // 'light' | 'dark'
    language: String,
    notifications: {
      email: Boolean,
      push: Boolean,
      desktop: Boolean
    }
  },
  auth: {
    provider: String, // 'local' | 'google' | 'github'
    passwordHash: String, // for local auth
    lastLoginAt: Date,
    loginAttempts: Number,
    lockedUntil: Date
  },
  createdAt: Date,
  updatedAt: Date
}

// 白板集合
{
  _id: ObjectId,
  title: String, // required
  description: String,
  ownerId: ObjectId, // ref: users._id
  collaborators: [{
    userId: ObjectId, // ref: users._id
    role: String, // 'editor' | 'viewer'
    permissions: [String], // ['read', 'write', 'delete', 'invite']
    joinedAt: Date
  }],
  elements: [{
    _id: ObjectId,
    id: String, // unique identifier for canvas
    type: String, // 'rectangle' | 'circle' | 'text' | 'image' | 'line'
    position: {
      x: Number,
      y: Number
    },
    dimensions: {
      width: Number,
      height: Number
    },
    style: {
      fill: String, // hex color
      stroke: String, // hex color
      strokeWidth: Number,
      opacity: Number
    },
    content: String, // for text elements
    createdBy: ObjectId, // ref: users._id
    createdAt: Date,
    updatedAt: Date,
    version: Number // for conflict resolution
  }],
  settings: {
    isPublic: Boolean,
    allowComments: Boolean,
    requireApproval: Boolean,
    maxCollaborators: Number
  },
  version: Number, // for optimistic locking
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 評論集合（可選功能）
{
  _id: ObjectId,
  boardId: ObjectId, // ref: boards._id
  elementId: ObjectId, // ref: elements._id (optional, for element-specific comments)
  authorId: ObjectId, // ref: users._id
  content: String,
  parentCommentId: ObjectId, // for nested comments
  mentions: [ObjectId], // user IDs mentioned in comment
  reactions: [{
    userId: ObjectId,
    type: String // 'like' | 'love' | 'laugh' | 'angry'
  }],
  isResolved: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 活動日誌集合（用於版本控制）
{
  _id: ObjectId,
  boardId: ObjectId, // ref: boards._id
  userId: ObjectId, // ref: users._id
  action: String, // 'create' | 'update' | 'delete' | 'move' | 'resize'
  elementId: ObjectId, // ref: elements._id
  previousState: Object, // snapshot before change
  newState: Object, // snapshot after change
  timestamp: Date
}
```

### 索引設計

```javascript
// 使用者集合索引
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ username: 1 }, { unique: true });
db.users.createIndex({ "auth.lastLoginAt": -1 });

// 白板集合索引
db.boards.createIndex({ ownerId: 1, createdAt: -1 });
db.boards.createIndex({ "collaborators.userId": 1 });
db.boards.createIndex({ isActive: 1, createdAt: -1 });
db.boards.createIndex({ title: "text", description: "text" });

// 元素集合索引（嵌套在白板文件中）
db.boards.createIndex({ "elements.id": 1 });
db.boards.createIndex({ "elements.createdBy": 1 });
db.boards.createIndex({ "elements.updatedAt": -1 });

// 評論集合索引
db.comments.createIndex({ boardId: 1, createdAt: -1 });
db.comments.createIndex({ authorId: 1 });
db.comments.createIndex({ parentCommentId: 1 });

// 活動日誌索引
db.activities.createIndex({ boardId: 1, timestamp: -1 });
db.activities.createIndex({ userId: 1 });
```

---

## 2. Nginx + Express.js + MongoDB - 智慧型任務管理系統

### MongoDB 文件結構設計

```javascript
// 使用者集合
{
  _id: ObjectId,
  email: String, // required, unique
  username: String, // required, unique
  displayName: String,
  avatar: String,
  role: String, // 'admin' | 'manager' | 'member'
  department: String,
  position: String,
  skills: [String],
  preferences: {
    notifications: {
      email: Boolean,
      push: Boolean,
      taskAssigned: Boolean,
      taskCompleted: Boolean,
      deadlineReminder: Boolean
    },
    workingHours: {
      start: String, // "09:00"
      end: String, // "18:00"
      timezone: String
    }
  },
  stats: {
    tasksCompleted: Number,
    tasksCreated: Number,
    averageCompletionTime: Number, // in hours
    currentStreak: Number // consecutive days
  },
  isActive: Boolean,
  lastActiveAt: Date,
  createdAt: Date,
  updatedAt: Date
}

// 專案集合
{
  _id: ObjectId,
  name: String, // required
  description: String,
  code: String, // unique project code like "PROJ-001"
  ownerId: ObjectId, // ref: users._id
  team: [{
    userId: ObjectId, // ref: users._id
    role: String, // 'lead' | 'developer' | 'designer' | 'qa'
    joinedAt: Date,
    permissions: [String]
  }],
  status: String, // 'planning' | 'active' | 'on_hold' | 'completed' | 'cancelled'
  priority: String, // 'low' | 'medium' | 'high' | 'critical'
  progress: Number, // 0-100
  startDate: Date,
  endDate: Date,
  estimatedHours: Number,
  actualHours: Number,
  budget: {
    allocated: Number,
    spent: Number,
    currency: String
  },
  tags: [String],
  settings: {
    isPublic: Boolean,
    allowGuestAccess: Boolean,
    requireTimeTracking: Boolean
  },
  createdAt: Date,
  updatedAt: Date
}

// 任務集合
{
  _id: ObjectId,
  title: String, // required
  description: String,
  type: String, // 'feature' | 'bug' | 'enhancement' | 'research' | 'meeting'
  status: String, // 'todo' | 'in_progress' | 'review' | 'testing' | 'done'
  priority: String, // 'lowest' | 'low' | 'medium' | 'high' | 'highest'
  projectId: ObjectId, // ref: projects._id
  assigneeId: ObjectId, // ref: users._id
  reporterId: ObjectId, // ref: users._id
  parentTaskId: ObjectId, // for subtasks
  subtasks: [ObjectId], // task IDs
  labels: [String],
  dueDate: Date,
  estimatedHours: Number,
  actualHours: Number,
  timeEntries: [{
    userId: ObjectId,
    hours: Number,
    description: String,
    date: Date,
    createdAt: Date
  }],
  attachments: [{
    filename: String,
    originalName: String,
    mimeType: String,
    size: Number,
    url: String,
    uploadedBy: ObjectId,
    uploadedAt: Date
  }],
  comments: [{
    authorId: ObjectId,
    content: String,
    mentions: [ObjectId],
    createdAt: Date,
    updatedAt: Date
  }],
  watchers: [ObjectId], // user IDs
  dependencies: [{
    taskId: ObjectId,
    type: String // 'blocks' | 'is_blocked_by' | 'relates_to'
  }],
  customFields: Object, // flexible schema for project-specific fields
  createdAt: Date,
  updatedAt: Date
}

// 工作記錄集合（時間追蹤）
{
  _id: ObjectId,
  userId: ObjectId, // ref: users._id
  taskId: ObjectId, // ref: tasks._id
  projectId: ObjectId, // ref: projects._id
  description: String,
  hours: Number, // required
  date: Date, // required
  billable: Boolean,
  approved: Boolean,
  approvedBy: ObjectId,
  approvedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### 索引設計

```javascript
// 使用者集合索引
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ username: 1 }, { unique: true });
db.users.createIndex({ department: 1, isActive: 1 });
db.users.createIndex({ skills: 1 });

// 專案集合索引
db.projects.createIndex({ ownerId: 1, createdAt: -1 });
db.projects.createIndex({ "team.userId": 1 });
db.projects.createIndex({ status: 1, priority: 1 });
db.projects.createIndex({ code: 1 }, { unique: true });
db.projects.createIndex({ name: "text", description: "text" });

// 任務集合索引
db.tasks.createIndex({ projectId: 1, status: 1 });
db.tasks.createIndex({ assigneeId: 1, status: 1 });
db.tasks.createIndex({ dueDate: 1, priority: 1 });
db.tasks.createIndex({ parentTaskId: 1 });
db.tasks.createIndex({ "dependencies.taskId": 1 });
db.tasks.createIndex({ title: "text", description: "text" });

// 時間記錄索引
db.timelogs.createIndex({ userId: 1, date: -1 });
db.tasks.createIndex({ taskId: 1, date: -1 });
db.timelogs.createIndex({ projectId: 1, billable: 1 });
```

---

## 3. Apache + Django + PostgreSQL - 企業級人力資源管理系統

### PostgreSQL 資料表設計

```sql
-- 部門資料表
CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    name_en VARCHAR(100), -- English name for international companies
    description TEXT,
    parent_dept_id INTEGER REFERENCES departments(id),
    manager_id INTEGER REFERENCES employees(id),
    budget_allocated DECIMAL(15,2),
    budget_spent DECIMAL(15,2),
    location VARCHAR(100),
    cost_center VARCHAR(50),
    is_active BOOLEAN DEFAULT true,
    sort_order INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 員工資料表
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    employee_code VARCHAR(20) UNIQUE NOT NULL,
    id_number VARCHAR(20) UNIQUE NOT NULL, -- National ID or Passport
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    first_name_en VARCHAR(50),
    last_name_en VARCHAR(50),
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    mobile VARCHAR(20),
    birth_date DATE,
    gender VARCHAR(10),
    marital_status VARCHAR(20),
    nationality VARCHAR(50),
    address JSONB, -- structured address
    emergency_contact JSONB,
    department_id INTEGER REFERENCES departments(id),
    position_id INTEGER REFERENCES positions(id),
    manager_id INTEGER REFERENCES employees(id),
    employment_type VARCHAR(20), -- 'full_time' | 'part_time' | 'contract' | 'intern'
    employment_status VARCHAR(20), -- 'active' | 'inactive' | 'terminated' | 'retired'
    hire_date DATE NOT NULL,
    termination_date DATE,
    probation_end_date DATE,
    salary DECIMAL(12,2),
    salary_currency VARCHAR(3) DEFAULT 'USD',
    pay_frequency VARCHAR(20), -- 'monthly' | 'bi_weekly' | 'weekly'
    bank_account JSONB, -- encrypted bank details
    social_insurance_number VARCHAR(50),
    tax_id VARCHAR(50),
    avatar_url VARCHAR(255),
    documents JSONB, -- store document references
    skills TEXT[],
    certifications JSONB,
    education JSONB,
    work_experience JSONB,
    performance_reviews JSONB,
    leave_balance JSONB, -- annual leave, sick leave, etc.
    is_manager BOOLEAN DEFAULT false,
    reports_to_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 職位資料表
CREATE TABLE positions (
    id SERIAL PRIMARY KEY,
    code VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(100) NOT NULL,
    title_en VARCHAR(100),
    department_id INTEGER REFERENCES departments(id),
    grade VARCHAR(10), -- job grade/level
    min_salary DECIMAL(12,2),
    max_salary DECIMAL(12,2),
    salary_currency VARCHAR(3) DEFAULT 'USD',
    description TEXT,
    requirements TEXT,
    responsibilities TEXT[],
    skills_required TEXT[],
    education_required VARCHAR(100),
    experience_required VARCHAR(50),
    employment_type VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 薪資記錄資料表
CREATE TABLE salary_records (
    id SERIAL PRIMARY KEY,
    employee_id INTEGER REFERENCES employees(id),
    effective_date DATE NOT NULL,
    base_salary DECIMAL(12,2) NOT NULL,
    allowances JSONB, -- housing, transportation, etc.
    deductions JSONB, -- tax, insurance, etc.
    gross_salary DECIMAL(12,2),
    net_salary DECIMAL(12,2),
    currency VARCHAR(3) DEFAULT 'USD',
    pay_period VARCHAR(20),
    notes TEXT,
    approved_by INTEGER REFERENCES employees(id),
    approved_at TIMESTAMP,
    created_by INTEGER REFERENCES employees(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(employee_id, effective_date)
);

-- 請假申請資料表
CREATE TABLE leave_requests (
    id SERIAL PRIMARY KEY,
    employee_id INTEGER REFERENCES employees(id),
    leave_type VARCHAR(50) NOT NULL, -- 'annual' | 'sick' | 'maternity' | 'paternity' | 'emergency'
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    days_requested DECIMAL(5,1) NOT NULL,
    reason TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'approved' | 'rejected' | 'cancelled'
    approved_by INTEGER REFERENCES employees(id),
    approved_at TIMESTAMP,
    rejected_reason TEXT,
    emergency_contact JSONB,
    work_handover_notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 績效評估資料表
CREATE TABLE performance_reviews (
    id SERIAL PRIMARY KEY,
    employee_id INTEGER REFERENCES employees(id),
    review_period_start DATE NOT NULL,
    review_period_end DATE NOT NULL,
    reviewer_id INTEGER REFERENCES employees(id),
    review_type VARCHAR(20), -- 'annual' | 'mid_year' | 'probation' | 'project'
    overall_rating DECIMAL(3,2), -- 1.00 to 5.00
    goals_achievement JSONB,
    strengths TEXT[],
    areas_for_improvement TEXT[],
    development_plan TEXT,
    reviewer_comments TEXT,
    employee_comments TEXT,
    status VARCHAR(20) DEFAULT 'draft', -- 'draft' | 'submitted' | 'completed'
    next_review_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 建立關聯約束
ALTER TABLE employees ADD CONSTRAINT fk_employees_department
    FOREIGN KEY (department_id) REFERENCES departments(id);

ALTER TABLE employees ADD CONSTRAINT fk_employees_position
    FOREIGN KEY (position_id) REFERENCES positions(id);

ALTER TABLE employees ADD CONSTRAINT fk_employees_manager
    FOREIGN KEY (manager_id) REFERENCES employees(id);

-- 建立索引以提升查詢效能
CREATE INDEX idx_employees_department ON employees(department_id);
CREATE INDEX idx_employees_manager ON employees(manager_id);
CREATE INDEX idx_employees_status ON employees(employment_status);
CREATE INDEX idx_employees_hire_date ON employees(hire_date);
CREATE INDEX idx_salary_effective_date ON salary_records(employee_id, effective_date DESC);
CREATE INDEX idx_leave_requests_employee ON leave_requests(employee_id, start_date DESC);
CREATE INDEX idx_leave_requests_status ON leave_requests(status, start_date);
CREATE INDEX idx_performance_employee ON performance_reviews(employee_id, review_period_end DESC);
```

這個資料庫設計支援完整的人力資源管理功能，包含員工生命週期管理、薪資管理、請假管理和績效評估。設計考慮了多語言支援、資料安全性和查詢效能優化。

---

## 4. Nginx + Flask + MySQL - 個人財務追蹤應用

### MySQL 資料表設計

```sql
-- 使用者資料表
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    avatar_url VARCHAR(255),
    timezone VARCHAR(50) DEFAULT 'UTC',
    currency VARCHAR(3) DEFAULT 'USD',
    monthly_budget DECIMAL(10,2) DEFAULT 0,
    settings JSON, -- flexible settings storage
    is_active BOOLEAN DEFAULT true,
    email_verified BOOLEAN DEFAULT false,
    last_login_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_active (is_active)
);

-- 帳戶資料表（銀行帳戶、信用卡、投資帳戶等）
CREATE TABLE accounts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'checking' | 'savings' | 'credit_card' | 'investment' | 'cash'
    institution VARCHAR(100),
    account_number_encrypted VARCHAR(255), -- encrypted account number
    balance DECIMAL(15,2) NOT NULL DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    credit_limit DECIMAL(15,2), -- for credit cards
    interest_rate DECIMAL(5,4), -- for savings/credit accounts
    is_active BOOLEAN DEFAULT true,
    is_primary BOOLEAN DEFAULT false,
    color VARCHAR(7), -- hex color for UI
    icon VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_accounts (user_id, is_active),
    INDEX idx_type (type)
);

-- 類別資料表（收入和支出分類）
CREATE TABLE categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(20) NOT NULL, -- 'income' | 'expense'
    parent_id INT, -- for subcategories
    color VARCHAR(7) NOT NULL, -- hex color for UI
    icon VARCHAR(50),
    budget_amount DECIMAL(10,2), -- monthly budget for this category
    is_system BOOLEAN DEFAULT false, -- system default categories
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE CASCADE,
    INDEX idx_user_categories (user_id, type),
    INDEX idx_parent (parent_id)
);

-- 交易資料表（收入和支出記錄）
CREATE TABLE transactions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    account_id INT NOT NULL,
    category_id INT NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    type VARCHAR(20) NOT NULL, -- 'income' | 'expense' | 'transfer'
    description VARCHAR(255) NOT NULL,
    notes TEXT,
    date DATE NOT NULL,
    time TIME, -- optional, for precise timing
    location VARCHAR(255), -- merchant location or address
    tags JSON, -- array of tags for filtering
    receipt_url VARCHAR(255), -- URL to receipt image
    is_recurring BOOLEAN DEFAULT false,
    recurring_id INT, -- reference to recurring transaction pattern
    transfer_to_account INT, -- for transfers between accounts
    exchange_rate DECIMAL(10,6), -- for foreign currency transactions
    fees DECIMAL(10,2), -- transaction fees
    tax_deductible BOOLEAN DEFAULT false,
    is_pending BOOLEAN DEFAULT false, -- for credit card transactions
    merchant_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (account_id) REFERENCES accounts(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id),
    FOREIGN KEY (recurring_id) REFERENCES recurring_transactions(id),
    INDEX idx_user_transactions (user_id, date DESC),
    INDEX idx_account_transactions (account_id, date DESC),
    INDEX idx_category_transactions (category_id, date DESC),
    INDEX idx_date_amount (date, amount),
    INDEX idx_pending (is_pending, date)
);

-- 預算資料表
CREATE TABLE budgets (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    category_id INT,
    name VARCHAR(100) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    period VARCHAR(20) NOT NULL, -- 'weekly' | 'monthly' | 'yearly'
    start_date DATE NOT NULL,
    end_date DATE,
    alert_threshold DECIMAL(3,2) DEFAULT 0.80, -- alert when 80% spent
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (category_id) REFERENCES categories(id),
    INDEX idx_user_budgets (user_id, is_active),
    INDEX idx_period (start_date, end_date)
);

-- 目標資料表（儲蓄目標、債務償還等）
CREATE TABLE goals (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    target_amount DECIMAL(15,2) NOT NULL,
    current_amount DECIMAL(15,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    target_date DATE,
    category VARCHAR(50), -- 'savings' | 'debt_payoff' | 'purchase' | 'emergency_fund'
    priority VARCHAR(20) DEFAULT 'medium', -- 'low' | 'medium' | 'high'
    is_achieved BOOLEAN DEFAULT false,
    achieved_at TIMESTAMP NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_goals (user_id, is_active),
    INDEX idx_target_date (target_date)
);

-- 投資組合資料表（股票、基金、加密貨幣等）
CREATE TABLE investments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    symbol VARCHAR(20) NOT NULL, -- stock symbol, crypto ticker, etc.
    name VARCHAR(100) NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'stock' | 'bond' | 'etf' | 'mutual_fund' | 'crypto' | 'real_estate'
    shares DECIMAL(15,8) NOT NULL DEFAULT 0,
    average_cost_basis DECIMAL(15,2),
    current_price DECIMAL(15,2),
    market_value DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    exchange VARCHAR(50), -- NYSE, NASDAQ, etc.
    sector VARCHAR(50),
    broker VARCHAR(100),
    purchase_date DATE,
    last_updated TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_investments (user_id, is_active),
    INDEX idx_symbol (symbol, type)
);

-- 建立觸發器以自動更新帳戶餘額
DELIMITER //
CREATE TRIGGER update_account_balance_after_transaction
    AFTER INSERT ON transactions
    FOR EACH ROW
BEGIN
    IF NEW.type = 'income' THEN
        UPDATE accounts SET balance = balance + NEW.amount WHERE id = NEW.account_id;
    ELSEIF NEW.type = 'expense' THEN
        UPDATE accounts SET balance = balance - NEW.amount WHERE id = NEW.account_id;
    ELSEIF NEW.type = 'transfer' AND NEW.transfer_to_account IS NOT NULL THEN
        UPDATE accounts SET balance = balance - NEW.amount WHERE id = NEW.account_id;
        UPDATE accounts SET balance = balance + NEW.amount WHERE id = NEW.transfer_to_account;
    END IF;
END;
//
DELIMITER ;
```

### 索引優化設計

```sql
-- 複合索引用於常見查詢模式
CREATE INDEX idx_transactions_user_date ON transactions(user_id, date DESC, type);
CREATE INDEX idx_transactions_account_date ON transactions(account_id, date DESC);
CREATE INDEX idx_transactions_category_date ON transactions(category_id, date DESC);

-- 預算查詢優化
CREATE INDEX idx_budgets_user_period ON budgets(user_id, start_date, end_date);

-- 投資查詢優化
CREATE INDEX idx_investments_user_type ON investments(user_id, type, is_active);
CREATE INDEX idx_investments_symbol ON investments(symbol, exchange);

-- 全文搜尋索引
CREATE FULLTEXT INDEX idx_transactions_description ON transactions(description, notes);
CREATE FULLTEXT INDEX idx_categories_name ON categories(name);
```

---

## 5. Nginx + FastAPI + Redis - 即時股票交易模擬平台

### PostgreSQL + TimescaleDB 設計

```sql
-- 使用者資料表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    display_name VARCHAR(100),
    avatar_url VARCHAR(255),
    account_balance DECIMAL(15,2) DEFAULT 100000.00, -- starting virtual money
    total_pnl DECIMAL(15,2) DEFAULT 0,
    win_rate DECIMAL(5,4) DEFAULT 0, -- percentage of profitable trades
    risk_tolerance VARCHAR(20) DEFAULT 'medium', -- 'low' | 'medium' | 'high'
    timezone VARCHAR(50) DEFAULT 'UTC',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 股票/資產資料表
CREATE TABLE assets (
    id SERIAL PRIMARY KEY,
    symbol VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'stock' | 'crypto' | 'forex' | 'commodity' | 'index'
    sector VARCHAR(50),
    exchange VARCHAR(50),
    country VARCHAR(50),
    currency VARCHAR(3) DEFAULT 'USD',
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 市場數據時間序列資料表（使用TimescaleDB）
CREATE TABLE market_data (
    time TIMESTAMPTZ NOT NULL,
    asset_id INTEGER NOT NULL,
    open_price DECIMAL(15,4) NOT NULL,
    high_price DECIMAL(15,4) NOT NULL,
    low_price DECIMAL(15,4) NOT NULL,
    close_price DECIMAL(15,4) NOT NULL,
    volume BIGINT NOT NULL,
    exchange VARCHAR(50),
    PRIMARY KEY (asset_id, time)
);

-- 將市場數據表轉換為TimescaleDB超級表
SELECT create_hypertable('market_data', 'time', chunk_time_interval => INTERVAL '1 day');

-- 投資組合資料表
CREATE TABLE portfolios (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    initial_balance DECIMAL(15,2) NOT NULL,
    current_balance DECIMAL(15,2) NOT NULL,
    total_pnl DECIMAL(15,2) DEFAULT 0,
    day_pnl DECIMAL(15,2) DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_portfolios (user_id, is_active)
);

-- 持倉資料表
CREATE TABLE positions (
    id SERIAL PRIMARY KEY,
    portfolio_id INTEGER NOT NULL,
    asset_id INTEGER NOT NULL,
    quantity DECIMAL(15,8) NOT NULL,
    average_price DECIMAL(15,4) NOT NULL,
    current_price DECIMAL(15,4),
    market_value DECIMAL(15,2),
    unrealized_pnl DECIMAL(15,2) DEFAULT 0,
    realized_pnl DECIMAL(15,2) DEFAULT 0,
    total_fees DECIMAL(15,2) DEFAULT 0,
    first_purchase_date TIMESTAMPTZ,
    last_update TIMESTAMPTZ,
    is_open BOOLEAN DEFAULT true,
    FOREIGN KEY (portfolio_id) REFERENCES portfolios(id) ON DELETE CASCADE,
    FOREIGN KEY (asset_id) REFERENCES assets(id),
    INDEX idx_portfolio_positions (portfolio_id, is_open),
    INDEX idx_asset_positions (asset_id, is_open)
);

-- 交易訂單資料表
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    portfolio_id INTEGER NOT NULL,
    asset_id INTEGER NOT NULL,
    order_type VARCHAR(20) NOT NULL, -- 'market' | 'limit' | 'stop' | 'stop_limit'
    side VARCHAR(10) NOT NULL, -- 'buy' | 'sell'
    quantity DECIMAL(15,8) NOT NULL,
    price DECIMAL(15,4), -- null for market orders
    stop_price DECIMAL(15,4), -- for stop orders
    limit_price DECIMAL(15,4), -- for limit orders
    time_in_force VARCHAR(20) DEFAULT 'gtc', -- 'gtc' | 'ioc' | 'fok' | 'day'
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'filled' | 'partial' | 'cancelled'
    filled_quantity DECIMAL(15,8) DEFAULT 0,
    average_fill_price DECIMAL(15,4),
    fees DECIMAL(15,2) DEFAULT 0,
    executed_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (portfolio_id) REFERENCES portfolios(id) ON DELETE CASCADE,
    FOREIGN KEY (asset_id) REFERENCES assets(id),
    INDEX idx_portfolio_orders (portfolio_id, status, created_at DESC),
    INDEX idx_asset_orders (asset_id, status)
);

-- 交易執行記錄資料表
CREATE TABLE trades (
    id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL,
    portfolio_id INTEGER NOT NULL,
    asset_id INTEGER NOT NULL,
    side VARCHAR(10) NOT NULL, -- 'buy' | 'sell'
    quantity DECIMAL(15,8) NOT NULL,
    price DECIMAL(15,4) NOT NULL,
    fees DECIMAL(15,2) DEFAULT 0,
    pnl DECIMAL(15,2), -- profit/loss for this trade
    executed_at TIMESTAMPTZ NOT NULL,
    market_price DECIMAL(15,4), -- market price at execution time
    slippage DECIMAL(15,4), -- price difference from expected
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (portfolio_id) REFERENCES portfolios(id) ON DELETE CASCADE,
    FOREIGN KEY (asset_id) REFERENCES assets(id),
    INDEX idx_portfolio_trades (portfolio_id, executed_at DESC),
    INDEX idx_asset_trades (asset_id, executed_at DESC)
);

-- 交易統計資料表（每日彙總）
CREATE TABLE daily_stats (
    date DATE NOT NULL,
    portfolio_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    starting_balance DECIMAL(15,2) NOT NULL,
    ending_balance DECIMAL(15,2) NOT NULL,
    day_pnl DECIMAL(15,2) NOT NULL,
    trades_count INTEGER DEFAULT 0,
    winning_trades INTEGER DEFAULT 0,
    losing_trades INTEGER DEFAULT 0,
    total_fees DECIMAL(15,2) DEFAULT 0,
    best_trade DECIMAL(15,2),
    worst_trade DECIMAL(15,2),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (date, portfolio_id),
    FOREIGN KEY (portfolio_id) REFERENCES portfolios(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- 將每日統計設為超級表用於時間序列查詢
SELECT create_hypertable('daily_stats', 'date', chunk_time_interval => INTERVAL '30 days');

-- 即時報價快取（Redis支援）
-- 使用Redis Sorted Sets儲存最新報價，key: asset:{asset_id}:quotes
-- 使用Redis Streams儲存即時交易資料，key: trades:{portfolio_id}
```

### 索引優化設計

```sql
-- 市場數據查詢優化
CREATE INDEX ON market_data (asset_id, time DESC);
CREATE INDEX ON market_data (time DESC, asset_id) WHERE time > NOW() - INTERVAL '7 days';

-- 投資組合查詢優化
CREATE INDEX ON positions (portfolio_id, is_open, unrealized_pnl DESC);
CREATE INDEX ON orders (portfolio_id, status, created_at DESC);
CREATE INDEX ON trades (portfolio_id, executed_at DESC);

-- 使用者統計查詢優化
CREATE INDEX ON daily_stats (user_id, date DESC);
CREATE INDEX ON daily_stats (day_pnl DESC) WHERE date >= CURRENT_DATE - INTERVAL '30 days';

-- 資產搜尋優化
CREATE INDEX ON assets USING gin (to_tsvector('english', name));
CREATE INDEX ON assets (type, sector, is_active);
```

---

## 6. IIS + ASP.NET Core + SQL Server - 醫療資訊管理系統

### SQL Server 資料表設計

```sql
-- 醫療機構資料表
CREATE TABLE medical_facilities (
    id INT IDENTITY(1,1) PRIMARY KEY,
    facility_code NVARCHAR(20) UNIQUE NOT NULL,
    name NVARCHAR(200) NOT NULL,
    name_en NVARCHAR(200),
    type NVARCHAR(50) NOT NULL, -- 'hospital' | 'clinic' | 'pharmacy' | 'lab'
    level NVARCHAR(50), -- 'primary' | 'secondary' | 'tertiary'
    address NVARCHAR(500),
    phone NVARCHAR(20),
    email NVARCHAR(100),
    website NVARCHAR(200),
    license_number NVARCHAR(50),
    accreditation NVARCHAR(100),
    bed_count INT,
    emergency_services BIT DEFAULT 0,
    operating_hours NVARCHAR(100),
    coordinates GEOGRAPHY, -- for location-based services
    is_active BIT DEFAULT 1,
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE()
);

-- 醫療人員資料表
CREATE TABLE medical_staff (
    id INT IDENTITY(1,1) PRIMARY KEY,
    staff_code NVARCHAR(20) UNIQUE NOT NULL,
    license_number NVARCHAR(50) UNIQUE NOT NULL,
    first_name NVARCHAR(50) NOT NULL,
    last_name NVARCHAR(50) NOT NULL,
    title NVARCHAR(100) NOT NULL, -- 'Dr.' | 'Nurse' | 'Technician' | 'Administrator'
    specialization NVARCHAR(100),
    department_id INT,
    facility_id INT NOT NULL,
    email NVARCHAR(100) UNIQUE,
    phone NVARCHAR(20),
    mobile NVARCHAR(20),
    qualification NVARCHAR(200),
    experience_years INT,
    languages NVARCHAR(200), -- comma-separated languages spoken
    consultation_fee DECIMAL(10,2),
    is_active BIT DEFAULT 1,
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (facility_id) REFERENCES medical_facilities(id),
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

-- 病患資料表
CREATE TABLE patients (
    id INT IDENTITY(1,1) PRIMARY KEY,
    patient_code NVARCHAR(20) UNIQUE NOT NULL,
    id_number NVARCHAR(20) UNIQUE NOT NULL, -- National ID or Passport
    first_name NVARCHAR(50) NOT NULL,
    last_name NVARCHAR(50) NOT NULL,
    date_of_birth DATE NOT NULL,
    gender NVARCHAR(10) NOT NULL,
    blood_type NVARCHAR(5),
    phone NVARCHAR(20),
    mobile NVARCHAR(20),
    email NVARCHAR(100),
    address NVARCHAR(500),
    emergency_contact NVARCHAR(200),
    emergency_phone NVARCHAR(20),
    insurance_provider NVARCHAR(100),
    insurance_number NVARCHAR(50),
    allergies NVARCHAR(1000),
    current_medications NVARCHAR(1000),
    medical_history NVARCHAR(MAX),
    family_history NVARCHAR(MAX),
    height_cm DECIMAL(5,1),
    weight_kg DECIMAL(5,1),
    bmi DECIMAL(4,2),
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE(),
    INDEX idx_patient_name (first_name, last_name),
    INDEX idx_patient_code (patient_code),
    INDEX idx_dob (date_of_birth)
);

-- 就診記錄資料表
CREATE TABLE visits (
    id INT IDENTITY(1,1) PRIMARY KEY,
    visit_number NVARCHAR(20) UNIQUE NOT NULL,
    patient_id INT NOT NULL,
    facility_id INT NOT NULL,
    doctor_id INT NOT NULL,
    visit_date DATETIME2 NOT NULL,
    visit_type NVARCHAR(50), -- 'consultation' | 'follow_up' | 'emergency' | 'surgery'
    chief_complaint NVARCHAR(500),
    vital_signs NVARCHAR(500), -- JSON string of vital signs
    diagnosis NVARCHAR(1000),
    treatment_plan NVARCHAR(MAX),
    medications_prescribed NVARCHAR(MAX),
    lab_tests_ordered NVARCHAR(MAX),
    imaging_ordered NVARCHAR(MAX),
    follow_up_date DATETIME2,
    visit_status NVARCHAR(20) DEFAULT 'completed', -- 'scheduled' | 'in_progress' | 'completed' | 'cancelled'
    duration_minutes INT,
    consultation_fee DECIMAL(10,2),
    payment_status NVARCHAR(20) DEFAULT 'pending',
    notes NVARCHAR(MAX),
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (facility_id) REFERENCES medical_facilities(id),
    FOREIGN KEY (doctor_id) REFERENCES medical_staff(id),
    INDEX idx_patient_visits (patient_id, visit_date DESC),
    INDEX idx_doctor_visits (doctor_id, visit_date DESC),
    INDEX idx_visit_date (visit_date DESC)
);

-- 處方資料表
CREATE TABLE prescriptions (
    id INT IDENTITY(1,1) PRIMARY KEY,
    visit_id INT NOT NULL,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    medication_name NVARCHAR(200) NOT NULL,
    generic_name NVARCHAR(200),
    dosage NVARCHAR(50) NOT NULL,
    frequency NVARCHAR(50) NOT NULL,
    duration_days INT,
    quantity INT NOT NULL,
    instructions NVARCHAR(500),
    substitution_allowed BIT DEFAULT 1,
    is_controlled_substance BIT DEFAULT 0,
    prescribed_at DATETIME2 DEFAULT GETUTCDATE(),
    filled_at DATETIME2 NULL,
    filled_by INT, -- pharmacist who filled the prescription
    status NVARCHAR(20) DEFAULT 'active', -- 'active' | 'filled' | 'cancelled' | 'expired'
    FOREIGN KEY (visit_id) REFERENCES visits(id),
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES medical_staff(id),
    INDEX idx_patient_prescriptions (patient_id, prescribed_at DESC),
    INDEX idx_medication (medication_name)
);

-- 實驗室檢查結果資料表
CREATE TABLE lab_results (
    id INT IDENTITY(1,1) PRIMARY KEY,
    visit_id INT NOT NULL,
    patient_id INT NOT NULL,
    test_code NVARCHAR(50) NOT NULL,
    test_name NVARCHAR(200) NOT NULL,
    test_category NVARCHAR(50), -- 'blood' | 'urine' | 'imaging' | 'pathology'
    result_value NVARCHAR(100),
    result_unit NVARCHAR(20),
    reference_range NVARCHAR(100),
    is_abnormal BIT DEFAULT 0,
    status NVARCHAR(20) DEFAULT 'preliminary', -- 'preliminary' | 'final' | 'corrected'
    performed_at DATETIME2,
    resulted_at DATETIME2,
    performed_by INT, -- lab technician
    verified_by INT, -- pathologist/doctor
    notes NVARCHAR(500),
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (visit_id) REFERENCES visits(id),
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    INDEX idx_patient_results (patient_id, resulted_at DESC),
    INDEX idx_test_category (test_category, resulted_at DESC)
);

-- 醫療影像資料表
CREATE TABLE medical_images (
    id INT IDENTITY(1,1) PRIMARY KEY,
    visit_id INT NOT NULL,
    patient_id INT NOT NULL,
    study_id NVARCHAR(50) UNIQUE NOT NULL,
    modality NVARCHAR(20) NOT NULL, -- 'X-Ray' | 'CT' | 'MRI' | 'Ultrasound' | 'Mammography'
    body_part NVARCHAR(100),
    study_description NVARCHAR(500),
    image_count INT DEFAULT 1,
    storage_path NVARCHAR(500) NOT NULL, -- path to DICOM files
    thumbnail_path NVARCHAR(500),
    file_size_mb DECIMAL(10,2),
    compression_ratio DECIMAL(5,2),
    is_confidential BIT DEFAULT 0,
    access_level NVARCHAR(20) DEFAULT 'normal', -- 'normal' | 'restricted' | 'confidential'
    radiologist_id INT,
    report_text NVARCHAR(MAX),
    findings NVARCHAR(MAX),
    impressions NVARCHAR(MAX),
    recommendations NVARCHAR(MAX),
    status NVARCHAR(20) DEFAULT 'preliminary', -- 'preliminary' | 'final' | 'amended'
    reported_at DATETIME2,
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (visit_id) REFERENCES visits(id),
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (radiologist_id) REFERENCES medical_staff(id),
    INDEX idx_patient_images (patient_id, created_at DESC),
    INDEX idx_modality (modality, body_part)
);

-- 疫苗接種記錄資料表
CREATE TABLE vaccinations (
    id INT IDENTITY(1,1) PRIMARY KEY,
    patient_id INT NOT NULL,
    vaccine_code NVARCHAR(50) NOT NULL,
    vaccine_name NVARCHAR(200) NOT NULL,
    dose_number INT NOT NULL,
    total_doses INT DEFAULT 1,
    administration_date DATE NOT NULL,
    administered_by INT, -- healthcare provider
    facility_id INT,
    batch_number NVARCHAR(50),
    manufacturer NVARCHAR(100),
    site_of_administration NVARCHAR(50), -- 'left_arm' | 'right_arm' | 'left_thigh' | 'right_thigh'
    route NVARCHAR(50), -- 'intramuscular' | 'subcutaneous' | 'oral' | 'intranasal'
    lot_number NVARCHAR(50),
    expiration_date DATE,
    next_due_date DATE,
    reaction_notes NVARCHAR(500),
    certificate_issued BIT DEFAULT 0,
    created_at DATETIME2 DEFAULT GETUTCDATE(),
    updated_at DATETIME2 DEFAULT GETUTCDATE(),
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (facility_id) REFERENCES medical_facilities(id),
    FOREIGN KEY (administered_by) REFERENCES medical_staff(id),
    INDEX idx_patient_vaccinations (patient_id, administration_date DESC),
    INDEX idx_vaccine_next_due (next_due_date) WHERE next_due_date IS NOT NULL
);

-- 建立醫療資訊系統專用的索引
CREATE INDEX idx_patients_medical_info ON patients(blood_type, allergies, current_medications);
CREATE INDEX idx_visits_medical_urgency ON visits(visit_type, visit_date DESC) WHERE visit_status = 'scheduled';
CREATE INDEX idx_lab_results_abnormal ON lab_results(is_abnormal, resulted_at DESC);
CREATE INDEX idx_prescriptions_active ON prescriptions(patient_id, status) WHERE status = 'active';
CREATE INDEX idx_medical_images_confidential ON medical_images(is_confidential, access_level);
```

這個醫療資訊管理系統的資料庫設計支援完整的病患生命週期管理，從掛號、診斷、治療到追蹤。設計考慮了醫療資訊的敏感性和法規要求，包含適當的隱私保護和資料安全措施。

---

## 7. Nginx + Spring Boot + Oracle Database - 供應鏈管理平台

### Oracle Database 設計

```sql
-- 供應商資料表
CREATE TABLE suppliers (
    supplier_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    supplier_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    contact_person VARCHAR2(100),
    email VARCHAR2(100),
    phone VARCHAR2(20),
    address VARCHAR2(500),
    country VARCHAR2(50),
    tax_id VARCHAR2(50),
    payment_terms VARCHAR2(100),
    lead_time_days NUMBER DEFAULT 0,
    minimum_order_amount NUMBER(15,2),
    rating NUMBER(3,2),
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 產品目錄資料表
CREATE TABLE products (
    product_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    product_code VARCHAR2(50) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    description CLOB,
    category_id NUMBER,
    supplier_id NUMBER NOT NULL,
    sku VARCHAR2(100) UNIQUE,
    unit_of_measure VARCHAR2(20),
    weight_kg NUMBER(10,3),
    standard_cost NUMBER(15,4),
    list_price NUMBER(15,2),
    minimum_stock_level NUMBER DEFAULT 0,
    reorder_point NUMBER DEFAULT 0,
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
);

-- 庫存資料表
CREATE TABLE inventory (
    inventory_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    product_id NUMBER NOT NULL,
    warehouse_id NUMBER NOT NULL,
    quantity_on_hand NUMBER(15,3) DEFAULT 0,
    quantity_allocated NUMBER(15,3) DEFAULT 0,
    quantity_available NUMBER(15,3) DEFAULT 0,
    average_cost NUMBER(15,4),
    last_count_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (warehouse_id) REFERENCES warehouses(warehouse_id)
);

-- 採購訂單資料表
CREATE TABLE purchase_orders (
    po_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    po_number VARCHAR2(20) UNIQUE NOT NULL,
    supplier_id NUMBER NOT NULL,
    order_date DATE NOT NULL,
    expected_delivery_date DATE,
    status VARCHAR2(20) DEFAULT 'draft',
    total_amount NUMBER(15,2),
    approved_by NUMBER,
    approved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
);

-- 銷售訂單資料表
CREATE TABLE sales_orders (
    so_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    so_number VARCHAR2(20) UNIQUE NOT NULL,
    customer_id NUMBER NOT NULL,
    order_date DATE NOT NULL,
    required_delivery_date DATE,
    status VARCHAR2(20) DEFAULT 'draft',
    total_amount NUMBER(15,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- 客戶資料表
CREATE TABLE customers (
    customer_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    customer_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    contact_person VARCHAR2(100),
    email VARCHAR2(100),
    phone VARCHAR2(20),
    address VARCHAR2(500),
    country VARCHAR2(50),
    credit_limit NUMBER(15,2),
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 倉庫資料表
CREATE TABLE warehouses (
    warehouse_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    warehouse_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(100) NOT NULL,
    address VARCHAR2(500),
    country VARCHAR2(50),
    type VARCHAR2(50),
    total_area_sqm NUMBER(10,2),
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 建立供應鏈管理專用索引
CREATE INDEX idx_products_supplier ON products(supplier_id, is_active);
CREATE INDEX idx_inventory_warehouse ON inventory(warehouse_id, quantity_available);
CREATE INDEX idx_purchase_orders_status ON purchase_orders(status, order_date DESC);
CREATE INDEX idx_sales_orders_status ON sales_orders(status, order_date DESC);
CREATE INDEX idx_inventory_low_stock ON inventory(quantity_on_hand) WHERE quantity_on_hand <= reorder_point;
```

這個供應鏈管理系統的資料庫設計支援完整的供應鏈流程，從採購、庫存管理到銷售訂單處理。設計考慮了企業級應用需求，包含多倉庫支援、庫存追蹤和供應商管理。

---

## 8. Apache + Tomcat + MySQL - 線上學習管理系統

### MySQL 資料表設計

```sql
-- 課程資料表
CREATE TABLE courses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_code VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    title_en VARCHAR(200),
    description LONGTEXT,
    short_description VARCHAR(500),
    instructor_id INT NOT NULL,
    category_id INT,
    level VARCHAR(20), -- 'beginner' | 'intermediate' | 'advanced'
    language VARCHAR(10) DEFAULT 'zh',
    duration_hours INT,
    max_students INT,
    price DECIMAL(10,2),
    currency VARCHAR(3) DEFAULT 'USD',
    thumbnail_url VARCHAR(255),
    trailer_url VARCHAR(255), -- preview video
    status VARCHAR(20) DEFAULT 'draft', -- 'draft' | 'published' | 'archived'
    is_featured BOOLEAN DEFAULT false,
    rating DECIMAL(3,2) DEFAULT 0,
    total_students INT DEFAULT 0,
    completion_rate DECIMAL(5,2) DEFAULT 0,
    tags JSON,
    prerequisites TEXT,
    learning_objectives TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (instructor_id) REFERENCES instructors(id),
    FOREIGN KEY (category_id) REFERENCES course_categories(id),
    INDEX idx_courses_status (status, created_at DESC),
    INDEX idx_courses_instructor (instructor_id, status),
    FULLTEXT idx_courses_search (title, description, tags)
);

-- 課程章節資料表
CREATE TABLE course_chapters (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    chapter_order INT NOT NULL,
    is_preview BOOLEAN DEFAULT false, -- free preview content
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (course_id) REFERENCES courses(id) ON DELETE CASCADE,
    INDEX idx_course_chapters (course_id, chapter_order)
);

-- 課程內容資料表（影片、文件、測驗等）
CREATE TABLE course_content (
    id INT PRIMARY KEY AUTO_INCREMENT,
    chapter_id INT NOT NULL,
    content_type VARCHAR(50) NOT NULL, -- 'video' | 'document' | 'quiz' | 'assignment' | 'text'
    title VARCHAR(200) NOT NULL,
    content_url VARCHAR(255), -- for videos and documents
    content_text LONGTEXT, -- for text content
    duration_minutes INT, -- for videos
    file_size_mb DECIMAL(8,2), -- for uploaded files
    content_order INT NOT NULL,
    is_preview BOOLEAN DEFAULT false,
    is_required BOOLEAN DEFAULT true, -- for completion tracking
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (chapter_id) REFERENCES course_chapters(id) ON DELETE CASCADE,
    INDEX idx_chapter_content (chapter_id, content_order)
);

-- 學生註冊資料表
CREATE TABLE course_enrollments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    student_id INT NOT NULL,
    enrollment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completion_date TIMESTAMP NULL,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    last_accessed_at TIMESTAMP NULL,
    certificate_issued BOOLEAN DEFAULT false,
    certificate_url VARCHAR(255),
    payment_status VARCHAR(20) DEFAULT 'completed',
    payment_amount DECIMAL(10,2),
    refund_amount DECIMAL(10,2) DEFAULT 0,
    rating INT, -- 1-5 stars
    review_text TEXT,
    review_date TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (course_id) REFERENCES courses(id),
    FOREIGN KEY (student_id) REFERENCES students(id),
    UNIQUE KEY unique_enrollment (course_id, student_id),
    INDEX idx_student_courses (student_id, enrollment_date DESC),
    INDEX idx_course_enrollments (course_id, progress_percentage)
);

-- 學習進度資料表
CREATE TABLE learning_progress (
    id INT PRIMARY KEY AUTO_INCREMENT,
    enrollment_id INT NOT NULL,
    content_id INT NOT NULL,
    status VARCHAR(20) DEFAULT 'not_started', -- 'not_started' | 'in_progress' | 'completed'
    started_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    time_spent_minutes INT DEFAULT 0,
    score DECIMAL(5,2), -- for quizzes and assignments
    attempts INT DEFAULT 0,
    last_attempt_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (enrollment_id) REFERENCES course_enrollments(id) ON DELETE CASCADE,
    FOREIGN KEY (content_id) REFERENCES course_content(id),
    INDEX idx_enrollment_progress (enrollment_id, status),
    INDEX idx_content_progress (content_id, status)
);

-- 測驗資料表
CREATE TABLE quizzes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    content_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    passing_score DECIMAL(5,2) DEFAULT 60,
    max_attempts INT DEFAULT 3,
    time_limit_minutes INT, -- null for no limit
    randomize_questions BOOLEAN DEFAULT false,
    show_results BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (content_id) REFERENCES course_content(id) ON DELETE CASCADE
);

-- 測驗題目資料表
CREATE TABLE quiz_questions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    quiz_id INT NOT NULL,
    question_type VARCHAR(50) NOT NULL, -- 'multiple_choice' | 'true_false' | 'short_answer' | 'essay'
    question_text TEXT NOT NULL,
    options JSON, -- for multiple choice questions
    correct_answer TEXT NOT NULL,
    points DECIMAL(4,2) DEFAULT 1,
    explanation TEXT,
    question_order INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (quiz_id) REFERENCES quizzes(id) ON DELETE CASCADE,
    INDEX idx_quiz_questions (quiz_id, question_order)
);

-- 測驗結果資料表
CREATE TABLE quiz_attempts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    enrollment_id INT NOT NULL,
    quiz_id INT NOT NULL,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    score DECIMAL(5,2),
    passed BOOLEAN,
    time_taken_minutes INT,
    answers JSON, -- store all answers
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (enrollment_id) REFERENCES course_enrollments(id),
    FOREIGN KEY (quiz_id) REFERENCES quizzes(id),
    INDEX idx_quiz_attempts (enrollment_id, started_at DESC)
);

-- 討論區資料表
CREATE TABLE course_discussions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    content_id INT, -- specific content discussion
    author_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    parent_id INT, -- for replies
    is_pinned BOOLEAN DEFAULT false,
    is_resolved BOOLEAN DEFAULT false,
    resolved_by INT,
    resolved_at TIMESTAMP NULL,
    view_count INT DEFAULT 0,
    reply_count INT DEFAULT 0,
    last_reply_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (course_id) REFERENCES courses(id),
    FOREIGN KEY (content_id) REFERENCES course_content(id),
    FOREIGN KEY (author_id) REFERENCES students(id),
    FOREIGN KEY (parent_id) REFERENCES course_discussions(id) ON DELETE CASCADE,
    INDEX idx_course_discussions (course_id, is_pinned, last_reply_at DESC),
    INDEX idx_content_discussions (content_id, created_at DESC)
);

-- 公告資料表
CREATE TABLE course_announcements (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    instructor_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    priority VARCHAR(20) DEFAULT 'normal', -- 'low' | 'normal' | 'high' | 'urgent'
    is_published BOOLEAN DEFAULT true,
    publish_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL,
    view_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (course_id) REFERENCES courses(id),
    FOREIGN KEY (instructor_id) REFERENCES instructors(id),
    INDEX idx_course_announcements (course_id, publish_at DESC),
    INDEX idx_announcements_publish (is_published, publish_at DESC)
);

-- 建立學習管理系統專用索引
CREATE INDEX idx_courses_featured ON courses(is_featured, rating DESC) WHERE status = 'published';
CREATE INDEX idx_courses_category ON courses(category_id, status, created_at DESC);
CREATE INDEX idx_enrollments_progress ON course_enrollments(course_id, progress_percentage DESC);
CREATE INDEX idx_learning_progress_completion ON learning_progress(enrollment_id, status, completed_at DESC);
CREATE INDEX idx_quiz_attempts_score ON quiz_attempts(quiz_id, score DESC, completed_at DESC);
CREATE INDEX idx_discussions_activity ON course_discussions(course_id, last_reply_at DESC, reply_count DESC);
```

這個線上學習管理系統的資料庫設計支援完整的學習生命週期，從課程創建、學生註冊到學習進度追蹤和評估。設計考慮了擴展性需求，支援大規模學生和課程管理。

---

## 9. LiteSpeed + Node.js + Redis - 高性能即時聊天應用

### MongoDB + Redis 設計

```javascript
// 使用者集合
{
  _id: ObjectId,
  username: String, // required, unique
  email: String, // required, unique
  displayName: String,
  avatar: String,
  status: String, // 'online' | 'away' | 'busy' | 'offline'
  lastSeen: Date,
  preferences: {
    theme: String,
    language: String,
    notifications: {
      sound: Boolean,
      desktop: Boolean,
      mobile: Boolean,
      email: Boolean
    },
    privacy: {
      showOnlineStatus: Boolean,
      allowDirectMessages: Boolean,
      showReadReceipts: Boolean
    }
  },
  friends: [ObjectId], // user IDs
  blockedUsers: [ObjectId], // blocked user IDs
  isVerified: Boolean,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 聊天室/頻道集合
{
  _id: ObjectId,
  name: String, // for group chats
  type: String, // 'direct' | 'group' | 'channel'
  description: String,
  avatar: String,
  ownerId: ObjectId, // ref: users._id
  participants: [{
    userId: ObjectId, // ref: users._id
    role: String, // 'admin' | 'moderator' | 'member'
    joinedAt: Date,
    lastReadAt: Date,
    isMuted: Boolean,
    muteExpiresAt: Date
  }],
  settings: {
    isPrivate: Boolean,
    maxMembers: Number,
    allowInvites: Boolean,
    slowMode: Boolean, // message cooldown
    slowModeDelay: Number // seconds between messages
  },
  lastMessageAt: Date,
  messageCount: Number,
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 訊息集合（分片設計支援大規模聊天）
{
  _id: ObjectId,
  chatRoomId: ObjectId, // ref: chat_rooms._id
  senderId: ObjectId, // ref: users._id
  type: String, // 'text' | 'image' | 'file' | 'system' | 'emoji'
  content: String, // for text messages
  attachments: [{
    type: String, // 'image' | 'video' | 'audio' | 'document'
    url: String,
    filename: String,
    size: Number,
    mimeType: String,
    thumbnailUrl: String // for images/videos
  }],
  replyToId: ObjectId, // for reply messages
  mentions: [ObjectId], // mentioned user IDs
  reactions: [{
    emoji: String,
    userId: ObjectId,
    createdAt: Date
  }],
  editedAt: Date,
  isDeleted: Boolean,
  deletedAt: Date,
  isSystemMessage: Boolean,
  metadata: Object, // flexible field for special message types
  createdAt: Date,
  updatedAt: Date
}

// 用戶狀態集合（用於即時狀態追蹤）
{
  _id: ObjectId,
  userId: ObjectId, // ref: users._id
  status: String, // 'online' | 'away' | 'busy' | 'offline'
  customStatus: String,
  statusExpiresAt: Date,
  currentChatRoomId: ObjectId, // currently active chat
  typingIn: [ObjectId], // chat rooms where user is typing
  lastActivityAt: Date,
  deviceInfo: {
    type: String, // 'desktop' | 'mobile' | 'tablet'
    browser: String,
    os: String
  },
  updatedAt: Date
}

// 檔案上傳集合
{
  _id: ObjectId,
  filename: String,
  originalName: String,
  mimeType: String,
  size: Number,
  url: String,
  thumbnailUrl: String,
  uploadedBy: ObjectId, // ref: users._id
  chatRoomId: ObjectId, // ref: chat_rooms._id
  messageId: ObjectId, // ref: messages._id
  isImage: Boolean,
  isVideo: Boolean,
  width: Number, // for images/videos
  height: Number,
  duration: Number, // for videos/audio
  checksum: String, // for duplicate detection
  isTemporary: Boolean,
  expiresAt: Date,
  createdAt: Date
}

// 聊天室邀請集合
{
  _id: ObjectId,
  chatRoomId: ObjectId, // ref: chat_rooms._id
  invitedBy: ObjectId, // ref: users._id
  invitedUserId: ObjectId, // ref: users._id
  status: String, // 'pending' | 'accepted' | 'declined' | 'expired'
  expiresAt: Date,
  respondedAt: Date,
  createdAt: Date
}

// Redis快取設計：
// 使用Sorted Sets儲存最近訊息：chat:{chatRoomId}:messages
// 使用Sets儲存線上使用者：online_users
// 使用Hashes儲存用戶狀態：user:{userId}:status
// 使用Streams儲存即時事件：events:{userId}
```

### 索引設計

```javascript
// 使用者集合索引
db.users.createIndex({ username: 1 }, { unique: true });
db.users.createIndex({ email: 1 }, { unique: true });
db.users.createIndex({ status: 1, lastSeen: -1 });

// 聊天室集合索引
db.chatRooms.createIndex({ "participants.userId": 1 });
db.chatRooms.createIndex({ type: 1, lastMessageAt: -1 });
db.chatRooms.createIndex({ isActive: 1, lastMessageAt: -1 });

// 訊息集合索引（支援分片）
db.messages.createIndex({ chatRoomId: 1, createdAt: -1 });
db.messages.createIndex({ senderId: 1, createdAt: -1 });
db.messages.createIndex({ replyToId: 1 });
db.messages.createIndex({ mentions: 1 });

// 用戶狀態索引
db.userStatus.createIndex({ userId: 1 }, { unique: true });
db.userStatus.createIndex({ status: 1, lastActivityAt: -1 });

// 檔案上傳索引
db.uploads.createIndex({ uploadedBy: 1, createdAt: -1 });
db.uploads.createIndex({ chatRoomId: 1, createdAt: -1 });
db.uploads.createIndex({ checksum: 1 });

// 邀請索引
db.invites.createIndex({ invitedUserId: 1, status: 1 });
db.invites.createIndex({ chatRoomId: 1, status: 1, expiresAt: 1 });
```

---

## 10. Nginx + Django + MongoDB - 內容管理與發布系統

### MongoDB 文件結構設計

```javascript
// 內容類型集合
{
  _id: ObjectId,
  name: String, // 'post' | 'page' | 'product' | 'event'
  displayName: String,
  description: String,
  fields: [{
    name: String,
    type: String, // 'text' | 'textarea' | 'rich_text' | 'image' | 'file' | 'date' | 'number' | 'boolean' | 'select' | 'reference'
    label: String,
    required: Boolean,
    multiple: Boolean,
    options: [String], // for select fields
    validation: Object,
    defaultValue: String,
    helpText: String,
    sortOrder: Number
  }],
  settings: {
    hasComments: Boolean,
    hasCategories: Boolean,
    hasTags: Boolean,
    hasSEO: Boolean,
    allowRevisions: Boolean,
    publishWorkflow: Boolean
  },
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 內容項目集合
{
  _id: ObjectId,
  contentTypeId: ObjectId, // ref: content_types._id
  title: String,
  slug: String, // URL-friendly version
  status: String, // 'draft' | 'review' | 'published' | 'archived'
  authorId: ObjectId, // ref: users._id
  content: Object, // dynamic fields based on content type
  excerpt: String,
  featuredImage: String,
  categories: [ObjectId], // ref: categories._id
  tags: [String],
  seo: {
    metaTitle: String,
    metaDescription: String,
    ogTitle: String,
    ogDescription: String,
    ogImage: String,
    canonicalUrl: String,
    noIndex: Boolean
  },
  publishDate: Date,
  lastModifiedDate: Date,
  viewCount: Number,
  likeCount: Number,
  commentCount: Number,
  shareCount: Number,
  isFeatured: Boolean,
  isSticky: Boolean,
  sortOrder: Number,
  parentId: ObjectId, // for hierarchical content
  relatedContent: [ObjectId], // related content IDs
  createdAt: Date,
  updatedAt: Date
}

// 內容修訂版本集合
{
  _id: ObjectId,
  contentId: ObjectId, // ref: content_items._id
  version: Number,
  authorId: ObjectId, // ref: users._id
  title: String,
  content: Object,
  changeLog: String,
  isPublished: Boolean,
  createdAt: Date
}

// 媒體檔案集合
{
  _id: ObjectId,
  filename: String,
  originalName: String,
  mimeType: String,
  size: Number,
  url: String,
  thumbnailUrl: String,
  mediumUrl: String,
  largeUrl: String,
  altText: String,
  caption: String,
  description: String,
  uploadedBy: ObjectId, // ref: users._id
  folderId: ObjectId, // ref: media_folders._id
  metadata: {
    width: Number,
    height: Number,
    duration: Number, // for videos/audio
    bitrate: Number,
    codec: String
  },
  isPublic: Boolean,
  downloadCount: Number,
  createdAt: Date,
  updatedAt: Date
}

// 評論集合
{
  _id: ObjectId,
  contentId: ObjectId, // ref: content_items._id
  authorId: ObjectId, // ref: users._id
  parentCommentId: ObjectId, // for nested comments
  content: String,
  status: String, // 'pending' | 'approved' | 'spam' | 'deleted'
  authorName: String,
  authorEmail: String,
  authorWebsite: String,
  authorIP: String,
  userAgent: String,
  likes: Number,
  dislikes: Number,
  isEdited: Boolean,
  editedAt: Date,
  createdAt: Date,
  updatedAt: Date
}

// 表單集合（動態表單）
{
  _id: ObjectId,
  name: String,
  title: String,
  description: String,
  fields: [{
    name: String,
    type: String,
    label: String,
    required: Boolean,
    options: [String],
    validation: Object,
    sortOrder: Number
  }],
  settings: {
    emailNotifications: Boolean,
    saveToDatabase: Boolean,
    redirectAfterSubmit: String,
    sendConfirmationEmail: Boolean
  },
  submissions: [{
    submittedAt: Date,
    data: Object,
    ipAddress: String,
    userAgent: String,
    status: String // 'new' | 'read' | 'replied'
  }],
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 選單集合
{
  _id: ObjectId,
  name: String,
  location: String, // 'header' | 'footer' | 'sidebar'
  items: [{
    title: String,
    url: String,
    target: String, // '_blank' | '_self'
    cssClass: String,
    icon: String,
    children: [], // nested menu items
    sortOrder: Number,
    isVisible: Boolean
  }],
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 外掛程式集合
{
  _id: ObjectId,
  name: String,
  version: String,
  description: String,
  author: String,
  settings: Object, // plugin-specific settings
  isActive: Boolean,
  isSystem: Boolean, // system plugins cannot be disabled
  createdAt: Date,
  updatedAt: Date
}

// 外掛程式資料集合（靈活結構用於儲存外掛程式資料）
{
  _id: ObjectId,
  pluginId: ObjectId, // ref: plugins._id
  key: String, // unique key for the data
  data: Object, // flexible data structure
  createdAt: Date,
  updatedAt: Date
}
```

### 索引設計

```javascript
// 內容類型索引
db.contentTypes.createIndex({ name: 1 }, { unique: true });
db.contentTypes.createIndex({ isActive: 1 });

// 內容項目索引
db.contentItems.createIndex({ contentTypeId: 1, status: 1 });
db.contentItems.createIndex({ slug: 1 }, { unique: true });
db.contentItems.createIndex({ authorId: 1, createdAt: -1 });
db.contentItems.createIndex({ status: 1, publishDate: -1 });
db.contentItems.createIndex({ categories: 1 });
db.contentItems.createIndex({ tags: 1 });
db.contentItems.createIndex({ title: "text", content: "text" });

// 內容修訂版本索引
db.contentRevisions.createIndex({ contentId: 1, version: -1 });
db.contentRevisions.createIndex({ isPublished: 1, createdAt: -1 });

// 媒體檔案索引
db.media.createIndex({ uploadedBy: 1, createdAt: -1 });
db.media.createIndex({ folderId: 1, createdAt: -1 });
db.media.createIndex({ mimeType: 1 });
db.media.createIndex({ filename: "text", altText: "text" });

// 評論索引
db.comments.createIndex({ contentId: 1, status: 1, createdAt: -1 });
db.comments.createIndex({ authorId: 1, createdAt: -1 });
db.comments.createIndex({ parentCommentId: 1 });

// 表單索引
db.forms.createIndex({ name: 1 }, { unique: true });
db.forms.createIndex({ isActive: 1 });

// 選單索引
db.menus.createIndex({ location: 1, isActive: 1 });

// 外掛程式索引
db.plugins.createIndex({ name: 1 }, { unique: true });
db.plugins.createIndex({ isActive: 1 });
db.pluginData.createIndex({ pluginId: 1, key: 1 }, { unique: true });
```

---

## 11. Nginx + Laravel + MySQL - 電商平台與會員系統

### MySQL 資料表設計

```sql
-- 產品目錄資料表
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    name_en VARCHAR(255),
    description LONGTEXT,
    short_description VARCHAR(500),
    category_id INT,
    brand_id INT,
    supplier_id INT,
    type VARCHAR(50) DEFAULT 'simple', -- 'simple' | 'configurable' | 'virtual' | 'downloadable'
    weight DECIMAL(8,3),
    dimensions VARCHAR(100), -- "L x W x H"
    is_virtual BOOLEAN DEFAULT false,
    is_downloadable BOOLEAN DEFAULT false,
    manage_stock BOOLEAN DEFAULT true,
    stock_quantity INT DEFAULT 0,
    low_stock_threshold INT DEFAULT 5,
    backorders_allowed BOOLEAN DEFAULT false,
    stock_status VARCHAR(20) DEFAULT 'in_stock', -- 'in_stock' | 'out_of_stock' | 'on_backorder'
    regular_price DECIMAL(10,2) NOT NULL,
    sale_price DECIMAL(10,2),
    sale_start_date DATETIME,
    sale_end_date DATETIME,
    tax_class VARCHAR(50),
    tax_status VARCHAR(20) DEFAULT 'taxable', -- 'taxable' | 'shipping' | 'none'
    shipping_class VARCHAR(50),
    purchase_note TEXT,
    menu_order INT DEFAULT 0,
    status VARCHAR(20) DEFAULT 'draft', -- 'draft' | 'pending' | 'private' | 'publish'
    visibility VARCHAR(20) DEFAULT 'visible', -- 'visible' | 'catalog' | 'search' | 'hidden'
    featured BOOLEAN DEFAULT false,
    rating DECIMAL(3,2) DEFAULT 0,
    review_count INT DEFAULT 0,
    total_sales INT DEFAULT 0,
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id),
    FOREIGN KEY (brand_id) REFERENCES brands(id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(id),
    INDEX idx_products_status (status, created_at DESC),
    INDEX idx_products_category (category_id, status),
    INDEX idx_products_featured (featured, created_at DESC),
    INDEX idx_products_stock (manage_stock, stock_status),
    FULLTEXT idx_products_search (name, description, short_description)
);

-- 產品變體資料表（用於可配置產品）
CREATE TABLE product_variations (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    attributes JSON NOT NULL, -- {"color": "red", "size": "large"}
    regular_price DECIMAL(10,2) NOT NULL,
    sale_price DECIMAL(10,2),
    stock_quantity INT DEFAULT 0,
    weight DECIMAL(8,3),
    dimensions VARCHAR(100),
    image_id INT,
    is_default BOOLEAN DEFAULT false,
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    FOREIGN KEY (image_id) REFERENCES product_images(id),
    INDEX idx_product_variations (product_id, is_default)
);

-- 產品圖片資料表
CREATE TABLE product_images (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    image_url VARCHAR(255) NOT NULL,
    thumbnail_url VARCHAR(255),
    alt_text VARCHAR(255),
    caption VARCHAR(255),
    sort_order INT DEFAULT 0,
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
    INDEX idx_product_images (product_id, sort_order)
);

-- 客戶資料表
CREATE TABLE customers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    company VARCHAR(100),
    phone VARCHAR(20),
    date_of_birth DATE,
    gender VARCHAR(10),
    billing_address JSON,
    shipping_address JSON,
    is_email_verified BOOLEAN DEFAULT false,
    email_verification_token VARCHAR(100),
    password_reset_token VARCHAR(100),
    password_reset_expires DATETIME,
    total_orders INT DEFAULT 0,
    total_spent DECIMAL(15,2) DEFAULT 0,
    last_order_at DATETIME,
    wishlist JSON, -- array of product IDs
    preferences JSON,
    status VARCHAR(20) DEFAULT 'active', -- 'active' | 'inactive' | 'suspended'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_customers_email (email),
    INDEX idx_customers_status (status)
);

-- 訂單資料表
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_number VARCHAR(20) UNIQUE NOT NULL,
    customer_id INT NOT NULL,
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'processing' | 'on_hold' | 'completed' | 'cancelled' | 'refunded' | 'failed'
    currency VARCHAR(3) DEFAULT 'USD',
    subtotal DECIMAL(15,2) NOT NULL,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    shipping_amount DECIMAL(15,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    total_amount DECIMAL(15,2) NOT NULL,
    payment_method VARCHAR(50),
    payment_status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'paid' | 'failed' | 'cancelled' | 'refunded'
    transaction_id VARCHAR(100),
    billing_address JSON,
    shipping_address JSON,
    shipping_method VARCHAR(100),
    tracking_number VARCHAR(100),
    notes TEXT,
    customer_notes TEXT,
    created_by INT, -- admin user who created the order
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    INDEX idx_orders_customer (customer_id, order_date DESC),
    INDEX idx_orders_status (status, order_date DESC),
    INDEX idx_orders_payment (payment_status, order_date DESC)
);

-- 訂單項目資料表
CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    variation_id INT, -- for product variations
    product_name VARCHAR(255) NOT NULL, -- snapshot of product name at time of order
    product_sku VARCHAR(100) NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL, -- price at time of order
    line_total DECIMAL(15,2) NOT NULL,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    discount_amount DECIMAL(15,2) DEFAULT 0,
    attributes JSON, -- product attributes at time of order
    is_virtual BOOLEAN DEFAULT false,
    is_downloadable BOOLEAN DEFAULT false,
    download_url VARCHAR(255),
    download_expires DATETIME,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id),
    FOREIGN KEY (variation_id) REFERENCES product_variations(id),
    INDEX idx_order_items_order (order_id),
    INDEX idx_order_items_product (product_id)
);

-- 購物車資料表（支援訪客購物車）
CREATE TABLE shopping_carts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    session_id VARCHAR(255), -- for guest users
    customer_id INT, -- for logged in users
    items JSON NOT NULL, -- cart items with quantities and variations
    coupon_code VARCHAR(50),
    discount_amount DECIMAL(15,2) DEFAULT 0,
    subtotal DECIMAL(15,2) DEFAULT 0,
    tax_amount DECIMAL(15,2) DEFAULT 0,
    shipping_amount DECIMAL(15,2) DEFAULT 0,
    total DECIMAL(15,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    is_active BOOLEAN DEFAULT true,
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE CASCADE,
    INDEX idx_carts_session (session_id, is_active),
    INDEX idx_carts_customer (customer_id, is_active)
);

-- 優惠券資料表
CREATE TABLE coupons (
    id INT PRIMARY KEY AUTO_INCREMENT,
    code VARCHAR(50) UNIQUE NOT NULL,
    description VARCHAR(255),
    type VARCHAR(20) NOT NULL, -- 'fixed_cart' | 'percent' | 'fixed_product'
    amount DECIMAL(15,2) NOT NULL,
    minimum_amount DECIMAL(15,2),
    maximum_amount DECIMAL(15,2),
    usage_limit INT, -- null for unlimited
    usage_count INT DEFAULT 0,
    individual_use BOOLEAN DEFAULT false, -- cannot be used with other coupons
    exclude_sale_items BOOLEAN DEFAULT false,
    product_ids JSON, -- specific products, null for all
    category_ids JSON, -- specific categories, null for all
    start_date DATETIME,
    end_date DATETIME,
    is_active BOOLEAN DEFAULT true,
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_coupons_code (code),
    INDEX idx_coupons_active (is_active, start_date, end_date)
);

-- 產品評論資料表
CREATE TABLE product_reviews (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    customer_id INT NOT NULL,
    order_id INT NOT NULL,
    rating INT NOT NULL, -- 1-5
    title VARCHAR(200),
    content TEXT,
    pros TEXT,
    cons TEXT,
    is_verified BOOLEAN DEFAULT false, -- verified purchase
    is_featured BOOLEAN DEFAULT false,
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'approved' | 'spam' | 'deleted'
    helpful_count INT DEFAULT 0,
    not_helpful_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id),
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    INDEX idx_product_reviews (product_id, status, created_at DESC),
    INDEX idx_customer_reviews (customer_id, created_at DESC)
);

-- 願望清單資料表
CREATE TABLE wishlists (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    is_public BOOLEAN DEFAULT false,
    is_default BOOLEAN DEFAULT false,
    items JSON NOT NULL, -- array of product IDs with dates added
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE CASCADE,
    INDEX idx_customer_wishlists (customer_id, is_default)
);

-- 建立電商系統專用索引
CREATE INDEX idx_products_price ON products(regular_price, sale_price) WHERE status = 'publish';
CREATE INDEX idx_products_category_featured ON products(category_id, featured, created_at DESC) WHERE status = 'publish';
CREATE INDEX idx_orders_date_range ON orders(order_date, status) WHERE order_date >= DATE_SUB(NOW(), INTERVAL 30 DAY);
CREATE INDEX idx_order_items_order_status ON order_items(order_id, product_id);
CREATE INDEX idx_product_reviews_rating ON product_reviews(product_id, rating DESC, status) WHERE status = 'approved';
CREATE INDEX idx_customers_orders ON customers(total_orders DESC, total_spent DESC);
```

這個電商平台的資料庫設計支援完整的電子商務功能，從產品管理、訂單處理到客戶關係管理。設計考慮了擴展性需求，支援多種產品類型、促銷活動和客戶忠誠度計劃。

---

## 12. Apache + Rails + PostgreSQL - 社群媒體分析平台

### PostgreSQL 設計

```sql
-- 社群媒體帳戶資料表
CREATE TABLE social_accounts (
    id SERIAL PRIMARY KEY,
    platform VARCHAR(50) NOT NULL, -- 'twitter' | 'facebook' | 'instagram' | 'linkedin' | 'youtube' | 'tiktok'
    account_id VARCHAR(100) NOT NULL, -- platform-specific account ID
    username VARCHAR(100) NOT NULL,
    display_name VARCHAR(200),
    profile_url VARCHAR(500),
    avatar_url VARCHAR(255),
    bio TEXT,
    follower_count INTEGER DEFAULT 0,
    following_count INTEGER DEFAULT 0,
    post_count INTEGER DEFAULT 0,
    is_verified BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMPTZ,
    access_token_encrypted TEXT, -- encrypted API access token
    refresh_token_encrypted TEXT,
    token_expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(platform, account_id)
);

-- 貼文資料表（支援多平台內容）
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    platform_post_id VARCHAR(100) NOT NULL,
    social_account_id INTEGER NOT NULL,
    content_type VARCHAR(50) NOT NULL, -- 'text' | 'image' | 'video' | 'link' | 'poll' | 'reel'
    content TEXT NOT NULL,
    media_urls JSONB, -- array of media URLs
    link_url VARCHAR(500),
    link_title VARCHAR(200),
    link_description TEXT,
    link_image_url VARCHAR(255),
    hashtags TEXT[], -- extracted hashtags
    mentions TEXT[], -- mentioned usernames
    location VARCHAR(200),
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    is_original BOOLEAN DEFAULT true,
    parent_post_id VARCHAR(100), -- for replies/retweets
    engagement_metrics JSONB, -- likes, shares, comments, views
    sentiment_score DECIMAL(3,2), -- -1.0 to 1.0 (negative to positive)
    language VARCHAR(10),
    published_at TIMESTAMPTZ NOT NULL,
    collected_at TIMESTAMPTZ DEFAULT NOW(),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (social_account_id) REFERENCES social_accounts(id) ON DELETE CASCADE,
    INDEX idx_posts_platform (social_account_id, published_at DESC),
    INDEX idx_posts_engagement (platform, published_at DESC),
    INDEX idx_posts_sentiment (sentiment_score, published_at DESC),
    INDEX idx_posts_hashtags (USING gin(hashtags)),
    INDEX idx_posts_mentions (USING gin(mentions))
);

-- 社群媒體分析報告資料表
CREATE TABLE analysis_reports (
    id SERIAL PRIMARY KEY,
    report_type VARCHAR(50) NOT NULL, -- 'daily' | 'weekly' | 'monthly' | 'custom'
    title VARCHAR(200) NOT NULL,
    description TEXT,
    date_range_start DATE NOT NULL,
    date_range_end DATE NOT NULL,
    platforms TEXT[], -- platforms included in analysis
    metrics JSONB NOT NULL, -- aggregated metrics
    insights JSONB, -- AI-generated insights
    recommendations TEXT[],
    charts_data JSONB, -- data for visualizations
    status VARCHAR(20) DEFAULT 'completed', -- 'running' | 'completed' | 'failed'
    generated_by INTEGER, -- user who generated the report
    generated_at TIMESTAMPTZ DEFAULT NOW(),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_reports_type (report_type, generated_at DESC),
    INDEX idx_reports_date_range (date_range_start, date_range_end)
);

-- 關鍵字監測資料表
CREATE TABLE keyword_monitoring (
    id SERIAL PRIMARY KEY,
    keyword VARCHAR(200) NOT NULL,
    platforms TEXT[] NOT NULL,
    is_active BOOLEAN DEFAULT true,
    alert_threshold INTEGER DEFAULT 10, -- alert when mentions exceed threshold
    notification_emails TEXT[],
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_keywords_active (keyword, is_active),
    INDEX idx_keywords_platform (USING gin(platforms))
);

-- 影響者資料表
CREATE TABLE influencers (
    id SERIAL PRIMARY KEY,
    social_account_id INTEGER NOT NULL,
    influencer_category VARCHAR(100), -- 'celebrity' | 'expert' | 'blogger' | 'micro_influencer'
    niche VARCHAR(100),
    collaboration_rate DECIMAL(10,2), -- cost per collaboration
    engagement_rate DECIMAL(5,4), -- average engagement rate
    authenticity_score DECIMAL(3,2), -- 0.00 to 1.00
    audience_demographics JSONB,
    past_collaborations JSONB,
    contact_info JSONB,
    is_available BOOLEAN DEFAULT true,
    rating DECIMAL(3,2) DEFAULT 0,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (social_account_id) REFERENCES social_accounts(id) ON DELETE CASCADE,
    INDEX idx_influencers_category (influencer_category, engagement_rate DESC),
    INDEX idx_influencers_available (is_available, rating DESC)
);

-- 競品監測資料表
CREATE TABLE competitor_monitoring (
    id SERIAL PRIMARY KEY,
    competitor_name VARCHAR(200) NOT NULL,
    social_accounts JSONB NOT NULL, -- array of competitor social accounts
    keywords TEXT[] NOT NULL, -- keywords to monitor for this competitor
    alert_frequency VARCHAR(20) DEFAULT 'daily', -- 'realtime' | 'hourly' | 'daily' | 'weekly'
    notification_settings JSONB,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_competitors_active (is_active, created_at DESC)
);

-- 貼文標籤資料表（情感分析結果）
CREATE TABLE post_sentiment_analysis (
    id SERIAL PRIMARY KEY,
    post_id INTEGER NOT NULL,
    sentiment_label VARCHAR(20) NOT NULL, -- 'positive' | 'negative' | 'neutral'
    confidence_score DECIMAL(3,2) NOT NULL,
    sentiment_keywords TEXT[], -- keywords that influenced the sentiment
    emotion_scores JSONB, -- joy, anger, fear, sadness, etc.
    analyzed_at TIMESTAMPTZ DEFAULT NOW(),
    analyzer_version VARCHAR(50),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    INDEX idx_sentiment_post (post_id, sentiment_label),
    INDEX idx_sentiment_date (analyzed_at DESC, confidence_score DESC)
);

-- 社群媒體活動趨勢資料表（時間序列）
CREATE TABLE social_trends (
    id SERIAL PRIMARY KEY,
    trend_date DATE NOT NULL,
    platform VARCHAR(50) NOT NULL,
    metric_type VARCHAR(50) NOT NULL, -- 'engagement' | 'reach' | 'impressions' | 'followers'
    metric_value DECIMAL(15,2) NOT NULL,
    trend_direction VARCHAR(10), -- 'up' | 'down' | 'stable'
    trend_percentage DECIMAL(5,2),
    related_keywords TEXT[],
    sample_posts JSONB, -- sample posts that contributed to the trend
    created_at TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(trend_date, platform, metric_type),
    INDEX idx_trends_platform (platform, trend_date DESC),
    INDEX idx_trends_metric (metric_type, trend_date DESC)
);

-- 建立社群媒體分析專用索引
CREATE INDEX idx_posts_content_search ON posts USING gin(to_tsvector('english', content));
CREATE INDEX idx_posts_engagement_rate ON posts(((engagement_metrics->>'likes')::INTEGER * 1.0 / NULLIF((engagement_metrics->>'followers')::INTEGER, 0)) DESC) WHERE engagement_metrics IS NOT NULL;
CREATE INDEX idx_social_accounts_platform ON social_accounts(platform, follower_count DESC) WHERE is_active = true;
CREATE INDEX idx_influencers_score ON influencers(engagement_rate DESC, authenticity_score DESC) WHERE is_available = true;
CREATE INDEX idx_keyword_monitoring_alerts ON keyword_monitoring(is_active, alert_threshold) WHERE is_active = true;
```

這個社群媒體分析平台的資料庫設計支援多平台社群媒體資料收集、情感分析、影響者追蹤和趨勢監測。設計考慮了大數據處理需求，包含時間序列資料和全文搜尋功能。

---

## 13. Nginx + Next.js + MongoDB - 現代化部落格與 SEO 平台

### MongoDB 文件結構設計

```javascript
// 部落格文章集合
{
  _id: ObjectId,
  title: String, // required
  slug: String, // URL-friendly version, unique
  content: String, // markdown or rich text
  excerpt: String, // short summary
  featuredImage: String, // URL to featured image
  authorId: ObjectId, // ref: users._id
  status: String, // 'draft' | 'published' | 'scheduled' | 'archived'
  visibility: String, // 'public' | 'private' | 'password'
  password: String, // for password-protected posts
  categories: [ObjectId], // ref: categories._id
  tags: [String],
  seo: {
    metaTitle: String,
    metaDescription: String,
    ogTitle: String,
    ogDescription: String,
    ogImage: String,
    canonicalUrl: String,
    noIndex: Boolean,
    focusKeyword: String,
    seoScore: Number // 0-100
  },
  readingTime: Number, // estimated reading time in minutes
  wordCount: Number,
  publishDate: Date,
  lastModifiedDate: Date,
  isFeatured: Boolean,
  isSticky: Boolean,
  allowComments: Boolean,
  viewCount: Number,
  likeCount: Number,
  shareCount: Number,
  commentCount: Number,
  engagement: {
    avgTimeOnPage: Number,
    bounceRate: Number,
    scrollDepth: Number
  },
  relatedPosts: [ObjectId], // related post IDs
  series: {
    name: String,
    order: Number,
    posts: [ObjectId] // other posts in series
  },
  monetization: {
    isSponsored: Boolean,
    sponsorName: String,
    affiliateLinks: [String],
    donationEnabled: Boolean
  },
  createdAt: Date,
  updatedAt: Date
}

// 文章評論集合
{
  _id: ObjectId,
  postId: ObjectId, // ref: posts._id
  authorId: ObjectId, // ref: users._id (null for guest comments)
  authorName: String,
  authorEmail: String,
  authorWebsite: String,
  authorAvatar: String,
  content: String,
  parentCommentId: ObjectId, // for nested comments
  status: String, // 'approved' | 'pending' | 'spam' | 'deleted'
  likes: Number,
  dislikes: Number,
  isEdited: Boolean,
  editedAt: Date,
  userAgent: String,
  ipAddress: String,
  createdAt: Date,
  updatedAt: Date
}

// 電子報訂閱集合
{
  _id: ObjectId,
  email: String, // required, unique
  firstName: String,
  lastName: String,
  status: String, // 'active' | 'unsubscribed' | 'bounced'
  subscriptionSource: String, // 'website' | 'popup' | 'social' | 'referral'
  interests: [String], // categories of interest
  preferences: {
    frequency: String, // 'daily' | 'weekly' | 'monthly'
    format: String, // 'html' | 'text'
    categories: [ObjectId] // preferred categories
  },
  unsubscribeToken: String,
  subscribedAt: Date,
  unsubscribedAt: Date,
  lastEmailSent: Date,
  emailOpenCount: Number,
  emailClickCount: Number,
  createdAt: Date,
  updatedAt: Date
}

// SEO分析集合
{
  _id: ObjectId,
  postId: ObjectId, // ref: posts._id
  url: String,
  analysisDate: Date,
  seoScore: Number, // 0-100
  issues: [{
    type: String, // 'title' | 'meta_description' | 'content' | 'images' | 'links'
    severity: String, // 'error' | 'warning' | 'info'
    message: String,
    suggestion: String
  }],
  recommendations: [String],
  keywordAnalysis: {
    focusKeyword: String,
    density: Number, // keyword density percentage
    relatedKeywords: [String],
    competitorAnalysis: Object
  },
  performance: {
    pageSpeed: Number,
    mobileFriendly: Boolean,
    coreWebVitals: Object
  },
  backlinks: [{
    sourceUrl: String,
    anchorText: String,
    domainAuthority: Number,
    firstSeen: Date,
    lastSeen: Date
  }],
  socialShares: {
    facebook: Number,
    twitter: Number,
    linkedin: Number,
    pinterest: Number,
    total: Number
  },
  createdAt: Date,
  updatedAt: Date
}

// 網站分析集合（Google Analytics整合）
{
  _id: ObjectId,
  date: Date, // analysis date
  pageViews: Number,
  uniquePageViews: Number,
  avgSessionDuration: Number,
  bounceRate: Number,
  trafficSources: {
    organic: Number,
    direct: Number,
    referral: Number,
    social: Number,
    email: Number
  },
  topPages: [{
    url: String,
    pageViews: Number,
    uniquePageViews: Number,
    avgTimeOnPage: Number
  }],
  demographics: {
    ageGroups: Object,
    genders: Object,
    interests: Object,
    locations: Object
  },
  devices: {
    desktop: Number,
    mobile: Number,
    tablet: Number
  },
  createdAt: Date
}

// 內容系列集合
{
  _id: ObjectId,
  name: String,
  slug: String,
  description: String,
  coverImage: String,
  authorId: ObjectId, // ref: users._id
  posts: [ObjectId], // ref: posts._id
  postOrder: [ObjectId], // ordered array of post IDs
  isCompleted: Boolean,
  estimatedReadTime: Number, // total estimated time for entire series
  subscriberCount: Number,
  status: String, // 'active' | 'completed' | 'paused'
  createdAt: Date,
  updatedAt: Date
}

// 網站設定集合
{
  _id: ObjectId,
  siteName: String,
  siteDescription: String,
  siteUrl: String,
  logoUrl: String,
  faviconUrl: String,
  theme: String, // 'light' | 'dark' | 'auto'
  primaryColor: String,
  fontFamily: String,
  seo: {
    defaultMetaTitle: String,
    defaultMetaDescription: String,
    defaultOgImage: String,
    googleAnalyticsId: String,
    googleSearchConsole: String,
    bingWebmasterTools: String
  },
  social: {
    twitter: String,
    facebook: String,
    instagram: String,
    linkedin: String,
    youtube: String
  },
  email: {
    smtpHost: String,
    smtpPort: Number,
    smtpUser: String,
    smtpPassword: String, // encrypted
    fromEmail: String,
    fromName: String
  },
  integrations: {
    googleAnalytics: Object,
    facebookPixel: Object,
    twitterPixel: Object,
    disqus: Object,
    mailchimp: Object
  },
  features: {
    comments: Boolean,
    newsletter: Boolean,
    search: Boolean,
    categories: Boolean,
    tags: Boolean,
    relatedPosts: Boolean,
    socialSharing: Boolean,
    seoAnalysis: Boolean
  },
  createdAt: Date,
  updatedAt: Date
}
```

### 索引設計

```javascript
// 部落格文章索引
db.posts.createIndex({ slug: 1 }, { unique: true });
db.posts.createIndex({ authorId: 1, createdAt: -1 });
db.posts.createIndex({ status: 1, publishDate: -1 });
db.posts.createIndex({ categories: 1, status: 1 });
db.posts.createIndex({ tags: 1 });
db.posts.createIndex({ "seo.focusKeyword": 1 });
db.posts.createIndex({ title: "text", content: "text", excerpt: "text" });

// 評論索引
db.comments.createIndex({ postId: 1, status: 1, createdAt: -1 });
db.comments.createIndex({ authorId: 1, createdAt: -1 });
db.comments.createIndex({ parentCommentId: 1 });

// 電子報訂閱索引
db.newsletter.createIndex({ email: 1 }, { unique: true });
db.newsletter.createIndex({ status: 1, subscribedAt: -1 });
db.newsletter.createIndex({ interests: 1 });

// SEO分析索引
db.seoAnalysis.createIndex({ postId: 1, analysisDate: -1 });
db.seoAnalysis.createIndex({ seoScore: -1 });

// 網站分析索引
db.analytics.createIndex({ date: -1 });
db.analytics.createIndex({ "topPages.url": 1 });

// 內容系列索引
db.series.createIndex({ slug: 1 }, { unique: true });
db.series.createIndex({ authorId: 1, createdAt: -1 });

// 網站設定索引（單一文件）
db.settings.createIndex({ _id: 1 }, { unique: true });
```

---

## 14. Nginx + Spring Boot + PostgreSQL - 銀行業務管理系統

### PostgreSQL 設計

```sql
-- 銀行機構資料表
CREATE TABLE banks (
    id SERIAL PRIMARY KEY,
    bank_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    name_en VARCHAR(200),
    swift_code VARCHAR(11) UNIQUE,
    routing_number VARCHAR(50),
    address VARCHAR(500),
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(200),
    country VARCHAR(50),
    currency VARCHAR(3) DEFAULT 'USD',
    timezone VARCHAR(50),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 客戶資料表
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    customer_number VARCHAR(20) UNIQUE NOT NULL,
    id_type VARCHAR(20) NOT NULL, -- 'passport' | 'national_id' | 'driving_license'
    id_number VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    date_of_birth DATE NOT NULL,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    phone VARCHAR(20),
    mobile VARCHAR(20),
    email VARCHAR(100) UNIQUE,
    address JSONB,
    employment_status VARCHAR(50),
    employer VARCHAR(200),
    monthly_income DECIMAL(15,2),
    risk_profile VARCHAR(20), -- 'conservative' | 'moderate' | 'aggressive'
    kyc_status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'approved' | 'rejected' | 'expired'
    kyc_verified_at TIMESTAMPTZ,
    kyc_documents JSONB,
    credit_score INTEGER,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_customers_number (customer_number),
    INDEX idx_customers_kyc (kyc_status, kyc_verified_at),
    INDEX idx_customers_risk (risk_profile, credit_score)
);

-- 帳戶資料表
CREATE TABLE accounts (
    id SERIAL PRIMARY KEY,
    account_number VARCHAR(20) UNIQUE NOT NULL,
    customer_id INTEGER NOT NULL,
    bank_id INTEGER NOT NULL,
    account_type VARCHAR(50) NOT NULL, -- 'checking' | 'savings' | 'cd' | 'loan' | 'credit_card' | 'investment'
    currency VARCHAR(3) DEFAULT 'USD',
    balance DECIMAL(15,2) DEFAULT 0,
    available_balance DECIMAL(15,2) DEFAULT 0,
    credit_limit DECIMAL(15,2), -- for credit accounts
    interest_rate DECIMAL(5,4),
    minimum_balance DECIMAL(15,2),
    monthly_fee DECIMAL(10,2),
    status VARCHAR(20) DEFAULT 'active', -- 'active' | 'inactive' | 'frozen' | 'closed'
    open_date DATE NOT NULL,
    close_date DATE,
    last_transaction_date DATE,
    branch_id INTEGER,
    relationship_manager_id INTEGER,
    created_by INTEGER,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    FOREIGN KEY (bank_id) REFERENCES banks(id),
    INDEX idx_accounts_customer (customer_id, status),
    INDEX idx_accounts_number (account_number),
    INDEX idx_accounts_type (account_type, status)
);

-- 交易資料表
CREATE TABLE transactions (
    id SERIAL PRIMARY KEY,
    transaction_id VARCHAR(50) UNIQUE NOT NULL,
    account_id INTEGER NOT NULL,
    transaction_type VARCHAR(50) NOT NULL, -- 'debit' | 'credit' | 'transfer' | 'fee' | 'interest' | 'adjustment'
    amount DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    balance_before DECIMAL(15,2),
    balance_after DECIMAL(15,2),
    description VARCHAR(255),
    reference VARCHAR(100), -- check number, transfer reference, etc.
    category VARCHAR(50), -- 'payment' | 'deposit' | 'withdrawal' | 'fee' | 'interest' | 'transfer'
    counterparty_account VARCHAR(20),
    counterparty_name VARCHAR(200),
    counterparty_bank VARCHAR(200),
    transaction_date TIMESTAMPTZ NOT NULL,
    value_date DATE,
    posting_date DATE,
    channel VARCHAR(50), -- 'atm' | 'branch' | 'online' | 'mobile' | 'wire' | 'ach'
    location VARCHAR(200),
    latitude DECIMAL(10,8),
    longitude DECIMAL(11,8),
    is_reversed BOOLEAN DEFAULT false,
    reversal_transaction_id VARCHAR(50),
    fees DECIMAL(10,2) DEFAULT 0,
    exchange_rate DECIMAL(10,6),
    notes TEXT,
    created_by VARCHAR(50), -- system or user who created
    approved_by INTEGER,
    approved_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (account_id) REFERENCES accounts(id),
    INDEX idx_transactions_account (account_id, transaction_date DESC),
    INDEX idx_transactions_date (transaction_date DESC),
    INDEX idx_transactions_type (transaction_type, transaction_date DESC),
    INDEX idx_transactions_amount (amount, transaction_date DESC)
);

-- 貸款資料表
CREATE TABLE loans (
    id SERIAL PRIMARY KEY,
    loan_number VARCHAR(20) UNIQUE NOT NULL,
    customer_id INTEGER NOT NULL,
    account_id INTEGER NOT NULL,
    loan_type VARCHAR(50) NOT NULL, -- 'personal' | 'mortgage' | 'auto' | 'business' | 'student'
    principal_amount DECIMAL(15,2) NOT NULL,
    interest_rate DECIMAL(5,4) NOT NULL,
    term_months INTEGER NOT NULL,
    monthly_payment DECIMAL(15,2),
    start_date DATE NOT NULL,
    maturity_date DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'active', -- 'active' | 'paid_off' | 'defaulted' | 'charged_off'
    collateral JSONB,
    guarantors JSONB,
    purpose VARCHAR(200),
    current_balance DECIMAL(15,2),
    next_payment_date DATE,
    next_payment_amount DECIMAL(15,2),
    days_past_due INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    FOREIGN KEY (account_id) REFERENCES accounts(id),
    INDEX idx_loans_customer (customer_id, status),
    INDEX idx_loans_status (status, next_payment_date),
    INDEX idx_loans_past_due (days_past_due) WHERE days_past_due > 0
);

-- 貸款還款資料表
CREATE TABLE loan_payments (
    id SERIAL PRIMARY KEY,
    loan_id INTEGER NOT NULL,
    payment_date DATE NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    principal DECIMAL(15,2) NOT NULL,
    interest DECIMAL(15,2) NOT NULL,
    fees DECIMAL(10,2) DEFAULT 0,
    late_fees DECIMAL(10,2) DEFAULT 0,
    payment_method VARCHAR(50),
    transaction_id VARCHAR(50),
    is_late BOOLEAN DEFAULT false,
    days_late INTEGER DEFAULT 0,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (loan_id) REFERENCES loans(id) ON DELETE CASCADE,
    INDEX idx_loan_payments (loan_id, payment_date DESC),
    INDEX idx_payments_date (payment_date DESC)
);

-- 投資產品資料表
CREATE TABLE investment_products (
    id SERIAL PRIMARY KEY,
    product_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    type VARCHAR(50) NOT NULL, -- 'mutual_fund' | 'etf' | 'stock' | 'bond' | 'cd' | 'annuity'
    category VARCHAR(50), -- 'equity' | 'fixed_income' | 'balanced' | 'alternative'
    risk_level VARCHAR(20), -- 'low' | 'medium' | 'high'
    minimum_investment DECIMAL(15,2),
    management_fee DECIMAL(5,4),
    performance_fee DECIMAL(5,4),
    expense_ratio DECIMAL(5,4),
    currency VARCHAR(3) DEFAULT 'USD',
    is_active BOOLEAN DEFAULT true,
    inception_date DATE,
    nav DECIMAL(15,4), -- net asset value
    nav_date DATE,
    one_year_return DECIMAL(5,4),
    three_year_return DECIMAL(5,4),
    five_year_return DECIMAL(5,4),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_products_type (type, risk_level),
    INDEX idx_products_active (is_active, nav_date DESC)
);

-- 投資組合資料表
CREATE TABLE investment_portfolios (
    id SERIAL PRIMARY KEY,
    portfolio_number VARCHAR(20) UNIQUE NOT NULL,
    customer_id INTEGER NOT NULL,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(50), -- 'retirement' | 'education' | 'general' | 'aggressive' | 'conservative'
    total_value DECIMAL(15,2) DEFAULT 0,
    cash_balance DECIMAL(15,2) DEFAULT 0,
    day_change DECIMAL(15,2) DEFAULT 0,
    day_change_percent DECIMAL(5,4) DEFAULT 0,
    total_return DECIMAL(15,2) DEFAULT 0,
    total_return_percent DECIMAL(5,4) DEFAULT 0,
    risk_score DECIMAL(3,2),
    benchmark VARCHAR(50), -- 'S&P500' | 'NASDAQ' | 'DOW' | 'BOND_INDEX'
    rebalance_frequency VARCHAR(20), -- 'monthly' | 'quarterly' | 'annually' | 'never'
    next_rebalance_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (customer_id) REFERENCES customers(id),
    INDEX idx_portfolios_customer (customer_id, is_active),
    INDEX idx_portfolios_performance (total_return_percent DESC, is_active)
);

-- 投資持有資料表
CREATE TABLE investment_holdings (
    id SERIAL PRIMARY KEY,
    portfolio_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    shares DECIMAL(15,8) NOT NULL,
    average_cost_basis DECIMAL(15,4),
    current_price DECIMAL(15,4),
    market_value DECIMAL(15,2),
    unrealized_gain_loss DECIMAL(15,2),
    weight_percent DECIMAL(5,4), -- percentage of portfolio
    first_purchase_date DATE,
    last_update TIMESTAMPTZ,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (portfolio_id) REFERENCES investment_portfolios(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES investment_products(id),
    INDEX idx_holdings_portfolio (portfolio_id, is_active),
    INDEX idx_holdings_product (product_id, is_active)
);

-- 投資交易資料表
CREATE TABLE investment_transactions (
    id SERIAL PRIMARY KEY,
    portfolio_id INTEGER NOT NULL,
    product_id INTEGER NOT NULL,
    transaction_type VARCHAR(20) NOT NULL, -- 'buy' | 'sell' | 'dividend' | 'split' | 'fee'
    shares DECIMAL(15,8) NOT NULL,
    price DECIMAL(15,4) NOT NULL,
    amount DECIMAL(15,2) NOT NULL,
    fees DECIMAL(10,2) DEFAULT 0,
    transaction_date DATE NOT NULL,
    settlement_date DATE,
    description VARCHAR(255),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (portfolio_id) REFERENCES investment_portfolios(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES investment_products(id),
    INDEX idx_investment_transactions (portfolio_id, transaction_date DESC),
    INDEX idx_transactions_product (product_id, transaction_date DESC)
);

-- 風險評估資料表
CREATE TABLE risk_assessments (
    id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    assessment_date DATE NOT NULL,
    risk_tolerance_score INTEGER NOT NULL, -- 1-10
    risk_capacity_score INTEGER NOT NULL, -- 1-10
    overall_risk_score INTEGER NOT NULL, -- 1-10
    recommended_allocation JSONB,
    questionnaire_responses JSONB,
    assessed_by INTEGER,
    valid_until DATE,
    status VARCHAR(20) DEFAULT 'active', -- 'active' | 'expired' | 'superseded'
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE CASCADE,
    INDEX idx_risk_customer (customer_id, assessment_date DESC),
    INDEX idx_risk_valid (valid_until) WHERE status = 'active'
);

-- 合規檢查資料表
CREATE TABLE compliance_checks (
    id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    check_type VARCHAR(50) NOT NULL, -- 'kyc' | 'aml' | 'fatca' | 'crs' | 'sanctions'
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'passed' | 'failed' | 'requires_review'
    risk_score INTEGER, -- 1-100
    findings TEXT,
    documents_required TEXT[],
    documents_received JSONB,
    checked_by INTEGER,
    checked_at TIMESTAMPTZ,
    next_review_date DATE,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE CASCADE,
    INDEX idx_compliance_customer (customer_id, check_type),
    INDEX idx_compliance_status (status, next_review_date)
);

-- 建立銀行業務系統專用索引
CREATE INDEX idx_accounts_balance ON accounts(balance, available_balance) WHERE status = 'active';
CREATE INDEX idx_transactions_recent ON transactions(account_id, transaction_date DESC) WHERE transaction_date >= CURRENT_DATE - INTERVAL '30 days';
CREATE INDEX idx_loans_payment_due ON loans(status, next_payment_date) WHERE status = 'active' AND next_payment_date <= CURRENT_DATE + INTERVAL '7 days';
CREATE INDEX idx_investment_portfolios_active ON investment_portfolios(is_active, total_return_percent DESC);
CREATE INDEX idx_customers_compliance ON customers(kyc_status, is_active);
CREATE INDEX idx_risk_assessments_current ON risk_assessments(customer_id, valid_until DESC) WHERE status = 'active';
```

這個銀行業務管理系統的資料庫設計支援完整的銀行業務操作，從客戶管理、帳戶管理到投資組合和風險評估。設計考慮了金融服務的監管要求，包含 KYC、AML 和風險管理功能。

---

## 15. IIS + ASP.NET Core + MySQL - 政府服務入口網站

### MySQL 資料表設計

```sql
-- 政府機構資料表
CREATE TABLE government_agencies (
    id INT PRIMARY KEY AUTO_INCREMENT,
    agency_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    name_en VARCHAR(200),
    category VARCHAR(100) NOT NULL, -- 'ministry' | 'department' | 'bureau' | 'office' | 'commission'
    parent_agency_id INT,
    address VARCHAR(500),
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(200),
    fax VARCHAR(20),
    operating_hours VARCHAR(200),
    service_area VARCHAR(100), -- 'national' | 'provincial' | 'municipal'
    is_active BOOLEAN DEFAULT true,
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_agency_id) REFERENCES government_agencies(id),
    INDEX idx_agencies_category (category, is_active),
    INDEX idx_agencies_parent (parent_agency_id)
);

-- 服務項目資料表
CREATE TABLE services (
    id INT PRIMARY KEY AUTO_INCREMENT,
    service_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    name_en VARCHAR(200),
    description LONGTEXT,
    category_id INT,
    agency_id INT NOT NULL,
    service_type VARCHAR(50) NOT NULL, -- 'application' | 'renewal' | 'certificate' | 'license' | 'permit' | 'information'
    processing_time VARCHAR(100), -- '1-2 business days' | '3-5 business days' | 'immediate'
    requirements LONGTEXT, -- JSON string of required documents
    fees DECIMAL(10,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    is_online BOOLEAN DEFAULT false,
    is_appointment_required BOOLEAN DEFAULT false,
    max_processing_days INT,
    status VARCHAR(20) DEFAULT 'active', -- 'active' | 'inactive' | 'suspended' | 'archived'
    is_featured BOOLEAN DEFAULT false,
    view_count INT DEFAULT 0,
    application_count INT DEFAULT 0,
    completion_rate DECIMAL(5,2) DEFAULT 0,
    average_rating DECIMAL(3,2) DEFAULT 0,
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (agency_id) REFERENCES government_agencies(id),
    FOREIGN KEY (category_id) REFERENCES service_categories(id),
    INDEX idx_services_agency (agency_id, status),
    INDEX idx_services_type (service_type, is_online),
    INDEX idx_services_featured (is_featured, view_count DESC) WHERE status = 'active',
    FULLTEXT idx_services_search (name, description)
);

-- 服務申請資料表
CREATE TABLE service_applications (
    id INT PRIMARY KEY AUTO_INCREMENT,
    application_number VARCHAR(20) UNIQUE NOT NULL,
    service_id INT NOT NULL,
    applicant_id INT NOT NULL,
    status VARCHAR(20) DEFAULT 'submitted', -- 'submitted' | 'under_review' | 'approved' | 'rejected' | 'completed' | 'cancelled'
    priority VARCHAR(20) DEFAULT 'normal', -- 'low' | 'normal' | 'high' | 'urgent'
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    assigned_to INT, -- staff member assigned to process
    assigned_at TIMESTAMP,
    started_processing_at TIMESTAMP,
    completed_at TIMESTAMP,
    rejected_at TIMESTAMP,
    rejection_reason TEXT,
    application_data JSON NOT NULL, -- form data submitted by applicant
    attached_documents JSON, -- uploaded document references
    processing_notes TEXT,
    internal_notes TEXT, -- for staff only
    payment_status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'paid' | 'waived' | 'refunded'
    payment_amount DECIMAL(10,2),
    payment_reference VARCHAR(100),
    appointment_date DATETIME,
    appointment_location VARCHAR(200),
    feedback_rating INT, -- 1-5 stars
    feedback_text TEXT,
    feedback_date TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (service_id) REFERENCES services(id),
    FOREIGN KEY (applicant_id) REFERENCES citizens(id),
    FOREIGN KEY (assigned_to) REFERENCES staff(id),
    INDEX idx_applications_service (service_id, status, submitted_at DESC),
    INDEX idx_applications_applicant (applicant_id, submitted_at DESC),
    INDEX idx_applications_assigned (assigned_to, status) WHERE assigned_to IS NOT NULL,
    INDEX idx_applications_appointment (appointment_date) WHERE appointment_date IS NOT NULL
);

-- 公民資料表（申請人）
CREATE TABLE citizens (
    id INT PRIMARY KEY AUTO_INCREMENT,
    citizen_id VARCHAR(20) UNIQUE NOT NULL,
    id_type VARCHAR(20) NOT NULL, -- 'national_id' | 'passport' | 'driving_license'
    id_number VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    date_of_birth DATE NOT NULL,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    phone VARCHAR(20),
    mobile VARCHAR(20),
    email VARCHAR(100) UNIQUE,
    address JSONB,
    emergency_contact JSONB,
    occupation VARCHAR(100),
    employer VARCHAR(200),
    education_level VARCHAR(50),
    marital_status VARCHAR(20),
    is_verified BOOLEAN DEFAULT false,
    verification_method VARCHAR(50), -- 'online' | 'in_person' | 'document'
    verification_date DATE,
    total_applications INT DEFAULT 0,
    last_application_at TIMESTAMP,
    account_status VARCHAR(20) DEFAULT 'active', -- 'active' | 'suspended' | 'deactivated'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_citizens_id (id_type, id_number),
    INDEX idx_citizens_name (first_name, last_name),
    INDEX idx_citizens_email (email),
    INDEX idx_citizens_status (account_status)
);

-- 政府職員資料表
CREATE TABLE staff (
    id INT PRIMARY KEY AUTO_INCREMENT,
    staff_id VARCHAR(20) UNIQUE NOT NULL,
    employee_number VARCHAR(20) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    position VARCHAR(100) NOT NULL,
    department_id INT,
    agency_id INT NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    mobile VARCHAR(20),
    manager_id INT,
    role VARCHAR(50) NOT NULL, -- 'admin' | 'supervisor' | 'processor' | 'viewer'
    permissions JSON, -- detailed permissions
    is_active BOOLEAN DEFAULT true,
    hire_date DATE,
    termination_date DATE,
    specialization VARCHAR(100), -- area of expertise
    workload_capacity INT DEFAULT 100, -- percentage of capacity
    current_workload INT DEFAULT 0, -- current number of active applications
    performance_rating DECIMAL(3,2),
    last_login_at TIMESTAMP,
    password_changed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (agency_id) REFERENCES government_agencies(id),
    FOREIGN KEY (department_id) REFERENCES departments(id),
    FOREIGN KEY (manager_id) REFERENCES staff(id),
    INDEX idx_staff_agency (agency_id, is_active),
    INDEX idx_staff_role (role, is_active),
    INDEX idx_staff_workload (current_workload, workload_capacity) WHERE is_active = true
);

-- 申請文件資料表
CREATE TABLE application_documents (
    id INT PRIMARY KEY AUTO_INCREMENT,
    application_id INT NOT NULL,
    document_type VARCHAR(100) NOT NULL,
    document_name VARCHAR(200) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_size INT NOT NULL, -- in bytes
    mime_type VARCHAR(100),
    is_required BOOLEAN DEFAULT false,
    is_verified BOOLEAN DEFAULT false,
    verified_by INT,
    verified_at TIMESTAMP,
    verification_notes TEXT,
    upload_ip VARCHAR(45),
    checksum VARCHAR(64), -- for integrity verification
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES service_applications(id) ON DELETE CASCADE,
    FOREIGN KEY (verified_by) REFERENCES staff(id),
    INDEX idx_documents_application (application_id, is_verified),
    INDEX idx_documents_type (document_type, is_verified)
);

-- 服務評價資料表
CREATE TABLE service_feedback (
    id INT PRIMARY KEY AUTO_INCREMENT,
    application_id INT NOT NULL,
    service_id INT NOT NULL,
    citizen_id INT NOT NULL,
    rating INT NOT NULL, -- 1-5 stars
    feedback_text TEXT,
    categories JSON, -- aspects rated: 'ease_of_use' | 'processing_time' | 'staff_helpfulness' | 'overall_satisfaction'
    would_recommend BOOLEAN,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_public BOOLEAN DEFAULT false,
    moderator_notes TEXT,
    status VARCHAR(20) DEFAULT 'published', -- 'published' | 'hidden' | 'flagged'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES service_applications(id),
    FOREIGN KEY (service_id) REFERENCES services(id),
    FOREIGN KEY (citizen_id) REFERENCES citizens(id),
    INDEX idx_feedback_service (service_id, rating DESC, submitted_at DESC),
    INDEX idx_feedback_citizen (citizen_id, submitted_at DESC),
    INDEX idx_feedback_rating (rating, submitted_at DESC) WHERE status = 'published'
);

-- 系統公告資料表
CREATE TABLE announcements (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    content LONGTEXT NOT NULL,
    announcement_type VARCHAR(50) DEFAULT 'general', -- 'general' | 'maintenance' | 'policy_change' | 'service_update'
    priority VARCHAR(20) DEFAULT 'normal', -- 'low' | 'normal' | 'high' | 'urgent'
    target_audience VARCHAR(50), -- 'all' | 'citizens' | 'staff' | 'specific_agency'
    target_agencies JSON, -- specific agency IDs if applicable
    is_published BOOLEAN DEFAULT false,
    publish_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    created_by INT NOT NULL,
    view_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (created_by) REFERENCES staff(id),
    INDEX idx_announcements_publish (is_published, publish_at DESC),
    INDEX idx_announcements_type (announcement_type, priority, publish_at DESC)
);

-- 系統日誌資料表（審核追蹤）
CREATE TABLE system_logs (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT, -- staff or citizen who performed the action
    user_type VARCHAR(20), -- 'staff' | 'citizen' | 'system'
    action VARCHAR(100) NOT NULL, -- 'login' | 'logout' | 'view' | 'create' | 'update' | 'delete' | 'approve' | 'reject'
    resource_type VARCHAR(50), -- 'application' | 'service' | 'document' | 'user' | 'announcement'
    resource_id VARCHAR(50), -- ID of the affected resource
    description TEXT,
    ip_address VARCHAR(45),
    user_agent TEXT,
    location VARCHAR(100), -- geographical location if available
    severity VARCHAR(20) DEFAULT 'info', -- 'debug' | 'info' | 'warning' | 'error' | 'critical'
    additional_data JSON, -- extra context data
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_logs_user (user_id, user_type, created_at DESC),
    INDEX idx_logs_action (action, created_at DESC),
    INDEX idx_logs_resource (resource_type, resource_id, created_at DESC),
    INDEX idx_logs_severity (severity, created_at DESC),
    INDEX idx_logs_date (created_at DESC) WHERE created_at >= DATE_SUB(NOW(), INTERVAL 90 DAY)
);

-- 建立政府服務系統專用索引
CREATE INDEX idx_services_online ON services(is_online, status) WHERE is_online = true;
CREATE INDEX idx_applications_processing ON service_applications(status, submitted_at) WHERE status IN ('submitted', 'under_review');
CREATE INDEX idx_staff_capacity ON staff(is_active, current_workload, workload_capacity) WHERE is_active = true;
CREATE INDEX idx_citizens_verification ON citizens(is_verified, verification_date DESC);
CREATE INDEX idx_documents_verification ON application_documents(is_verified, verified_at DESC);
CREATE INDEX idx_feedback_published ON service_feedback(status, rating DESC, submitted_at DESC) WHERE status = 'published';
CREATE INDEX idx_announcements_active ON announcements(is_published, expires_at) WHERE is_published = true AND (expires_at IS NULL OR expires_at > NOW());
```

這個政府服務入口網站的資料庫設計支援完整的電子政務功能，從服務申請、在線處理到公民反饋管理。設計考慮了政府服務的特殊需求，包含審核追蹤、文件驗證和服務品質監測。

---

## 16. Nginx + Flask + PostgreSQL - 科學數據可視化平台

### PostgreSQL 設計

```sql
-- 研究專案資料表
CREATE TABLE research_projects (
    id SERIAL PRIMARY KEY,
    project_code VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    description TEXT,
    principal_investigator_id INTEGER NOT NULL,
    organization_id INTEGER,
    funding_source VARCHAR(200),
    grant_number VARCHAR(100),
    budget_allocated DECIMAL(15,2),
    budget_spent DECIMAL(15,2),
    start_date DATE NOT NULL,
    end_date DATE,
    status VARCHAR(20) DEFAULT 'active', -- 'planning' | 'active' | 'on_hold' | 'completed' | 'cancelled'
    research_field VARCHAR(100),
    keywords TEXT[],
    is_public BOOLEAN DEFAULT false,
    is_collaborative BOOLEAN DEFAULT false,
    collaborators JSONB,
    ethical_approval_required BOOLEAN DEFAULT false,
    ethical_approval_number VARCHAR(100),
    ethical_approval_date DATE,
    data_sharing_policy VARCHAR(50), -- 'open' | 'restricted' | 'closed'
    publication_status VARCHAR(50), -- 'unpublished' | 'submitted' | 'published' | 'rejected'
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (principal_investigator_id) REFERENCES researchers(id),
    FOREIGN KEY (organization_id) REFERENCES research_organizations(id),
    INDEX idx_projects_investigator (principal_investigator_id, status),
    INDEX idx_projects_status (status, start_date DESC),
    INDEX idx_projects_field (research_field, is_public),
    INDEX idx_projects_keywords (USING gin(keywords))
);

-- 實驗資料表
CREATE TABLE experiments (
    id SERIAL PRIMARY KEY,
    experiment_code VARCHAR(20) UNIQUE NOT NULL,
    project_id INTEGER NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    hypothesis TEXT,
    methodology TEXT,
    lead_researcher_id INTEGER NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE,
    status VARCHAR(20) DEFAULT 'planned', -- 'planned' | 'in_progress' | 'completed' | 'cancelled' | 'failed'
    experiment_type VARCHAR(100), -- 'clinical_trial' | 'lab_experiment' | 'field_study' | 'simulation' | 'survey'
    sample_size INTEGER,
    control_groups JSONB,
    variables JSONB, -- independent, dependent, controlled variables
    equipment_used TEXT[],
    software_used TEXT[],
    protocols TEXT[],
    safety_measures TEXT[],
    data_collection_methods TEXT[],
    quality_control JSONB,
    results_summary TEXT,
    conclusions TEXT,
    limitations TEXT,
    future_work TEXT,
    is_blinded BOOLEAN DEFAULT false,
    blinding_method VARCHAR(100),
    randomization_method VARCHAR(100),
    statistical_significance DECIMAL(5,4),
    p_value DECIMAL(10,6),
    confidence_interval VARCHAR(50),
    effect_size DECIMAL(8,4),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (project_id) REFERENCES research_projects(id) ON DELETE CASCADE,
    FOREIGN KEY (lead_researcher_id) REFERENCES researchers(id),
    INDEX idx_experiments_project (project_id, status),
    INDEX idx_experiments_researcher (lead_researcher_id, status),
    INDEX idx_experiments_type (experiment_type, status)
);

-- 數據集資料表
CREATE TABLE datasets (
    id SERIAL PRIMARY KEY,
    dataset_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    experiment_id INTEGER,
    project_id INTEGER NOT NULL,
    data_type VARCHAR(100) NOT NULL, -- 'numerical' | 'categorical' | 'text' | 'image' | 'time_series' | 'genomic' | 'spectroscopic'
    file_format VARCHAR(50), -- 'csv' | 'json' | 'xlsx' | 'matlab' | 'hdf5' | 'dicom' | 'nii'
    storage_path VARCHAR(500) NOT NULL,
    file_size_mb DECIMAL(12,2),
    record_count INTEGER,
    column_count INTEGER,
    data_schema JSONB, -- column definitions and types
    missing_data_info JSONB,
    preprocessing_steps JSONB,
    quality_metrics JSONB,
    is_processed BOOLEAN DEFAULT false,
    processing_pipeline JSONB,
    version VARCHAR(20) DEFAULT '1.0',
    parent_dataset_id INTEGER, -- for derived datasets
    access_level VARCHAR(20) DEFAULT 'private', -- 'private' | 'restricted' | 'public'
    license VARCHAR(100),
    citation_info TEXT,
    doi VARCHAR(100), -- Digital Object Identifier
    checksum VARCHAR(64),
    compression_method VARCHAR(50),
    encryption_method VARCHAR(50),
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (experiment_id) REFERENCES experiments(id),
    FOREIGN KEY (project_id) REFERENCES research_projects(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_dataset_id) REFERENCES datasets(id),
    FOREIGN KEY (created_by) REFERENCES researchers(id),
    INDEX idx_datasets_project (project_id, data_type),
    INDEX idx_datasets_type (data_type, access_level),
    INDEX idx_datasets_creator (created_by, created_at DESC)
);

-- 數據點資料表（用於結構化數據存儲）
CREATE TABLE data_points (
    id SERIAL PRIMARY KEY,
    dataset_id INTEGER NOT NULL,
    observation_id VARCHAR(100) NOT NULL, -- unique identifier within dataset
    timestamp TIMESTAMPTZ,
    location GEOMETRY, -- for geospatial data
    metadata JSONB, -- flexible metadata storage
    values JSONB NOT NULL, -- actual data values
    quality_flags JSONB, -- data quality indicators
    outlier_score DECIMAL(5,4), -- 0-1, higher means more likely outlier
    is_validated BOOLEAN DEFAULT false,
    validated_by INTEGER,
    validated_at TIMESTAMPTZ,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (dataset_id) REFERENCES datasets(id) ON DELETE CASCADE,
    FOREIGN KEY (validated_by) REFERENCES researchers(id),
    INDEX idx_data_points_dataset (dataset_id, timestamp),
    INDEX idx_data_points_location (location) WHERE location IS NOT NULL,
    INDEX idx_data_points_validation (is_validated, validated_at DESC)
);

-- 視覺化圖表資料表
CREATE TABLE visualizations (
    id SERIAL PRIMARY KEY,
    visualization_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    dataset_id INTEGER NOT NULL,
    project_id INTEGER NOT NULL,
    chart_type VARCHAR(50) NOT NULL, -- 'scatter' | 'line' | 'bar' | 'histogram' | 'heatmap' | 'boxplot' | 'violin' | 'network' | '3d_surface'
    configuration JSONB NOT NULL, -- chart configuration and styling
    data_filters JSONB, -- applied filters and transformations
    dimensions JSONB, -- chart dimensions and layout
    interactivity_settings JSONB,
    is_template BOOLEAN DEFAULT false,
    template_category VARCHAR(100),
    is_public BOOLEAN DEFAULT false,
    view_count INTEGER DEFAULT 0,
    download_count INTEGER DEFAULT 0,
    last_accessed_at TIMESTAMPTZ,
    thumbnail_url VARCHAR(255),
    full_size_url VARCHAR(255),
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (dataset_id) REFERENCES datasets(id),
    FOREIGN KEY (project_id) REFERENCES research_projects(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES researchers(id),
    INDEX idx_visualizations_dataset (dataset_id, chart_type),
    INDEX idx_visualizations_creator (created_by, created_at DESC),
    INDEX idx_visualizations_public (is_public, view_count DESC) WHERE is_public = true
);

-- 統計分析結果資料表
CREATE TABLE statistical_analyses (
    id SERIAL PRIMARY KEY,
    analysis_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    dataset_id INTEGER NOT NULL,
    analysis_type VARCHAR(100) NOT NULL, -- 'descriptive' | 'correlation' | 'regression' | 'clustering' | 'pca' | 'factor_analysis'
    variables JSONB NOT NULL, -- variables included in analysis
    parameters JSONB, -- analysis parameters and settings
    results JSONB NOT NULL, -- statistical results and metrics
    interpretation TEXT,
    conclusions TEXT,
    limitations TEXT,
    software_used VARCHAR(100),
    software_version VARCHAR(20),
    execution_time_seconds INTEGER,
    is_significant BOOLEAN,
    confidence_level DECIMAL(4,3), -- e.g., 0.95 for 95% confidence
    p_value DECIMAL(10,6),
    effect_size DECIMAL(8,4),
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (dataset_id) REFERENCES datasets(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES researchers(id),
    INDEX idx_analyses_dataset (dataset_id, analysis_type),
    INDEX idx_analyses_creator (created_by, created_at DESC),
    INDEX idx_analyses_significant (is_significant, p_value) WHERE is_significant = true
);

-- 機器學習模型資料表
CREATE TABLE ml_models (
    id SERIAL PRIMARY KEY,
    model_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    dataset_id INTEGER NOT NULL,
    algorithm VARCHAR(100) NOT NULL, -- 'linear_regression' | 'random_forest' | 'svm' | 'neural_network' | 'kmeans' | 'pca'
    model_type VARCHAR(50), -- 'supervised' | 'unsupervised' | 'reinforcement'
    target_variable VARCHAR(100),
    feature_variables TEXT[],
    hyperparameters JSONB,
    performance_metrics JSONB, -- accuracy, precision, recall, f1_score, etc.
    training_data_split JSONB,
    cross_validation_results JSONB,
    model_file_path VARCHAR(500),
    model_size_mb DECIMAL(10,2),
    training_time_seconds INTEGER,
    is_deployed BOOLEAN DEFAULT false,
    deployment_endpoint VARCHAR(200),
    version VARCHAR(20) DEFAULT '1.0',
    parent_model_id INTEGER, -- for model iterations
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (dataset_id) REFERENCES datasets(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_model_id) REFERENCES ml_models(id),
    FOREIGN KEY (created_by) REFERENCES researchers(id),
    INDEX idx_models_dataset (dataset_id, algorithm),
    INDEX idx_models_performance (algorithm, (performance_metrics->>'accuracy')::DECIMAL DESC),
    INDEX idx_models_deployed (is_deployed, created_at DESC)
);

-- 研究出版物資料表
CREATE TABLE publications (
    id SERIAL PRIMARY KEY,
    publication_code VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(500) NOT NULL,
    authors TEXT[] NOT NULL,
    abstract TEXT,
    keywords TEXT[],
    journal_name VARCHAR(200),
    publisher VARCHAR(200),
    publication_date DATE,
    doi VARCHAR(100),
    pmid VARCHAR(20), -- PubMed ID
    issn VARCHAR(20),
    isbn VARCHAR(20),
    publication_type VARCHAR(50), -- 'journal_article' | 'conference_paper' | 'book' | 'thesis' | 'report'
    research_field VARCHAR(100),
    citation_count INTEGER DEFAULT 0,
    download_count INTEGER DEFAULT 0,
    is_peer_reviewed BOOLEAN DEFAULT false,
    is_open_access BOOLEAN DEFAULT false,
    access_url VARCHAR(500),
    pdf_url VARCHAR(500),
    related_datasets JSONB, -- related dataset IDs
    related_projects JSONB, -- related project IDs
    funding_acknowledgment TEXT,
    conflict_of_interest TEXT,
    status VARCHAR(20) DEFAULT 'published', -- 'draft' | 'submitted' | 'under_review' | 'published' | 'rejected'
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (created_by) REFERENCES researchers(id),
    INDEX idx_publications_creator (created_by, publication_date DESC),
    INDEX idx_publications_journal (journal_name, publication_date DESC),
    INDEX idx_publications_keywords (USING gin(keywords)),
    INDEX idx_publications_citations (citation_count DESC, publication_date DESC)
);

-- 協作共享資料表
CREATE TABLE data_sharing (
    id SERIAL PRIMARY KEY,
    dataset_id INTEGER NOT NULL,
    requester_id INTEGER NOT NULL,
    owner_id INTEGER NOT NULL,
    request_type VARCHAR(50) DEFAULT 'access', -- 'access' | 'download' | 'collaboration'
    access_level VARCHAR(20) DEFAULT 'read', -- 'read' | 'write' | 'admin'
    purpose TEXT NOT NULL,
    institution VARCHAR(200),
    project_title VARCHAR(200),
    expected_usage TEXT,
    data_usage_agreement TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'approved' | 'rejected' | 'expired'
    reviewed_by INTEGER,
    reviewed_at TIMESTAMPTZ,
    approved_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    access_count INTEGER DEFAULT 0,
    last_accessed_at TIMESTAMPTZ,
    usage_report TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (dataset_id) REFERENCES datasets(id) ON DELETE CASCADE,
    FOREIGN KEY (requester_id) REFERENCES researchers(id),
    FOREIGN KEY (owner_id) REFERENCES researchers(id),
    FOREIGN KEY (reviewed_by) REFERENCES researchers(id),
    INDEX idx_sharing_dataset (dataset_id, status),
    INDEX idx_sharing_requester (requester_id, status, created_at DESC),
    INDEX idx_sharing_owner (owner_id, status, created_at DESC)
);

-- 建立科學數據平台專用索引
CREATE INDEX idx_experiments_dates ON experiments(project_id, start_date, end_date) WHERE status IN ('in_progress', 'completed');
CREATE INDEX idx_datasets_processed ON datasets(is_processed, data_type, created_at DESC);
CREATE INDEX idx_data_points_timestamp ON data_points(dataset_id, timestamp DESC) WHERE timestamp IS NOT NULL;
CREATE INDEX idx_visualizations_chart_type ON visualizations(dataset_id, chart_type, view_count DESC);
CREATE INDEX idx_analyses_performance ON statistical_analyses(dataset_id, analysis_type, (results->>'r_squared')::DECIMAL DESC);
CREATE INDEX idx_models_algorithm ON ml_models(algorithm, is_deployed, (performance_metrics->>'accuracy')::DECIMAL DESC);
CREATE INDEX idx_publications_impact ON publications(citation_count DESC, publication_date DESC) WHERE status = 'published';
CREATE INDEX idx_sharing_active ON data_sharing(status, expires_at) WHERE status = 'approved' AND (expires_at IS NULL OR expires_at > NOW());
```

這個科學數據可視化平台的資料庫設計支援完整的科研生命週期，從實驗設計、數據收集到分析和出版。設計考慮了科研數據的特殊需求，包含數據品質控制、統計分析和協作共享功能。

---

## 17. Apache + Express.js + MongoDB - 物聯網設備管理系統

### MongoDB + InfluxDB 設計

```javascript
// 設備資料集合
{
  _id: ObjectId,
  deviceId: String, // unique device identifier
  name: String,
  description: String,
  deviceType: String, // 'sensor' | 'actuator' | 'gateway' | 'camera' | 'smart_meter'
  category: String, // 'temperature' | 'humidity' | 'motion' | 'air_quality' | 'energy' | 'security'
  manufacturer: String,
  model: String,
  firmwareVersion: String,
  hardwareVersion: String,
  location: {
    name: String, // room name, building, etc.
    coordinates: {
      latitude: Number,
      longitude: Number,
      altitude: Number
    },
    address: String,
    zone: String, // 'production' | 'office' | 'warehouse' | 'residential'
    floor: Number,
    room: String
  },
  specifications: {
    powerSource: String, // 'battery' | 'mains' | 'solar' | 'poe'
    batteryLevel: Number, // 0-100
    signalStrength: Number, // RSSI or signal quality
    connectivity: {
      type: String, // 'wifi' | 'ethernet' | 'cellular' | 'lora' | 'zigbee' | 'bluetooth'
      protocol: String, // 'mqtt' | 'http' | 'websocket' | 'coap'
      ipAddress: String,
      macAddress: String,
      port: Number
    },
    sensors: [{
      type: String, // 'temperature' | 'humidity' | 'pressure' | 'motion' | 'light' | 'sound'
      unit: String, // 'celsius' | 'percentage' | 'lux' | 'decibel'
      range: {
        min: Number,
        max: Number
      },
      accuracy: String,
      calibrationDate: Date,
      nextCalibrationDate: Date
    }],
    capabilities: [String], // 'measure' | 'control' | 'alert' | 'record' | 'stream'
    dataRate: Number, // samples per second
    storageCapacity: Number, // in MB
    processingPower: String // CPU specs
  },
  status: {
    isOnline: Boolean,
    lastSeen: Date,
    connectionStatus: String, // 'connected' | 'disconnected' | 'error' | 'maintenance'
    operationalStatus: String, // 'normal' | 'warning' | 'error' | 'maintenance' | 'offline'
    batteryStatus: String, // 'normal' | 'low' | 'critical' | 'charging'
    errorCodes: [String],
    warningMessages: [String]
  },
  configuration: {
    reportingInterval: Number, // seconds between reports
    dataRetentionDays: Number,
    alertThresholds: Object, // sensor-specific thresholds
    maintenanceSchedule: {
      lastMaintenance: Date,
      nextMaintenance: Date,
      maintenanceInterval: Number // days
    },
    security: {
      encryptionEnabled: Boolean,
      authenticationRequired: Boolean,
      accessControlList: [String] // allowed IP addresses or users
    }
  },
  metadata: {
    installationDate: Date,
    warrantyExpiry: Date,
    purchaseCost: Number,
    supplier: String,
    contactPerson: String,
    notes: String,
    tags: [String],
    customFields: Object
  },
  organizationId: ObjectId, // for multi-tenant support
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// 感測器數據集合（InfluxDB時間序列設計）
{
  measurement: 'sensor_data',
  tags: {
    deviceId: String,
    sensorType: String,
    location: String,
    organizationId: String
  },
  fields: {
    value: Number, // sensor reading
    unit: String,
    quality: String, // 'good' | 'uncertain' | 'bad'
    rawValue: Number, // unprocessed sensor value
    processedValue: Number, // after calibration/filtering
    batteryLevel: Number,
    signalStrength: Number,
    temperature: Number, // device temperature
    humidity: Number // device humidity
  },
  timestamp: Date
}

// 設備警報集合
{
  _id: ObjectId,
  deviceId: ObjectId, // ref: devices._id
  alertType: String, // 'threshold' | 'connection' | 'battery' | 'maintenance' | 'error' | 'security'
  severity: String, // 'info' | 'warning' | 'error' | 'critical'
  title: String,
  message: String,
  sensorType: String, // which sensor triggered the alert
  threshold: {
    condition: String, // 'above' | 'below' | 'equals'
    value: Number,
    unit: String
  },
  currentValue: Number,
  status: String, // 'active' | 'acknowledged' | 'resolved' | 'dismissed'
  acknowledgedBy: ObjectId,
  acknowledgedAt: Date,
  resolvedAt: Date,
  resolution: String,
  isFalsePositive: Boolean,
  relatedAlerts: [ObjectId], // related alert IDs
  escalationLevel: Number, // 0-3, higher means more urgent
  notificationSent: Boolean,
  notificationChannels: [String], // 'email' | 'sms' | 'push' | 'webhook'
  metadata: Object,
  createdAt: Date,
  updatedAt: Date
}

// 設備控制指令集合
{
  _id: ObjectId,
  deviceId: ObjectId, // ref: devices._id
  commandType: String, // 'set_point' | 'calibrate' | 'restart' | 'update_firmware' | 'configure'
  parameters: Object, // command-specific parameters
  status: String, // 'pending' | 'sent' | 'executed' | 'failed' | 'timeout'
  priority: String, // 'low' | 'normal' | 'high' | 'critical'
  scheduledTime: Date,
  executedAt: Date,
  response: Object, // device response data
  errorMessage: String,
  retryCount: Number,
  maxRetries: Number,
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// 設備維護記錄集合
{
  _id: ObjectId,
  deviceId: ObjectId, // ref: devices._id
  maintenanceType: String, // 'preventive' | 'corrective' | 'calibration' | 'repair' | 'replacement'
  title: String,
  description: String,
  scheduledDate: Date,
  actualDate: Date,
  performedBy: ObjectId, // maintenance personnel
  duration: Number, // minutes
  cost: Number,
  currency: String,
  parts: [{
    name: String,
    partNumber: String,
    quantity: Number,
    unitCost: Number
  }],
  findings: String,
  actions: String,
  recommendations: String,
  nextMaintenanceDate: Date,
  status: String, // 'scheduled' | 'in_progress' | 'completed' | 'cancelled'
  priority: String, // 'low' | 'normal' | 'high' | 'critical'
  downtime: Number, // minutes of downtime
  beforePhotos: [String], // URLs to photos
  afterPhotos: [String],
  checklist: Object, // maintenance checklist items
  signature: String, // digital signature
  createdAt: Date,
  updatedAt: Date
}

// 設備群組集合（用於批量管理）
{
  _id: ObjectId,
  name: String,
  description: String,
  groupType: String, // 'location' | 'device_type' | 'zone' | 'custom'
  criteria: Object, // grouping criteria
  deviceIds: [ObjectId], // ref: devices._id
  settings: {
    inheritConfiguration: Boolean,
    commonThresholds: Object,
    bulkOperations: Boolean
  },
  isActive: Boolean,
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// 數據分析規則集合
{
  _id: ObjectId,
  name: String,
  description: String,
  ruleType: String, // 'threshold' | 'trend' | 'anomaly' | 'correlation' | 'pattern'
  deviceIds: [ObjectId], // devices this rule applies to
  sensorTypes: [String],
  conditions: [{
    sensorType: String,
    operator: String, // 'gt' | 'lt' | 'eq' | 'between' | 'contains'
    value: Number,
    duration: Number, // seconds condition must be true
    frequency: String // 'always' | 'once' | 'every_n_times'
  }],
  actions: [{
    actionType: String, // 'alert' | 'control' | 'log' | 'webhook' | 'email'
    parameters: Object,
    delay: Number // seconds to wait before action
  }],
  isActive: Boolean,
  priority: Number, // 1-10, higher number = higher priority
  cooldownPeriod: Number, // seconds between rule triggers
  lastTriggered: Date,
  triggerCount: Number,
  successCount: Number,
  failureCount: Number,
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// 設備數據匯出任務集合
{
  _id: ObjectId,
  name: String,
  description: String,
  deviceIds: [ObjectId],
  sensorTypes: [String],
  dateRange: {
    start: Date,
    end: Date
  },
  format: String, // 'csv' | 'json' | 'xlsx' | 'parquet'
  compression: String, // 'none' | 'gzip' | 'zip'
  destination: {
    type: String, // 's3' | 'ftp' | 'email' | 'webhook'
    url: String,
    credentials: Object // encrypted credentials
  },
  schedule: {
    type: String, // 'once' | 'daily' | 'weekly' | 'monthly'
    cronExpression: String,
    timezone: String
  },
  filters: Object, // data filtering criteria
  aggregation: {
    interval: String, // '1m' | '5m' | '1h' | '1d'
    function: String // 'avg' | 'min' | 'max' | 'sum' | 'count'
  },
  status: String, // 'pending' | 'running' | 'completed' | 'failed' | 'cancelled'
  progress: Number, // 0-100
  fileSize: Number, // bytes
  recordCount: Number,
  errorMessage: String,
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// 設備韌體更新集合
{
  _id: ObjectId,
  version: String,
  deviceTypes: [String], // compatible device types
  fileUrl: String,
  fileSize: Number,
  checksum: String,
  releaseNotes: String,
  isMandatory: Boolean,
  rolloutStrategy: String, // 'immediate' | 'staged' | 'pilot'
  targetDevices: [ObjectId], // specific devices, null for all compatible
  status: String, // 'draft' | 'scheduled' | 'in_progress' | 'completed' | 'cancelled'
  scheduledDate: Date,
  completedDate: Date,
  successCount: Number,
  failureCount: Number,
  progress: Number, // 0-100
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// InfluxDB 時間序列設計：
// 測量名稱：sensor_data, device_status, network_metrics, energy_consumption
// 標籤：device_id, sensor_type, location, organization_id, device_type
// 欄位：value, quality, battery_level, signal_strength, temperature, humidity
// 時間戳：自動從設備報告時間產生
```

### 索引設計

```javascript
// 設備集合索引
db.devices.createIndex({ deviceId: 1 }, { unique: true });
db.devices.createIndex({ organizationId: 1, status: 1 });
db.devices.createIndex({ deviceType: 1, category: 1 });
db.devices.createIndex({ "location.name": 1 });
db.devices.createIndex({ "status.isOnline": 1, "status.lastSeen": -1 });
db.devices.createIndex({ "specifications.batteryLevel": 1 });
db.devices.createIndex({ name: "text", description: "text" });

// 警報集合索引
db.alerts.createIndex({ deviceId: 1, createdAt: -1 });
db.alerts.createIndex({ severity: 1, status: 1, createdAt: -1 });
db.alerts.createIndex({ alertType: 1, status: 1 });
db.alerts.createIndex({ status: 1, escalationLevel: 1 });

// 控制指令索引
db.commands.createIndex({ deviceId: 1, status: 1, createdAt: -1 });
db.commands.createIndex({ status: 1, scheduledTime: 1 });
db.commands.createIndex({ priority: 1, createdAt: -1 });

// 維護記錄索引
db.maintenance.createIndex({ deviceId: 1, actualDate: -1 });
db.maintenance.createIndex({ maintenanceType: 1, status: 1 });
db.maintenance.createIndex({ nextMaintenanceDate: 1 });

// 設備群組索引
db.deviceGroups.createIndex({ name: 1 }, { unique: true });
db.deviceGroups.createIndex({ groupType: 1, isActive: 1 });

// 分析規則索引
db.analysisRules.createIndex({ deviceIds: 1, isActive: 1 });
db.analysisRules.createIndex({ ruleType: 1, priority: -1 });
db.analysisRules.createIndex({ lastTriggered: -1 });

// 匯出任務索引
db.exportJobs.createIndex({ status: 1, createdAt: -1 });
db.exportJobs.createIndex({ schedule: 1, status: 1 });

// 韌體更新索引
db.firmwareUpdates.createIndex({ version: 1 });
db.firmwareUpdates.createIndex({ deviceTypes: 1, status: 1 });
db.firmwareUpdates.createIndex({ status: 1, scheduledDate: 1 });
```

---

## 18. Nginx + FastAPI + PostgreSQL - 機器學習模型服務平台

### PostgreSQL 設計

```sql
-- 機器學習模型資料表
CREATE TABLE ml_models (
    id SERIAL PRIMARY KEY,
    model_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    version VARCHAR(20) NOT NULL,
    model_type VARCHAR(50) NOT NULL, -- 'classification' | 'regression' | 'clustering' | 'nlp' | 'computer_vision' | 'time_series'
    algorithm VARCHAR(100) NOT NULL, -- 'random_forest' | 'xgboost' | 'neural_network' | 'svm' | 'linear_regression' | 'kmeans'
    framework VARCHAR(50), -- 'tensorflow' | 'pytorch' | 'scikit_learn' | 'keras' | 'onnx'
    framework_version VARCHAR(20),
    task_type VARCHAR(100), -- 'image_classification' | 'text_sentiment' | 'fraud_detection' | 'recommendation'
    input_schema JSONB NOT NULL, -- expected input format
    output_schema JSONB NOT NULL, -- expected output format
    model_file_path VARCHAR(500) NOT NULL,
    model_file_size_mb DECIMAL(10,2),
    checksum VARCHAR(64),
    hyperparameters JSONB,
    training_config JSONB,
    performance_metrics JSONB, -- accuracy, precision, recall, f1_score, etc.
    training_data_info JSONB,
    validation_results JSONB,
    cross_validation_scores JSONB,
    feature_importance JSONB,
    model_interpretability JSONB,
    status VARCHAR(20) DEFAULT 'training', -- 'training' | 'trained' | 'validating' | 'deployed' | 'deprecated' | 'archived'
    is_active BOOLEAN DEFAULT true,
    deployment_endpoint VARCHAR(200),
    api_version VARCHAR(20),
    request_count BIGINT DEFAULT 0,
    error_count BIGINT DEFAULT 0,
    avg_response_time_ms DECIMAL(8,2),
    last_prediction_at TIMESTAMPTZ,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_models_type (model_type, algorithm),
    INDEX idx_models_status (status, is_active),
    INDEX idx_models_performance (model_type, (performance_metrics->>'accuracy')::DECIMAL DESC),
    INDEX idx_models_deployed (deployment_endpoint) WHERE deployment_endpoint IS NOT NULL
);

-- 模型版本控制資料表
CREATE TABLE model_versions (
    id SERIAL PRIMARY KEY,
    model_id INTEGER NOT NULL,
    version VARCHAR(20) NOT NULL,
    parent_version VARCHAR(20), -- previous version this was based on
    change_type VARCHAR(50), -- 'major' | 'minor' | 'patch' | 'architecture' | 'data' | 'hyperparameters'
    changes_summary TEXT,
    performance_comparison JSONB,
    backward_compatibility BOOLEAN DEFAULT true,
    migration_guide TEXT,
    rollback_plan TEXT,
    approval_required BOOLEAN DEFAULT false,
    approved_by INTEGER,
    approved_at TIMESTAMPTZ,
    deployment_notes TEXT,
    is_production BOOLEAN DEFAULT false,
    production_date TIMESTAMPTZ,
    deprecated_date TIMESTAMPTZ,
    deprecation_reason TEXT,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (model_id) REFERENCES ml_models(id) ON DELETE CASCADE,
    FOREIGN KEY (approved_by) REFERENCES users(id),
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_model_versions (model_id, version),
    INDEX idx_versions_production (is_production, production_date DESC)
);

-- 訓練作業資料表
CREATE TABLE training_jobs (
    id SERIAL PRIMARY KEY,
    job_code VARCHAR(50) UNIQUE NOT NULL,
    model_id INTEGER NOT NULL,
    job_type VARCHAR(50) NOT NULL, -- 'initial_training' | 'retraining' | 'fine_tuning' | 'hyperparameter_tuning'
    status VARCHAR(20) DEFAULT 'queued', -- 'queued' | 'running' | 'completed' | 'failed' | 'cancelled' | 'timeout'
    priority INTEGER DEFAULT 5, -- 1-10, higher number = higher priority
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    estimated_completion TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_seconds INTEGER,
    error_message TEXT,
    logs_url VARCHAR(500),
    training_config JSONB NOT NULL,
    dataset_info JSONB,
    data_split JSONB, -- train/validation/test splits
    preprocessing_steps JSONB,
    feature_engineering JSONB,
    model_architecture JSONB,
    training_metrics JSONB, -- loss curves, accuracy over time
    validation_metrics JSONB,
    early_stopping BOOLEAN DEFAULT false,
    early_stopping_patience INTEGER,
    early_stopping_metric VARCHAR(100),
    best_epoch INTEGER,
    resource_usage JSONB, -- CPU, GPU, memory usage
    cost DECIMAL(10,2), -- computational cost
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (model_id) REFERENCES ml_models(id) ON DELETE CASCADE,
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_training_jobs_model (model_id, created_at DESC),
    INDEX idx_jobs_status (status, priority DESC, created_at),
    INDEX idx_jobs_running (status, started_at) WHERE status = 'running'
);

-- 預測請求資料表
CREATE TABLE prediction_requests (
    id SERIAL PRIMARY KEY,
    request_id VARCHAR(50) UNIQUE NOT NULL,
    model_id INTEGER NOT NULL,
    endpoint VARCHAR(200),
    input_data JSONB NOT NULL,
    prediction_result JSONB,
    confidence_score DECIMAL(5,4),
    processing_time_ms INTEGER,
    status VARCHAR(20) DEFAULT 'completed', -- 'completed' | 'failed' | 'timeout' | 'rate_limited'
    error_message TEXT,
    user_id INTEGER, -- authenticated user
    api_key_id VARCHAR(50), -- API key used
    ip_address INET,
    user_agent TEXT,
    cost DECIMAL(8,4), -- API usage cost
    tokens_used INTEGER, -- for NLP models
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (model_id) REFERENCES ml_models(id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_requests_model (model_id, created_at DESC),
    INDEX idx_requests_user (user_id, created_at DESC),
    INDEX idx_requests_performance (processing_time_ms, created_at DESC)
);

-- 模型監控資料表
CREATE TABLE model_monitoring (
    id SERIAL PRIMARY KEY,
    model_id INTEGER NOT NULL,
    monitoring_date DATE NOT NULL,
    metric_type VARCHAR(50) NOT NULL, -- 'accuracy' | 'latency' | 'throughput' | 'error_rate' | 'data_drift'
    metric_value DECIMAL(15,4) NOT NULL,
    threshold_value DECIMAL(15,4),
    is_anomaly BOOLEAN DEFAULT false,
    anomaly_score DECIMAL(5,4),
    baseline_value DECIMAL(15,4),
    standard_deviation DECIMAL(15,4),
    sample_size INTEGER,
    confidence_interval VARCHAR(50),
    alert_triggered BOOLEAN DEFAULT false,
    alert_details JSONB,
    investigation_status VARCHAR(20), -- 'none' | 'investigating' | 'resolved' | 'false_positive'
    investigation_notes TEXT,
    resolved_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (model_id) REFERENCES ml_models(id) ON DELETE CASCADE,
    INDEX idx_monitoring_model (model_id, monitoring_date DESC),
    INDEX idx_monitoring_anomalies (is_anomaly, monitoring_date DESC),
    INDEX idx_monitoring_alerts (alert_triggered, monitoring_date DESC),
    UNIQUE(model_id, monitoring_date, metric_type)
);

-- 特徵儲存資料表（用於線上特徵存儲）
CREATE TABLE feature_store (
    id SERIAL PRIMARY KEY,
    entity_id VARCHAR(100) NOT NULL, -- entity being described (user_id, product_id, etc.)
    entity_type VARCHAR(50) NOT NULL, -- 'user' | 'product' | 'transaction' | 'session'
    feature_name VARCHAR(100) NOT NULL,
    feature_value JSONB NOT NULL,
    feature_type VARCHAR(50), -- 'numerical' | 'categorical' | 'text' | 'boolean' | 'timestamp'
    version VARCHAR(20) DEFAULT '1.0',
    is_active BOOLEAN DEFAULT true,
    last_updated TIMESTAMPTZ DEFAULT NOW(),
    ttl_seconds INTEGER, -- time to live for this feature
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    INDEX idx_feature_entity (entity_type, entity_id),
    INDEX idx_feature_name (feature_name, entity_type),
    INDEX idx_feature_active (is_active, last_updated DESC),
    UNIQUE(entity_type, entity_id, feature_name, version)
);

-- 模型實驗資料表（A/B測試）
CREATE TABLE model_experiments (
    id SERIAL PRIMARY KEY,
    experiment_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    hypothesis TEXT,
    model_variants JSONB NOT NULL, -- different model versions being tested
    target_metric VARCHAR(100) NOT NULL, -- metric to optimize
    primary_metric VARCHAR(100),
    secondary_metrics TEXT[],
    traffic_split JSONB, -- percentage split between variants
    minimum_sample_size INTEGER,
    statistical_significance DECIMAL(5,4), -- required p-value threshold
    start_date DATE NOT NULL,
    end_date DATE,
    status VARCHAR(20) DEFAULT 'draft', -- 'draft' | 'running' | 'completed' | 'cancelled'
    winner_variant VARCHAR(50),
    confidence_level DECIMAL(5,4),
    improvement_percentage DECIMAL(8,4),
    results_summary JSONB,
    conclusions TEXT,
    recommendations TEXT,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_experiments_status (status, start_date DESC),
    INDEX idx_experiments_running (status, end_date) WHERE status = 'running'
);

-- 模型解釋資料表（XAI）
CREATE TABLE model_explanations (
    id SERIAL PRIMARY KEY,
    prediction_request_id INTEGER NOT NULL,
    model_id INTEGER NOT NULL,
    explanation_type VARCHAR(50) NOT NULL, -- 'lime' | 'shap' | 'feature_importance' | 'partial_dependence' | 'counterfactual'
    input_data JSONB NOT NULL,
    explanation_result JSONB NOT NULL,
    explanation_score DECIMAL(5,4), -- confidence in explanation
    explanation_method VARCHAR(100),
    explanation_parameters JSONB,
    visualization_data JSONB,
    human_readable_summary TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (prediction_request_id) REFERENCES prediction_requests(id) ON DELETE CASCADE,
    FOREIGN KEY (model_id) REFERENCES ml_models(id) ON DELETE CASCADE,
    INDEX idx_explanations_request (prediction_request_id),
    INDEX idx_explanations_model (model_id, explanation_type, created_at DESC)
);

-- API 金鑰管理資料表
CREATE TABLE api_keys (
    id SERIAL PRIMARY KEY,
    key_id VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    user_id INTEGER NOT NULL,
    hashed_key VARCHAR(255) NOT NULL, -- bcrypt hash of the actual API key
    permissions JSONB, -- allowed models, rate limits, etc.
    rate_limit_per_minute INTEGER DEFAULT 60,
    rate_limit_per_hour INTEGER DEFAULT 1000,
    rate_limit_per_day INTEGER DEFAULT 10000,
    usage_count BIGINT DEFAULT 0,
    last_used_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ,
    is_active BOOLEAN DEFAULT true,
    revoked_at TIMESTAMPTZ,
    revoked_by INTEGER,
    revocation_reason TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (revoked_by) REFERENCES users(id),
    INDEX idx_api_keys_user (user_id, is_active),
    INDEX idx_api_keys_active (is_active, expires_at) WHERE is_active = true
);

-- 模型部署環境資料表
CREATE TABLE deployment_environments (
    id SERIAL PRIMARY KEY,
    environment_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(20) NOT NULL, -- 'development' | 'staging' | 'production' | 'testing'
    description TEXT,
    configuration JSONB,
    resource_limits JSONB, -- CPU, memory, GPU limits
    scaling_config JSONB, -- auto-scaling settings
    monitoring_config JSONB,
    backup_config JSONB,
    security_config JSONB,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_environments_type (type, is_active)
);

-- 建立機器學習平台專用索引
CREATE INDEX idx_models_framework ON ml_models(framework, algorithm, status);
CREATE INDEX idx_training_jobs_performance ON training_jobs(model_id, completed_at DESC, duration_seconds);
CREATE INDEX idx_prediction_requests_recent ON prediction_requests(model_id, created_at DESC) WHERE created_at >= NOW() - INTERVAL '24 hours';
CREATE INDEX idx_model_monitoring_anomalies ON model_monitoring(model_id, is_anomaly, monitoring_date DESC);
CREATE INDEX idx_feature_store_lookup ON feature_store(entity_type, entity_id, feature_name) WHERE is_active = true;
CREATE INDEX idx_experiments_active ON model_experiments(status, end_date) WHERE status = 'running';
CREATE INDEX idx_api_keys_usage ON api_keys(last_used_at DESC, usage_count DESC) WHERE is_active = true;
CREATE INDEX idx_model_versions_production ON model_versions(model_id, is_production, production_date DESC);
```

這個機器學習模型服務平台的資料庫設計支援完整的機器學習生命週期，從模型訓練、驗證、部署到監控和解釋。設計考慮了 MLOps 需求，包含模型版本控制、實驗追蹤和效能監測。

---

## 19. LiteSpeed + Django + MySQL - 新聞聚合與推薦系統

### MySQL 資料表設計

```sql
-- 新聞來源資料表
CREATE TABLE news_sources (
    id INT PRIMARY KEY AUTO_INCREMENT,
    source_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    name_en VARCHAR(200),
    website VARCHAR(500) NOT NULL,
    rss_url VARCHAR(500),
    api_endpoint VARCHAR(500),
    category VARCHAR(100) NOT NULL, -- 'news' | 'tech' | 'finance' | 'sports' | 'entertainment' | 'health'
    country VARCHAR(50),
    language VARCHAR(10) DEFAULT 'zh',
    update_frequency VARCHAR(20) DEFAULT 'hourly', -- 'realtime' | '15min' | '30min' | 'hourly' | 'daily'
    is_active BOOLEAN DEFAULT true,
    reliability_score DECIMAL(3,2) DEFAULT 0.5, -- 0.0 to 1.0
    last_crawl_at TIMESTAMP NULL,
    crawl_status VARCHAR(20), -- 'success' | 'failed' | 'in_progress'
    error_message TEXT,
    article_count INT DEFAULT 0,
    subscriber_count INT DEFAULT 0,
    social_metrics JSON, -- follower counts on social platforms
    contact_info JSON,
    api_credentials JSON, -- encrypted API keys
    rate_limits JSON, -- API rate limiting info
    scraping_rules JSON, -- rules for content extraction
    content_filters JSON, -- keywords to include/exclude
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_sources_category (category, is_active),
    INDEX idx_sources_reliability (reliability_score DESC, is_active),
    INDEX idx_sources_crawl (last_crawl_at, update_frequency),
    FULLTEXT idx_sources_search (name, description)
);

-- 新聞文章資料表
CREATE TABLE articles (
    id INT PRIMARY KEY AUTO_INCREMENT,
    article_id VARCHAR(100) UNIQUE NOT NULL, -- source-specific article ID
    source_id INT NOT NULL,
    title VARCHAR(500) NOT NULL,
    title_en VARCHAR(500),
    content LONGTEXT,
    summary TEXT, -- AI-generated summary
    excerpt VARCHAR(1000),
    author VARCHAR(200),
    published_at TIMESTAMP NOT NULL,
    crawled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    url VARCHAR(1000) UNIQUE NOT NULL,
    image_url VARCHAR(500),
    thumbnail_url VARCHAR(500),
    category VARCHAR(100),
    tags JSON, -- array of tags
    keywords TEXT[], -- extracted keywords
    language VARCHAR(10) DEFAULT 'zh',
    word_count INT,
    reading_time INT, -- estimated reading time in minutes
    sentiment_score DECIMAL(3,2), -- -1.0 to 1.0
    importance_score DECIMAL(3,2) DEFAULT 0.5, -- 0.0 to 1.0
    is_breaking_news BOOLEAN DEFAULT false,
    is_featured BOOLEAN DEFAULT false,
    view_count INT DEFAULT 0,
    share_count INT DEFAULT 0,
    comment_count INT DEFAULT 0,
    engagement_score DECIMAL(8,2) DEFAULT 0,
    content_quality DECIMAL(3,2), -- content quality score
    fact_check_status VARCHAR(20), -- 'verified' | 'questionable' | 'fake' | 'unverified'
    fact_check_source VARCHAR(200),
    related_articles JSON, -- array of related article IDs
    entities JSON, -- extracted entities (people, organizations, locations)
    topics JSON, -- AI-detected topics
    translation_status VARCHAR(20) DEFAULT 'original', -- 'original' | 'translated' | 'pending'
    translated_content LONGTEXT,
    translated_title VARCHAR(500),
    original_language VARCHAR(10),
    monetization JSON, -- advertising and sponsorship info
    status VARCHAR(20) DEFAULT 'published', -- 'draft' | 'published' | 'hidden' | 'deleted'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (source_id) REFERENCES news_sources(id) ON DELETE CASCADE,
    INDEX idx_articles_source (source_id, published_at DESC),
    INDEX idx_articles_category (category, published_at DESC),
    INDEX idx_articles_featured (is_featured, importance_score DESC, published_at DESC),
    INDEX idx_articles_breaking (is_breaking_news, published_at DESC),
    INDEX idx_articles_sentiment (sentiment_score, published_at DESC),
    INDEX idx_articles_engagement (engagement_score DESC, published_at DESC),
    FULLTEXT idx_articles_search (title, content, summary)
);

-- 用戶閱讀行為資料表
CREATE TABLE user_reading_behavior (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    article_id INT NOT NULL,
    session_id VARCHAR(255) NOT NULL,
    reading_started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    reading_ended_at TIMESTAMP NULL,
    time_spent_seconds INT DEFAULT 0,
    scroll_depth DECIMAL(5,2) DEFAULT 0, -- percentage of article read
    reading_completion DECIMAL(5,2) DEFAULT 0, -- percentage completed
    reading_speed INT, -- words per minute
    device_type VARCHAR(50), -- 'desktop' | 'mobile' | 'tablet'
    referrer VARCHAR(500), -- how user found the article
    exit_point VARCHAR(100), -- where user left the article
    interactions JSON, -- clicks, highlights, shares during reading
    satisfaction_score INT, -- 1-5 stars if provided
    feedback_text TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (article_id) REFERENCES articles(id) ON DELETE CASCADE,
    INDEX idx_reading_user (user_id, reading_started_at DESC),
    INDEX idx_reading_article (article_id, time_spent_seconds DESC),
    INDEX idx_reading_behavior (user_id, article_id, session_id)
);

-- 推薦系統資料表
CREATE TABLE recommendations (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    recommendation_type VARCHAR(50) NOT NULL, -- 'content_based' | 'collaborative' | 'trending' | 'personalized'
    algorithm VARCHAR(100), -- specific algorithm used
    articles JSON NOT NULL, -- array of recommended article IDs with scores
    context JSON, -- context that influenced recommendations
    diversity_score DECIMAL(3,2), -- 0.0 to 1.0, higher means more diverse
    serendipity_score DECIMAL(3,2), -- unexpected but relevant content
    explanation TEXT, -- why these articles were recommended
    a_b_test_group VARCHAR(50), -- for A/B testing different algorithms
    impression_count INT DEFAULT 0,
    click_count INT DEFAULT 0,
    conversion_rate DECIMAL(5,4) DEFAULT 0,
    generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_recommendations_user (user_id, generated_at DESC),
    INDEX idx_recommendations_type (recommendation_type, generated_at DESC),
    INDEX idx_recommendations_performance (click_count DESC, conversion_rate DESC)
);

-- 用戶興趣資料表
CREATE TABLE user_interests (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    interest_type VARCHAR(50) NOT NULL, -- 'category' | 'topic' | 'entity' | 'keyword' | 'source'
    interest_value VARCHAR(200) NOT NULL, -- the actual interest (category name, topic, etc.)
    interest_score DECIMAL(5,4) NOT NULL, -- 0.0 to 1.0, strength of interest
    confidence_score DECIMAL(3,2), -- confidence in this interest assessment
    source VARCHAR(50), -- 'explicit' | 'behavioral' | 'demographic' | 'social'
    evidence JSON, -- data that supports this interest
    is_active BOOLEAN DEFAULT true,
    discovered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_interests_user (user_id, interest_score DESC),
    INDEX idx_interests_type (interest_type, interest_value),
    UNIQUE KEY unique_user_interest (user_id, interest_type, interest_value)
);

-- 內容推薦模型資料表
CREATE TABLE recommendation_models (
    id INT PRIMARY KEY AUTO_INCREMENT,
    model_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    model_type VARCHAR(50) NOT NULL, -- 'content_based' | 'collaborative' | 'hybrid' | 'deep_learning'
    algorithm VARCHAR(100),
    features JSON NOT NULL, -- features used in the model
    hyperparameters JSON,
    training_data_info JSON,
    performance_metrics JSON,
    accuracy_score DECIMAL(5,4),
    diversity_score DECIMAL(3,2),
    novelty_score DECIMAL(3,2),
    coverage_score DECIMAL(3,2), -- percentage of articles that can be recommended
    serendipity_score DECIMAL(3,2),
    training_frequency VARCHAR(20), -- 'daily' | 'weekly' | 'monthly'
    last_trained TIMESTAMP,
    next_training TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    version VARCHAR(20) DEFAULT '1.0',
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_models_type (model_type, is_active),
    INDEX idx_models_performance (accuracy_score DESC, diversity_score DESC),
    INDEX idx_models_training (next_training) WHERE is_active = true
);

-- 新聞趨勢資料表（熱門話題追蹤）
CREATE TABLE news_trends (
    id INT PRIMARY KEY AUTO_INCREMENT,
    trend_keyword VARCHAR(200) NOT NULL,
    trend_date DATE NOT NULL,
    category VARCHAR(100),
    trend_score DECIMAL(8,2) NOT NULL, -- trending score
    article_count INT NOT NULL, -- number of articles about this trend
    social_mentions INT DEFAULT 0,
    search_volume INT DEFAULT 0,
    peak_time TIMESTAMP,
    trend_direction VARCHAR(10), -- 'rising' | 'falling' | 'stable' | 'new'
    related_keywords JSON, -- related trending keywords
    sentiment_distribution JSON, -- positive/negative/neutral percentages
    geographic_distribution JSON, -- where the trend is popular
    demographic_info JSON, -- age, gender distribution of readers
    sample_articles JSON, -- sample article IDs for this trend
    trend_lifecycle VARCHAR(20), -- 'emerging' | 'peaking' | 'declining' | 'mature'
    expected_duration_hours INT, -- predicted trend duration
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_trends_date (trend_date DESC, trend_score DESC),
    INDEX idx_trends_keyword (trend_keyword, trend_date DESC),
    INDEX idx_trends_category (category, trend_date DESC, trend_score DESC),
    UNIQUE KEY unique_trend_date (trend_keyword, trend_date)
);

-- 用戶個人化設定資料表
CREATE TABLE user_preferences (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    preferred_categories JSON, -- array of preferred categories
    preferred_sources JSON, -- array of preferred news sources
    blocked_categories JSON, -- categories to avoid
    blocked_sources JSON, -- sources to avoid
    reading_frequency VARCHAR(20), -- 'light' | 'moderate' | 'heavy'
    content_depth VARCHAR(20), -- 'summary' | 'detailed' | 'comprehensive'
    notification_settings JSON, -- push notification preferences
    email_digest_frequency VARCHAR(20), -- 'never' | 'daily' | 'weekly'
    language_preferences TEXT[], -- preferred languages
    region_focus VARCHAR(100), -- geographic focus
    political_leaning VARCHAR(20), -- 'left' | 'center' | 'right' | 'neutral'
    content_sensitivity VARCHAR(20), -- 'low' | 'medium' | 'high' (avoid sensitive content)
    personalization_level VARCHAR(20), -- 'minimal' | 'moderate' | 'maximum'
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_preferences_user (user_id)
);

-- 內容分析結果資料表
CREATE TABLE content_analysis (
    id INT PRIMARY KEY AUTO_INCREMENT,
    article_id INT NOT NULL,
    analysis_type VARCHAR(50) NOT NULL, -- 'sentiment' | 'topic_modeling' | 'entity_extraction' | 'readability' | 'quality'
    analysis_result JSON NOT NULL,
    confidence_score DECIMAL(3,2),
    analyzer_version VARCHAR(50),
    processing_time_ms INT,
    analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (article_id) REFERENCES articles(id) ON DELETE CASCADE,
    INDEX idx_analysis_article (article_id, analysis_type),
    INDEX idx_analysis_type (analysis_type, analyzed_at DESC)
);

-- 建立新聞聚合系統專用索引
CREATE INDEX idx_articles_trending ON articles(published_at DESC, importance_score DESC, view_count DESC) WHERE status = 'published';
CREATE INDEX idx_articles_personalized ON articles(category, published_at DESC, engagement_score DESC);
CREATE INDEX idx_user_behavior_patterns ON user_reading_behavior(user_id, time_spent_seconds DESC, scroll_depth DESC);
CREATE INDEX idx_recommendations_active ON recommendations(user_id, is_active, expires_at) WHERE is_active = true AND expires_at > NOW();
CREATE INDEX idx_user_interests_active ON user_interests(user_id, interest_score DESC) WHERE is_active = true;
CREATE INDEX idx_trends_current ON news_trends(trend_date, trend_score DESC) WHERE trend_date >= CURDATE() - INTERVAL 7 DAY;
CREATE INDEX idx_articles_fulltext ON articles(title, content, summary) WHERE status = 'published';
CREATE INDEX idx_sources_reliable ON news_sources(reliability_score DESC, is_active) WHERE is_active = true;
```

這個新聞聚合與推薦系統的資料庫設計支援完整的內容生態系統，從新聞收集、內容分析到個人化推薦。設計考慮了大規模內容處理需求，包含全文搜尋、行為分析和趨勢追蹤功能。

---

## 20. Nginx + Tomcat + Oracle Database - 企業資源規劃系統

### Oracle Database 設計

```sql
-- 企業組織架構資料表
CREATE TABLE organizations (
    organization_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    org_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    name_en VARCHAR2(200),
    type VARCHAR2(50), -- 'corporation' | 'division' | 'subsidiary' | 'branch' | 'department'
    parent_org_id NUMBER,
    industry VARCHAR2(100),
    size_category VARCHAR2(20), -- 'startup' | 'sme' | 'enterprise' | 'conglomerate'
    address VARCHAR2(500),
    country VARCHAR2(50),
    timezone VARCHAR2(50),
    fiscal_year_start DATE,
    currency VARCHAR2(3) DEFAULT 'USD',
    tax_id VARCHAR2(50),
    registration_number VARCHAR2(50),
    website VARCHAR2(200),
    logo_url VARCHAR2(255),
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_org_id) REFERENCES organizations(organization_id)
);

-- 部門資料表
CREATE TABLE departments (
    department_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    dept_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(100) NOT NULL,
    name_en VARCHAR2(100),
    organization_id NUMBER NOT NULL,
    parent_dept_id NUMBER,
    manager_id NUMBER,
    cost_center VARCHAR2(50),
    budget_allocated NUMBER(15,2),
    budget_spent NUMBER(15,2),
    headcount_current NUMBER DEFAULT 0,
    headcount_budgeted NUMBER DEFAULT 0,
    location VARCHAR2(100),
    description CLOB,
    objectives CLOB,
    kpis JSON,
    is_profit_center CHAR(1) DEFAULT 'N',
    is_cost_center CHAR(1) DEFAULT 'Y',
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_dept_id) REFERENCES departments(department_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
);

-- 員工資料表
CREATE TABLE employees (
    employee_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    emp_code VARCHAR2(20) UNIQUE NOT NULL,
    user_id NUMBER UNIQUE, -- link to user management system
    organization_id NUMBER NOT NULL,
    department_id NUMBER,
    reports_to NUMBER, -- manager employee_id
    first_name VARCHAR2(50) NOT NULL,
    last_name VARCHAR2(50) NOT NULL,
    preferred_name VARCHAR2(50),
    email VARCHAR2(100) UNIQUE NOT NULL,
    phone VARCHAR2(20),
    mobile VARCHAR2(20),
    position_title VARCHAR2(100),
    job_grade VARCHAR2(20),
    employment_type VARCHAR2(20), -- 'full_time' | 'part_time' | 'contract' | 'intern' | 'consultant'
    employment_status VARCHAR2(20) DEFAULT 'active', -- 'active' | 'inactive' | 'terminated' | 'retired' | 'on_leave'
    hire_date DATE NOT NULL,
    termination_date DATE,
    salary_annual NUMBER(15,2),
    salary_currency VARCHAR2(3) DEFAULT 'USD',
    pay_frequency VARCHAR2(20), -- 'monthly' | 'bi_weekly' | 'weekly'
    work_location VARCHAR2(100),
    manager_level NUMBER, -- 1-5, higher number = higher management level
    skills TEXT[],
    certifications JSON,
    education JSON,
    emergency_contact JSON,
    bank_account JSON, -- encrypted bank details
    tax_information JSON,
    benefits_enrolled JSON,
    performance_reviews JSON,
    is_manager CHAR(1) DEFAULT 'N',
    direct_reports_count NUMBER DEFAULT 0,
    cost_to_company NUMBER(15,2), -- total cost including benefits
    utilization_rate DECIMAL(5,2), -- for consulting/contract staff
    last_login TIMESTAMP,
    password_changed_at TIMESTAMP,
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (reports_to) REFERENCES employees(employee_id)
);

-- 專案資料表
CREATE TABLE projects (
    project_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    project_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    name_en VARCHAR2(200),
    description CLOB,
    organization_id NUMBER NOT NULL,
    department_id NUMBER,
    project_manager_id NUMBER,
    project_type VARCHAR2(50), -- 'internal' | 'client' | 'research' | 'infrastructure' | 'maintenance'
    status VARCHAR2(20) DEFAULT 'planning', -- 'planning' | 'active' | 'on_hold' | 'completed' | 'cancelled'
    priority VARCHAR2(20) DEFAULT 'medium', -- 'low' | 'medium' | 'high' | 'critical'
    start_date DATE,
    planned_end_date DATE,
    actual_end_date DATE,
    budget_allocated NUMBER(15,2),
    budget_spent NUMBER(15,2),
    budget_currency VARCHAR2(3) DEFAULT 'USD',
    progress_percentage NUMBER(5,2) DEFAULT 0,
    client_id NUMBER, -- if client project
    contract_value NUMBER(15,2),
    profitability NUMBER(15,2),
    roi_percentage DECIMAL(8,4),
    risk_level VARCHAR2(20), -- 'low' | 'medium' | 'high' | 'critical'
    milestones JSON,
    deliverables JSON,
    dependencies JSON,
    resources_allocated JSON,
    quality_metrics JSON,
    lessons_learned CLOB,
    is_template CHAR(1) DEFAULT 'N',
    template_based_on NUMBER, -- if created from template
    is_billable CHAR(1) DEFAULT 'Y',
    billing_method VARCHAR2(50), -- 'fixed_price' | 'time_and_materials' | 'milestone' | 'retainer'
    created_by NUMBER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (project_manager_id) REFERENCES employees(employee_id),
    FOREIGN KEY (client_id) REFERENCES clients(client_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id)
);

-- 客戶資料表
CREATE TABLE clients (
    client_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    client_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    name_en VARCHAR2(200),
    industry VARCHAR2(100),
    size_category VARCHAR2(20), -- 'startup' | 'sme' | 'enterprise'
    website VARCHAR2(200),
    primary_contact_id NUMBER,
    billing_contact_id NUMBER,
    technical_contact_id NUMBER,
    address VARCHAR2(500),
    country VARCHAR2(50),
    phone VARCHAR2(20),
    email VARCHAR2(100),
    tax_id VARCHAR2(50),
    payment_terms VARCHAR2(100),
    credit_limit NUMBER(15,2),
    current_balance NUMBER(15,2) DEFAULT 0,
    relationship_manager_id NUMBER,
    relationship_start_date DATE,
    last_interaction_date DATE,
    interaction_frequency VARCHAR2(20), -- 'daily' | 'weekly' | 'monthly' | 'quarterly'
    satisfaction_score DECIMAL(3,2),
    churn_risk_score DECIMAL(3,2),
    contract_value_total NUMBER(15,2),
    lifetime_value NUMBER(15,2),
    referral_source VARCHAR2(100),
    marketing_segment VARCHAR2(50),
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (relationship_manager_id) REFERENCES employees(employee_id)
);

-- 財務會計資料表
CREATE TABLE financial_accounts (
    account_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    account_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(100) NOT NULL,
    account_type VARCHAR2(50) NOT NULL, -- 'asset' | 'liability' | 'equity' | 'revenue' | 'expense'
    category VARCHAR2(50), -- 'current_asset' | 'fixed_asset' | 'current_liability' | 'long_term_liability'
    sub_category VARCHAR2(50),
    organization_id NUMBER NOT NULL,
    department_id NUMBER,
    is_system_account CHAR(1) DEFAULT 'N',
    is_active CHAR(1) DEFAULT 'Y',
    balance DECIMAL(15,2) DEFAULT 0,
    balance_currency VARCHAR2(3) DEFAULT 'USD',
    normal_balance VARCHAR2(10), -- 'debit' | 'credit'
    level NUMBER, -- account hierarchy level
    parent_account_id NUMBER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (parent_account_id) REFERENCES financial_accounts(account_id)
);

-- 會計分錄資料表
CREATE TABLE journal_entries (
    entry_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    entry_number VARCHAR2(20) UNIQUE NOT NULL,
    entry_date DATE NOT NULL,
    posting_date DATE,
    period VARCHAR2(20), -- '2024-01' format
    organization_id NUMBER NOT NULL,
    description VARCHAR2(500),
    reference VARCHAR2(100), -- invoice number, check number, etc.
    source VARCHAR2(50), -- 'manual' | 'invoice' | 'payment' | 'payroll' | 'adjustment'
    total_debit DECIMAL(15,2) DEFAULT 0,
    total_credit DECIMAL(15,2) DEFAULT 0,
    is_balanced CHAR(1) DEFAULT 'Y',
    is_posted CHAR(1) DEFAULT 'N',
    posted_at TIMESTAMP,
    is_adjusting_entry CHAR(1) DEFAULT 'N',
    reversing_entry_id NUMBER,
    approval_status VARCHAR2(20) DEFAULT 'draft', -- 'draft' | 'submitted' | 'approved' | 'rejected'
    approved_by NUMBER,
    approved_at TIMESTAMP,
    created_by NUMBER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (reversing_entry_id) REFERENCES journal_entries(entry_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id)
);

-- 會計分錄明細資料表
CREATE TABLE journal_entry_lines (
    line_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    entry_id NUMBER NOT NULL,
    account_id NUMBER NOT NULL,
    description VARCHAR2(200),
    debit_amount DECIMAL(15,2) DEFAULT 0,
    credit_amount DECIMAL(15,2) DEFAULT 0,
    line_reference VARCHAR2(100),
    dimension_1 VARCHAR2(50), -- project, department, etc.
    dimension_2 VARCHAR2(50),
    dimension_3 VARCHAR2(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (entry_id) REFERENCES journal_entries(entry_id) ON DELETE CASCADE,
    FOREIGN KEY (account_id) REFERENCES financial_accounts(account_id)
);

-- 供應商資料表
CREATE TABLE vendors (
    vendor_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    vendor_code VARCHAR2(20) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    contact_person VARCHAR2(100),
    email VARCHAR2(100),
    phone VARCHAR2(20),
    address VARCHAR2(500),
    country VARCHAR2(50),
    tax_id VARCHAR2(50),
    payment_terms VARCHAR2(100),
    lead_time_days NUMBER DEFAULT 0,
    minimum_order_amount NUMBER(15,2),
    rating NUMBER(3,2),
    is_preferred CHAR(1) DEFAULT 'N',
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 採購訂單資料表
CREATE TABLE purchase_orders (
    po_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    po_number VARCHAR2(20) UNIQUE NOT NULL,
    vendor_id NUMBER NOT NULL,
    organization_id NUMBER NOT NULL,
    department_id NUMBER,
    requested_by NUMBER,
    approved_by NUMBER,
    order_date DATE NOT NULL,
    expected_delivery_date DATE,
    status VARCHAR2(20) DEFAULT 'draft', -- 'draft' | 'submitted' | 'approved' | 'partial' | 'complete' | 'cancelled'
    priority VARCHAR2(10) DEFAULT 'normal',
    total_amount NUMBER(15,2),
    tax_amount NUMBER(15,2),
    discount_amount NUMBER(15,2),
    shipping_cost NUMBER(15,2),
    currency VARCHAR2(3) DEFAULT 'USD',
    payment_terms VARCHAR2(100),
    shipping_address VARCHAR2(500),
    notes CLOB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (vendor_id) REFERENCES vendors(vendor_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (requested_by) REFERENCES employees(employee_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id)
);

-- 銷售訂單資料表
CREATE TABLE sales_orders (
    so_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    so_number VARCHAR2(20) UNIQUE NOT NULL,
    client_id NUMBER NOT NULL,
    organization_id NUMBER NOT NULL,
    sales_person_id NUMBER,
    order_date DATE NOT NULL,
    required_delivery_date DATE,
    status VARCHAR2(20) DEFAULT 'draft', -- 'draft' | 'confirmed' | 'processing' | 'shipped' | 'delivered' | 'cancelled'
    total_amount NUMBER(15,2),
    tax_amount NUMBER(15,2),
    discount_amount NUMBER(15,2),
    shipping_amount NUMBER(15,2),
    currency VARCHAR2(3) DEFAULT 'USD',
    payment_status VARCHAR2(20) DEFAULT 'pending',
    payment_terms VARCHAR2(100),
    shipping_address VARCHAR2(500),
    billing_address VARCHAR2(500),
    notes CLOB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (client_id) REFERENCES clients(client_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (sales_person_id) REFERENCES employees(employee_id)
);

-- 庫存項目資料表
CREATE TABLE inventory_items (
    item_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    item_code VARCHAR2(50) UNIQUE NOT NULL,
    name VARCHAR2(200) NOT NULL,
    description CLOB,
    category_id NUMBER,
    unit_of_measure VARCHAR2(20),
    unit_cost DECIMAL(15,4),
    standard_cost DECIMAL(15,4),
    list_price DECIMAL(15,2),
    minimum_stock_level NUMBER DEFAULT 0,
    maximum_stock_level NUMBER,
    reorder_point NUMBER DEFAULT 0,
    is_active CHAR(1) DEFAULT 'Y',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 庫存餘額資料表
CREATE TABLE inventory_balances (
    balance_id NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    item_id NUMBER NOT NULL,
    organization_id NUMBER NOT NULL,
    location_id NUMBER,
    quantity_on_hand NUMBER(15,3) DEFAULT 0,
    quantity_allocated NUMBER(15,3) DEFAULT 0,
    quantity_available NUMBER(15,3) DEFAULT 0,
    quantity_on_order NUMBER(15,3) DEFAULT 0,
    average_cost DECIMAL(15,4),
    last_count_date DATE,
    last_count_quantity NUMBER(15,3),
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (item_id) REFERENCES inventory_items(item_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (location_id) REFERENCES locations(location_id),
    UNIQUE(item_id, organization_id, location_id)
);

-- 建立企業資源規劃系統專用索引
CREATE INDEX idx_employees_org_dept ON employees(organization_id, department_id, is_active);
CREATE INDEX idx_projects_org_status ON projects(organization_id, status, planned_end_date);
CREATE INDEX idx_clients_relationship ON clients(relationship_manager_id, is_active, satisfaction_score DESC);
CREATE INDEX idx_journal_entries_period ON journal_entries(organization_id, period, posting_date DESC);
CREATE INDEX idx_purchase_orders_status ON purchase_orders(status, order_date DESC, total_amount DESC);
CREATE INDEX idx_sales_orders_status ON sales_orders(status, order_date DESC, total_amount DESC);
CREATE INDEX idx_inventory_low_stock ON inventory_balances(quantity_on_hand) WHERE quantity_on_hand <= reorder_point;
CREATE INDEX idx_financial_accounts_hierarchy ON financial_accounts(parent_account_id, level, account_type);
CREATE INDEX idx_employees_reporting ON employees(reports_to, is_active) WHERE is_active = 'Y';
CREATE INDEX idx_projects_performance ON projects(organization_id, profitability DESC, roi_percentage DESC) WHERE status = 'completed';
```

這個企業資源規劃系統的資料庫設計支援完整的企業營運管理，從組織架構、人力資源到財務會計、供應鏈和專案管理。設計考慮了企業級應用的複雜需求，包含多組織支援、財務合規性和營運效率優化。

---

## 21. Apache + Flask + MySQL - 環境監測數據平台

### MySQL 資料表設計

```sql
-- 監測站點資料表
CREATE TABLE monitoring_stations (
    id INT PRIMARY KEY AUTO_INCREMENT,
    station_code VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    location_name VARCHAR(200),
    latitude DECIMAL(10,8) NOT NULL,
    longitude DECIMAL(11,8) NOT NULL,
    elevation_meters DECIMAL(8,2),
    address VARCHAR(500),
    installation_date DATE NOT NULL,
    operational_status VARCHAR(20) DEFAULT 'active',
    station_type VARCHAR(50),
    coverage_radius_km DECIMAL(5,2),
    power_source VARCHAR(50),
    communication_type VARCHAR(50),
    data_transmission_interval INT DEFAULT 300,
    last_data_received TIMESTAMP NULL,
    last_maintenance_date DATE,
    next_maintenance_date DATE,
    is_public_data BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_stations_location (latitude, longitude),
    INDEX idx_stations_status (operational_status, last_data_received),
    INDEX idx_stations_maintenance (next_maintenance_date)
);

-- 感測器類型資料表
CREATE TABLE sensor_types (
    id INT PRIMARY KEY AUTO_INCREMENT,
    sensor_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(50) NOT NULL,
    measurement_unit VARCHAR(20) NOT NULL,
    measurement_range_min DECIMAL(15,6),
    measurement_range_max DECIMAL(15,6),
    accuracy DECIMAL(8,4),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_sensor_types_category (category, is_active)
);

-- 感測器設備資料表
CREATE TABLE sensors (
    id INT PRIMARY KEY AUTO_INCREMENT,
    sensor_code VARCHAR(50) UNIQUE NOT NULL,
    station_id INT NOT NULL,
    sensor_type_id INT NOT NULL,
    installation_date DATE NOT NULL,
    operational_status VARCHAR(20) DEFAULT 'active',
    last_calibration_date DATE,
    next_calibration_date DATE,
    battery_level DECIMAL(5,2),
    signal_strength DECIMAL(5,2),
    error_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (station_id) REFERENCES monitoring_stations(id) ON DELETE CASCADE,
    FOREIGN KEY (sensor_type_id) REFERENCES sensor_types(id),
    INDEX idx_sensors_station (station_id, operational_status),
    INDEX idx_sensors_calibration (next_calibration_date)
);

-- 環境測量數據資料表（時間序列）
CREATE TABLE environmental_measurements (
    id INT PRIMARY KEY AUTO_INCREMENT,
    sensor_id INT NOT NULL,
    station_id INT NOT NULL,
    measurement_timestamp TIMESTAMP NOT NULL,
    value DECIMAL(15,6) NOT NULL,
    unit VARCHAR(20) NOT NULL,
    quality_flag VARCHAR(20) DEFAULT 'good', -- 'good' | 'suspect' | 'bad'
    raw_value DECIMAL(15,6),
    processed_value DECIMAL(15,6),
    measurement_method VARCHAR(50), -- 'direct' | 'calculated' | 'averaged'
    environmental_conditions JSON, -- temperature, humidity, pressure at measurement time
    metadata JSON, -- additional measurement metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sensor_id) REFERENCES sensors(id),
    FOREIGN KEY (station_id) REFERENCES monitoring_stations(id),
    INDEX idx_measurements_sensor (sensor_id, measurement_timestamp DESC),
    INDEX idx_measurements_station (station_id, measurement_timestamp DESC),
    INDEX idx_measurements_timestamp (measurement_timestamp DESC),
    INDEX idx_measurements_value (value, measurement_timestamp DESC)
);

-- 數據品質檢查資料表
CREATE TABLE data_quality_checks (
    id INT PRIMARY KEY AUTO_INCREMENT,
    measurement_id INT NOT NULL,
    check_type VARCHAR(50) NOT NULL, -- 'range' | 'rate_of_change' | 'spike' | 'flatline' | 'comparison'
    check_result VARCHAR(20) NOT NULL, -- 'pass' | 'fail' | 'warning'
    expected_range_min DECIMAL(15,6),
    expected_range_max DECIMAL(15,6),
    actual_value DECIMAL(15,6),
    deviation_percentage DECIMAL(8,4),
    check_parameters JSON,
    is_auto_corrected BOOLEAN DEFAULT false,
    correction_applied DECIMAL(15,6),
    check_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (measurement_id) REFERENCES environmental_measurements(id) ON DELETE CASCADE,
    INDEX idx_quality_checks_measurement (measurement_id, check_type),
    INDEX idx_quality_checks_result (check_result, check_timestamp DESC)
);

-- 警報規則資料表
CREATE TABLE alert_rules (
    id INT PRIMARY KEY AUTO_INCREMENT,
    rule_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    rule_type VARCHAR(50) NOT NULL, -- 'threshold' | 'trend' | 'comparison' | 'custom'
    sensor_types JSON, -- applicable sensor types
    stations JSON, -- applicable stations, null for all
    conditions JSON NOT NULL, -- rule conditions
    actions JSON NOT NULL, -- actions to take when triggered
    severity VARCHAR(20) DEFAULT 'medium', -- 'low' | 'medium' | 'high' | 'critical'
    is_active BOOLEAN DEFAULT true,
    cooldown_minutes INT DEFAULT 60, -- minimum time between alerts
    last_triggered TIMESTAMP NULL,
    trigger_count INT DEFAULT 0,
    success_count INT DEFAULT 0,
    failure_count INT DEFAULT 0,
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_alert_rules_active (is_active, rule_type),
    INDEX idx_alert_rules_triggered (last_triggered DESC, trigger_count DESC)
);

-- 警報事件資料表
CREATE TABLE alert_events (
    id INT PRIMARY KEY AUTO_INCREMENT,
    rule_id INT NOT NULL,
    station_id INT NOT NULL,
    sensor_id INT,
    alert_type VARCHAR(50) NOT NULL,
    severity VARCHAR(20) NOT NULL,
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    trigger_value DECIMAL(15,6),
    threshold_value DECIMAL(15,6),
    trigger_condition VARCHAR(50), -- 'above' | 'below' | 'equals' | 'outside_range'
    status VARCHAR(20) DEFAULT 'active', -- 'active' | 'acknowledged' | 'resolved' | 'dismissed'
    acknowledged_by INT,
    acknowledged_at TIMESTAMP,
    resolved_at TIMESTAMP,
    resolution_notes TEXT,
    false_positive BOOLEAN DEFAULT false,
    related_events JSON, -- related alert event IDs
    notification_sent BOOLEAN DEFAULT false,
    notification_channels JSON,
    escalation_level INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (rule_id) REFERENCES alert_rules(id),
    FOREIGN KEY (station_id) REFERENCES monitoring_stations(id),
    FOREIGN KEY (sensor_id) REFERENCES sensors(id),
    FOREIGN KEY (acknowledged_by) REFERENCES users(id),
    INDEX idx_alert_events_station (station_id, created_at DESC),
    INDEX idx_alert_events_severity (severity, status, created_at DESC),
    INDEX idx_alert_events_status (status, created_at DESC)
);

-- 數據匯出任務資料表
CREATE TABLE data_export_jobs (
    id INT PRIMARY KEY AUTO_INCREMENT,
    job_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    stations JSON, -- stations to include
    sensor_types JSON, -- sensor types to include
    date_range_start DATETIME NOT NULL,
    date_range_end DATETIME NOT NULL,
    aggregation_interval VARCHAR(20), -- '1m' | '5m' | '15m' | '1h' | '1d'
    data_format VARCHAR(20) DEFAULT 'csv', -- 'csv' | 'json' | 'xlsx' | 'netcdf'
    include_quality_flags BOOLEAN DEFAULT true,
    include_metadata BOOLEAN DEFAULT false,
    compression VARCHAR(20), -- 'none' | 'gzip' | 'zip'
    destination_type VARCHAR(20), -- 'download' | 'email' | 'ftp' | 's3' | 'api'
    destination_config JSON, -- destination-specific configuration
    schedule_type VARCHAR(20), -- 'once' | 'daily' | 'weekly' | 'monthly'
    schedule_config JSON,
    status VARCHAR(20) DEFAULT 'pending', -- 'pending' | 'running' | 'completed' | 'failed' | 'cancelled'
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    file_size_mb DECIMAL(10,2),
    record_count BIGINT,
    download_url VARCHAR(500),
    download_expires_at TIMESTAMP,
    error_message TEXT,
    created_by INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (created_by) REFERENCES users(id),
    INDEX idx_export_jobs_status (status, created_at DESC),
    INDEX idx_export_jobs_schedule (schedule_type, created_at DESC)
);

-- 數據分析報告資料表
CREATE TABLE analysis_reports (
    id INT PRIMARY KEY AUTO_INCREMENT,
    report_code VARCHAR(50) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    report_type VARCHAR(50) NOT NULL, -- 'summary' | 'trend' | 'comparison' | 'compliance' | 'custom'
    stations JSON,
    sensor_types JSON,
    date_range_start DATE NOT NULL,
    date_range_end DATE NOT NULL,
    analysis_parameters JSON,
    results JSON NOT NULL,
    charts_data JSON,
    insights TEXT,
    recommendations TEXT,
    compliance_status VARCHAR(20), -- 'compliant' | 'non_compliant' | 'partial'
    regulatory_standards JSON, -- applicable standards
    status VARCHAR(20) DEFAULT 'completed', -- 'running' | 'completed' | 'failed'
    generated_by INT,
    generated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_public BOOLEAN DEFAULT false,
    view_count INT DEFAULT 0,
    download_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (generated_by) REFERENCES users(id),
    INDEX idx_reports_type (report_type, generated_at DESC),
    INDEX idx_reports_public (is_public, generated_at DESC)
);

-- 建立環境監測系統專用索引
CREATE INDEX idx_measurements_recent ON environmental_measurements(sensor_id, measurement_timestamp DESC) WHERE measurement_timestamp >= DATE_SUB(NOW(), INTERVAL 24 HOUR);
CREATE INDEX idx_measurements_range ON environmental_measurements(sensor_id, value, measurement_timestamp DESC) WHERE measurement_timestamp >= DATE_SUB(NOW(), INTERVAL 7 DAY);
CREATE INDEX idx_stations_operational ON monitoring_stations(operational_status, last_data_received DESC);
CREATE INDEX idx_sensors_health ON sensors(operational_status, battery_level, signal_strength);
CREATE INDEX idx_alert_events_active ON alert_events(status, created_at DESC) WHERE status = 'active';
CREATE INDEX idx_quality_checks_failures ON data_quality_checks(check_result, check_timestamp DESC) WHERE check_result IN ('fail', 'warning');
CREATE INDEX idx_export_jobs_scheduled ON data_export_jobs(schedule_type, created_at DESC) WHERE status IN ('pending', 'running');
CREATE INDEX idx_measurements_location_time ON environmental_measurements(station_id, measurement_timestamp DESC);
```

這個環境監測數據平台的資料庫設計支援完整的環境監測生命週期，從數據收集、品質控制到警報管理和報告生成。設計考慮了大規模時間序列數據處理需求，包含地理空間查詢和即時監測功能。

---

## 22. Nginx + Rails + MongoDB - 電競賽事管理平台

### MongoDB 文件結構設計

```javascript
// 電競遊戲集合
{
  _id: ObjectId,
  gameCode: String, // unique game identifier
  name: String,
  displayName: String,
  genre: String, // 'fps' | 'moba' | 'rts' | 'fighting' | 'sports' | 'racing'
  platform: String, // 'pc' | 'console' | 'mobile' | 'cross_platform'
  developer: String,
  publisher: String,
  releaseDate: Date,
  currentVersion: String,
  isActive: Boolean,
  supportedRegions: [String], // region codes
  ageRating: String, // 'everyone' | 'teen' | 'mature'
  gameModes: [{
    mode: String, // 'solo' | 'duo' | 'squad' | 'battle_royale' | 'ranked' | 'casual'
    name: String,
    maxPlayers: Number,
    minPlayers: Number,
    averageMatchDuration: Number // minutes
  }],
  statistics: {
    totalPlayers: Number,
    activePlayers: Number,
    totalMatches: Number,
    averageMatchDuration: Number
  },
  metadata: {
    steamAppId: Number,
    epicGameId: String,
    playstationId: String,
    xboxId: String,
    nintendoId: String
  },
  createdAt: Date,
  updatedAt: Date
}

// 賽事集合
{
  _id: ObjectId,
  tournamentCode: String, // unique tournament identifier
  name: String,
  shortName: String, // abbreviated name for displays
  description: String,
  gameId: ObjectId, // ref: games._id
  tournamentType: String, // 'league' | 'tournament' | 'cup' | 'championship' | 'friendly'
  format: String, // 'single_elimination' | 'double_elimination' | 'round_robin' | 'swiss' | 'groups_then_knockout'
  status: String, // 'upcoming' | 'registration_open' | 'registration_closed' | 'in_progress' | 'completed' | 'cancelled'
  maxTeams: Number,
  minTeamSize: Number,
  maxTeamSize: Number,
  entryFee: Number,
  currency: String,
  prizePool: {
    total: Number,
    currency: String,
    distribution: Object // placement-based distribution
  },
  schedule: {
    registrationStart: Date,
    registrationEnd: Date,
    startDate: Date,
    endDate: Date,
    timezone: String
  },
  location: {
    type: String, // 'online' | 'offline' | 'hybrid'
    venue: String,
    address: String,
    city: String,
    country: String,
    coordinates: {
      latitude: Number,
      longitude: Number
    }
  },
  rules: {
    gameVersion: String,
    allowedRegions: [String],
    ageRestrictions: String,
    equipmentRequirements: String,
    streamingRequirements: String,
    conductRules: String
  },
  sponsors: [{
    name: String,
    logo: String,
    website: String,
    tier: String // 'title' | 'presenting' | 'official' | 'supporting'
  }],
  streaming: {
    platform: String, // 'twitch' | 'youtube' | 'facebook' | 'custom'
    channel: String,
    isOfficialStream: Boolean,
    language: String,
    commentators: [String]
  },
  statistics: {
    registeredTeams: Number,
    totalMatches: Number,
    completedMatches: Number,
    totalViewers: Number,
    peakViewers: Number
  },
  isPublic: Boolean,
  createdBy: ObjectId,
  createdAt: Date,
  updatedAt: Date
}

// 隊伍集合
{
  _id: ObjectId,
  teamCode: String, // unique team identifier
  name: String,
  tag: String, // clan tag, e.g., "SK"
  logo: String,
  country: String,
  region: String,
  captainId: ObjectId, // ref: users._id
  players: [{
    userId: ObjectId, // ref: users._id
    ign: String, // in-game name
    role: String, // 'captain' | 'player' | 'substitute' | 'coach' | 'analyst'
    position: String, // 'top' | 'jungle' | 'mid' | 'adc' | 'support' | 'flex'
    joinDate: Date,
    isActive: Boolean
  }],
  roster: {
    maxSize: Number,
    currentSize: Number,
    substitutes: Number
  },
  statistics: {
    matchesPlayed: Number,
    wins: Number,
    losses: Number,
    winRate: Number,
    averagePlacement: Number,
    totalEarnings: Number
  },
  social: {
    website: String,
    twitter: String,
    instagram: String,
    youtube: String,
    discord: String
  },
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 比賽集合
{
  _id: ObjectId,
  matchCode: String, // unique match identifier
  tournamentId: ObjectId, // ref: tournaments._id
  round: String, // 'quarterfinal' | 'semifinal' | 'final' | 'round_1' | 'group_a'
  matchNumber: Number,
  status: String, // 'scheduled' | 'live' | 'completed' | 'cancelled' | 'postponed'
  format: String, // 'bo1' | 'bo3' | 'bo5' | 'bo7'
  teams: [{
    teamId: ObjectId, // ref: teams._id
    score: Number,
    isWinner: Boolean,
    players: [ObjectId] // player IDs for this match
  }],
  schedule: {
    scheduledDate: Date,
    actualStartTime: Date,
    actualEndTime: Date,
    timezone: String,
    estimatedDuration: Number // minutes
  },
  result: {
    winnerId: ObjectId, // winning team ID
    finalScore: String, // e.g., "3-1"
    duration: Number, // actual duration in minutes
    mvpPlayerId: ObjectId,
    highlights: [String] // URLs to highlight videos
  },
  streaming: {
    streamUrl: String,
    platform: String,
    viewers: {
      peak: Number,
      average: Number,
      total: Number
    },
    chatMessages: Number
  },
  statistics: {
    totalKills: Number,
    totalDeaths: Number,
    totalAssists: Number,
    gameDuration: Number,
    firstBloodTime: Number,
    teamFights: Number
  },
  maps: [{
    mapName: String,
    gameMode: String,
    duration: Number,
    team1Score: Number,
    team2Score: Number,
    isCompleted: Boolean
  }],
  commentary: {
    casters: [String],
    analyst: [String],
    language: String
  },
  isOfficial: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 玩家統計集合
{
  _id: ObjectId,
  userId: ObjectId, // ref: users._id
  gameId: ObjectId, // ref: games._id
  season: String, // current season identifier
  rank: String, // 'bronze' | 'silver' | 'gold' | 'platinum' | 'diamond' | 'master' | 'grandmaster'
  tier: Number, // rank tier/division
  lp: Number, // league points
  statistics: {
    matchesPlayed: Number,
    wins: Number,
    losses: Number,
    winRate: Number,
    averageKDA: Number,
    averageScore: Number,
    totalKills: Number,
    totalDeaths: Number,
    totalAssists: Number,
    csPerMinute: Number, // creep score per minute
    goldPerMinute: Number,
    damagePerMinute: Number,
    visionScorePerMinute: Number,
    firstBloodRate: Number,
    mvpRate: Number
  },
  achievements: [{
    achievementId: String,
    name: String,
    description: String,
    unlockedAt: Date,
    rarity: String // 'common' | 'rare' | 'epic' | 'legendary'
  }],
  lastUpdated: Date,
  createdAt: Date,
  updatedAt: Date
}

// 轉播平台整合集合
{
  _id: ObjectId,
  platform: String, // 'twitch' | 'youtube' | 'facebook' | 'discord'
  channelId: String,
  channelName: String,
  tournamentId: ObjectId, // ref: tournaments._id
  matchId: ObjectId, // ref: matches._id
  stream: {
    streamKey: String, // encrypted
    isLive: Boolean,
    startedAt: Date,
    endedAt: Date,
    viewerCount: {
      current: Number,
      peak: Number,
      average: Number
    },
    chatMessages: Number,
    donations: Number,
    subscriptions: Number
  },
  settings: {
    quality: String, // '720p' | '1080p' | '1440p' | '4k'
    bitrate: Number,
    fps: Number,
    autoRecord: Boolean,
    chatEnabled: Boolean
  },
  isActive: Boolean,
  createdAt: Date,
  updatedAt: Date
}

// 觀眾互動集合
{
  _id: ObjectId,
  matchId: ObjectId, // ref: matches._id
  userId: ObjectId, // ref: users._id
  interactionType: String, // 'chat_message' | 'prediction' | 'poll_vote' | 'donation' | 'subscription'
  content: String,
  metadata: Object, // interaction-specific data
  timestamp: Date,
  isVisible: Boolean, // for chat moderation
  moderatedBy: ObjectId,
  moderatedAt: Date,
  createdAt: Date
}

// 電競內容創作集合
{
  _id: ObjectId,
  contentType: String, // 'highlight' | 'analysis' | 'interview' | 'tutorial' | 'news'
  title: String,
  description: String,
  gameId: ObjectId, // ref: games._id
  tournamentId: ObjectId, // ref: tournaments._id
  matchId: ObjectId, // ref: matches._id
  creatorId: ObjectId, // ref: users._id
  video: {
    url: String,
    thumbnail: String,
    duration: Number, // seconds
    resolution: String,
    fileSize: Number
  },
  tags: [String],
  viewCount: Number,
  likeCount: Number,
  shareCount: Number,
  commentCount: Number,
  monetization: {
    isMonetized: Boolean,
    revenue: Number,
    adImpressions: Number
  },
  isPublic: Boolean,
  isApproved: Boolean,
  approvedBy: ObjectId,
  approvedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### 索引設計

```javascript
// 遊戲集合索引
db.games.createIndex({ gameCode: 1 }, { unique: true });
db.games.createIndex({ genre: 1, platform: 1, isActive: 1 });
db.games.createIndex({ name: "text", displayName: "text" });

// 賽事集合索引
db.tournaments.createIndex({ tournamentCode: 1 }, { unique: true });
db.tournaments.createIndex({ gameId: 1, status: 1, startDate: 1 });
db.tournaments.createIndex({ status: 1, startDate: -1 });
db.tournaments.createIndex({ "schedule.startDate": 1, status: 1 });

// 隊伍集合索引
db.teams.createIndex({ teamCode: 1 }, { unique: true });
db.teams.createIndex({ captainId: 1 });
db.teams.createIndex({ "players.userId": 1 });
db.teams.createIndex({ country: 1, isActive: 1 });

// 比賽集合索引
db.matches.createIndex({ matchCode: 1 }, { unique: true });
db.matches.createIndex({ tournamentId: 1, status: 1 });
db.matches.createIndex({ "teams.teamId": 1 });
db.matches.createIndex({ "schedule.scheduledDate": 1, status: 1 });

// 玩家統計索引
db.playerStats.createIndex(
  { userId: 1, gameId: 1, season: 1 },
  { unique: true }
);
db.playerStats.createIndex({ rank: 1, tier: -1, lp: -1 });
db.playerStats.createIndex({ "statistics.winRate": -1 });

// 轉播平台索引
db.streaming.createIndex({ platform: 1, channelId: 1 }, { unique: true });
db.streaming.createIndex({ tournamentId: 1, isActive: 1 });
db.streaming.createIndex({ "stream.isLive": 1, "stream.startedAt": -1 });

// 觀眾互動索引
db.interactions.createIndex({ matchId: 1, timestamp: -1 });
db.interactions.createIndex({ userId: 1, interactionType: 1 });
db.interactions.createIndex({ interactionType: 1, timestamp: -1 });

// 內容創作索引
db.content.createIndex({ contentType: 1, createdAt: -1 });
db.content.createIndex({ gameId: 1, tournamentId: 1 });
db.content.createIndex({ creatorId: 1, isPublic: 1 });
db.content.createIndex({ viewCount: -1, createdAt: -1 });
```

---

## 繼續為剩餘的 3 個專案提供詳細資料庫設計...

每個資料庫設計都根據專案的特定業務需求進行優化，包含適當的索引策略、關聯關係和效能考量。
