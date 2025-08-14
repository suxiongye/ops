# OPS投稿系统功能文档

## 概述

OPS (Open Preprint Systems) 投稿系统是基于 PKP 框架实现的预印本管理核心模块，负责处理用户投稿、预印本发布和版本管理等核心业务功能。该系统采用了典型的 MVC 架构，结合现代的 Repository 模式和 Service 层设计。

## 模块架构

### 目录结构

```
/classes/submission/          # 核心业务逻辑层
├── Submission.php           # OPS预印本实体类 (继承PKPSubmission)
├── Repository.php          # 投稿仓库类 (继承PKP\submission\Repository)
├── DAO.php                 # 数据访问对象 (继承PKP\submission\DAO)
├── Collector.php           # 查询收集器 (继承PKP\submission\Collector)
└── maps/
    └── Schema.php          # 数据映射和序列化

/pages/submission/            # 前端页面处理层
├── SubmissionHandler.php    # 投稿向导页面处理器
└── index.php               # 路由入口文件

/api/v1/submissions/          # REST API 接口层
└── SubmissionHandler.php    # API 接口处理器
```

### 架构层次
```
前端界面 (Templates/Vue.js)
    ↓
页面处理器 (SubmissionHandler)
    ↓
API 接口层 (REST API)
    ↓
业务逻辑层 (Repository/Service)
    ↓
数据访问层 (DAO/Collector)
    ↓
数据库层 (MySQL/PostgreSQL)
```

## 核心类功能分析

### 1. Submission 类 (/classes/submission/Submission.php)

**继承关系**: `APP\submission\Submission extends PKP\submission\PKPSubmission`

**主要职责**:
- 表示OPS预印本实体，扩展PKP的通用投稿模型
- 处理预印本特有的业务逻辑和属性
- 管理版权许可和作者显示设置

**重要常量**:
```php
// 作者显示设置
const AUTHOR_TOC_DEFAULT = 0;    // 默认显示
const AUTHOR_TOC_HIDE = 1;       // 隐藏作者
const AUTHOR_TOC_SHOW = 2;       // 强制显示

// 预印本访问权限
const PREPRINT_ACCESS_OPEN = 1;  // 开放访问
```

**核心方法**:
- `_getContextLicenseFieldValue()`: 获取许可证字段值
- `getSectionId()/setSectionId()`: 管理预印本所属分区
- `getGalleys()`: 获取预印本文件版本
- `getTotalGalleyViews()`: 统计预印本浏览量
- `getHideAuthor()`: 获取作者显示设置

### 2. Repository 类 (/classes/submission/Repository.php)

**继承关系**: `APP\submission\Repository extends PKP\submission\Repository`

**主要职责**:
- 实现投稿的业务逻辑和数据操作
- 处理投稿验证、状态更新和DOI管理
- 管理预印本的生命周期

**核心方法**:
- `validateSubmit()`: 投稿验证逻辑，包括摘要必填和字数限制
- `updateStatus()`: 更新投稿状态，处理发布/撤回时的墓碑记录
- `createDois()`: 为投稿和文件创建DOI标识符

**关键验证规则**:
```php
// 摘要验证
if (!$section->getAbstractsNotRequired() && !$publication->getData('abstract', $locale)) {
    $errors['abstract'] = [$locale => [__('validator.required')]];
}

// 字数限制验证
if ($wordCount > $section->getAbstractWordCount()) {
    // 返回字数超限错误
}
```

### 3. DAO 类 (/classes/submission/DAO.php)

**继承关系**: `APP\submission\DAO extends PKP\submission\DAO`

**主要职责**:
- 处理数据库直接操作
- 提供导出功能的查询接口
- 管理投稿删除事件

**核心方法**:
- `deleteById()`: 删除投稿并触发事件
- `getExportable()`: 获取可导出的已发布投稿，支持多种过滤条件

**查询特性**:
- 支持按公开ID类型过滤
- 支持按标题和作者模糊查询
- 支持导出状态筛选
- 使用Laravel Query Builder构建复杂查询

### 4. Collector 类 (/classes/submission/Collector.php)

**继承关系**: `APP\submission\Collector extends PKP\submission\Collector`

**主要职责**:
- 构建投稿查询条件
- 提供灵活的筛选接口
- 扩展DOI状态过滤功能

**核心方法**:
- `filterBySectionIds()`: 按分区ID筛选
- `addDoiStatusFilterToQuery()`: 添加DOI状态过滤
- `addHasDoisFilterToQuery()`: 添加DOI存在性过滤

### 5. Schema 映射类 (/classes/submission/maps/Schema.php)

**继承关系**: `APP\submission\maps\Schema extends PKP\submission\maps\Schema`

**主要职责**:
- 处理数据序列化和API响应格式化
- 生成预印本查看URL
- 支持多语言字段映射

## 页面处理器分析

### SubmissionHandler (/pages/submission/SubmissionHandler.php)

**继承关系**: `APP\pages\submission\SubmissionHandler extends PKP\pages\submission\PKPSubmissionHandler`

**主要职责**:
- 处理投稿向导的前端交互
- 管理投稿流程的各个步骤
- 整合表单组件和模板渲染

**核心流程方法**:
- `start()`: 初始化投稿向导，验证用户权限和可用分区
- `complete()`: 完成投稿流程，检查发布权限
- `getReconfigureForm()`: 获取投稿重新配置表单
- `getDetailsForm()`: 获取投稿详情表单，包含字数和摘要要求
- `getFilesStep()`: 处理文件上传步骤，管理galley文件
- `getEditorsStep()`: 处理编辑器步骤，包含许可证和关联表单

**投稿向导步骤**:
1. **开始步骤**: 用户组和分区选择
2. **详情步骤**: 标题、摘要、关键词等元数据
3. **文件步骤**: 上传预印本文件和支持材料  
4. **编辑器步骤**: 许可证、版本关联、给编辑的话
5. **确认步骤**: 最终确认和提交

## API 接口分析

### SubmissionHandler (/api/v1/submissions/SubmissionHandler.php)

**继承关系**: `APP\API\v1\submissions\SubmissionHandler extends PKP\API\v1\submissions\PKPSubmissionHandler`

**主要职责**:
- 提供RESTful API接口
- 扩展作者发布权限
- 处理预印本版本关联

**扩展功能**:
- 允许作者创建和发布版本
- 提供 `relatePublication()` 接口用于版本关联
- 支持版本关系状态管理 (relationStatus, vorDoi)

**API 端点扩展**:
```php
PUT /submissions/{submissionId}/publications/{publicationId}/relate
```

## 核心业务流程

### 1. 投稿创建流程

```
用户访问投稿页面
    ↓
验证用户权限和可用分区 (start())
    ↓
填写投稿基本信息 (StartSubmission表单)
    ↓
完善投稿详情 (Details表单)
    ↓
上传文件 (文件管理系统)
    ↓
填写编辑信息 (ForTheEditors表单)
    ↓
确认提交 (Repository::validateSubmit())
    ↓
创建投稿记录并设置状态
```

### 2. 投稿验证流程

```
Repository::validateSubmit() 调用
    ↓
继承PKP基础验证规则
    ↓
检查分区摘要要求
    ↓
验证摘要字数限制
    ↓
返回验证错误列表
```

### 3. 投稿状态管理

```
投稿状态变更 (Repository::updateStatus())
    ↓
更新数据库状态
    ↓
处理发布状态变更
    ↓
管理墓碑记录 (PreprintTombstoneManager)
    ↓
触发相关事件和通知
```

### 4. DOI 管理流程

```
Repository::createDois() 调用
    ↓
检查DOI启用状态
    ↓
为预印本创建DOI
    ↓
为文件版本创建DOI
    ↓
处理创建失败异常
    ↓
返回失败信息列表
```

## 数据库关联

### 核心表结构

1. **submissions** - 投稿主表
   - `submission_id` (主键)
   - `context_id` (服务器ID)
   - `current_publication_id` (当前发布版本ID)
   - `status` (投稿状态)
   - `stage_id` (工作流阶段，OPS固定为生产阶段)

2. **publications** - 发布版本表
   - `publication_id` (主键)
   - `submission_id` (外键到submissions)
   - `section_id` (分区ID)
   - `date_published` (发布日期)
   - `doi_id` (DOI标识符)

3. **publication_galleys** - 文件版本表
   - `galley_id` (主键)
   - `publication_id` (外键到publications)
   - `submission_file_id` (文件ID)
   - `doi_id` (DOI标识符)

### 关联关系

```
submissions (1) → (n) publications → (n) publication_galleys
     ↓                    ↓                    ↓
   context             section            submission_files
     ↓                    ↓                    ↓
   servers             sections            files
```

### 统计表关联

系统包含多个统计表用于记录访问数据:
- `metrics_*` - 基础统计表
- `metrics_submission_*` - 按投稿统计
- `metrics_submission_geo_*` - 地理位置统计
- `usage_stats_*` - 使用统计

## 与其他模块的依赖关系

### 核心依赖

1. **PKP框架依赖**:
   - `PKP\submission\PKPSubmission` - 基础投稿模型
   - `PKP\submission\Repository` - 基础仓库
   - `PKP\submission\DAO` - 基础数据访问
   - `PKP\submission\Collector` - 基础查询收集器

2. **应用模块依赖**:
   - `APP\publication\Publication` - 预印本发布版本
   - `APP\section\Section` - 预印本分区管理
   - `APP\server\Server` - 服务器上下文
   - `APP\preprint\PreprintTombstoneManager` - 墓碑管理

3. **服务依赖**:
   - `APP\core\Services` - 服务容器
   - `APP\facades\Repo` - 仓库门面
   - `APP\services\StatsPublicationService` - 统计服务

### 外部集成

1. **DOI系统**: 与PKP DOI管理系统集成
2. **文件系统**: 与投稿文件管理系统集成  
3. **用户系统**: 与PKP用户和权限系统集成
4. **通知系统**: 与邮件和消息通知系统集成
5. **搜索系统**: 与全文搜索和索引系统集成

## 配置要点

### JSON Schema 配置

投稿的JSON Schema定义 (`/schemas/submission.json`):
```json
{
  "required": ["sectionId"],
  "properties": {
    "sectionId": {
      "type": "integer",
      "description": "必须指定分区ID，只能在创建时设置"
    },
    "stageId": {
      "type": "integer", 
      "description": "工作流阶段，OPS固定为生产阶段(5)",
      "default": 5,
      "validation": ["min:5", "max:5"]
    }
  }
}
```

### 工作流配置

OPS简化了PKP的多阶段工作流，只使用生产阶段:
- `WORKFLOW_STAGE_ID_PRODUCTION = 5` (唯一支持的阶段)
- 跳过同行评议和编辑审核阶段
- 直接进入发布流程

### 权限配置

投稿相关权限扩展:
- 作者可以发布自己的投稿
- 作者可以创建新版本
- 编辑和管理员拥有完整管理权限

## 开发指导

### 扩展投稿功能

1. **添加新字段**: 
   - 修改 JSON Schema
   - 扩展 Submission 类
   - 更新数据库迁移

2. **自定义验证规则**:
   - 重写 `Repository::validateSubmit()`
   - 添加特定业务验证逻辑

3. **扩展API接口**:
   - 在 API Handler 中添加新端点
   - 实现相应的权限检查

### 测试建议

1. **单元测试**: 测试Repository和DAO方法
2. **集成测试**: 测试投稿流程端到端
3. **API测试**: 验证REST接口功能
4. **前端测试**: 使用Cypress测试投稿向导

### 性能优化

1. **查询优化**: 使用Collector进行高效查询
2. **缓存策略**: 对统计数据实施缓存
3. **文件处理**: 优化大文件上传和存储
4. **索引优化**: 为常用查询字段创建索引

## 总结

OPS投稿系统是一个功能完整、架构清晰的预印本管理系统。它继承了PKP框架的强大功能，同时针对预印本发布的特点进行了专门的优化和扩展。系统采用现代的设计模式，具有良好的可扩展性和维护性，是学术出版领域的重要工具。