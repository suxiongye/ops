# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is Open Preprint Systems (OPS) v3.4.0-9, a scholarly preprint server application built on the Public Knowledge Project (PKP) platform. OPS is designed to host and manage preprint publications in an open access environment.

## Development Commands

### Core Development
- **Install dependencies**: `composer install`
- **Code formatting**: `composer fix` (uses PHP CS Fixer)
- **Run all tests**: `lib/pkp/tools/runAllTests.sh`
- **JavaScript build**: `lib/pkp/tools/buildjs.sh`
- **Database migration**: `php tools/migration.php`
- **Plugin management**: `php tools/plugins.php`

### Testing
- **Full test suite**: `lib/pkp/tools/runAllTests.sh`
- **Library classes only**: `lib/pkp/tools/runAllTests.sh -C`
- **Application classes only**: `lib/pkp/tools/runAllTests.sh -c`
- **Plugin tests**: `lib/pkp/tools/runAllTests.sh -P -p`
- **Job tests**: `lib/pkp/tools/runAllTests.sh -J -j`
- **Cypress E2E tests**: `npx cypress run`

### Tool Scripts
- **Scheduled tasks**: `php tools/runScheduledTasks.php`
- **Rebuild search index**: `php tools/rebuildSearchIndex.php`
- **Import/Export**: `php tools/importExport.php`
- **Upgrade system**: `php tools/upgrade.php`

## Architecture Overview

### Core Framework Structure
- **MVC Pattern**: Controllers (`controllers/`), Models (`classes/`), Views (`templates/`)
- **PKP Library**: Shared foundation in `lib/pkp/` containing core framework code
- **Application Layer**: OPS-specific code in root directories extending PKP base classes

### Key Architectural Components

#### Database Layer
- **DAO Pattern**: Data Access Objects for database operations
- **Entity/Repository Pattern**: Modern data layer with Collectors and Repositories
- **Doctrine DBAL**: Database abstraction layer supporting MySQL/PostgreSQL
- **Migrations**: Schema changes in `classes/migration/`

#### Service Layer
- **Service Container**: Laravel-based dependency injection
- **Service Providers**: Application and PKP service registration
- **Repository Pattern**: Data access abstraction with Collectors for querying

#### Plugin System
- **Plugin Types**: Import/Export, Generic, Block, Gateway, Theme, PubId
- **Hook System**: Event-driven architecture for extensibility
- **Plugin Registry**: Centralized plugin management

#### API Architecture
- **REST API**: Modern API endpoints in `api/v1/`
- **Handler Pattern**: Request handling through specialized Handler classes
- **JSON Responses**: Standardized API response format

#### Frontend Architecture
- **Vue.js Components**: Modern reactive UI components
- **PKP UI Library**: Shared component library
- **Smarty Templates**: Server-side template rendering
- **CSS/JS Building**: Asset compilation and minification

### File Organization
- **`classes/`**: Core application logic and models
- **`controllers/`**: Request handlers and form controllers  
- **`pages/`**: Page-level handlers for user interface
- **`api/`**: REST API endpoints
- **`templates/`**: Smarty template files
- **`locale/`**: Internationalization files
- **`plugins/`**: Modular extensions
- **`tools/`**: Command-line utilities
- **`lib/pkp/`**: Shared PKP framework code

### Workflow System
- **Editorial Workflow**: Submission → Review → Copyediting → Production
- **Decision Framework**: Configurable editorial decisions with typed decision classes
- **Stage Management**: Workflow stages with file attachments and assignments
- **Notification System**: Event-driven user notifications

### Key Patterns
- **Event/Observer**: Notification and hook system
- **Factory Pattern**: Object creation through registries
- **Strategy Pattern**: Configurable behaviors (payment, authentication)
- **Facade Pattern**: Simplified access to complex subsystems via `Repo` facade

## Configuration

### Environment Variables
Required for testing and development:
- `BASEURL`: Full URL to application root
- `DBHOST`, `DBNAME`, `DBUSERNAME`, `DBPASSWORD`: Database connection
- `FILESDIR`: File storage directory
- `DBTYPE`: MySQL or PostgreSQL

### Key Config Files
- **`config.inc.php`**: Main application configuration
- **`cypress.config.js`**: E2E test configuration  
- **`lib/pkp/composer.json`**: PHP dependencies and autoloading
- **Database**: Configured via web installer or config.inc.php

## Common Development Workflows

### Working with Submissions
- Models: `Submission`, `Publication`, `SubmissionFile`
- Services: `SubmissionService`, `PublicationService`
- Key workflow: Draft → Under Review → Published/Declined

### Plugin Development
- Extend base plugin classes in `lib/pkp/classes/plugins/`
- Use hook system for event handling
- Follow PKP plugin development guidelines

### Database Changes
- Create migration classes in `classes/migration/install/` or `classes/migration/upgrade/`
- Use Doctrine Schema for cross-database compatibility
- Test migrations on both MySQL and PostgreSQL

### Frontend Development
- Vue.js components in `js/` directories
- Use PKP UI library components when available
- Build with `lib/pkp/tools/buildjs.sh`

### Testing Strategy
- PHPUnit for unit/integration tests
- Cypress for end-to-end testing
- Maintain test coverage for new features
- Use mock data and fixtures for consistent testing

## Important Notes

- This is a complex scholarly publishing platform with multi-tenant support
- Security is critical - sanitize all user inputs and validate permissions
- Performance matters - consider caching and database optimization
- Follow PKP coding standards and contribution guidelines
- Internationalization (i18n) is required for all user-facing text

## 中文开发指导 (Chinese Development Guide)

### 当前任务状态 (2025-08-05 完成全部分析)
**🎉 所有阶段已完成**: OPS系统功能文档梳理工作已全部完成！

#### 阶段1: 核心业务理解 ✅ (已完成)
1. ✅ **投稿流程**: `/classes/submission/` + `/pages/submission/` → DOCS_SUBMISSION.md
2. ✅ **预印本管理**: `/classes/preprint/` + `/pages/preprint/` → DOCS_PREPRINT.md  
3. ✅ **用户系统**: `/classes/user/` + `/pages/user/` → DOCS_USER.md

#### 阶段2: 工作流引擎 ✅ (已完成)  
1. ✅ **工作流引擎**: `/pages/workflow/` + `/classes/decision/` → DOCS_WORKFLOW.md

#### 阶段3: 编辑工作流 ✅ (已完成)
1. ✅ **编辑功能**: `/pages/authorDashboard/` + `/classes/services/` → DOCS_EDITORIAL.md
2. ✅ **通知系统**: `/classes/notification/` + `/classes/mail/` → DOCS_EDITORIAL.md

#### 阶段4: 扩展功能 ✅ (已完成)
1. ✅ **API系统**: `/api/v1/` + `/controllers/api/` → DOCS_EXTENSIONS.md
2. ✅ **插件系统**: `/plugins/` + `/lib/pkp/classes/plugins/` → DOCS_EXTENSIONS.md
3. ✅ **搜索和统计**: `/classes/search/` + `/classes/statistics/` → DOCS_EXTENSIONS.md

#### 阶段5: 系统集成 ✅ (已完成)
1. ✅ **文件管理**: `/classes/file/` + `/classes/submissionFile/` → DOCS_INTEGRATION.md
2. ✅ **DOI管理**: `/classes/doi/` → DOCS_INTEGRATION.md
3. ✅ **OAI-PMH**: `/classes/oai/` → DOCS_INTEGRATION.md

### 完成的功能文档清单
- **DOCS_SUBMISSION.md** - 投稿流程系统 (包含提交管理、发布管理、章节管理)
- **DOCS_PREPRINT.md** - 预印本管理系统 (包含预印本实体、服务层、展示版本)
- **DOCS_USER.md** - 用户系统 (包含用户管理、角色权限、认证授权)
- **DOCS_WORKFLOW.md** - 工作流引擎 (包含决策系统、阶段管理、Hook机制)
- **DOCS_EDITORIAL.md** - 编辑工作流系统 (包含作者仪表板、通知系统、邮件服务)
- **DOCS_EXTENSIONS.md** - 扩展功能系统 (包含API、插件、搜索、统计)
- **DOCS_INTEGRATION.md** - 系统集成功能 (包含文件管理、DOI管理、OAI-PMH)

### 继续任务的提示词模板

#### 开始分析特定模块：
```
我需要继续梳理OPS系统的功能文档。请帮我分析 [目录名] 模块，生成详细的功能文档，包括：

1. 主要类的作用和职责
2. 核心业务流程说明
3. 关键接口和方法描述
4. 与其他模块的依赖关系
5. 数据库表关联
6. 配置和使用要点

请参考已有的 OPS_ARCHITECTURE.md 架构文档来理解整体上下文。
```

#### 继续任务的快速提示词：
```
我需要继续OPS系统的模块功能文档梳理工作。请根据 OPS_ARCHITECTURE.md 中的阶段1计划，帮我分析投稿系统模块 (/classes/submission/ 和 /pages/submission/)，生成详细的功能文档。
```

### 文档输出格式建议
为每个模块创建独立的markdown文档：
- `DOCS_[模块名].md` (如：DOCS_SUBMISSION.md)
- 统一的文档结构和格式
- 便于后续开发时快速查阅

### 开发注意事项
- 先理解业务流程，再看技术实现
- 重点关注PKP框架的设计模式
- 注意多语言和国际化支持
- 考虑插件扩展机制