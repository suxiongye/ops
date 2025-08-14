# OPS预印本管理功能文档

## 概述

OPS预印本管理模块是系统的前端展示和用户交互核心，负责处理预印本的查看、下载、搜索和归档功能。该模块主要包含预印本详情页面、预印本列表页面、文件管理、搜索索引以及墓碑记录管理等功能。

## 模块架构

### 目录结构

```
/classes/preprint/               # 预印本业务逻辑类
└── PreprintTombstoneManager.php # 预印本墓碑记录管理器

/pages/preprint/                 # 预印本详情页面处理
├── PreprintHandler.php         # 预印本查看和下载处理器
└── index.php                   # 路由入口

/pages/preprints/                # 预印本列表页面处理  
├── PreprintsHandler.php        # 预印本归档列表处理器
└── index.php                   # 路由入口

/classes/search/                 # 预印本搜索功能
├── PreprintSearch.php          # 预印本搜索逻辑
├── PreprintSearchIndex.php     # 预印本搜索索引维护
└── PreprintSearchDAO.php       # 预印本搜索数据访问

/controllers/grid/preprintGalleys/ # 预印本文件管理界面
├── PreprintGalleyGridHandler.php     # 文件网格处理器
├── PreprintGalleyGridRow.php         # 文件网格行
├── PreprintGalleyGridCellProvider.php # 文件网格单元格提供者
└── form/
    └── PreprintGalleyForm.php        # 文件表单

/templates/frontend/             # 前端模板
├── pages/
│   ├── preprint.tpl            # 预印本详情页模板
│   └── preprints.tpl           # 预印本列表页模板
└── objects/
    ├── preprint_details.tpl    # 预印本详情组件
    └── preprint_summary.tpl    # 预印本摘要组件
```

### 架构层次

```
用户界面 (Templates)
    ↓
页面处理器 (PreprintHandler/PreprintsHandler)
    ↓
业务逻辑层 (TombstoneManager/Search)
    ↓
数据访问层 (Repository/DAO)
    ↓
数据库层 (submissions/publications/galleys)
```

## 核心类功能分析

### 1. PreprintTombstoneManager (/classes/preprint/PreprintTombstoneManager.php)

**主要职责**:
- 管理被撤回预印本的墓碑记录
- 处理OAI-PMH协议的deleted records
- 维护预印本删除历史和元数据

**核心方法**:

#### `insertPreprintTombstone($preprint, $context, Section $section)`
为撤回的预印本创建墓碑记录：
```php
// 设置OAI标识符和集合规范
$setSpec = $context->getPath() . ':' . OAIUtils::toValidSetSpec($section->getLocalizedAbbrev());
$oaiIdentifier = 'oai:' . Config::getVar('oai', 'repository_id') . ':' . 'preprint/' . $preprint->getId();

// 创建墓碑记录
$preprintTombstone = $tombstoneDao->newDataObject();
$preprintTombstone->setDataObjectId($preprint->getId());
$preprintTombstone->stampDateDeleted();
$preprintTombstone->setSetSpec($setSpec);  
$preprintTombstone->setSetName($section->getLocalizedTitle());
$preprintTombstone->setOAIIdentifier($oaiIdentifier);
```

#### `insertTombstonesByContext(Context $context)`
为指定上下文的所有已发布投稿批量创建墓碑记录

#### `deleteTombstonesByContextId(int $contextId)`
删除指定上下文的所有墓碑记录

**使用场景**:
- 预印本从已发布状态变为其他状态时自动创建墓碑记录
- OAI-PMH协议要求保持deleted records的可追溯性
- 系统维护和数据清理

### 2. PreprintHandler (/pages/preprint/PreprintHandler.php)

**继承关系**: `APP\pages\preprint\PreprintHandler extends APP\handler\Handler`

**主要职责**:
- 处理单个预印本的查看请求
- 管理预印本文件下载
- 处理版本切换和权限验证
- 生成预印本详情页面

**重要属性**:
```php
public $context;           // 上下文对象
public $preprint;          // 预印本对象  
public $publication;       // 发布版本对象
public $galley;           // 文件版本对象
public $submissionFileId; // 文件ID
```

**核心方法**:

#### `authorize($request, &$args, $roleAssignments)`
权限验证和API令牌处理：
- 支持Bearer Token授权访问未发布内容
- 验证上下文要求和发布策略
- JWT令牌解码和兼容性处理

#### `initialize($request, $args = [])`
请求初始化和路由解析：
```php
// 获取预印本 (支持ID或URL路径)
$submission = ctype_digit((string) $urlPath)
    ? Repo::submission()->get((int) $urlPath, $request->getContext()->getId())
    : Repo::submission()->getByUrlPath($urlPath, $request->getContext()->getId());

// 权限检查
if (!$submission || 
    ($submission->getData('status') !== PKPSubmission::STATUS_PUBLISHED && !$user) || 
    ($submission->getData('status') !== PKPSubmission::STATUS_PUBLISHED && $user && !Repo::submission()->canPreview($user, $submission))) {
    $request->getDispatcher()->handle404();
}
```

#### `view($args, $request)`
预印本查看处理：
- 根据是否有galley参数决定显示Landing Page还是文件内容
- 处理版本历史和分类信息
- 生成引用信息和统计数据
- 设置SEO元标签和canonical URL

**Landing Page功能**:
- 显示预印本完整元数据
- 按主要文件和补充材料分类显示galleys
- 显示引用信息和关键词
- 提供版本历史导航

**文件查看功能**:
- 处理远程URL重定向
- 验证文件访问权限
- 重定向到下载接口

#### `download($args, $request)`
文件下载处理：
```php
// 权限验证
if ($this->userCanViewGalley($request)) {
    // 获取文件ID
    if (!$this->submissionFileId) {
        $this->submissionFileId = $this->galley->getData('submissionFileId');
    }
    
    // 验证依赖文件访问权限
    if ($this->submissionFileId != $this->galley->getData('submissionFileId')) {
        // 检查是否为依赖文件 (CSS, 图片等)
        $dependentFileIds = Repo::submissionFile()->getCollector()
            ->filterByAssoc(Application::ASSOC_TYPE_SUBMISSION_FILE, [$this->galley->getData('submissionFileId')])
            ->filterByFileStages([SubmissionFile::SUBMISSION_FILE_DEPENDENT])
            ->includeDependentFiles()
            ->getIds()->toArray();
    }
    
    // 触发使用统计事件
    if ($this->galley->getData('submissionFileId') == $this->submissionFileId) {
        event(new UsageEvent($assocType, $request->getContext(), $this->preprint, $this->galley, $submissionFile));
    }
    
    // 执行文件下载
    Services::get('file')->download($submissionFile->getData('fileId'), $filename);
}
```

#### `userCanViewGalley($request)`
用户文件访问权限检查：
- 已发布预印本：公开访问
- 未发布预印本：需要预览权限

### 3. PreprintsHandler (/pages/preprints/PreprintsHandler.php)

**继承关系**: `APP\pages\preprints\PreprintsHandler extends APP\handler\Handler`

**主要职责**:
- 处理预印本归档列表页面
- 提供分页浏览功能
- 展示分区和分类筛选
- 支持排序和搜索

**核心方法**:

#### `index($args, $request)`
预印本归档页面处理：
```php
// 分页参数处理
$page = isset($args[0]) ? (int) $args[0] : 1;
$count = $context->getData('itemsPerPage') ?: Config::getVar('interface', 'items_per_page');
$offset = $page > 1 ? ($page - 1) * $count : 0;

// 获取已发布预印本列表
$collector = Repo::submission()->getCollector()
    ->filterByContextIds([$context->getId()])
    ->filterByStatus([Submission::STATUS_PUBLISHED])
    ->orderBy(Collector::ORDERBY_DATE_PUBLISHED);

$publishedSubmissions = $collector->limit($count)->offset($offset)->getMany();

// 计算分页信息
$total = $collector->getCount();
$showingStart = $offset + 1;
$showingEnd = min($offset + $count, $offset + count($publishedSubmissions));
$nextPage = $total > $showingEnd ? $page + 1 : null;
$prevPage = $showingStart > 1 ? $page - 1 : null;
```

**模板数据**:
- `sections`: 可用分区列表
- `categories`: 分类层次结构
- `publishedSubmissions`: 当前页预印本列表
- `pubIdPlugins`: 公共标识符插件
- `authorUserGroups`: 作者用户组
- 分页相关信息

### 4. 搜索功能类

#### PreprintSearch (/classes/search/PreprintSearch.php)

**继承关系**: `APP\search\PreprintSearch extends PKP\search\SubmissionSearch`

**主要职责**:
- 扩展PKP搜索功能适配预印本
- 处理搜索结果排序和评分
- 提供特定于预印本的搜索逻辑

#### PreprintSearchIndex (/classes/search/PreprintSearchIndex.php)

**继承关系**: `APP\search\PreprintSearchIndex extends PKP\search\SubmissionSearchIndex`

**主要职责**:
- 维护预印本搜索索引
- 处理元数据变更时的索引更新
- 支持全文搜索和文件内容索引

**核心方法**:
- `submissionMetadataChanged($submission)`: 预印本元数据变更时更新索引
- 支持Hook机制允许插件扩展搜索功能

### 5. Galley管理功能

#### PreprintGalleyGridHandler (/controllers/grid/preprintGalleys/PreprintGalleyGridHandler.php)

**继承关系**: `APP\controllers\grid\preprintGalleys\PreprintGalleyGridHandler extends PKP\controllers\grid\GridHandler`

**主要职责**:
- 提供预印本文件管理界面
- 处理文件上传、编辑、删除操作
- 管理文件顺序和元数据
- 集成DOI和公共标识符管理

## 核心业务流程

### 1. 预印本查看流程

```
用户访问预印本URL
    ↓
PreprintHandler::initialize() - 路由解析和权限验证
    ↓
确定预印本和版本 (支持版本化URL)
    ↓
PreprintHandler::view() - 生成页面内容
    ↓
判断请求类型
    ├─ Landing Page: 显示完整元数据和文件列表
    └─ 文件查看: 重定向到下载或外部URL
    ↓
记录使用统计 (UsageEvent)
    ↓
渲染模板并返回响应
```

### 2. 文件下载流程

```
用户点击文件链接
    ↓
PreprintHandler::download() - 下载请求处理
    ↓
权限验证 (userCanViewGalley)
    ↓
文件类型判断
    ├─ 远程URL: 直接重定向
    └─ 本地文件: 继续处理
    ↓
依赖文件验证 (CSS/图片/附件)
    ↓
触发使用统计事件
    ↓
执行文件下载 (Services::file->download)
```

### 3. 预印本归档浏览流程

```
用户访问/preprints页面
    ↓
PreprintsHandler::index() - 列表页面处理
    ↓
获取分页参数和筛选条件
    ↓
查询已发布预印本
    ↓
按发布日期排序
    ↓
计算分页信息
    ↓
获取分区和分类数据
    ↓
渲染列表模板
```

### 4. 搜索索引更新流程

```
预印本元数据变更
    ↓
PreprintSearchIndex::submissionMetadataChanged() 触发
    ↓
检查搜索插件Hook
    ↓
提取预印本内容
    ├─ 元数据字段
    ├─ 文件内容 (全文)
    └─ 作者信息
    ↓
更新搜索索引
    ↓
清理过期索引数据
```

### 5. 墓碑记录管理流程

```
预印本状态从已发布变为其他状态
    ↓
Repository::updateStatus() 触发
    ↓
PreprintTombstoneManager::insertPreprintTombstone() 调用
    ↓
生成OAI标识符和集合规范
    ↓
创建墓碑记录
    ├─ 数据对象ID
    ├─ 删除时间戳
    ├─ OAI元数据
    └─ 分区信息
    ↓
插入数据库
    ↓
触发Hook允许插件扩展
```

## 关键接口和URL路由

### 预印本查看路由

```
/preprint/view/{id}                    # 通过ID查看
/preprint/view/{urlPath}               # 通过URL路径查看
/preprint/view/{id}/version/{versionId} # 查看特定版本
/preprint/view/{id}/{galleyId}         # 查看特定文件
/preprint/download/{id}/{galleyId}     # 下载文件
/preprint/download/{id}/{galleyId}/{fileId} # 下载依赖文件
```

### API接口支持

支持通过Authorization Header使用JWT令牌访问：
```
Authorization: Bearer {jwt_token}
```

### 预印本归档路由

```
/preprints                  # 归档首页
/preprints/{page}          # 分页浏览
```

## 模板系统

### 主要模板文件

1. **preprint.tpl** - 预印本详情页主模板
   - 显示完整元数据
   - 文件下载区域
   - 引用信息
   - 版本历史
   - 分类和关键词

2. **preprints.tpl** - 预印本列表页主模板
   - 分页导航
   - 分区筛选
   - 预印本摘要列表
   - 搜索接口

3. **preprint_details.tpl** - 预印本详情组件
   - 可重用的详情显示组件
   - 支持在不同页面中嵌入

4. **preprint_summary.tpl** - 预印本摘要组件
   - 列表页使用的摘要显示
   - 包含基本元数据和链接

### 模板变量

**预印本详情页变量**:
```php
'preprint' => $preprint,                    // 预印本对象
'publication' => $publication,              // 当前版本
'firstPublication' => $firstPublication,    // 首次发布版本
'currentPublication' => $currentPublication, // 当前版本
'galley' => $galley,                       // 当前文件版本
'primaryGalleys' => $primaryGalleys,       // 主要文件
'supplementaryGalleys' => $supplementaryGalleys, // 补充材料
'section' => $section,                     // 所属分区
'categories' => $categories,               // 分类列表
'ccLicenseBadge' => $ccLicenseBadge,      // CC许可证徽章
'parsedCitations' => $parsedCitations,    // 解析的引用
```

**归档列表页变量**:
```php
'sections' => $sections,                   // 分区列表
'categories' => $categories,               // 分类列表
'publishedSubmissions' => $publishedSubmissions, // 预印本列表
'showingStart' => $showingStart,          // 显示开始位置
'showingEnd' => $showingEnd,              // 显示结束位置
'total' => $total,                        // 总数
'nextPage' => $nextPage,                  // 下一页
'prevPage' => $prevPage,                  // 上一页
```

## 与其他模块的集成

### 1. 投稿系统集成
- 使用Submission和Publication实体
- 继承投稿的权限和状态管理
- 共享文件管理和DOI系统

### 2. 用户系统集成  
- 权限验证和预览功能
- 作者信息展示
- 用户组管理

### 3. 文件系统集成
- SubmissionFile和Galley管理
- 文件存储和下载服务
- 依赖文件处理

### 4. 搜索系统集成
- 与PKP搜索框架集成
- 支持插件扩展搜索功能
- 全文索引和元数据搜索

### 5. 统计系统集成
- UsageEvent事件记录
- 浏览量和下载量统计
- 与COUNTER协议兼容

### 6. OAI-PMH集成
- 墓碑记录支持OAI deleted records
- 元数据收割支持
- 集合规范管理

## 开发指导

### 扩展预印本展示功能

1. **自定义模板**:
   - 继承默认模板
   - 添加特定字段显示
   - 实现主题定制

2. **Hook扩展点**:
   ```php  
   // 预印本查看Hook
   Hook::call('PreprintHandler::view', [&$request, &$preprint, $publication])
   
   // 文件查看Hook  
   Hook::call('PreprintHandler::view::galley', [&$request, &$galley, &$preprint, $publication])
   
   // 文件下载Hook
   Hook::call('PreprintHandler::download', [$preprint, &$galley, &$submissionFileId])
   
   // 搜索索引Hook
   Hook::call('PreprintSearchIndex::preprintMetadataChanged', [$submission])
   
   // 墓碑记录Hook
   Hook::call('PreprintTombstoneManager::insertPreprintTombstone', [$tombstone, $preprint, $context])
   ```

3. **插件开发**:
   - 实现DisplayPlugin接口
   - 注册Hook处理器
   - 扩展模板和样式

### 性能优化建议

1. **缓存策略**:
   - 页面缓存预印本详情
   - 搜索结果缓存
   - 文件元数据缓存

2. **数据库优化**:
   - 预印本列表查询优化
   - 搜索索引维护
   - 统计数据预聚合

3. **文件服务优化**:
   - CDN文件分发
   - 缩略图生成
   - 断点续传支持

### 安全考虑

1. **访问控制**:
   - 文件下载权限验证
   - 版本访问权限检查
   - API令牌安全验证

2. **防恶意访问**:
   - 下载频率限制
   - Hot-linking防护
   - 恶意文件检测

3. **数据保护**:
   - 文件路径保护
   - 元数据隐私过滤
   - 日志记录和审计

## 总结

OPS预印本管理模块提供了完整的预印本展示、访问和管理功能。通过清晰的分层架构和灵活的扩展机制，系统能够很好地满足学术出版的需求，同时保持了良好的性能和安全性。该模块与PKP框架的深度集成，确保了功能的一致性和可维护性。