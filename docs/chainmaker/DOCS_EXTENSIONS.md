# OPS 扩展功能系统文档

## 概述

本文档详细介绍了OPS（Open Preprint Systems）的扩展功能系统，包括API系统、插件系统、搜索和统计模块。这些模块为OPS提供了强大的扩展性、数据交互能力和分析功能。

## 1. API系统模块

### 1.1 REST API架构 (`/api/v1/`)

OPS基于RESTful架构提供了完整的API接口，支持前后端分离和第三方集成。

#### 核心API处理器

##### SubmissionHandler
**文件位置**：`api/v1/submissions/SubmissionHandler.php:30`

**主要功能**：
- 继承PKP的`PKPSubmissionHandler`
- 提供OPS特有的提交管理API
- 支持预印本关系管理和版本控制

**核心扩展**：
1. **关系管理API**：`PUT /submissions/{id}/publications/{publicationId}/relate`
2. **作者发布权限**：允许作者创建和发布版本
3. **生产阶段访问**：扩展作者对生产阶段的访问权限

**关键方法**：
- `relatePublication()` - 建立预印本关系
- `setupEndpoints()` - 配置API端点和权限

##### ContextHandler
**文件位置**：`api/v1/contexts/ContextHandler.php:18`

**功能**：直接继承PKP的上下文处理器，提供服务器/期刊管理API。

##### 统计API处理器

###### StatsPublicationHandler
**文件位置**：`api/v1/stats/publications/StatsPublicationHandler.php:20`

**特性**：
- 支持按章节过滤的统计查询
- 使用`sectionIds`查询参数

###### StatsEditorialHandler
**文件位置**：`api/v1/stats/editorial/StatsEditorialHandler.php`

**功能**：提供编辑统计数据的API接口。

#### API端点结构

**主要API分类**：
1. **内部API** (`_*`): 后台管理功能
   - `_dois/` - DOI管理
   - `_email/` - 邮件管理
   - `_submissions/` - 提交后台管理
   - `_uploadPublicFile/` - 公共文件上传

2. **公开API**：
   - `contexts/` - 上下文/服务器信息
   - `submissions/` - 提交和预印本
   - `users/` - 用户管理
   - `stats/` - 统计数据

3. **专用API**：
   - `dois/` - DOI服务
   - `mailables/` - 邮件模板
   - `temporaryFiles/` - 临时文件管理

### 1.2 控制器架构 (`/controllers/`)

#### API控制器

##### ManageFileApiHandler
**文件位置**：`controllers/api/file/ManageFileApiHandler.php`

**功能**：提供文件管理的API接口。

#### Grid控制器系统

**主要Grid组件**：
1. **PreprintGalleyGrid** - 预印本展示版本管理
2. **SectionGrid** - 章节管理
3. **PubIdExportGrid** - 公共标识符导出
4. **NavigationMenuGrid** - 导航菜单管理

#### Modal控制器

##### OPSPublishHandler
**文件位置**：`controllers/modals/publish/OPSPublishHandler.php`

**功能**：处理预印本发布的模态对话框操作。

### 1.3 API权限和安全

**权限控制**：
- 基于角色的访问控制（RBAC）
- 工作流阶段权限验证
- 上下文隔离和多租户支持

**安全特性**：
- API密钥认证
- CSRF保护
- 输入验证和净化
- 权限检查集成

## 2. 插件系统模块

### 2.1 插件架构和基类

OPS继承了PKP框架强大的插件系统，提供高度可扩展的架构。

#### 插件类型层次结构

1. **Plugin** - 所有插件的抽象基类
2. **LazyLoadPlugin** - 支持懒加载的插件基类
3. **专用插件类型** - 针对特定功能的插件基类

#### 插件类型分类

**按功能分类**：
1. **GenericPlugin** - 通用功能插件
2. **BlockPlugin** - 侧边栏和内容块插件
3. **ImportExportPlugin** - 数据导入导出插件
4. **GatewayPlugin** - 外部API端点插件
5. **ThemePlugin** - 主题和界面插件
6. **PubIdPlugin** - 公共标识符插件

### 2.2 OPS特有插件

#### 区块插件 (`/plugins/blocks/`)

##### BrowseBlockPlugin
**文件位置**：`plugins/blocks/browse/BrowseBlockPlugin.php`

**功能**：提供预印本浏览导航块。

##### LanguageToggleBlockPlugin
**功能**：语言切换控件。

##### DevelopedByBlockPlugin
**功能**：开发者信息显示块。

#### 通用插件 (`/plugins/generic/`)

##### CrossrefPlugin
**文件位置**：`plugins/generic/crossref/CrossrefPlugin.php:33`

**主要功能**：
- 实现`IDoiRegistrationAgency`接口
- 支持DOI注册到Crossref
- 提供预印本元数据导出

**核心特性**：
1. **DOI管理**：自动DOI生成和注册
2. **批量导出**：支持批量提交到Crossref
3. **状态跟踪**：记录注册成功/失败状态
4. **Schema扩展**：向DOI实体添加Crossref特定字段

**关键方法**：
- `exportSubmissions()` - 导出提交数据
- `depositSubmissions()` - 向Crossref提交DOI
- `isPluginConfigured()` - 检查插件配置状态

##### CitationStyleLanguagePlugin
**功能**：提供多种引用格式支持（APA、MLA、Chicago等）。

##### GoogleAnalyticsPlugin
**功能**：集成Google Analytics统计。

##### OrcidProfilePlugin
**功能**：ORCID用户身份验证和管理。

#### 主题插件 (`/plugins/themes/`)

##### DefaultThemePlugin
**文件位置**：`plugins/themes/default/DefaultThemePlugin.php`

**功能**：提供OPS的默认主题界面。

#### 导入导出插件 (`/plugins/importexport/`)

##### NativeImportExportPlugin
**文件位置**：`plugins/importexport/native/NativeImportExportPlugin.php`

**功能**：
- 支持OPS原生XML格式
- 提供完整的数据导入导出功能
- 包含预印本、作者、文件等所有相关数据

### 2.3 插件生命周期管理

#### 插件注册
```php
public function register($category, $path, $mainContextId = null)
{
    // 设置插件元数据
    // 注册Hook回调
    // 注册模板资源
    return true;
}
```

#### 插件配置
- 通过`settings.xml`定义默认设置
- 支持多语言配置
- 上下文相关的设置管理

#### Hook系统集成
- 事件驱动的架构
- 优先级控制的Hook执行
- 深度系统集成能力

### 2.4 插件开发规范

#### 目录结构
```
plugins/[category]/[pluginName]/
├── [PluginName]Plugin.php      # 主插件类
├── version.xml                 # 版本信息
├── settings.xml               # 默认设置
├── locale/                    # 多语言文件
├── templates/                 # 模板文件
├── css/                      # 样式文件
└── js/                       # JavaScript文件
```

#### 核心接口
- `getDisplayName()` - 插件显示名称
- `getDescription()` - 插件描述
- `register()` - 插件注册
- `getEnabled()` - 启用状态检查

## 3. 搜索系统模块

### 3.1 预印本搜索 (`/classes/search/`)

#### PreprintSearch
**文件位置**：`classes/search/PreprintSearch.php:35`

**主要功能**：
- 继承PKP的`SubmissionSearch`
- 提供OPS特有的预印本搜索功能
- 支持多维度搜索和排序

**核心搜索功能**：

##### 搜索过滤器
**支持的搜索字段**：
1. **基本搜索**：
   - `query` - 全文搜索
   - `title` - 标题搜索
   - `authors` - 作者搜索
   - `abstract` - 摘要搜索

2. **高级搜索**：
   - `discipline` - 学科领域
   - `subject` - 主题关键词
   - `type` - 文档类型
   - `coverage` - 覆盖范围
   - `galleyFullText` - 全文内容

3. **时间过滤**：
   - `fromDate` - 起始日期
   - `toDate` - 结束日期

4. **上下文过滤**：
   - `searchServer` - 特定服务器搜索
   - `siteSearch` - 全站搜索

##### 搜索结果排序
**排序选项**：
1. **相关性排序**：`score`
2. **作者排序**：`authors`
3. **发布日期**：`publicationDate`
4. **标题排序**：`title`
5. **热度排序**：
   - `popularityAll` - 总体热度
   - `popularityMonth` - 月度热度
6. **服务器排序**：`serverTitle`

##### 核心方法
- `getSparseArray()` - 搜索结果排序处理
- `getSearchFilters()` - 获取搜索过滤器
- `formatResults()` - 格式化搜索结果
- `getSimilarityTerms()` - 获取相似内容推荐

#### PreprintSearchDAO
**文件位置**：`classes/search/PreprintSearchDAO.php`

**功能**：提供预印本搜索的数据访问层。

#### PreprintSearchIndex
**文件位置**：`classes/search/PreprintSearchIndex.php`

**功能**：管理预印本搜索索引的建立和维护。

### 3.2 搜索索引管理

**索引字段映射**：
```php
public function getIndexFieldMap()
{
    return [
        SUBMISSION_SEARCH_AUTHOR => 'authors',
        SUBMISSION_SEARCH_TITLE => 'title',
        SUBMISSION_SEARCH_ABSTRACT => 'abstract',
        SUBMISSION_SEARCH_GALLEY_FILE => 'galleyFullText',
        SUBMISSION_SEARCH_DISCIPLINE => 'discipline',
        SUBMISSION_SEARCH_SUBJECT => 'subject',
        SUBMISSION_SEARCH_TYPE => 'type',
        SUBMISSION_SEARCH_COVERAGE => 'coverage'
    ];
}
```

**搜索优化特性**：
- 全文索引支持
- 多语言搜索
- 模糊匹配和相关性评分
- 缓存机制提高性能

## 4. 统计系统模块

### 4.1 统计助手 (`/classes/statistics/`)

#### StatisticsHelper
**文件位置**：`classes/statistics/StatisticsHelper.php:22`

**主要功能**：
- 继承PKP的`PKPStatisticsHelper`
- 定义OPS特有的统计指标
- 支持COUNTER标准统计

**统计指标类型**：
1. **调查指标**：
   - `STATISTICS_METRIC_INVESTIGATIONS` - 调查总数
   - `STATISTICS_METRIC_INVESTIGATIONS_UNIQUE` - 唯一调查数

2. **请求指标**：
   - `STATISTICS_METRIC_REQUESTS` - 请求总数  
   - `STATISTICS_METRIC_REQUESTS_UNIQUE` - 唯一请求数

#### 临时统计数据访问对象

##### TemporaryItemInvestigationsDAO
**文件位置**：`classes/statistics/TemporaryItemInvestigationsDAO.php`

**功能**：管理临时项目调查统计数据。

##### TemporaryItemRequestsDAO
**文件位置**：`classes/statistics/TemporaryItemRequestsDAO.php`

**功能**：管理临时项目请求统计数据。

##### TemporaryTotalsDAO
**文件位置**：`classes/statistics/TemporaryTotalsDAO.php`

**功能**：管理临时统计总计数据。

### 4.2 统计服务集成

**统计数据收集**：
- 页面访问统计
- 文件下载统计
- 搜索行为统计
- 用户活动统计

**统计数据处理**：
- 实时数据收集
- 定期数据聚合
- 历史数据归档
- 性能优化处理

**统计报告生成**：
- 编辑统计报告
- 发布统计报告
- 使用分析报告
- 地理分布报告

## 5. 系统集成和依赖关系

### 5.1 模块间集成

**API与核心系统**：
- 通过Repository模式访问数据
- 集成权限验证系统
- 支持Hook扩展机制

**插件与核心系统**：
- Hook事件系统深度集成
- 模板系统扩展
- 数据库Schema扩展
- 设置管理集成

**搜索与内容系统**：
- 与提交系统集成
- 支持多语言内容索引
- 实时索引更新
- 缓存优化

**统计与应用数据**：
- 用户行为追踪
- 内容访问统计
- 系统性能监控
- 业务指标分析

### 5.2 数据库集成

**API数据表**：
- 使用现有核心数据表
- 支持扩展字段存储
- 维护数据一致性

**插件数据表**：
- `plugin_settings` - 插件设置存储
- `versions` - 插件版本管理
- 扩展表支持（如DOI相关表）

**搜索数据表**：
- `submission_search_objects` - 搜索对象
- `submission_search_object_keywords` - 搜索关键词
- `submission_search_keyword_list` - 关键词列表

**统计数据表**：
- `metrics` - 统计指标数据
- `usage_stats_*` - 使用统计相关表
- `temporary_*` - 临时统计数据表

## 6. 配置和部署要点

### 6.1 API配置
- RESTful路由配置
- 权限策略设置
- 响应格式标准化
- 错误处理机制

### 6.2 插件配置
- 插件加载顺序
- Hook优先级设置
- 插件设置管理
- 多语言支持配置

### 6.3 搜索配置
- 索引更新策略
- 搜索性能优化
- 缓存配置
- 多语言搜索支持

### 6.4 统计配置
- 数据收集策略
- 隐私保护设置
- 性能优化配置
- 报告生成调度

## 7. 开发和扩展指南

### 7.1 API扩展开发
1. 继承现有Handler类
2. 实现必要的端点方法
3. 配置权限和验证
4. 添加API文档

### 7.2 插件开发
1. 选择合适的插件类型
2. 实现必要的接口方法
3. 注册Hook回调
4. 添加配置和本地化

### 7.3 搜索功能扩展
1. 扩展搜索字段
2. 自定义排序逻辑
3. 优化索引策略
4. 增强搜索体验

### 7.4 统计功能扩展
1. 定义新的统计指标
2. 实现数据收集逻辑
3. 创建统计报告
4. 优化性能和存储

## 8. 技术架构特点

### 8.1 设计模式
- **RESTful架构**：标准化的API设计
- **插件架构**：高度可扩展的模块化设计
- **事件驱动**：Hook系统支持松耦合
- **MVC模式**：清晰的架构分离

### 8.2 性能优化
- **懒加载**：插件按需加载
- **缓存机制**：搜索和统计数据缓存
- **索引优化**：高效的搜索索引
- **异步处理**：统计数据异步计算

### 8.3 扩展性支持
- **Hook系统**：无侵入式功能扩展
- **插件生态**：丰富的插件支持
- **API开放**：第三方集成友好
- **多语言**：国际化和本地化支持

这个扩展功能系统为OPS提供了强大的功能扩展能力，通过API、插件、搜索和统计模块的协同工作，构建了一个完整的学术预印本发布平台生态系统。