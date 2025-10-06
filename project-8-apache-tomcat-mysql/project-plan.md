# Project 8: 線上學習管理系統 - Apache + Tomcat + MySQL

## 專案背景與目標

**主題領域：** 教育科技、電子學習
**專案特色：** 課程管理平台，支援線上課程創建、學生進度追蹤和互動式測驗。

**專案目標：**

- 建立完整的線上學習生態系統
- 實現互動式課程內容和測驗系統
- 提供學生學習進度和表現分析
- 支援多種教學模式和學習路徑

## 技術棧詳細規格

```
前端層：React + Redux + Video.js
後端層：Spring MVC + Spring Security
資料層：MySQL + Hibernate ORM
搜尋引擎：Elasticsearch + Kibana
影片處理：FFmpeg + AWS Elastic Transcoder
支付整合：Stripe + PayPal SDK
通訊：WebRTC + Jitsi
測試：Selenium + JUnit
```

## 系統架構設計

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  React LMS      │◄──►│    Apache       │◄──►│  Tomcat Server  │
│  + Video.js     │    │  (Load Balancer)│    │  + Spring MVC   │
│  + WebRTC       │    │                 │    │  + WebSocket    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                        ┌─────────────────┐
                        │   MySQL         │
                        │  + InnoDB       │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │ Elasticsearch   │
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │ AWS S3 Storage  │
                        └─────────────────┘
```

## 資料庫架構設計

```sql
-- 用戶資料表
CREATE TABLE Users (
    UserID INT PRIMARY KEY AUTO_INCREMENT,
    Username VARCHAR(50) UNIQUE NOT NULL,
    Email VARCHAR(100) UNIQUE NOT NULL,
    PasswordHash VARCHAR(255) NOT NULL,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    UserType ENUM('student', 'instructor', 'admin', 'content_creator') NOT NULL,
    AvatarURL VARCHAR(255),
    Bio TEXT,
    Timezone VARCHAR(50) DEFAULT 'UTC',
    Language VARCHAR(10) DEFAULT 'en',
    IsActive BOOLEAN DEFAULT true,
    EmailVerified BOOLEAN DEFAULT false,
    LastLogin DATETIME,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX IX_Users_Email (Email),
    INDEX IX_Users_UserType (UserType)
);

-- 課程資料表
CREATE TABLE Courses (
    CourseID INT PRIMARY KEY AUTO_INCREMENT,
    Title VARCHAR(200) NOT NULL,
    Description TEXT,
    ShortDescription VARCHAR(500),
    InstructorID INT NOT NULL,
    CategoryID INT NOT NULL,
    Level ENUM('beginner', 'intermediate', 'advanced') DEFAULT 'beginner',
    Language VARCHAR(10) DEFAULT 'en',
    Price DECIMAL(10,2) DEFAULT 0,
    Currency VARCHAR(3) DEFAULT 'USD',
    ThumbnailURL VARCHAR(255),
    TrailerURL VARCHAR(255),
    DurationHours INT DEFAULT 0,
    TotalLessons INT DEFAULT 0,
    Status ENUM('draft', 'published', 'unpublished', 'archived') DEFAULT 'draft',
    Tags JSON,
    LearningObjectives TEXT,
    Prerequisites TEXT,
    TargetAudience TEXT,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    PublishedDate TIMESTAMP,
    FOREIGN KEY (InstructorID) REFERENCES Users(UserID),
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID),
    INDEX IX_Courses_Instructor (InstructorID),
    INDEX IX_Courses_Category (CategoryID),
    INDEX IX_Courses_Status (Status)
);

-- 課程類別資料表
CREATE TABLE Categories (
    CategoryID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(100) NOT NULL,
    Description TEXT,
    ParentID INT,
    IconURL VARCHAR(255),
    Color VARCHAR(7),
    SortOrder INT DEFAULT 0,
    IsActive BOOLEAN DEFAULT true,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (ParentID) REFERENCES Categories(CategoryID),
    INDEX IX_Categories_Parent (ParentID)
);

-- 課程章節資料表
CREATE TABLE Chapters (
    ChapterID INT PRIMARY KEY AUTO_INCREMENT,
    CourseID INT NOT NULL,
    Title VARCHAR(200) NOT NULL,
    Description TEXT,
    SortOrder INT NOT NULL,
    IsFree BOOLEAN DEFAULT false,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID),
    INDEX IX_Chapters_Course (CourseID, SortOrder)
);

-- 課程單元資料表
CREATE TABLE Lessons (
    LessonID INT PRIMARY KEY AUTO_INCREMENT,
    ChapterID INT NOT NULL,
    Title VARCHAR(200) NOT NULL,
    Description TEXT,
    LessonType ENUM('video', 'text', 'quiz', 'assignment', 'live_session') NOT NULL,
    ContentURL VARCHAR(255), -- Video URL or content path
    ContentText LONGTEXT, -- For text-based lessons
    DurationMinutes INT DEFAULT 0,
    SortOrder INT NOT NULL,
    IsFree BOOLEAN DEFAULT false,
    IsPublished BOOLEAN DEFAULT true,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (ChapterID) REFERENCES Chapters(ChapterID),
    INDEX IX_Lessons_Chapter (ChapterID, SortOrder)
);

-- 學生註冊資料表
CREATE TABLE Enrollments (
    EnrollmentID INT PRIMARY KEY AUTO_INCREMENT,
    StudentID INT NOT NULL,
    CourseID INT NOT NULL,
    EnrollmentDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CompletionDate TIMESTAMP,
    ProgressPercentage DECIMAL(5,2) DEFAULT 0,
    Status ENUM('active', 'completed', 'cancelled', 'suspended') DEFAULT 'active',
    CertificateURL VARCHAR(255),
    Grade DECIMAL(5,2),
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (StudentID) REFERENCES Users(UserID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID),
    UNIQUE KEY UK_Enrollments_Student_Course (StudentID, CourseID),
    INDEX IX_Enrollments_Student (StudentID),
    INDEX IX_Enrollments_Course (CourseID)
);

-- 學習進度資料表
CREATE TABLE LearningProgress (
    ProgressID INT PRIMARY KEY AUTO_INCREMENT,
    EnrollmentID INT NOT NULL,
    LessonID INT NOT NULL,
    Status ENUM('not_started', 'in_progress', 'completed') DEFAULT 'not_started',
    StartedDate TIMESTAMP,
    CompletedDate TIMESTAMP,
    TimeSpentMinutes INT DEFAULT 0,
    LastPosition INT DEFAULT 0, -- For video progress
    Notes TEXT,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (EnrollmentID) REFERENCES Enrollments(EnrollmentID),
    FOREIGN KEY (LessonID) REFERENCES Lessons(LessonID),
    UNIQUE KEY UK_Progress_Enrollment_Lesson (EnrollmentID, LessonID)
);

-- 測驗資料表
CREATE TABLE Quizzes (
    QuizID INT PRIMARY KEY AUTO_INCREMENT,
    LessonID INT NOT NULL,
    Title VARCHAR(200) NOT NULL,
    Description TEXT,
    QuizType ENUM('multiple_choice', 'true_false', 'short_answer', 'essay') NOT NULL,
    PassingScore DECIMAL(5,2) DEFAULT 70,
    MaxAttempts INT DEFAULT 3,
    TimeLimitMinutes INT,
    IsRandomOrder BOOLEAN DEFAULT false,
    ShowResults ENUM('immediately', 'after_deadline', 'never') DEFAULT 'immediately',
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (LessonID) REFERENCES Lessons(LessonID)
);

-- 測驗題目資料表
CREATE TABLE QuizQuestions (
    QuestionID INT PRIMARY KEY AUTO_INCREMENT,
    QuizID INT NOT NULL,
    QuestionText TEXT NOT NULL,
    QuestionType ENUM('multiple_choice', 'true_false', 'short_answer', 'essay') NOT NULL,
    Options JSON, -- For multiple choice questions
    CorrectAnswer TEXT NOT NULL,
    Points DECIMAL(5,2) DEFAULT 1,
    Explanation TEXT,
    SortOrder INT NOT NULL,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (QuizID) REFERENCES Quizzes(QuizID)
);

-- 測驗結果資料表
CREATE TABLE QuizAttempts (
    AttemptID INT PRIMARY KEY AUTO_INCREMENT,
    EnrollmentID INT NOT NULL,
    QuizID INT NOT NULL,
    StartedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CompletedDate TIMESTAMP,
    Score DECIMAL(5,2),
    MaxScore DECIMAL(5,2),
    Status ENUM('in_progress', 'completed', 'timed_out') DEFAULT 'in_progress',
    TimeSpentMinutes INT DEFAULT 0,
    Answers JSON, -- Store student's answers
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (EnrollmentID) REFERENCES Enrollments(EnrollmentID),
    FOREIGN KEY (QuizID) REFERENCES Quizzes(QuizID),
    INDEX IX_Attempts_Enrollment (EnrollmentID),
    INDEX IX_Attempts_Quiz (QuizID)
);

-- 討論區資料表
CREATE TABLE Discussions (
    DiscussionID INT PRIMARY KEY AUTO_INCREMENT,
    CourseID INT NOT NULL,
    LessonID INT,
    UserID INT NOT NULL,
    Title VARCHAR(200) NOT NULL,
    Content TEXT NOT NULL,
    IsAnnouncement BOOLEAN DEFAULT false,
    IsPinned BOOLEAN DEFAULT false,
    IsAnswered BOOLEAN DEFAULT false,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID),
    FOREIGN KEY (LessonID) REFERENCES Lessons(LessonID),
    FOREIGN KEY (UserID) REFERENCES Users(UserID),
    INDEX IX_Discussions_Course (CourseID, CreatedDate)
);

-- 討論回覆資料表
CREATE TABLE DiscussionReplies (
    ReplyID INT PRIMARY KEY AUTO_INCREMENT,
    DiscussionID INT NOT NULL,
    UserID INT NOT NULL,
    Content TEXT NOT NULL,
    IsAnswer BOOLEAN DEFAULT false,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (DiscussionID) REFERENCES Discussions(DiscussionID),
    FOREIGN KEY (UserID) REFERENCES Users(UserID)
);

-- 課程評價資料表
CREATE TABLE CourseReviews (
    ReviewID INT PRIMARY KEY AUTO_INCREMENT,
    EnrollmentID INT NOT NULL,
    CourseID INT NOT NULL,
    Rating INT CHECK (Rating >= 1 AND Rating <= 5),
    ReviewText TEXT,
    IsPublic BOOLEAN DEFAULT true,
    IsVerified BOOLEAN DEFAULT false,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (EnrollmentID) REFERENCES Enrollments(EnrollmentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID),
    UNIQUE KEY UK_Reviews_Enrollment (EnrollmentID)
);

-- 即時課程資料表
CREATE TABLE LiveSessions (
    SessionID INT PRIMARY KEY AUTO_INCREMENT,
    CourseID INT NOT NULL,
    LessonID INT,
    InstructorID INT NOT NULL,
    Title VARCHAR(200) NOT NULL,
    Description TEXT,
    ScheduledDateTime DATETIME NOT NULL,
    DurationMinutes INT NOT NULL,
    MeetingLink VARCHAR(255),
    RecordingURL VARCHAR(255),
    Status ENUM('scheduled', 'live', 'completed', 'cancelled') DEFAULT 'scheduled',
    MaxParticipants INT,
    CurrentParticipants INT DEFAULT 0,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID),
    FOREIGN KEY (LessonID) REFERENCES Lessons(LessonID),
    FOREIGN KEY (InstructorID) REFERENCES Users(UserID)
);

-- 作業與繳交資料表
CREATE TABLE Assignments (
    AssignmentID INT PRIMARY KEY AUTO_INCREMENT,
    LessonID INT NOT NULL,
    Title VARCHAR(200) NOT NULL,
    Description TEXT NOT NULL,
    Instructions TEXT,
    DueDate DATETIME,
    MaxPoints DECIMAL(5,2) DEFAULT 100,
    SubmissionType ENUM('file_upload', 'text', 'link') NOT NULL,
    AllowLateSubmission BOOLEAN DEFAULT false,
    LateSubmissionDeadline DATETIME,
    CreatedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ModifiedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (LessonID) REFERENCES Lessons(LessonID)
);

-- 作業繳交資料表
CREATE TABLE AssignmentSubmissions (
    SubmissionID INT PRIMARY KEY AUTO_INCREMENT,
    AssignmentID INT NOT NULL,
    StudentID INT NOT NULL,
    SubmissionText TEXT,
    FileURLs JSON,
    SubmittedDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    Grade DECIMAL(5,2),
    Feedback TEXT,
    GradedBy INT,
    GradedDate TIMESTAMP,
    Status ENUM('submitted', 'graded', 'late') DEFAULT 'submitted',
    FOREIGN KEY (AssignmentID) REFERENCES Assignments(AssignmentID),
    FOREIGN KEY (StudentID) REFERENCES Users(UserID),
    FOREIGN KEY (GradedBy) REFERENCES Users(UserID),
    UNIQUE KEY UK_Submissions_Assignment_Student (AssignmentID, StudentID)
);
```

## 開發檢查清單 (14 天計劃)

### Day 1: 規劃與環境設置

- [ ] 確定 LMS 系統需求和功能範圍（課程管理、學生追蹤、測驗系統）
- [ ] 設計 MySQL 資料庫結構和關係模型
- [ ] 初始化 Spring MVC 專案與 Tomcat 配置
- [ ] 配置開發環境（Java, MySQL, Elasticsearch）
- [ ] 創建 Git 倉庫並設置分支策略

### Day 2: Spring MVC 基礎架構

- [ ] 設置 Spring MVC 專案結構和控制器
- [ ] 配置 Hibernate ORM 和資料庫連線
- [ ] 設置 Spring Security 用戶認證系統
- [ ] 配置 WebSocket 即時通訊服務
- [ ] 設置自動 API 文檔生成

### Day 3: 用戶與課程管理

- [ ] 實現用戶註冊、登入和角色管理
- [ ] 創建課程創建和編輯功能
- [ ] 實現課程目錄和搜尋系統
- [ ] 添加課程評價和評分系統
- [ ] 測試用戶和課程基本功能

### Day 4: 課程內容管理系統

- [ ] 實現章節和單元管理功能
- [ ] 創建多媒體內容上傳和處理
- [ ] 實現課程內容版本控制
- [ ] 添加內容標籤和搜尋功能
- [ ] 測試課程內容管理

### Day 5: 前端基礎設置

- [ ] 設置 React 應用結構和路由系統
- [ ] 配置 Redux 狀態管理和 Video.js
- [ ] 實現登入和認證表單
- [ ] 創建課程目錄和詳情頁面
- [ ] 連接前端與 Spring MVC API

### Day 6: 學生學習介面

- [ ] 實現課程播放器和進度追蹤
- [ ] 創建筆記和書籤功能
- [ ] 添加學習路徑和推薦系統
- [ ] 實現離線下載和同步功能
- [ ] 測試學習介面功能

### Day 7: 測驗系統開發

- [ ] 實現測驗創建和題目管理
- [ ] 創建測驗引擎和評分系統
- [ ] 添加測驗結果分析和報告
- [ ] 實現反饋和複習建議功能
- [ ] 測試測驗系統

### Day 8: 即時互動功能

- [ ] 實現 WebRTC 視訊會議系統
- [ ] 創建即時討論和問答功能
- [ ] 添加螢幕分享和白板工具
- [ ] 實現即時投票和調查功能
- [ ] 測試即時互動功能

### Day 9: 作業與評分系統

- [ ] 實現作業發布和繳交系統
- [ ] 創建線上評分和反饋工具
- [ ] 添加作業檔案上傳和檢視
- [ ] 實現成績簿和統計分析
- [ ] 測試作業系統

### Day 10: 搜尋與推薦系統

- [ ] 整合 Elasticsearch 搜尋引擎
- [ ] 實現課程內容全文搜尋
- [ ] 創建智慧推薦演算法
- [ ] 添加搜尋分析和優化功能
- [ ] 測試搜尋系統

### Day 11: 支付與商務系統

- [ ] 整合 Stripe 和 PayPal 支付系統
- [ ] 實現訂閱管理和計費系統
- [ ] 添加優惠券和促銷功能
- [ ] 實現收入分析和財務報告
- [ ] 測試支付系統

### Day 12: 測試與品質保證

- [ ] 編寫 JUnit 單元測試和整合測試
- [ ] 實現 Selenium 自動化測試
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

- Spring Security 整合和自訂認證
- 基於角色的訪問控制（學生、教師、系統管理員）
- 雙因素認證支援
- 安全的密碼策略和會話管理

### 資料安全

- 輸入驗證和 SQL 注入防護
- 敏感資料加密儲存（支付資訊、個人資料）
- XSS 和 CSRF 攻擊防護機制
- 內容安全策略（CSP）實施

### 網路安全

- HTTPS 強制使用和安全標頭配置
- CORS 設定優化和安全配置
- DDoS 攻擊防護和速率限制
- WebRTC 連線安全驗證

## 擴展性設計

### 架構擴展性

- 微服務架構支援和服務拆分準備
- MySQL 讀寫分離和集群配置方案
- Elasticsearch 集群擴展策略
- CDN 和媒體服務整合

### 功能擴展性

- 外掛系統架構設計
- 第三方服務整合介面（Zoom, Teams）
- 多語言和本地化支援
- API 版本管理和向下相容策略

## 部署策略

### 開發環境

- Docker Compose 多服務容器化
- 本地 Tomcat 和 MySQL 環境
- 開發工具和熱重載配置

### 生產環境

- AWS EC2 和 RDS 雲端部署
- Kubernetes 容器協調管理
- 持續整合與交付管道
- 藍綠部署和滾動更新策略

### 監控與維護

- 應用程式效能監控和指標收集
- ELK Stack 日誌聚合和分析
- 錯誤追蹤和警報機制
- 備份策略和災難恢復計劃

## 專案特色功能

1. **互動式課程體驗** - 支援影片、文字、測驗、作業等多種內容類型
2. **即時協作學習** - 視訊會議、討論區、群組學習功能
3. **智慧學習分析** - 學習行為分析和個人化推薦系統
4. **行動學習支援** - 響應式設計和離線學習功能
5. **多媒體內容管理** - 進階影片處理和內容保護機制
6. **企業培訓整合** - 支援企業客戶和批量用戶管理

## 風險評估與應對策略

### 技術風險

- **影片串流效能** - 使用 CDN 和優化編碼確保品質
- **即時互動延遲** - 使用 WebRTC 和優化網路設定
- **搜尋系統擴展** - 實施 Elasticsearch 集群和快取策略

### 業務風險

- **內容版權保護** - 實施 DRM 和內容保護機制
- **用戶資料隱私** - 嚴格遵守教育資料保護法規
- **系統可用性** - 實施高可用性架構和備份恢復計劃

這個專案計劃提供了完整的開發藍圖，從技術架構到具體實現步驞都有詳細規劃，確保專案能夠高效、高品質地完成。
