# Project 20: 專案管理平台 - Nginx + Vue.js + PostgreSQL

## 專案背景與目標

**主題領域：** 專案管理、團隊協作
**專案特色：** 現代化專案管理平台，支援敏捷開發、資源分配和進度追蹤。

**專案目標：**

- 建立全方位的專案管理生態系統
- 實現敏捷開發方法論支援
- 提供資源管理和時間追蹤功能
- 支援跨團隊和跨組織協作

## 技術棧詳細規格

```
前端層：Vue.js + Vuex + Element Plus + Chart.js
後端層：Node.js + Express + Socket.io
資料層：PostgreSQL + Redis (Session/Cache)
即時通訊：Socket.io + WebRTC
文件處理：Multer + Sharp
報表系統：Chart.js + ExcelJS
測試：Jest + Vue Test Utils + Cypress
監控：Prometheus + Grafana + Sentry
CI/CD：GitHub Actions + Docker
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Vue.js Admin   │◄──►│     Nginx       │◄──►│ Express Server  │
│  + Vuex Store   │    │  (Load Balancer)│    │  + Socket.io    │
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
    subscription_plan VARCHAR(50) DEFAULT 'premium',
    max_users INTEGER DEFAULT 500,
    max_projects INTEGER DEFAULT 100,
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
    skills JSONB, -- Array of skills and competencies
    hourly_rate DECIMAL(10,2),
    role VARCHAR(20) DEFAULT 'member', -- admin, manager, member, viewer
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, pending
    email_verified BOOLEAN DEFAULT false,
    phone_verified BOOLEAN DEFAULT false,
    two_factor_enabled BOOLEAN DEFAULT false,
    two_factor_secret VARCHAR(100),
    last_login_at TIMESTAMP,
    preferences JSONB,
    notification_settings JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_users_org (organization_id),
    INDEX idx_users_email (email),
    INDEX idx_users_role (role),
    INDEX idx_users_status (status)
);

-- 專案資料表
CREATE TABLE projects (
    project_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    project_key VARCHAR(10) UNIQUE NOT NULL, -- PROJ, DEV, etc.
    project_name VARCHAR(200) NOT NULL,
    description TEXT,
    project_type VARCHAR(50), -- software, marketing, research, etc.
    status VARCHAR(20) DEFAULT 'active', -- planning, active, on_hold, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high, critical
    start_date DATE,
    end_date DATE,
    completed_at TIMESTAMP,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    owner_id INTEGER NOT NULL,
    project_manager_id INTEGER,
    team_lead_id INTEGER,
    budget DECIMAL(15,2),
    spent_amount DECIMAL(15,2) DEFAULT 0,
    estimated_hours DECIMAL(10,2),
    actual_hours DECIMAL(10,2) DEFAULT 0,
    color VARCHAR(7), -- Hex color for UI
    icon VARCHAR(50),
    visibility VARCHAR(20) DEFAULT 'private', -- public, private, workspace
    template_id INTEGER, -- Reference to template project
    settings JSONB,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (owner_id) REFERENCES users(user_id),
    FOREIGN KEY (project_manager_id) REFERENCES users(user_id),
    FOREIGN KEY (team_lead_id) REFERENCES users(user_id),
    FOREIGN KEY (template_id) REFERENCES projects(project_id),
    INDEX idx_projects_org (organization_id),
    INDEX idx_projects_owner (owner_id),
    INDEX idx_projects_status (status),
    INDEX idx_projects_key (project_key)
);

-- 專案成員資料表
CREATE TABLE project_members (
    member_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    role VARCHAR(20) DEFAULT 'member', -- owner, admin, member, viewer
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    invited_by INTEGER,
    hourly_rate DECIMAL(10,2),
    allocation_percentage DECIMAL(5,2) DEFAULT 100, -- Resource allocation %
    is_active BOOLEAN DEFAULT true,
    permissions JSONB,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (invited_by) REFERENCES users(user_id),
    UNIQUE KEY uk_project_members (project_id, user_id),
    INDEX idx_members_project (project_id),
    INDEX idx_members_user (user_id)
);

-- 史詩資料表 (Epic)
CREATE TABLE epics (
    epic_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    epic_key VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'open', -- open, in_progress, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium',
    assignee_id INTEGER,
    reporter_id INTEGER,
    start_date DATE,
    end_date DATE,
    completed_at TIMESTAMP,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    story_points INTEGER,
    business_value INTEGER,
    color VARCHAR(7),
    labels JSONB,
    attachments JSONB,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (assignee_id) REFERENCES users(user_id),
    FOREIGN KEY (reporter_id) REFERENCES users(user_id),
    INDEX idx_epics_project (project_id),
    INDEX idx_epics_assignee (assignee_id),
    INDEX idx_epics_status (status)
);

-- 故事資料表 (User Story)
CREATE TABLE user_stories (
    story_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    epic_id INTEGER,
    story_key VARCHAR(20) UNIQUE NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    story_type VARCHAR(20) DEFAULT 'story', -- story, bug, task, spike
    status VARCHAR(20) DEFAULT 'open', -- open, in_progress, in_review, done, cancelled
    priority VARCHAR(20) DEFAULT 'medium',
    assignee_id INTEGER,
    reporter_id INTEGER,
    reviewer_id INTEGER,
    sprint_id INTEGER,
    story_points INTEGER,
    business_value INTEGER,
    acceptance_criteria TEXT,
    definition_of_done TEXT,
    labels JSONB,
    attachments JSONB,
    parent_story_id INTEGER, -- For sub-tasks
    depends_on JSONB, -- Array of story IDs this depends on
    blocks JSONB, -- Array of story IDs this blocks
    time_tracking JSONB,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (epic_id) REFERENCES epics(epic_id),
    FOREIGN KEY (assignee_id) REFERENCES users(user_id),
    FOREIGN KEY (reporter_id) REFERENCES users(user_id),
    FOREIGN KEY (reviewer_id) REFERENCES users(user_id),
    FOREIGN KEY (sprint_id) REFERENCES sprints(sprint_id),
    FOREIGN KEY (parent_story_id) REFERENCES user_stories(story_id),
    INDEX idx_stories_project (project_id),
    INDEX idx_stories_epic (epic_id),
    INDEX idx_stories_assignee (assignee_id),
    INDEX idx_stories_sprint (sprint_id),
    INDEX idx_stories_status (status)
);

-- 衝刺資料表 (Sprint)
CREATE TABLE sprints (
    sprint_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    sprint_name VARCHAR(100) NOT NULL,
    sprint_goal TEXT,
    status VARCHAR(20) DEFAULT 'planned', -- planned, active, completed, cancelled
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    completed_at TIMESTAMP,
    planned_story_points INTEGER DEFAULT 0,
    completed_story_points INTEGER DEFAULT 0,
    total_stories INTEGER DEFAULT 0,
    completed_stories INTEGER DEFAULT 0,
    velocity DECIMAL(8,2), -- Average story points per sprint
    capacity_hours DECIMAL(8,2), -- Total team capacity in hours
    available_hours DECIMAL(8,2), -- Remaining capacity
    retrospective TEXT, -- Sprint retrospective notes
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_sprints_project (project_id),
    INDEX idx_sprints_status (status),
    INDEX idx_sprints_dates (start_date, end_date)
);

-- 任務資料表 (Task)
CREATE TABLE tasks (
    task_id SERIAL PRIMARY KEY,
    story_id INTEGER NOT NULL,
    task_name VARCHAR(200) NOT NULL,
    description TEXT,
    task_type VARCHAR(20) DEFAULT 'development', -- development, testing, design, documentation
    status VARCHAR(20) DEFAULT 'todo', -- todo, in_progress, in_review, done
    priority VARCHAR(20) DEFAULT 'medium',
    assignee_id INTEGER,
    reporter_id INTEGER,
    estimated_hours DECIMAL(8,2),
    actual_hours DECIMAL(8,2) DEFAULT 0,
    remaining_hours DECIMAL(8,2),
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    due_date TIMESTAMP,
    labels JSONB,
    attachments JSONB,
    checklist JSONB, -- Sub-tasks checklist
    time_entries JSONB, -- Time tracking entries
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (story_id) REFERENCES user_stories(story_id),
    FOREIGN KEY (assignee_id) REFERENCES users(user_id),
    FOREIGN KEY (reporter_id) REFERENCES users(user_id),
    INDEX idx_tasks_story (story_id),
    INDEX idx_tasks_assignee (assignee_id),
    INDEX idx_tasks_status (status)
);

-- 時間追蹤資料表
CREATE TABLE time_tracking (
    tracking_id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    task_id INTEGER,
    story_id INTEGER,
    project_id INTEGER NOT NULL,
    description TEXT,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    duration_minutes INTEGER,
    is_billable BOOLEAN DEFAULT false,
    hourly_rate DECIMAL(10,2),
    total_amount DECIMAL(15,2),
    work_type VARCHAR(50), -- development, testing, meeting, etc.
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (task_id) REFERENCES tasks(task_id),
    FOREIGN KEY (story_id) REFERENCES user_stories(story_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    INDEX idx_tracking_user (user_id, start_time),
    INDEX idx_tracking_task (task_id),
    INDEX idx_tracking_project (project_id)
);

-- 評論資料表
CREATE TABLE comments (
    comment_id SERIAL PRIMARY KEY,
    entity_type VARCHAR(20) NOT NULL, -- project, epic, story, task
    entity_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    parent_comment_id INTEGER, -- For threaded comments
    content TEXT NOT NULL,
    comment_type VARCHAR(20) DEFAULT 'comment', -- comment, status_change, assignment
    old_status VARCHAR(20),
    new_status VARCHAR(20),
    old_assignee_id INTEGER,
    new_assignee_id INTEGER,
    attachments JSONB,
    is_internal BOOLEAN DEFAULT false, -- Internal notes vs public comments
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (parent_comment_id) REFERENCES comments(comment_id),
    FOREIGN KEY (old_assignee_id) REFERENCES users(user_id),
    FOREIGN KEY (new_assignee_id) REFERENCES users(user_id),
    INDEX idx_comments_entity (entity_type, entity_id, created_at),
    INDEX idx_comments_user (user_id),
    INDEX idx_comments_parent (parent_comment_id)
);

-- 附件資料表
CREATE TABLE attachments (
    attachment_id SERIAL PRIMARY KEY,
    entity_type VARCHAR(20) NOT NULL, -- project, epic, story, task, comment
    entity_id INTEGER NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    original_name VARCHAR(255),
    file_path VARCHAR(500) NOT NULL,
    file_url VARCHAR(255),
    file_size BIGINT NOT NULL,
    mime_type VARCHAR(100),
    file_hash VARCHAR(255),
    uploaded_by INTEGER NOT NULL,
    thumbnail_url VARCHAR(255),
    preview_url VARCHAR(255),
    download_count INTEGER DEFAULT 0,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (uploaded_by) REFERENCES users(user_id),
    INDEX idx_attachments_entity (entity_type, entity_id),
    INDEX idx_attachments_uploader (uploaded_by)
);

-- 標籤資料表
CREATE TABLE labels (
    label_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    project_id INTEGER,
    label_name VARCHAR(50) NOT NULL,
    label_color VARCHAR(7) NOT NULL,
    description TEXT,
    usage_count INTEGER DEFAULT 0,
    created_by INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_labels_org (organization_id),
    INDEX idx_labels_project (project_id),
    INDEX idx_labels_name (label_name)
);

-- 故事標籤關聯資料表
CREATE TABLE story_labels (
    association_id SERIAL PRIMARY KEY,
    story_id INTEGER NOT NULL,
    label_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (story_id) REFERENCES user_stories(story_id),
    FOREIGN KEY (label_id) REFERENCES labels(label_id),
    UNIQUE KEY uk_story_labels (story_id, label_id),
    INDEX idx_story_labels_story (story_id),
    INDEX idx_story_labels_label (label_id)
);

-- 里程碑資料表
CREATE TABLE milestones (
    milestone_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    due_date DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'open', -- open, completed, overdue, cancelled
    completed_at TIMESTAMP,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    created_by INTEGER NOT NULL,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_milestones_project (project_id),
    INDEX idx_milestones_due (due_date),
    INDEX idx_milestones_status (status)
);

-- 故事里程碑關聯資料表
CREATE TABLE story_milestones (
    association_id SERIAL PRIMARY KEY,
    story_id INTEGER NOT NULL,
    milestone_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (story_id) REFERENCES user_stories(story_id),
    FOREIGN KEY (milestone_id) REFERENCES milestones(milestone_id),
    UNIQUE KEY uk_story_milestones (story_id, milestone_id),
    INDEX idx_story_milestones_story (story_id),
    INDEX idx_story_milestones_milestone (milestone_id)
);

-- 版本資料表 (Release)
CREATE TABLE releases (
    release_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    version_name VARCHAR(50) NOT NULL,
    version_code VARCHAR(20) NOT NULL,
    description TEXT,
    release_date DATE,
    status VARCHAR(20) DEFAULT 'planned', -- planned, released, archived
    release_type VARCHAR(20) DEFAULT 'minor', -- major, minor, patch
    is_archived BOOLEAN DEFAULT false,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_releases_project (project_id),
    INDEX idx_releases_version (version_code),
    INDEX idx_releases_status (status)
);

-- 故事版本關聯資料表
CREATE TABLE story_releases (
    association_id SERIAL PRIMARY KEY,
    story_id INTEGER NOT NULL,
    release_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (story_id) REFERENCES user_stories(story_id),
    FOREIGN KEY (release_id) REFERENCES releases(release_id),
    UNIQUE KEY uk_story_releases (story_id, release_id),
    INDEX idx_story_releases_story (story_id),
    INDEX idx_story_releases_release (release_id)
);

-- 團隊資料表
CREATE TABLE teams (
    team_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    team_name VARCHAR(100) NOT NULL,
    description TEXT,
    team_lead_id INTEGER,
    color VARCHAR(7),
    icon VARCHAR(50),
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (team_lead_id) REFERENCES users(user_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_teams_org (organization_id),
    INDEX idx_teams_lead (team_lead_id)
);

-- 團隊成員資料表
CREATE TABLE team_members (
    member_id SERIAL PRIMARY KEY,
    team_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    role VARCHAR(20) DEFAULT 'member', -- lead, senior, member, junior
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    FOREIGN KEY (team_id) REFERENCES teams(team_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    UNIQUE KEY uk_team_members (team_id, user_id),
    INDEX idx_team_members_team (team_id),
    INDEX idx_team_members_user (user_id)
);

-- 專案團隊關聯資料表
CREATE TABLE project_teams (
    association_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    team_id INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (team_id) REFERENCES teams(team_id),
    UNIQUE KEY uk_project_teams (project_id, team_id),
    INDEX idx_project_teams_project (project_id),
    INDEX idx_project_teams_team (team_id)
);

-- 通知資料表
CREATE TABLE notifications (
    notification_id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    notification_type VARCHAR(50) NOT NULL, -- story_assigned, story_updated, comment_added, etc.
    title VARCHAR(200) NOT NULL,
    message TEXT NOT NULL,
    entity_type VARCHAR(20), -- project, story, task, etc.
    entity_id INTEGER,
    action_url VARCHAR(255),
    is_read BOOLEAN DEFAULT false,
    read_at TIMESTAMP,
    priority VARCHAR(20) DEFAULT 'normal', -- low, normal, high, urgent
    expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_notifications_user (user_id, created_at),
    INDEX idx_notifications_unread (is_read, created_at),
    INDEX idx_notifications_type (notification_type)
);

-- 活動日誌資料表
CREATE TABLE activity_logs (
    log_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    user_id INTEGER,
    project_id INTEGER,
    entity_type VARCHAR(20) NOT NULL, -- project, story, task, etc.
    entity_id INTEGER NOT NULL,
    action VARCHAR(50) NOT NULL, -- created, updated, deleted, assigned, etc.
    old_values JSONB,
    new_values JSONB,
    metadata JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    INDEX idx_logs_org (organization_id, created_at),
    INDEX idx_logs_user (user_id, created_at),
    INDEX idx_logs_project (project_id, created_at),
    INDEX idx_logs_entity (entity_type, entity_id)
);

-- 儀表板資料表
CREATE TABLE dashboards (
    dashboard_id SERIAL PRIMARY KEY,
    user_id INTEGER,
    project_id INTEGER,
    organization_id INTEGER NOT NULL,
    dashboard_name VARCHAR(100) NOT NULL,
    dashboard_type VARCHAR(20) DEFAULT 'personal', -- personal, project, organization
    layout JSONB, -- Dashboard widget layout
    widgets JSONB, -- Array of dashboard widgets
    filters JSONB, -- Dashboard filters
    is_default BOOLEAN DEFAULT false,
    is_public BOOLEAN DEFAULT false,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_dashboards_user (user_id),
    INDEX idx_dashboards_project (project_id),
    INDEX idx_dashboards_org (organization_id)
);

-- 儀表板小工具資料表
CREATE TABLE dashboard_widgets (
    widget_id SERIAL PRIMARY KEY,
    dashboard_id INTEGER NOT NULL,
    widget_type VARCHAR(50) NOT NULL, -- burndown_chart, velocity_chart, etc.
    widget_name VARCHAR(100) NOT NULL,
    configuration JSONB, -- Widget-specific configuration
    position_x INTEGER DEFAULT 0,
    position_y INTEGER DEFAULT 0,
    width INTEGER DEFAULT 4,
    height INTEGER DEFAULT 3,
    is_visible BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (dashboard_id) REFERENCES dashboards(dashboard_id),
    INDEX idx_widgets_dashboard (dashboard_id),
    INDEX idx_widgets_type (widget_type)
);

-- 報告資料表
CREATE TABLE reports (
    report_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    project_id INTEGER,
    report_name VARCHAR(100) NOT NULL,
    report_type VARCHAR(50) NOT NULL, -- velocity, burndown, progress, etc.
    description TEXT,
    query_parameters JSONB,
    schedule_type VARCHAR(20), -- manual, daily, weekly, monthly
    next_run_date DATE,
    last_run_date DATE,
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_reports_org (organization_id),
    INDEX idx_reports_project (project_id),
    INDEX idx_reports_type (report_type)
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
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    UNIQUE KEY uk_settings_org_group_name (organization_id, setting_group, setting_name)
);

-- 專案範本資料表
CREATE TABLE project_templates (
    template_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    template_name VARCHAR(100) NOT NULL,
    description TEXT,
    project_type VARCHAR(50),
    template_data JSONB, -- Project structure and default settings
    is_public BOOLEAN DEFAULT false,
    usage_count INTEGER DEFAULT 0,
    created_by INTEGER NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_templates_org (organization_id),
    INDEX idx_templates_type (project_type)
);

-- 整合資料表
CREATE TABLE integrations (
    integration_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    project_id INTEGER,
    integration_type VARCHAR(50) NOT NULL, -- github, gitlab, jira, slack
    name VARCHAR(100) NOT NULL,
    configuration JSONB,
    credentials_encrypted JSONB,
    settings JSONB,
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMP,
    sync_status VARCHAR(20), -- success, error, in_progress
    sync_error TEXT,
    webhook_url VARCHAR(255),
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_integrations_org (organization_id),
    INDEX idx_integrations_project (project_id),
    INDEX idx_integrations_type (integration_type)
);

-- 即時連線資料表 (Redis)
{
  userId: 'user-123',
  connections: [{
    connectionId: 'conn-456',
    projectId: 'project-789',
    connectedAt: Date,
    lastPing: Date,
    deviceInfo: {
      type: 'desktop',
      os: 'Windows',
      browser: 'Chrome'
    }
  }]
}

// 專案統計快取 (Redis)
{
  key: 'project:{projectId}:stats',
  value: {
    projectId: 'project-123',
    totalStories: 45,
    completedStories: 32,
    inProgressStories: 8,
    overdueStories: 3,
    totalHours: 240,
    completedHours: 180,
    velocity: 25,
    lastUpdated: Date
  },
  ttl: 300 // 5 minutes
}

// 衝刺統計快取 (Redis)
{
  key: 'sprint:{sprintId}:stats',
  value: {
    sprintId: 'sprint-123',
    plannedPoints: 40,
    completedPoints: 35,
    totalStories: 12,
    completedStories: 10,
    burndownData: Array, // Daily burndown data points
    lastUpdated: Date
  },
  ttl: 300 // 5 minutes
}

// 用戶活動快取 (Redis)
{
  key: 'user:{userId}:activity',
  value: {
    userId: 'user-123',
    lastActivity: Date,
    currentTask: 'task-456',
    timeSpentToday: 480, // minutes
    storiesWorkedOn: ['story-1', 'story-2'],
    projectsWorkedOn: ['project-1', 'project-2']
  },
  ttl: 60 // 1 minute
}
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定專案管理平台需求和功能範圍（敏捷開發、資源分配、進度追蹤、報表分析）
- [ ] 設計 PostgreSQL 資料結構和專案模型
- [ ] 初始化 Node.js 專案與環境設置
- [ ] 配置開發環境（Node.js, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Express 基礎架構

- [ ] 設置 Express 伺服器和專案路由系統
- [ ] 配置 PostgreSQL 和 Sequelize ORM
- [ ] 設置 Socket.io 即時通訊服務
- [ ] 配置 Redis 快取和會話管理
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與組織管理

- [ ] 實現多組織架構和用戶管理系統
- [ ] 創建角色權限和團隊管理功能
- [ ] 實現用戶認證和授權機制
- [ ] 添加組織設定和系統參數管理
- [ ] 測試用戶和組織功能

### Day 4: 專案管理系統

- [ ] 實現專案創建和設定管理
- [ ] 創建專案成員和團隊分配功能
- [ ] 添加專案範本和複製功能
- [ ] 實現專案統計和進度追蹤
- [ ] 測試專案管理功能

### Day 5: 前端基礎設置

- [ ] 設置 Vue.js 應用結構和路由系統
- [ ] 配置 Vuex 狀態管理和 Socket.io
- [ ] 實現登入和認證表單
- [ ] 創建專案儀表板和導航結構
- [ ] 連接前端與 Express API

### Day 6: 故事與任務系統

- [ ] 實現用戶故事創建和編輯功能
- [ ] 創建任務分配和狀態管理系統
- [ ] 添加故事點估計和優先級設定
- [ ] 實現任務關聯和依賴管理
- [ ] 測試故事和任務功能

### Day 7: 衝刺管理系統

- [ ] 實現衝刺規劃和故事分配功能
- [ ] 創建衝刺追蹤和燃盡圖表
- [ ] 添加衝刺統計和速度計算
- [ ] 實現衝刺回顧和檢討功能
- [ ] 測試衝刺管理功能

### Day 8: 時間追蹤系統

- [ ] 實現時間追蹤和記錄功能
- [ ] 創建工時報告和統計分析
- [ ] 添加專案預算和成本追蹤
- [ ] 實現資源分配和利用率分析
- [ ] 測試時間追蹤功能

### Day 9: 協作功能開發

- [ ] 實現評論系統和討論功能
- [ ] 創建檔案附件和分享系統
- [ ] 添加通知和提醒機制
- [ ] 實現即時協作和狀態同步
- [ ] 測試協作功能系統

### Day 10: 報表與分析系統

- [ ] 實現專案進度報表和圖表
- [ ] 創建團隊生產力和效率分析
- [ ] 添加自訂儀表板和視覺化
- [ ] 實現報表排程和匯出功能
- [ ] 測試報表和分析功能

### Day 11: 進階專案功能

- [ ] 實現里程碑和版本管理系統
- [ ] 創建標籤和分類組織系統
- [ ] 添加專案範本和重複使用功能
- [ ] 實現第三方服務整合介面
- [ ] 測試進階專案功能

### Day 12: 測試與品質保證

- [ ] 編寫 Jest 和 Vue Test Utils 測試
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
- 基於專案和角色的細粒度權限管理
- 安全的檔案上傳和病毒掃描機制

### 資料安全

- 輸入驗證和 SQL 注入防護機制
- 敏感資料加密儲存和傳輸保護
- 安全的專案資料隔離和備份策略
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
- 第三方服務整合介面（GitHub, Jira, Slack）
- 多專案類型和範本支援系統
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
- 專案管理系統日誌聚合分析
- 備份策略和災難恢復計劃制定

## 專案特色功能

1. **敏捷開發支援** - Scrum 和 Kanban 方法論完整支援
2. **智慧報表系統** - 即時圖表和自訂儀表板功能
3. **資源管理工具** - 團隊資源分配和利用率追蹤
4. **時間追蹤系統** - 精準工時記錄和成本分析功能
5. **協作平台整合** - 第三方工具無縫整合和同步機制
6. **進階分析引擎** - 預測分析和生產力洞察報告系統

## 風險評估與應對策略

### 技術風險

- **效能擴展挑戰** - 實施快取策略和資料庫優化機制
- **即時同步複雜性** - 使用樂觀鎖和衝突解決機制
- **報表效能問題** - 實施資料聚合和非同步處理機制

### 業務風險

- **資料準確性要求** - 多重驗證和稽核機制確保資料品質
- **系統可用性需求** - 高可用性架構和災難恢復計劃實施
- **使用者體驗品質** - 持續監測和優化專案管理使用者體驗

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
