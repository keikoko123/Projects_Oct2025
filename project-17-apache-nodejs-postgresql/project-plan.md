# Project 17: 即時協作平台 - Apache + Node.js + PostgreSQL

## 專案背景與目標

**主題領域：** 團隊協作、即時通訊
**專案特色：** 現代化協作平台，支援即時通訊、文件協作和專案管理。

**專案目標：**

- 建立全方位的團隊協作生態系統
- 實現即時通訊和視訊會議功能
- 提供文件協作和版本控制系統
- 支援跨團隊和跨組織協作

## 技術棧詳細規格

```
前端層：React + Redux + Socket.io Client
後端層：Node.js + Express + Socket.io
資料層：PostgreSQL + Redis (Session/Cache)
即時通訊：Socket.io + WebRTC
檔案儲存：AWS S3 + MinIO
視訊會議：WebRTC + Janus Gateway
文件協作：ShareDB + Operational Transform
搜尋功能：Elasticsearch + PostgreSQL Full-text
測試：Jest + Supertest + Cypress
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React App      │◄──►│    Apache       │◄──►│ Node.js Server  │
│  + Redux Store  │    │  (Load Balancer)│    │  + Socket.io    │
│  + Real-time    │    │                 │    │  + Express API  │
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
-- 用戶資料表
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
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
    status VARCHAR(20) DEFAULT 'active', -- active, away, busy, offline
    last_seen_at TIMESTAMP,
    is_online BOOLEAN DEFAULT false,
    phone VARCHAR(20),
    date_of_birth DATE,
    job_title VARCHAR(100),
    department VARCHAR(100),
    organization_id INTEGER,
    role VARCHAR(20) DEFAULT 'member', -- admin, moderator, member
    email_verified BOOLEAN DEFAULT false,
    phone_verified BOOLEAN DEFAULT false,
    two_factor_enabled BOOLEAN DEFAULT false,
    two_factor_secret VARCHAR(100),
    preferences JSONB,
    notification_settings JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    INDEX idx_users_email (email),
    INDEX idx_users_username (username),
    INDEX idx_users_org (organization_id),
    INDEX idx_users_status (status)
);

-- 組織資料表
CREATE TABLE organizations (
    organization_id SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    website VARCHAR(255),
    logo_url VARCHAR(255),
    domain VARCHAR(100) UNIQUE,
    subscription_plan VARCHAR(50) DEFAULT 'free',
    max_users INTEGER DEFAULT 10,
    max_storage_mb INTEGER DEFAULT 1000,
    settings JSONB,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_orgs_slug (slug),
    INDEX idx_orgs_domain (domain)
);

-- 工作區資料表
CREATE TABLE workspaces (
    workspace_id SERIAL PRIMARY KEY,
    organization_id INTEGER NOT NULL,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL,
    description TEXT,
    visibility VARCHAR(20) DEFAULT 'private', -- public, private, invite_only
    color VARCHAR(7), -- Hex color
    icon VARCHAR(50),
    owner_id INTEGER NOT NULL,
    settings JSONB,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (owner_id) REFERENCES users(user_id),
    INDEX idx_workspaces_org (organization_id),
    INDEX idx_workspaces_slug (slug)
);

-- 工作區成員資料表
CREATE TABLE workspace_members (
    member_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    role VARCHAR(20) DEFAULT 'member', -- owner, admin, moderator, member
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    invited_by INTEGER,
    is_active BOOLEAN DEFAULT true,
    last_activity_at TIMESTAMP,
    permissions JSONB,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (invited_by) REFERENCES users(user_id),
    UNIQUE KEY uk_workspace_members (workspace_id, user_id),
    INDEX idx_members_workspace (workspace_id),
    INDEX idx_members_user (user_id)
);

-- 頻道資料表
CREATE TABLE channels (
    channel_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    channel_type VARCHAR(20) DEFAULT 'text', -- text, voice, video
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL,
    description TEXT,
    topic TEXT,
    is_private BOOLEAN DEFAULT false,
    is_archived BOOLEAN DEFAULT false,
    created_by INTEGER NOT NULL,
    last_message_at TIMESTAMP,
    message_count INTEGER DEFAULT 0,
    member_count INTEGER DEFAULT 0,
    settings JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_channels_workspace (workspace_id),
    INDEX idx_channels_type (channel_type)
);

-- 頻道成員資料表
CREATE TABLE channel_members (
    member_id SERIAL PRIMARY KEY,
    channel_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    invited_by INTEGER,
    role VARCHAR(20) DEFAULT 'member', -- admin, moderator, member
    is_muted BOOLEAN DEFAULT false,
    mute_expires_at TIMESTAMP,
    last_read_at TIMESTAMP,
    last_read_message_id INTEGER,
    notification_level VARCHAR(20) DEFAULT 'all', -- all, mentions, none
    FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (invited_by) REFERENCES users(user_id),
    UNIQUE KEY uk_channel_members (channel_id, user_id),
    INDEX idx_channel_members_channel (channel_id),
    INDEX idx_channel_members_user (user_id)
);

-- 訊息資料表
CREATE TABLE messages (
    message_id SERIAL PRIMARY KEY,
    channel_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text', -- text, file, image, video, audio, system
    content TEXT,
    file_url VARCHAR(255),
    file_name VARCHAR(255),
    file_size BIGINT,
    file_type VARCHAR(100),
    image_width INTEGER,
    image_height INTEGER,
    thumbnail_url VARCHAR(255),
    reply_to_message_id INTEGER,
    thread_ts TIMESTAMP, -- For threaded conversations
    edited_at TIMESTAMP,
    edited_by INTEGER,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP,
    deleted_by INTEGER,
    reactions JSONB, -- Emoji reactions with user counts
    mentions JSONB, -- Array of mentioned user IDs
    attachments JSONB, -- Additional file attachments
    metadata JSONB, -- Message-specific metadata
    search_vector TSVECTOR, -- For full-text search
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (reply_to_message_id) REFERENCES messages(message_id),
    FOREIGN KEY (edited_by) REFERENCES users(user_id),
    FOREIGN KEY (deleted_by) REFERENCES users(user_id),
    INDEX idx_messages_channel (channel_id, created_at),
    INDEX idx_messages_user (user_id),
    INDEX idx_messages_thread (thread_ts),
    INDEX idx_messages_search (USING GIN (search_vector))
);

-- 檔案資料表
CREATE TABLE files (
    file_id SERIAL PRIMARY KEY,
    file_name VARCHAR(255) NOT NULL,
    original_name VARCHAR(255),
    file_path VARCHAR(500) NOT NULL,
    file_url VARCHAR(255),
    file_size BIGINT NOT NULL,
    mime_type VARCHAR(100),
    file_hash VARCHAR(255),
    uploaded_by INTEGER NOT NULL,
    channel_id INTEGER,
    message_id INTEGER,
    folder_id INTEGER,
    version INTEGER DEFAULT 1,
    is_latest_version BOOLEAN DEFAULT true,
    parent_file_id INTEGER, -- For version control
    thumbnail_url VARCHAR(255),
    preview_url VARCHAR(255),
    download_count INTEGER DEFAULT 0,
    is_public BOOLEAN DEFAULT false,
    access_level VARCHAR(20) DEFAULT 'workspace', -- public, workspace, private
    metadata JSONB,
    tags JSONB,
    ocr_text TEXT, -- OCR extracted text for searchable PDFs
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (uploaded_by) REFERENCES users(user_id),
    FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
    FOREIGN KEY (message_id) REFERENCES messages(message_id),
    FOREIGN KEY (folder_id) REFERENCES folders(folder_id),
    FOREIGN KEY (parent_file_id) REFERENCES files(file_id),
    INDEX idx_files_channel (channel_id),
    INDEX idx_files_uploader (uploaded_by),
    INDEX idx_files_folder (folder_id)
);

-- 資料夾資料表
CREATE TABLE folders (
    folder_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    parent_folder_id INTEGER,
    name VARCHAR(100) NOT NULL,
    path VARCHAR(500), -- Full path from root
    created_by INTEGER NOT NULL,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (parent_folder_id) REFERENCES folders(folder_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_folders_workspace (workspace_id),
    INDEX idx_folders_parent (parent_folder_id)
);

-- 視訊會議資料表
CREATE TABLE video_conferences (
    conference_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    channel_id INTEGER,
    conference_name VARCHAR(200) NOT NULL,
    conference_type VARCHAR(20) DEFAULT 'scheduled', -- instant, scheduled
    status VARCHAR(20) DEFAULT 'scheduled', -- scheduled, active, ended, cancelled
    scheduled_start_time TIMESTAMP,
    actual_start_time TIMESTAMP,
    end_time TIMESTAMP,
    duration_minutes INTEGER,
    host_id INTEGER NOT NULL,
    max_participants INTEGER DEFAULT 50,
    current_participants INTEGER DEFAULT 0,
    is_recorded BOOLEAN DEFAULT false,
    recording_url VARCHAR(255),
    is_password_protected BOOLEAN DEFAULT false,
    password_hash VARCHAR(255),
    settings JSONB, -- Conference settings
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
    FOREIGN KEY (host_id) REFERENCES users(user_id),
    INDEX idx_conferences_workspace (workspace_id),
    INDEX idx_conferences_status (status)
);

-- 會議參與者資料表
CREATE TABLE conference_participants (
    participant_id SERIAL PRIMARY KEY,
    conference_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    joined_at TIMESTAMP,
    left_at TIMESTAMP,
    duration_minutes INTEGER,
    role VARCHAR(20) DEFAULT 'participant', -- host, co_host, participant
    is_muted BOOLEAN DEFAULT false,
    is_video_on BOOLEAN DEFAULT true,
    is_sharing_screen BOOLEAN DEFAULT false,
    connection_quality VARCHAR(20), -- excellent, good, poor
    device_info JSONB,
    FOREIGN KEY (conference_id) REFERENCES video_conferences(conference_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_participants_conference (conference_id),
    INDEX idx_participants_user (user_id)
);

-- 專案資料表
CREATE TABLE projects (
    project_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    name VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'active', -- planning, active, on_hold, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium', -- low, medium, high, urgent
    start_date DATE,
    due_date DATE,
    completed_at TIMESTAMP,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    owner_id INTEGER NOT NULL,
    team_lead_id INTEGER,
    budget DECIMAL(15,2),
    spent_amount DECIMAL(15,2) DEFAULT 0,
    color VARCHAR(7), -- Hex color for UI
    icon VARCHAR(50),
    is_template BOOLEAN DEFAULT false,
    template_id INTEGER,
    settings JSONB,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (owner_id) REFERENCES users(user_id),
    FOREIGN KEY (team_lead_id) REFERENCES users(user_id),
    FOREIGN KEY (template_id) REFERENCES projects(project_id),
    INDEX idx_projects_workspace (workspace_id),
    INDEX idx_projects_owner (owner_id),
    INDEX idx_projects_status (status)
);

-- 專案任務資料表
CREATE TABLE project_tasks (
    task_id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    parent_task_id INTEGER,
    task_number VARCHAR(20), -- Auto-generated task number
    title VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'todo', -- todo, in_progress, review, completed, cancelled
    priority VARCHAR(20) DEFAULT 'medium',
    assignee_id INTEGER,
    reporter_id INTEGER,
    start_date DATE,
    due_date DATE,
    completed_at TIMESTAMP,
    estimated_hours DECIMAL(8,2),
    actual_hours DECIMAL(8,2) DEFAULT 0,
    progress_percentage DECIMAL(5,2) DEFAULT 0,
    tags JSONB,
    attachments JSONB,
    checklist JSONB, -- Sub-tasks checklist
    time_tracking JSONB, -- Time tracking entries
    comments_count INTEGER DEFAULT 0,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (project_id) REFERENCES projects(project_id),
    FOREIGN KEY (parent_task_id) REFERENCES project_tasks(task_id),
    FOREIGN KEY (assignee_id) REFERENCES users(user_id),
    FOREIGN KEY (reporter_id) REFERENCES users(user_id),
    INDEX idx_tasks_project (project_id),
    INDEX idx_tasks_assignee (assignee_id),
    INDEX idx_tasks_status (status)
);

-- 任務評論資料表
CREATE TABLE task_comments (
    comment_id SERIAL PRIMARY KEY,
    task_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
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
    FOREIGN KEY (task_id) REFERENCES project_tasks(task_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (old_assignee_id) REFERENCES users(user_id),
    FOREIGN KEY (new_assignee_id) REFERENCES users(user_id),
    INDEX idx_comments_task (task_id, created_at),
    INDEX idx_comments_user (user_id)
);

-- 任務時間追蹤資料表
CREATE TABLE time_tracking (
    tracking_id SERIAL PRIMARY KEY,
    task_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    description TEXT,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    duration_minutes INTEGER,
    is_billable BOOLEAN DEFAULT false,
    hourly_rate DECIMAL(10,2),
    total_amount DECIMAL(15,2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (task_id) REFERENCES project_tasks(task_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_tracking_task (task_id),
    INDEX idx_tracking_user (user_id, start_time)
);

-- 文件協作資料表
CREATE TABLE collaborative_documents (
    document_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    name VARCHAR(200) NOT NULL,
    document_type VARCHAR(50) DEFAULT 'document', -- document, spreadsheet, presentation
    content JSONB, -- Operational Transform operations
    snapshot JSONB, -- Latest document snapshot
    version INTEGER DEFAULT 0,
    is_locked BOOLEAN DEFAULT false,
    locked_by INTEGER,
    locked_at TIMESTAMP,
    created_by INTEGER NOT NULL,
    last_edited_by INTEGER,
    last_edited_at TIMESTAMP,
    collaborators JSONB, -- Active collaborators
    permissions JSONB, -- Document permissions
    settings JSONB,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (last_edited_by) REFERENCES users(user_id),
    FOREIGN KEY (locked_by) REFERENCES users(user_id),
    INDEX idx_documents_workspace (workspace_id),
    INDEX idx_documents_type (document_type)
);

-- 文件操作資料表 (Operational Transform)
CREATE TABLE document_operations (
    operation_id SERIAL PRIMARY KEY,
    document_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    operation JSONB NOT NULL, -- OT operation
    version INTEGER NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (document_id) REFERENCES collaborative_documents(document_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_operations_document (document_id, version),
    INDEX idx_operations_user (user_id, timestamp)
);

-- 行事曆事件資料表
CREATE TABLE calendar_events (
    event_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    event_type VARCHAR(50) DEFAULT 'meeting', -- meeting, task, reminder, holiday
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    is_all_day BOOLEAN DEFAULT false,
    timezone VARCHAR(50) DEFAULT 'UTC',
    location VARCHAR(255),
    meeting_url VARCHAR(255),
    conference_id INTEGER,
    created_by INTEGER NOT NULL,
    is_recurring BOOLEAN DEFAULT false,
    recurrence_rule JSONB, -- iCal RRULE format
    attendees JSONB, -- Array of user IDs
    reminders JSONB, -- Reminder settings
    color VARCHAR(7), -- Event color
    is_private BOOLEAN DEFAULT false,
    is_archived BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (conference_id) REFERENCES video_conferences(conference_id),
    INDEX idx_events_workspace (workspace_id, start_time),
    INDEX idx_events_creator (created_by)
);

-- 投票資料表
CREATE TABLE polls (
    poll_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    channel_id INTEGER,
    created_by INTEGER NOT NULL,
    question TEXT NOT NULL,
    options JSONB NOT NULL, -- Array of poll options
    is_multiple_choice BOOLEAN DEFAULT false,
    is_anonymous BOOLEAN DEFAULT false,
    allow_user_suggestions BOOLEAN DEFAULT false,
    expires_at TIMESTAMP,
    total_votes INTEGER DEFAULT 0,
    is_closed BOOLEAN DEFAULT false,
    closed_at TIMESTAMP,
    settings JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_polls_workspace (workspace_id),
    INDEX idx_polls_channel (channel_id)
);

-- 投票回覆資料表
CREATE TABLE poll_responses (
    response_id SERIAL PRIMARY KEY,
    poll_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    selected_options JSONB NOT NULL, -- Array of selected option indices
    custom_option TEXT, -- For user suggestions
    responded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (poll_id) REFERENCES polls(poll_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    UNIQUE KEY uk_poll_responses (poll_id, user_id),
    INDEX idx_responses_poll (poll_id),
    INDEX idx_responses_user (user_id)
);

-- 機器人資料表
CREATE TABLE bots (
    bot_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    name VARCHAR(100) NOT NULL,
    display_name VARCHAR(100),
    avatar_url VARCHAR(255),
    description TEXT,
    bot_type VARCHAR(50), -- webhook, interactive, automated
    webhook_url VARCHAR(255),
    access_token VARCHAR(255),
    is_active BOOLEAN DEFAULT true,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_bots_workspace (workspace_id)
);

-- 機器人訊息資料表
CREATE TABLE bot_messages (
    message_id SERIAL PRIMARY KEY,
    bot_id INTEGER NOT NULL,
    trigger_message_id INTEGER,
    response_type VARCHAR(50), -- text, card, modal, etc.
    content JSONB NOT NULL,
    interactive_elements JSONB, -- Buttons, menus, etc.
    is_ephemeral BOOLEAN DEFAULT false, -- Show only to trigger user
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (bot_id) REFERENCES bots(bot_id),
    FOREIGN KEY (trigger_message_id) REFERENCES messages(message_id),
    INDEX idx_bot_messages_bot (bot_id, created_at)
);

-- 應用程式整合資料表
CREATE TABLE integrations (
    integration_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    integration_type VARCHAR(50) NOT NULL, -- github, jira, trello, etc.
    name VARCHAR(100) NOT NULL,
    configuration JSONB,
    credentials_encrypted JSONB,
    settings JSONB,
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMP,
    sync_status VARCHAR(20), -- success, error, in_progress
    sync_error TEXT,
    created_by INTEGER NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    INDEX idx_integrations_workspace (workspace_id),
    INDEX idx_integrations_type (integration_type)
);

-- 活動日誌資料表
CREATE TABLE activity_logs (
    log_id SERIAL PRIMARY KEY,
    workspace_id INTEGER NOT NULL,
    user_id INTEGER,
    activity_type VARCHAR(50) NOT NULL, -- message_sent, file_uploaded, task_completed, etc.
    entity_type VARCHAR(50), -- message, file, task, project, etc.
    entity_id INTEGER,
    description TEXT,
    metadata JSONB,
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (workspace_id) REFERENCES workspaces(workspace_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_logs_workspace (workspace_id, created_at),
    INDEX idx_logs_user (user_id, created_at),
    INDEX idx_logs_type (activity_type)
);

-- 通知設定資料表
CREATE TABLE notification_settings (
    setting_id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    notification_type VARCHAR(50) NOT NULL, -- message, mention, task, etc.
    channel VARCHAR(20) NOT NULL, -- in_app, email, push, sms
    is_enabled BOOLEAN DEFAULT true,
    settings JSONB, -- Notification-specific settings
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    UNIQUE KEY uk_notification_settings (user_id, notification_type, channel),
    INDEX idx_notification_settings_user (user_id)
);

-- 使用者狀態資料表
CREATE TABLE user_statuses (
    status_id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL,
    status_type VARCHAR(20) DEFAULT 'presence', -- presence, custom, dnd
    status_text VARCHAR(100),
    emoji VARCHAR(10),
    expires_at TIMESTAMP,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_statuses_user (user_id),
    INDEX idx_statuses_active (is_active)
);

-- 即時連線資料表 (Redis)
{
  userId: 'user-123',
  connections: [{
    connectionId: 'conn-456',
    workspaceId: 'workspace-789',
    channelIds: ['channel-1', 'channel-2'],
    connectedAt: Date,
    lastPing: Date,
    deviceInfo: {
      type: 'desktop',
      os: 'Windows',
      browser: 'Chrome'
    }
  }]
}

// 頻道狀態快取 (Redis)
{
  key: 'channel:{channelId}:status',
  value: {
    channelId: 'channel-123',
    memberCount: 15,
    onlineCount: 8,
    lastActivity: Date,
    typingUsers: ['user-1', 'user-2']
  },
  ttl: 300 // 5 minutes
}

// 文件協作狀態 (Redis)
{
  key: 'document:{documentId}:presence',
  value: {
    documentId: 'doc-123',
    activeUsers: [{
      userId: 'user-1',
      cursor: { line: 10, column: 5 },
      selection: { start: 100, end: 150 },
      lastSeen: Date
    }],
    version: 42
  },
  ttl: 60 // 1 minute
}
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定協作平台需求和功能範圍（即時通訊、文件協作、專案管理、視訊會議）
- [ ] 設計 PostgreSQL 資料結構和協作模型
- [ ] 初始化 Node.js 專案與環境設置
- [ ] 配置開發環境（Node.js, PostgreSQL, Redis）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Node.js 基礎架構

- [ ] 設置 Express 伺服器和路由系統
- [ ] 配置 PostgreSQL 和 Sequelize ORM
- [ ] 設置 Socket.io 即時通訊服務
- [ ] 配置 Redis 快取和會話管理
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與組織管理

- [ ] 實現用戶註冊、登入和個人資料管理
- [ ] 創建組織和工作區管理系統
- [ ] 實現角色權限和成員管理
- [ ] 添加組織設定和自訂功能
- [ ] 測試用戶和組織功能

### Day 4: 即時通訊系統

- [ ] 實現頻道創建和訊息系統
- [ ] 創建即時訊息傳送和接收
- [ ] 添加訊息回覆和討論串功能
- [ ] 實現檔案分享和媒體訊息
- [ ] 測試即時通訊功能

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Redux 狀態管理和 Socket.io
- [ ] 實現登入和認證表單
- [ ] 創建聊天介面和頻道列表
- [ ] 連接前端與 Node.js API

### Day 6: 文件協作系統

- [ ] 實現文件上傳和儲存系統
- [ ] 創建文件版本控制和協作編輯
- [ ] 添加文件預覽和下載功能
- [ ] 實現文件搜尋和組織功能
- [ ] 測試文件協作功能

### Day 7: 專案管理系統

- [ ] 實現專案創建和任務分配
- [ ] 創建任務追蹤和狀態管理
- [ ] 添加時間追蹤和進度監測
- [ ] 實現專案報告和儀表板
- [ ] 測試專案管理功能

### Day 8: 視訊會議系統

- [ ] 實現視訊會議室創建和管理
- [ ] 創建 WebRTC 視訊通話功能
- [ ] 添加螢幕分享和錄製功能
- [ ] 實現會議排程和邀請系統
- [ ] 測試視訊會議功能

### Day 9: 進階協作功能

- [ ] 實現投票和決策工具
- [ ] 創建機器人和整合系統
- [ ] 添加行事曆和活動管理
- [ ] 實現通知和提醒系統
- [ ] 測試進階協作功能

### Day 10: 搜尋與分析系統

- [ ] 整合 Elasticsearch 全文搜尋
- [ ] 實現搜尋結果和篩選器
- [ ] 創建使用分析和統計報表
- [ ] 添加智慧建議和推薦系統
- [ ] 測試搜尋和分析功能

### Day 11: 即時協作功能

- [ ] 實現即時打字指示器和狀態
- [ ] 創建即時文件協作和衝突解決
- [ ] 添加即時通知和活動摘要
- [ ] 實現離線支援和同步機制
- [ ] 測試即時協作功能

### Day 12: 測試與品質保證

- [ ] 編寫 Jest 和 Supertest 測試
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
- [ ] 專案總結與回歸會議

## 安全性設計

### 認證與授權

- JWT Token 機制和安全會話管理
- 多因素認證和社交登入支援
- 基於角色和頻道的細粒度權限控制
- 安全的檔案上傳和病毒掃描

### 資料安全

- 輸入驗證和 XSS 攻擊防護
- 敏感資料加密儲存（密碼、個人資訊）
- 安全的檔案存取控制和審計追蹤
- 資料備份和災難恢復策略

### 網路安全

- HTTPS 強制使用和安全標頭配置
- WebSocket 連線加密和驗證
- DDoS 攻擊防護和速率限制
- 安全的即時通訊協議

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- PostgreSQL 讀寫分離和集群配置
- Redis Cluster 水平擴展策略
- WebSocket 集群和負載均衡

### 功能擴展性

- 外掛系統架構設計
- 第三方服務整合介面（GitHub, Jira, Slack）
- 多組織和多工作區支援
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- 本地 PostgreSQL 和 Redis 環境
- 熱重載開發環境配置

### 生產環境

- AWS 或雲端容器服務部署
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- PostgreSQL 和 Redis 監控工具
- 即時通訊品質和連線監測
- 備份策略和災難恢復計劃

## 專案特色功能

1. **即時協作體驗** - 亞秒級即時通訊和協作功能
2. **視訊會議整合** - WebRTC 視訊會議和螢幕分享
3. **文件協作引擎** - 即時文件編輯和版本控制系統
4. **智慧搜尋系統** - 全文搜尋和智慧建議功能
5. **專案管理工具** - 任務追蹤和時間管理整合
6. **第三方整合** - 豐富的應用程式生態系統整合

## 風險評估與應對策略

### 技術風險

- **即時通訊延遲** - 使用 WebSocket 和邊緣快取優化效能
- **資料一致性挑戰** - 實施樂觀鎖和衝突解決機制
- **擴展複雜性** - 採用自動擴展和負載均衡機制

### 業務風險

- **資料隱私保護** - 嚴格遵守資料保護法規和隱私政策
- **系統可用性** - 高可用性架構和災難恢復計劃
- **使用者體驗品質** - 持續監測和優化即時協作體驗

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驟都有詳細規劃，確保專案能夠高效、高品質地完成。
