# OPS 编辑工作流系统功能文档

## 概述

编辑工作流系统是OPS（Open Preprint Systems）的核心组件，负责管理作者仪表板、编辑统计、通知系统和邮件服务。本文档详细介绍了这些模块的功能架构、核心业务流程和技术实现。

## 1. 编辑功能模块

### 1.1 作者仪表板 (`/pages/authorDashboard/`)

#### 核心类：AuthorDashboardHandler
**文件位置**：`pages/authorDashboard/AuthorDashboardHandler.php:31`

**主要职责**：
- 继承PKP框架的`PKPAuthorDashboardHandler`
- 提供OPS特定的预印本管理界面
- 管理发布工作流和关系表单
- 处理预印本展示版本（Galleys）

**核心方法**：
- `setupTemplate()` - 配置模板和Vue.js组件状态
- `_getRepresentationsGridUrl()` - 获取预印本展示网格URL
- `identifyStageId()` - 识别当前工作流阶段
- `getTitleAbstractForm()` - 生成标题摘要表单

**关键特性**：
1. **发布控制**：支持作者直接发布预印本
2. **关系管理**：通过RelationForm管理预印本版本关系
3. **多语言支持**：支持多区域设置的表单配置
4. **权限检查**：验证用户发布权限

#### OPS特有扩展
- **预印本展示版本**：集成`PreprintGalleyGridHandler`
- **发布工作流**：通过`OPSPublishHandler`处理发布请求
- **版本关系**：支持预印本间的关联关系管理

### 1.2 编辑统计服务 (`/classes/services/`)

#### 核心类：StatsEditorialService
**文件位置**：`classes/services/StatsEditorialService.php:22`

**主要功能**：
- 继承PKP的`PKPStatsEditorialService`
- 提供编辑统计数据概览
- 支持按章节过滤统计数据

**统计指标**：
1. **提交收到数**：`submissionsReceived`
2. **提交拒绝数**：`submissionsDeclined` 
3. **提交发布数**：`submissionsPublished`
4. **提交跳过数**：`submissionsSkipped`

**核心方法**：
- `getOverview()` - 获取编辑统计概览
- `getQueryBuilder()` - 构建统计查询，支持章节过滤

#### 服务提供者：OPSServiceProvider
**文件位置**：`classes/services/OPSServiceProvider.php:27`

**注册的服务**：
- `file` - 文件管理服务
- `navigationMenu` - 导航菜单服务  
- `context` - 上下文服务
- `publicationStats` - 发布统计服务
- `editorialStats` - 编辑统计服务
- `geoStats` - 地理统计服务
- `sushiStats` - SUSHI统计服务

## 2. 通知系统模块

### 2.1 通知管理器 (`/classes/notification/`)

#### 核心类：NotificationManager
**文件位置**：`classes/notification/NotificationManager.php:29`

**主要职责**：
- 继承PKP的`PKPNotificationManager`
- 处理OPS特定的通知类型
- 管理通知URL路由和图标样式
- 缓存用户权限角色信息

**核心方法**：
- `getNotificationUrl()` - 生成通知链接URL
- `_getPreprintTitle()` - 获取预印本标题
- `getIconClass()` - 返回通知图标CSS类
- `getMgrDelegate()` - 获取通知管理委托

**OPS特有通知处理**：
- **提交通知**：新提交通知重定向到生产阶段
- **预印本标题**：从关联对象获取预印本标题
- **审批通知**：使用专门的审批通知管理器

#### 审批通知管理器：ApproveSubmissionNotificationManager
**文件位置**：`classes/notification/managerDelegate/ApproveSubmissionNotificationManager.php:23`

**通知类型**：
- `NOTIFICATION_TYPE_APPROVE_SUBMISSION` - 审批提交通知
- `NOTIFICATION_TYPE_FORMAT_NEEDS_APPROVED_SUBMISSION` - 格式需要审批通知

**核心功能**：
- 提供通知标题和消息内容
- 继承PKP基础审批通知功能
- 支持多语言本地化

### 2.2 通知设置表单
**文件位置**：`classes/notification/form/NotificationSettingsForm.php`

**功能**：管理用户通知偏好设置，允许用户自定义接收哪些类型的通知。

## 3. 邮件系统模块

### 3.1 邮件仓库 (`/classes/mail/`)

#### 核心类：Repository
**文件位置**：`classes/mail/Repository.php:20`

**主要功能**：
- 继承PKP的邮件仓库
- 管理OPS特定的邮件模板
- 控制邮件功能启用状态

**支持的邮件类型**：
1. **系统邮件**：
   - `AnnouncementNotify` - 公告通知
   - `PasswordResetRequested` - 密码重置
   - `UserCreated` - 用户创建
   - `ValidateEmailContext/Site` - 邮箱验证

2. **编辑决策邮件**：
   - `DecisionAcceptNotifyAuthor` - 接受决策通知
   - `DecisionInitialDeclineNotifyAuthor` - 初始拒绝通知
   - `DecisionRevertInitialDeclineNotifyAuthor` - 撤销拒绝通知
   - `DecisionNotifyOtherAuthors` - 通知其他作者

3. **OPS特有邮件**：
   - `PostedAcknowledgement` - 发布确认
   - `PostedNewVersionAcknowledgement` - 新版本发布确认
   - `SubmissionAcknowledgementCanPost` - 可发布提交确认

### 3.2 邮件模板 (`/classes/mail/mailables/`)

#### PostedAcknowledgement
**文件位置**：`classes/mail/mailables/PostedAcknowledgement.php:26`

**功能**：发送给作者的预印本发布确认邮件

**特性**：
- 使用`POSTED_ACK`邮件模板
- 发送给作者角色用户
- 支持配置化邮件内容
- 属于生产阶段邮件组

#### PostedNewVersionAcknowledgement
**功能**：新版本预印本发布的确认邮件

#### SubmissionAcknowledgementCanPost  
**功能**：通知作者提交可以直接发布的确认邮件

### 3.3 邮件变量 (`/classes/mail/variables/`)

#### ContextEmailVariable
**文件位置**：`classes/mail/variables/ContextEmailVariable.php`

**功能**：提供上下文相关的邮件模板变量

#### SubmissionEmailVariable  
**文件位置**：`classes/mail/variables/SubmissionEmailVariable.php`

**功能**：提供提交相关的邮件模板变量

## 4. 与其他模块的集成关系

### 4.1 与工作流系统集成
- **阶段管理**：通过`WorkflowStageDAO`管理工作流阶段
- **决策集成**：与决策系统集成处理编辑决策
- **权限控制**：基于工作流阶段的权限验证

### 4.2 与提交系统集成
- **提交状态**：监控提交状态变化
- **文件管理**：集成提交文件管理
- **版本控制**：支持提交版本管理

### 4.3 与用户系统集成
- **角色权限**：基于用户角色的功能访问
- **通知偏好**：用户个性化通知设置
- **邮件发送**：基于用户邮箱的通知发送

## 5. 数据库表关联

### 5.1 通知相关表
- `notifications` - 通知主表
- `notification_settings` - 通知设置
- `notification_subscription_settings` - 通知订阅设置

### 5.2 邮件相关表
- `email_templates` - 邮件模板
- `email_templates_settings` - 邮件模板设置
- `email_log` - 邮件发送日志

### 5.3 统计相关表
- `metrics` - 统计指标数据
- `usage_stats_temporary_records` - 临时统计记录

## 6. 配置和使用要点

### 6.1 编辑功能配置
- **发布权限**：通过`canCurrentUserPublish()`检查
- **章节配置**：支持字数限制和摘要要求
- **多语言支持**：配置支持的表单语言

### 6.2 通知系统配置
- **通知类型**：定义不同的通知类型常量
- **URL路由**：配置通知点击后的跳转链接
- **图标样式**：为不同通知类型配置图标

### 6.3 邮件系统配置
- **邮件开关**：通过上下文数据控制邮件功能
- **模板管理**：支持自定义邮件模板
- **变量系统**：提供丰富的邮件模板变量

## 7. 扩展和开发指南

### 7.1 添加新的编辑功能
1. 继承现有Handler类
2. 实现必要的模板方法
3. 添加相应的Vue.js组件
4. 配置权限和路由

### 7.2 扩展通知系统
1. 定义新的通知类型常量
2. 实现通知管理委托类
3. 添加通知消息本地化
4. 配置通知URL和图标

### 7.3 添加新的邮件类型
1. 创建新的Mailable类
2. 定义邮件模板key
3. 在Repository中注册
4. 添加邮件变量支持

## 8. 技术架构特点

### 8.1 设计模式
- **继承模式**：扩展PKP框架基础功能
- **委托模式**：通知管理使用委托模式
- **服务定位**：通过服务容器管理依赖
- **观察者模式**：Hook系统支持事件监听

### 8.2 前后端架构
- **Vue.js组件**：现代化的前端交互界面
- **API驱动**：RESTful API支持前端操作
- **状态管理**：通过TemplateManager管理组件状态
- **实时更新**：支持动态内容更新

### 8.3 国际化支持
- **多语言表单**：支持多区域设置的表单
- **本地化消息**：所有用户界面文本本地化
- **邮件本地化**：支持多语言邮件模板

这个编辑工作流系统展现了OPS作为学术预印本平台的专业性和完整性，通过继承PKP框架的强大功能并添加预印本特有的特性，为用户提供了完整的编辑和发布工作流支持。