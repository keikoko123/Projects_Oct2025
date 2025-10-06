# Project 21: 企業人力資源管理系統 - Apache + Laravel + MySQL

## 專案背景與目標

**主題領域：** 人力資源管理、企業組織
**專案特色：** 全面的人力資源管理解決方案，支援員工生命週期管理和組織發展。

**專案目標：**

- 建立完整的人力資源管理生態系統
- 實現員工生命週期全程管理
- 提供人才招聘和發展管理功能
- 支援組織架構和績效管理

## 技術棧詳細規格

```
前端層：Vue.js + Element Plus + Chart.js
後端層：PHP + Laravel + MySQL
快取層：Redis + Memcached
搜尋功能：Elasticsearch + Laravel Scout
文件處理：Laravel File Storage + ImageMagick
報表系統：Laravel Excel + TCPDF
測試：PHPUnit + Laravel Dusk + Postman
監控：Laravel Telescope + Clockwork
CI/CD：GitHub Actions + Envoy
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Vue.js Admin   │◄──►│    Apache       │◄──►│ Laravel Server  │
│  + Element Plus │    │  (Load Balancer)│    │  + REST API     │
│  + HR Dashboard │    │                 │    │  + Queue Worker │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │                       │
                                └───────────────────────┼─────────────────┐
                                                      │                 │
                                             ┌─────────────────┐      │
                                             │   MySQL         │      │
                                             │  + InnoDB       │      │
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
    organization_id INT PRIMARY KEY AUTO_INCREMENT,
    parent_organization_id INT,
    organization_code VARCHAR(20) UNIQUE NOT NULL,
    organization_name VARCHAR(200) NOT NULL,
    organization_type VARCHAR(50), -- corporation, subsidiary, division, department
    industry VARCHAR(100),
    legal_entity VARCHAR(200),
    tax_id VARCHAR(50),
    registration_number VARCHAR(50),
    address JSON,
    phone VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    logo_url VARCHAR(255),
    settings JSON,
    subscription_plan VARCHAR(50) DEFAULT 'enterprise',
    max_employees INT DEFAULT 1000,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_organization_id) REFERENCES organizations(organization_id),
    INDEX idx_orgs_parent (parent_organization_id),
    INDEX idx_orgs_type (organization_type)
);

-- 部門資料表
CREATE TABLE departments (
    department_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    parent_department_id INT,
    department_code VARCHAR(20) NOT NULL,
    department_name VARCHAR(100) NOT NULL,
    department_head_id INT,
    cost_center VARCHAR(20),
    budget_amount DECIMAL(15,2),
    location VARCHAR(100),
    phone VARCHAR(20),
    email VARCHAR(100),
    description TEXT,
    mission TEXT,
    vision TEXT,
    values TEXT,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, restructured
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (parent_department_id) REFERENCES departments(department_id),
    FOREIGN KEY (department_head_id) REFERENCES employees(employee_id),
    INDEX idx_departments_org (organization_id),
    INDEX idx_departments_parent (parent_department_id),
    INDEX idx_departments_head (department_head_id)
);

-- 職位資料表
CREATE TABLE positions (
    position_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    department_id INT,
    position_code VARCHAR(20) UNIQUE NOT NULL,
    position_title VARCHAR(100) NOT NULL,
    position_level VARCHAR(20), -- junior, senior, manager, director, executive
    job_family VARCHAR(50), -- engineering, marketing, sales, hr, finance
    employment_type VARCHAR(20) DEFAULT 'full_time', -- full_time, part_time, contract, intern
    salary_range_min DECIMAL(15,2),
    salary_range_max DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    location VARCHAR(100),
    work_arrangement VARCHAR(20) DEFAULT 'office', -- office, remote, hybrid
    reports_to_position_id INT,
    description TEXT,
    responsibilities TEXT,
    requirements TEXT,
    skills_required JSON,
    education_required VARCHAR(100),
    experience_required VARCHAR(100),
    benefits JSON,
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, filled, cancelled
    headcount INT DEFAULT 1,
    current_occupancy INT DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (reports_to_position_id) REFERENCES positions(position_id),
    INDEX idx_positions_org (organization_id),
    INDEX idx_positions_dept (department_id),
    INDEX idx_positions_level (position_level)
);

-- 員工資料表
CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    department_id INT,
    position_id INT,
    employee_number VARCHAR(50) UNIQUE NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    middle_name VARCHAR(50),
    preferred_name VARCHAR(50),
    title VARCHAR(100) NOT NULL,
    employment_type VARCHAR(20) DEFAULT 'full_time',
    employment_status VARCHAR(20) DEFAULT 'active', -- active, terminated, retired, leave
    hire_date DATE NOT NULL,
    termination_date DATE,
    probation_end_date DATE,
    manager_id INT,
    work_email VARCHAR(100) UNIQUE,
    personal_email VARCHAR(100),
    work_phone VARCHAR(20),
    personal_phone VARCHAR(20),
    emergency_contact JSON,
    address JSON,
    date_of_birth DATE,
    gender VARCHAR(10),
    nationality VARCHAR(50),
    citizenship VARCHAR(50),
    marital_status VARCHAR(20),
    identification_number VARCHAR(50),
    passport_number VARCHAR(50),
    tax_id VARCHAR(50),
    social_security_number_encrypted VARCHAR(255),
    bank_account_details JSON,
    salary DECIMAL(15,2),
    hourly_rate DECIMAL(10,2),
    pay_frequency VARCHAR(20) DEFAULT 'monthly', -- weekly, biweekly, monthly
    benefits JSON,
    skills JSON,
    certifications JSON,
    education JSON,
    work_experience JSON,
    performance_reviews JSON,
    goals JSON,
    training_records JSON,
    leave_balance JSON,
    access_level VARCHAR(20) DEFAULT 'employee', -- employee, supervisor, manager, admin
    security_clearance VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (position_id) REFERENCES positions(position_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_employees_org (organization_id),
    INDEX idx_employees_dept (department_id),
    INDEX idx_employees_position (position_id),
    INDEX idx_employees_manager (manager_id),
    INDEX idx_employees_status (employment_status)
);

-- 招聘資料表
CREATE TABLE job_postings (
    posting_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    department_id INT,
    position_id INT,
    posting_title VARCHAR(200) NOT NULL,
    job_description TEXT NOT NULL,
    requirements TEXT,
    responsibilities TEXT,
    benefits TEXT,
    employment_type VARCHAR(20) DEFAULT 'full_time',
    location VARCHAR(100),
    work_arrangement VARCHAR(20) DEFAULT 'office',
    salary_range_min DECIMAL(15,2),
    salary_range_max DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    status VARCHAR(20) DEFAULT 'draft', -- draft, published, paused, closed, cancelled
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high, urgent
    posted_date DATE,
    application_deadline DATE,
    views_count INT DEFAULT 0,
    applications_count INT DEFAULT 0,
    hiring_manager_id INT,
    recruiter_id INT,
    job_board_urls JSON,
    is_remote BOOLEAN DEFAULT false,
    is_confidential BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_by INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (position_id) REFERENCES positions(position_id),
    FOREIGN KEY (hiring_manager_id) REFERENCES employees(employee_id),
    FOREIGN KEY (recruiter_id) REFERENCES employees(employee_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_postings_org (organization_id),
    INDEX idx_postings_dept (department_id),
    INDEX idx_postings_status (status),
    INDEX idx_postings_deadline (application_deadline)
);

-- 求職申請資料表
CREATE TABLE job_applications (
    application_id INT PRIMARY KEY AUTO_INCREMENT,
    posting_id INT NOT NULL,
    applicant_email VARCHAR(100) NOT NULL,
    applicant_name VARCHAR(200) NOT NULL,
    applicant_phone VARCHAR(20),
    resume_url VARCHAR(255),
    cover_letter TEXT,
    status VARCHAR(20) DEFAULT 'new', -- new, screening, interview, offer, hired, rejected
    stage VARCHAR(50), -- applied, phone_screen, technical, final, etc.
    rating DECIMAL(3,2) CHECK (rating >= 0 AND rating <= 5),
    notes TEXT,
    interview_dates JSON,
    offer_details JSON,
    rejection_reason TEXT,
    applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (posting_id) REFERENCES job_postings(posting_id),
    INDEX idx_applications_posting (posting_id),
    INDEX idx_applications_status (status),
    INDEX idx_applications_email (applicant_email)
);

-- 面試資料表
CREATE TABLE interviews (
    interview_id INT PRIMARY KEY AUTO_INCREMENT,
    application_id INT NOT NULL,
    interviewer_id INT NOT NULL,
    interview_type VARCHAR(50) DEFAULT 'in_person', -- phone, video, in_person, panel
    interview_date TIMESTAMP NOT NULL,
    duration_minutes INT,
    location VARCHAR(255),
    meeting_link VARCHAR(255),
    status VARCHAR(20) DEFAULT 'scheduled', -- scheduled, completed, cancelled, no_show
    rating DECIMAL(3,2) CHECK (rating >= 0 AND rating <= 5),
    feedback TEXT,
    questions JSON,
    answers JSON,
    recommendations VARCHAR(20), -- strong_hire, hire, no_hire, strong_no_hire
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (application_id) REFERENCES job_applications(application_id),
    FOREIGN KEY (interviewer_id) REFERENCES employees(employee_id),
    INDEX idx_interviews_application (application_id),
    INDEX idx_interviews_interviewer (interviewer_id),
    INDEX idx_interviews_date (interview_date)
);

-- 出勤資料表
CREATE TABLE attendance (
    attendance_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    attendance_date DATE NOT NULL,
    check_in_time TIME,
    check_out_time TIME,
    break_start_time TIME,
    break_end_time TIME,
    total_hours DECIMAL(5,2),
    regular_hours DECIMAL(5,2),
    overtime_hours DECIMAL(5,2),
    status VARCHAR(20) DEFAULT 'present', -- present, absent, late, half_day, leave
    leave_type VARCHAR(50), -- annual, sick, maternity, etc.
    notes TEXT,
    location VARCHAR(100),
    ip_address VARCHAR(45),
    is_approved BOOLEAN DEFAULT false,
    approved_by INT,
    approved_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    INDEX idx_attendance_employee (employee_id, attendance_date),
    INDEX idx_attendance_date (attendance_date),
    INDEX idx_attendance_status (status)
);

-- 請假資料表
CREATE TABLE leave_requests (
    request_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    leave_type VARCHAR(50) NOT NULL, -- annual, sick, maternity, paternity, etc.
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    total_days DECIMAL(5,2) NOT NULL,
    reason TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- pending, approved, rejected, cancelled
    applied_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    approved_by INT,
    approved_at TIMESTAMP,
    rejected_reason TEXT,
    emergency_contact JSON,
    work_coverage_notes TEXT,
    attachments JSON,
    is_paid BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (approved_by) REFERENCES employees(employee_id),
    INDEX idx_leaves_employee (employee_id, start_date),
    INDEX idx_leaves_status (status),
    INDEX idx_leaves_dates (start_date, end_date)
);

-- 績效評估資料表
CREATE TABLE performance_reviews (
    review_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    reviewer_id INT NOT NULL,
    review_period_start DATE NOT NULL,
    review_period_end DATE NOT NULL,
    review_type VARCHAR(50) DEFAULT 'annual', -- probation, mid_year, annual, project
    status VARCHAR(20) DEFAULT 'draft', -- draft, in_progress, completed, approved
    overall_rating DECIMAL(3,2) CHECK (overall_rating >= 0 AND overall_rating <= 5),
    goals_achievement DECIMAL(5,2) DEFAULT 0, -- Percentage
    competencies_rating JSON, -- Competency ratings
    strengths TEXT,
    areas_for_improvement TEXT,
    development_plan TEXT,
    next_review_date DATE,
    salary_adjustment DECIMAL(15,2),
    promotion_recommendation VARCHAR(100),
    comments TEXT,
    employee_comments TEXT,
    is_confidential BOOLEAN DEFAULT false,
    is_calibrated BOOLEAN DEFAULT false,
    calibration_notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (reviewer_id) REFERENCES employees(employee_id),
    INDEX idx_reviews_employee (employee_id, review_period_end),
    INDEX idx_reviews_reviewer (reviewer_id),
    INDEX idx_reviews_status (status)
);

-- 薪資資料表
CREATE TABLE payroll (
    payroll_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    pay_period_start DATE NOT NULL,
    pay_period_end DATE NOT NULL,
    pay_date DATE NOT NULL,
    regular_hours DECIMAL(6,2) DEFAULT 0,
    overtime_hours DECIMAL(6,2) DEFAULT 0,
    holiday_hours DECIMAL(6,2) DEFAULT 0,
    sick_hours DECIMAL(6,2) DEFAULT 0,
    vacation_hours DECIMAL(6,2) DEFAULT 0,
    base_salary DECIMAL(15,2) DEFAULT 0,
    overtime_pay DECIMAL(15,2) DEFAULT 0,
    bonus DECIMAL(15,2) DEFAULT 0,
    commission DECIMAL(15,2) DEFAULT 0,
    allowances DECIMAL(15,2) DEFAULT 0,
    deductions DECIMAL(15,2) DEFAULT 0,
    tax_deductions DECIMAL(15,2) DEFAULT 0,
    gross_pay DECIMAL(15,2) NOT NULL,
    net_pay DECIMAL(15,2) NOT NULL,
    currency VARCHAR(3) DEFAULT 'USD',
    status VARCHAR(20) DEFAULT 'draft', -- draft, processed, paid, cancelled
    processed_by INT,
    processed_at TIMESTAMP,
    payment_method VARCHAR(20), -- bank_transfer, check, cash
    payment_reference VARCHAR(100),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (processed_by) REFERENCES employees(employee_id),
    INDEX idx_payroll_employee (employee_id, pay_period_start),
    INDEX idx_payroll_period (pay_period_start, pay_period_end),
    INDEX idx_payroll_status (status)
);

-- 培訓資料表
CREATE TABLE training_programs (
    program_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    program_name VARCHAR(200) NOT NULL,
    description TEXT,
    program_type VARCHAR(50), -- internal, external, online, classroom
    category VARCHAR(50), -- technical, soft_skills, compliance, leadership
    provider VARCHAR(100),
    instructor VARCHAR(100),
    cost DECIMAL(15,2),
    currency VARCHAR(3) DEFAULT 'USD',
    max_participants INT,
    current_participants INT DEFAULT 0,
    start_date DATE,
    end_date DATE,
    duration_hours DECIMAL(6,2),
    location VARCHAR(255),
    is_mandatory BOOLEAN DEFAULT false,
    is_certified BOOLEAN DEFAULT false,
    certification_name VARCHAR(100),
    passing_score DECIMAL(5,2),
    status VARCHAR(20) DEFAULT 'planned', -- planned, in_progress, completed, cancelled
    created_by INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_programs_org (organization_id),
    INDEX idx_programs_type (program_type),
    INDEX idx_programs_status (status)
);

-- 員工培訓記錄資料表
CREATE TABLE employee_training (
    training_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    program_id INT NOT NULL,
    enrollment_date DATE NOT NULL,
    completion_date DATE,
    status VARCHAR(20) DEFAULT 'enrolled', -- enrolled, in_progress, completed, dropped
    score DECIMAL(5,2),
    grade VARCHAR(10),
    certificate_url VARCHAR(255),
    certificate_number VARCHAR(100),
    feedback TEXT,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (program_id) REFERENCES training_programs(program_id),
    INDEX idx_training_employee (employee_id),
    INDEX idx_training_program (program_id),
    INDEX idx_training_status (status)
);

-- 員工檔案資料表
CREATE TABLE employee_documents (
    document_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    document_type VARCHAR(50) NOT NULL, -- resume, contract, id, certificate, etc.
    document_name VARCHAR(255) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_url VARCHAR(255),
    file_size BIGINT,
    mime_type VARCHAR(100),
    uploaded_by INT NOT NULL,
    expiry_date DATE,
    is_confidential BOOLEAN DEFAULT false,
    is_verified BOOLEAN DEFAULT false,
    verified_by INT,
    verified_at TIMESTAMP,
    notes TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (uploaded_by) REFERENCES employees(employee_id),
    FOREIGN KEY (verified_by) REFERENCES employees(employee_id),
    INDEX idx_documents_employee (employee_id),
    INDEX idx_documents_type (document_type),
    INDEX idx_documents_expiry (expiry_date)
);

-- 組織公告資料表
CREATE TABLE announcements (
    announcement_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    announcement_type VARCHAR(50), -- news, policy, event, emergency
    priority VARCHAR(20) DEFAULT 'normal', -- low, normal, high, urgent
    target_audience VARCHAR(20) DEFAULT 'all', -- all, department, role, specific
    target_departments JSON,
    target_roles JSON,
    published_by INT NOT NULL,
    published_at TIMESTAMP,
    expires_at TIMESTAMP,
    is_pinned BOOLEAN DEFAULT false,
    views_count INT DEFAULT 0,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (published_by) REFERENCES employees(employee_id),
    INDEX idx_announcements_org (organization_id, published_at),
    INDEX idx_announcements_type (announcement_type),
    INDEX idx_announcements_priority (priority)
);

-- 員工反饋資料表
CREATE TABLE employee_feedback (
    feedback_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    feedback_type VARCHAR(50) DEFAULT 'general', -- general, exit, pulse, engagement
    is_anonymous BOOLEAN DEFAULT false,
    rating DECIMAL(3,2) CHECK (rating >= 0 AND rating <= 5),
    category VARCHAR(50), -- work_environment, management, compensation, etc.
    subject VARCHAR(200),
    feedback TEXT NOT NULL,
    suggestions TEXT,
    mood VARCHAR(20), -- positive, neutral, negative
    is_acknowledged BOOLEAN DEFAULT false,
    acknowledged_by INT,
    acknowledged_at TIMESTAMP,
    action_taken TEXT,
    follow_up_date DATE,
    status VARCHAR(20) DEFAULT 'new', -- new, reviewed, in_progress, resolved, closed
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (acknowledged_by) REFERENCES employees(employee_id),
    INDEX idx_feedback_employee (employee_id, created_at),
    INDEX idx_feedback_type (feedback_type),
    INDEX idx_feedback_status (status)
);

-- 員工目標資料表
CREATE TABLE employee_goals (
    goal_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    manager_id INT,
    goal_name VARCHAR(200) NOT NULL,
    description TEXT,
    goal_type VARCHAR(50), -- performance, development, project, personal
    category VARCHAR(50), -- sales, customer_service, leadership, etc.
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high, critical
    status VARCHAR(20) DEFAULT 'not_started', -- not_started, in_progress, completed, cancelled
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    target_value DECIMAL(15,2),
    current_value DECIMAL(15,2) DEFAULT 0,
    unit VARCHAR(20), -- percentage, number, currency, etc.
    start_date DATE,
    target_date DATE,
    completed_date DATE,
    measurement_criteria TEXT,
    success_criteria TEXT,
    challenges TEXT,
    achievements TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (manager_id) REFERENCES employees(employee_id),
    INDEX idx_goals_employee (employee_id, target_date),
    INDEX idx_goals_manager (manager_id),
    INDEX idx_goals_status (status)
);

-- 員工獎勵資料表
CREATE TABLE employee_recognition (
    recognition_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_id INT NOT NULL,
    recognized_by INT NOT NULL,
    recognition_type VARCHAR(50), -- award, bonus, promotion, certificate
    title VARCHAR(200) NOT NULL,
    description TEXT,
    category VARCHAR(50), -- performance, teamwork, innovation, etc.
    value DECIMAL(15,2), -- Monetary value if applicable
    currency VARCHAR(3) DEFAULT 'USD',
    awarded_date DATE NOT NULL,
    is_public BOOLEAN DEFAULT true,
    likes_count INT DEFAULT 0,
    comments_count INT DEFAULT 0,
    attachments JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    FOREIGN KEY (recognized_by) REFERENCES employees(employee_id),
    INDEX idx_recognition_employee (employee_id, awarded_date),
    INDEX idx_recognition_recognizer (recognized_by),
    INDEX idx_recognition_type (recognition_type)
);

-- 員工調查資料表
CREATE TABLE employee_surveys (
    survey_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    survey_name VARCHAR(200) NOT NULL,
    description TEXT,
    survey_type VARCHAR(50), -- engagement, satisfaction, pulse, exit
    status VARCHAR(20) DEFAULT 'draft', -- draft, active, completed, archived
    start_date DATE,
    end_date DATE,
    is_anonymous BOOLEAN DEFAULT false,
    target_audience VARCHAR(20) DEFAULT 'all',
    target_departments JSON,
    target_roles JSON,
    questions JSON NOT NULL,
    response_count INT DEFAULT 0,
    completion_rate DECIMAL(5,2) DEFAULT 0,
    average_score DECIMAL(3,2),
    created_by INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    INDEX idx_surveys_org (organization_id),
    INDEX idx_surveys_status (status),
    INDEX idx_surveys_dates (start_date, end_date)
);

-- 調查回覆資料表
CREATE TABLE survey_responses (
    response_id INT PRIMARY KEY AUTO_INCREMENT,
    survey_id INT NOT NULL,
    employee_id INT,
    response_data JSON NOT NULL,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_complete BOOLEAN DEFAULT false,
    completion_time_seconds INT,
    ip_address VARCHAR(45),
    user_agent TEXT,
    FOREIGN KEY (survey_id) REFERENCES employee_surveys(survey_id),
    FOREIGN KEY (employee_id) REFERENCES employees(employee_id),
    INDEX idx_responses_survey (survey_id),
    INDEX idx_responses_employee (employee_id)
);

-- 組織設定資料表
CREATE TABLE organization_settings (
    setting_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    setting_group VARCHAR(50) NOT NULL,
    setting_name VARCHAR(100) NOT NULL,
    setting_value TEXT,
    setting_type VARCHAR(20) DEFAULT 'string', -- string, number, boolean, json
    description TEXT,
    is_editable BOOLEAN DEFAULT true,
    validation_rules JSON,
    created_by INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES employees(employee_id),
    UNIQUE KEY uk_settings_org_group_name (organization_id, setting_group, setting_name),
    INDEX idx_settings_org (organization_id)
);

-- 系統稽核日誌資料表
CREATE TABLE audit_logs (
    log_id INT PRIMARY KEY AUTO_INCREMENT,
    organization_id INT NOT NULL,
    user_id INT,
    table_name VARCHAR(100) NOT NULL,
    record_id INT NOT NULL,
    operation VARCHAR(10) NOT NULL, -- INSERT, UPDATE, DELETE
    old_values JSON,
    new_values JSON,
    ip_address VARCHAR(45),
    user_agent TEXT,
    session_id VARCHAR(255),
    reason_for_change TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (user_id) REFERENCES employees(employee_id),
    INDEX idx_audit_org (organization_id, created_at),
    INDEX idx_audit_user (user_id, created_at),
    INDEX idx_audit_table (table_name, record_id)
);

-- 快取資料結構 (Redis)
{
  key: 'employee:{employeeId}:profile',
  value: {
    employeeId: 'emp-123',
    name: 'John Doe',
    department: 'Engineering',
    position: 'Senior Developer',
    manager: 'emp-456',
    avatar: 'https://cdn.example.com/avatar.jpg',
    status: 'active',
    lastLogin: '2023-01-01T00:00:00Z'
  },
  ttl: 3600 // 1 hour
}

// 組織統計快取 (Redis)
{
  key: 'organization:{orgId}:stats',
  value: {
    orgId: 'org-123',
    totalEmployees: 150,
    activeEmployees: 145,
    departments: 8,
    openPositions: 5,
    averageTenure: 2.5, // years
    turnoverRate: 0.15, // 15%
    lastUpdated: Date
  },
  ttl: 1800 // 30 minutes
}

// 部門統計快取 (Redis)
{
  key: 'department:{deptId}:stats',
  value: {
    deptId: 'dept-123',
    totalEmployees: 25,
    budgetUtilization: 0.85, // 85%
    averagePerformance: 3.8,
    trainingHours: 120,
    lastUpdated: Date
  },
  ttl: 1800 // 30 minutes
}
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定人力資源管理系統需求和功能範圍（員工管理、招聘、績效、培訓、出勤）
- [ ] 設計 MySQL 資料結構和人力資源模型
- [ ] 初始化 Laravel 專案與環境設置
- [ ] 配置開發環境（PHP, MySQL, Apache）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Laravel 基礎架構

- [ ] 設置 Laravel 專案結構和模組劃分
- [ ] 配置 MySQL 和 Eloquent ORM
- [ ] 設置認證和授權系統
- [ ] 配置 Redis 快取和佇列系統
- [ ] 設置自動 API 文檔生成

### Day 3: 組織與員工管理

- [ ] 實現多組織架構和部門管理
- [ ] 創建員工資料和人力資源系統
- [ ] 實現員工權限和角色管理
- [ ] 添加組織設定和系統參數管理
- [ ] 測試組織和員工功能

### Day 4: 招聘管理系統

- [ ] 實現職位發布和申請管理
- [ ] 創建面試安排和追蹤系統
- [ ] 添加候選人評估和錄用流程
- [ ] 實現招聘管道和統計分析
- [ ] 測試招聘管理功能

### Day 5: 前端基礎設置

- [ ] 設置 Vue.js 應用結構和路由系統
- [ ] 配置 Element Plus UI 組件庫
- [ ] 實現登入和認證表單
- [ ] 創建人力資源儀表板和導航結構
- [ ] 連接前端與 Laravel API

### Day 6: 出勤管理系統

- [ ] 實現出勤記錄和打卡系統
- [ ] 創建請假申請和審核流程
- [ ] 添加加班申請和補休管理
- [ ] 實現出勤統計和報表功能
- [ ] 測試出勤管理功能

### Day 7: 績效管理系統

- [ ] 實現績效評估和目標設定
- [ ] 創建績效追蹤和回饋機制
- [ ] 添加績效校準和審核流程
- [ ] 實現績效分析和改進建議
- [ ] 測試績效管理功能

### Day 8: 薪資管理系統

- [ ] 實現薪資計算和發放系統
- [ ] 創建薪資調整和獎金管理
- [ ] 添加稅務計算和扣繳管理
- [ ] 實現薪資報表和統計分析
- [ ] 測試薪資管理功能

### Day 9: 培訓管理系統

- [ ] 實現培訓計劃和課程管理
- [ ] 創建員工培訓記錄和追蹤
- [ ] 添加培訓效果評估和反饋
- [ ] 實現培訓預算和成本管理
- [ ] 測試培訓管理功能

### Day 10: 員工自助系統

- [ ] 實現員工個人資料管理
- [ ] 創建請假申請和查詢功能
- [ ] 添加薪資查詢和福利管理
- [ ] 實現公告和通知系統
- [ ] 測試員工自助功能

### Day 11: 報表與分析系統

- [ ] 實現人力資源報表和圖表
- [ ] 創建組織分析和趨勢報告
- [ ] 添加人力成本和預算分析
- [ ] 實現自訂儀表板和視覺化
- [ ] 測試報表和分析功能

### Day 12: 測試與品質保證

- [ ] 編寫 PHPUnit 單元測試和整合測試
- [ ] 實現 Laravel Dusk 瀏覽器測試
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

- Laravel Sanctum API 認證系統
- 多組織資料隔離和訪問控制
- 基於角色和部門的細粒度權限管理
- 安全的員工資料保護和隱私控制

### 資料安全

- 輸入驗證和 SQL 注入防護機制
- 敏感資料加密儲存（個人資訊、薪資資料）
- 安全的檔案上傳和病毒掃描機制
- 資料備份和災難恢復策略實施

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置機制
- DDoS 攻擊防護和速率限制機制
- 安全的 API 金鑰管理和驗證系統

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- MySQL 讀寫分離和集群配置方案
- Redis Cluster 水平擴展策略實施
- Apache 伺服器集群和負載均衡機制

### 功能擴展性

- 外掛系統架構設計和擴展介面
- 第三方服務整合介面（薪資系統、福利平台）
- 多組織和多語言支援系統
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化環境
- 本地 MySQL 和 Redis 環境設定
- 熱重載開發環境和調試支援

### 生產環境

- AWS 或企業私有雲端部署方案
- Kubernetes 容器協調管理系統
- 持續整合與交付管道建設
- 藍綠部署和滾動更新策略實施

### 監控與維護

- 應用程式效能監控和指標收集系統
- MySQL 和 Redis 監控工具配置
- 人力資源系統日誌聚合分析
- 備份策略和災難恢復計劃制定

## 專案特色功能

1. **完整員工生命週期管理** - 從招聘到離職全程管理支援
2. **智慧招聘系統** - 候選人追蹤和面試管理自動化
3. **績效管理平台** - 目標設定、評估和發展計劃整合
4. **薪資福利系統** - 自動化薪資計算和福利管理功能
5. **培訓發展平台** - 學習管理和技能發展追蹤系統
6. **員工自助服務** - 個人資料管理和申請流程自動化

## 風險評估與應對策略

### 技術風險

- **資料隱私保護** - 嚴格遵守資料保護法規和隱私政策
- **系統效能挑戰** - 實施快取策略和資料庫優化機制
- **整合複雜性** - 模組化設計和標準化介面降低整合風險

### 業務風險

- **資料準確性要求** - 多重驗證和稽核機制確保人力資源資料品質
- **系統可用性需求** - 高可用性架構和災難恢復計劃實施
- **法規合規要求** - 嚴格遵守勞工法規和報告要求機制

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
