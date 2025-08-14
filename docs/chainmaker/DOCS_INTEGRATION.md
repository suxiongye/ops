# OPS 系统集成功能文档

## 概述

本文档详细介绍了OPS（Open Preprint Systems）的核心系统集成功能，包括文件管理、DOI管理和OAI-PMH模块。这些模块为OPS提供了完整的学术内容管理、标识符管理和元数据交换能力，构成了现代学术预印本发布平台的技术基础。

## 1. 文件管理系统

### 1.1 文件管理架构 (`/classes/file/`)

#### PublicFileManager
**文件位置**：`classes/file/PublicFileManager.php:22`

**主要功能**：
- 继承PKP的`PKPPublicFileManager`
- 管理公共文件的上传和访问
- 提供上下文相关的文件路径管理

**核心方法**：
- `getContextFilesPath()` - 获取上下文文件路径

**文件路径结构**：
```
{public_files_dir}/contexts/{contextId}/
```

#### LibraryFileManager
**文件位置**：`classes/file/LibraryFileManager.php:21`

**功能**：
- 继承PKP的`PKPLibraryFileManager`
- 管理服务器资源库文件
- 支持机构文档管理

### 1.2 提交文件管理 (`/classes/submissionFile/`)

#### Repository
**文件位置**：`classes/submissionFile/Repository.php:25`

**主要功能**：
- 扩展PKP基础提交文件仓库
- 管理预印本文件的生命周期
- 提供OPS特有的文件处理逻辑

**核心特性**：

##### 文件与展示版本集成
```php
public function add(SubmissionFile $submissionFile): int
{
    if ($submissionFile->getData('assocType') === Application::ASSOC_TYPE_REPRESENTATION) {
        $galley = Repo::galley()->get($submissionFile->getData('assocId'));
        // 创建文件与展示版本的关联
    }
}
```

##### 作者文件权限扩展
**支持的文件阶段**：
- `SUBMISSION_FILE_SUBMISSION` - 初始提交文件
- `SUBMISSION_FILE_NOTE` - 讨论附件文件
- `SUBMISSION_FILE_PROOF` - 校样文件（OPS扩展：允许作者访问）
- `SUBMISSION_FILE_ATTACHMENT` - 一般附件
- `SUBMISSION_FILE_DEPENDENT` - 依赖文件
- `SUBMISSION_FILE_QUERY` - 查询讨论文件

**OPS特有权限**：
```php
public function getAssignedFileStages(array $stageAssignments, int $action): array
{
    // 允许作者在生产阶段上传校样文件
    if (array_key_exists(WORKFLOW_STAGE_ID_PRODUCTION, $stageAssignments)
            && in_array(Role::ROLE_ID_AUTHOR, $stageAssignments[WORKFLOW_STAGE_ID_PRODUCTION])) {
        $allowedFileStages[] = SubmissionFile::SUBMISSION_FILE_PROOF;
    }
}
```

##### 文件删除和搜索索引集成
```php
public function deleteRelatedSubmissionFileObjects(SubmissionFile $submissionFile): void
{
    // 更新展示版本关联
    // 触发搜索索引更新事件
    event(new SubmissionFileDeleted($submissionId, $submissionFileId));
}
```

### 1.3 PKP框架文件管理架构

#### 核心文件类型系统

**文件阶段（File Stages）**：
1. **SUBMISSION_FILE_SUBMISSION** (2) - 初始提交文件
2. **SUBMISSION_FILE_NOTE** (3) - 讨论附件文件
3. **SUBMISSION_FILE_REVIEW_FILE** (4) - 外部评审文件
4. **SUBMISSION_FILE_REVIEW_ATTACHMENT** (5) - 评审者附件
5. **SUBMISSION_FILE_FINAL** (6) - 最终发布文件
6. **SUBMISSION_FILE_COPYEDIT** (9) - 编辑阶段文件
7. **SUBMISSION_FILE_PROOF** (10) - 校样/展示版本文件
8. **SUBMISSION_FILE_PRODUCTION_READY** (11) - 生产就绪文件
9. **SUBMISSION_FILE_ATTACHMENT** (13) - 一般附件
10. **SUBMISSION_FILE_DEPENDENT** (17) - 依赖文件
11. **SUBMISSION_FILE_QUERY** (18) - 查询讨论文件

#### 文档类型支持

**学术文档类型**：
- **PDF文档** - 主要的学术发布格式
- **Word文档** - 作者提交格式
- **LaTeX/XML** - 结构化学术文档
- **EPUB** - 数字出版格式

**多媒体支持**：
- **图像文件** - PNG, JPEG, SVG等
- **音频文件** - 研究数据和补充材料
- **视频文件** - 演示和说明材料
- **归档文件** - ZIP格式的多文件提交

#### 文件安全机制

**上传安全**：
- MIME类型验证
- 文件扩展名检查
- PHP文件上传阻止
- 文件大小限制

**访问控制**：
- 基于角色的文件访问权限
- 工作流阶段权限验证
- 匿名评审文件名处理
- 文件下载审计

#### 存储架构

**物理存储结构**：
```
files_dir/
├── contexts/
│   └── {contextId}/
│       └── submissions/
│           └── {submissionId}/
│               ├── submission/
│               ├── review/
│               ├── copyedit/
│               └── production/
├── temporary/
└── public/
```

**现代化存储抽象**：
- 基于Flysystem的存储抽象
- 支持多种存储后端
- 可配置的权限管理
- 自动文件清理机制

## 2. DOI管理系统

### 2.1 DOI仓库 (`/classes/doi/`)

#### Repository
**文件位置**：`classes/doi/Repository.php:34`

**主要功能**：
- 继承PKP的DOI仓库
- 提供OPS特有的DOI生成和管理
- 支持预印本和展示版本的DOI

**核心DOI功能**：

##### 预印本DOI生成
```php
public function mintPublicationDoi(Publication $publication, Submission $submission, Context $context): ?int
{
    if ($context->getData(Context::SETTING_DOI_SUFFIX_TYPE) === Repo::doi()::SUFFIX_DEFAULT) {
        $doiSuffix = $this->generateDefaultSuffix();
    } else {
        $doiSuffix = $this->generateSuffixPattern($publication, $context, 
            $context->getData(Context::SETTING_DOI_SUFFIX_TYPE), $submission);
    }
    return $this->mintAndStoreDoi($context, $doiSuffix);
}
```

##### 展示版本DOI生成
```php
public function mintGalleyDoi(Galley $galley, Publication $publication, 
    Submission $submission, Context $context): ?int
{
    // 为预印本的不同格式版本生成独立DOI
    $doiSuffix = $this->generateSuffixPattern($galley, $context, 
        $context->getData(Context::SETTING_DOI_SUFFIX_TYPE), $submission, $galley);
    return $this->mintAndStoreDoi($context, $doiSuffix);
}
```

##### DOI模式生成
**支持的DOI后缀类型**：
1. **SUFFIX_DEFAULT** - 系统生成的默认后缀
2. **SUFFIX_CUSTOM_PATTERN** - 自定义模式后缀
3. **SUFFIX_MANUAL** - 手动指定后缀

**自定义模式支持**：
```php
protected function generateSuffixPattern(DataObject $object, Context $context, 
    string $patternType, ?Submission $submission = null, ?Representation $representation = null): string
{
    switch ($patternType) {
        case self::SUFFIX_CUSTOM_PATTERN:
            $pubIdSuffixPattern = $this->getPubIdSuffixPattern($object, $context);
            $publication = $submission !== null ? 
                Repo::publication()->get($submission->getData('currentPublicationId')) : null;
            $doiSuffix = PubIdPlugin::generateCustomPattern($context, $pubIdSuffixPattern, 
                $object, $submission, $publication, $representation);
            break;
    }
}
```

#### 提交相关DOI管理
```php
public function getDoisForSubmission(int $submissionId): array
{
    // 收集提交的所有相关DOI
    // 1. 发布版本DOI
    // 2. 展示版本DOI（PDF、HTML等不同格式）
    // 3. 考虑上下文DOI类型启用设置
}
```

#### DOI验证和分配
```php
public function isAssigned(int $doiId, string $pubObjectType): bool
{
    $isAssigned = match ($pubObjectType) {
        Repo::doi()::TYPE_REPRESENTATION => Repo::galley()
            ->getCollector()
            ->filterByDoiIds([$doiId])
            ->getQueryBuilder()
            ->getCountForPagination() > 0,
        default => false,
    };
    return $isAssigned || parent::isAssigned($doiId, $pubObjectType);
}
```

### 2.2 DOI数据访问对象

#### DAO
**文件位置**：`classes/doi/DAO.php:29`

**主要功能**：
- 继承PKP的DOI DAO
- 提供批量DOI查询功能
- 支持DOI注册机构的批量操作

**批量存款查询**：
```php
public function getAllDepositableSubmissionIds(Context $context): Collection
{
    // 查询所有可存款的提交ID和DOI ID
    // 支持发布版本DOI和展示版本DOI
    // 过滤状态：未注册、错误、过期
    $q->whereIn('d.status', [Doi::STATUS_UNREGISTERED, Doi::STATUS_ERROR, Doi::STATUS_STALE]);
}
```

**复杂查询支持**：
- 根据上下文启用的DOI类型过滤
- 支持发布版本和展示版本DOI的联合查询
- 仅包含已发布状态的提交
- 提供批量DOI存款作业所需的数据

### 2.3 DOI类型和配置

**支持的DOI类型**：
1. **TYPE_PUBLICATION** - 发布版本DOI
2. **TYPE_REPRESENTATION** - 展示版本DOI

**DOI状态管理**：
1. **STATUS_UNREGISTERED** - 未注册
2. **STATUS_REGISTERED** - 已注册
3. **STATUS_ERROR** - 注册错误
4. **STATUS_STALE** - 需要更新

**集成注册机构**：
- Crossref集成（通过CrossrefPlugin）
- 支持自定义注册机构
- 批量注册和状态跟踪

## 3. OAI-PMH元数据交换系统

### 3.1 OAI-PMH服务器 (`/classes/oai/ops/`)

#### ServerOAI
**文件位置**：`classes/oai/ops/ServerOAI.py:33`

**主要功能**：
- 继承PKP的OAI基类
- 提供OPS特有的OAI-PMH服务
- 支持站点级和服务器级OAI接口

**核心OAI功能**：

##### 预印本标识符管理
```php
public function preprintIdToIdentifier($preprintId)
{
    return 'oai:' . $this->config->repositoryId . ':' . 'preprint/' . $preprintId;
}

public function identifierToPreprintId($identifier)
{
    $prefix = 'oai:' . $this->config->repositoryId . ':' . 'preprint/';
    if (strstr($identifier, $prefix)) {
        return (int) str_replace($prefix, '', $identifier);
    }
    return false;
}
```

##### 集合（Sets）管理
```php
public function setSpecToSectionId($setSpec, $serverId = null)
{
    // 解析集合规范为服务器ID和章节ID
    // 支持层次化集合结构：server:section
    $tmpArray = preg_split('/:/', $setSpec);
    if (count($tmpArray) == 1) {
        [$serverSpec] = $tmpArray;
        $sectionSpec = null;
    } elseif (count($tmpArray) == 2) {
        [$serverSpec, $sectionSpec] = $tmpArray;
    }
}
```

##### 仓库信息
```php
public function repositoryInfo()
{
    $info = new OAIRepository();
    if (isset($this->server)) {
        $info->repositoryName = $this->server->getLocalizedName();
        $info->adminEmail = $this->server->getData('contactEmail');
    } else {
        $info->repositoryName = $this->site->getLocalizedTitle();
        $info->adminEmail = $this->site->getLocalizedContactEmail();
    }
    $info->toolkitTitle = 'Open Preprint Systems';
    $info->toolkitVersion = $currentVersion->getVersionString();
    $info->toolkitURL = 'https://pkp.sfu.ca/ops/';
}
```

#### OAI接口方法

##### 记录检索
- `record($identifier)` - 获取单个记录
- `records($metadataPrefix, $from, $until, $set, $offset, $limit, &$total)` - 批量记录
- `identifiers(...)` - 仅标识符列表
- `sets($offset, $limit, &$total)` - 集合列表

##### Hook集成
```php
public function records($metadataPrefix, $from, $until, $set, $offset, $limit, &$total)
{
    $records = null;
    if (!Hook::call('ServerOAI::records', [$this, $from, $until, $set, $offset, $limit, &$total, &$records])) {
        // 默认记录检索逻辑
        $records = $this->dao->getRecords([$serverId, $sectionId], $from, $until, $set, $offset, $limit, $total);
    }
    return $records;
}
```

### 3.2 OAI数据访问对象

#### OAIDAO
**文件位置**：`classes/oai/ops/OAIDAO.php:34`

**主要功能**：
- 继承PKP的OAI DAO
- 实现OPS特有的OAI数据访问
- 提供复杂的查询和缓存机制

**核心数据访问功能**：

##### 缓存机制
```php
public function &getServer($serverId)
{
    if (!isset($this->serverCache[$serverId])) {
        $this->serverCache[$serverId] = $this->serverDao->getById($serverId);
    }
    return $this->serverCache[$serverId];
}
```

##### 集合层次结构
```php
public static function setSpec($server, $section = null): string
{
    return isset($section)
        ? $server->getPath() . ':' . OAIUtils::toValidSetSpec($section->getLocalizedAbbrev())
        : $server->getPath();
}
```

##### 复杂记录查询
```php
public function _getRecordsRecordSetQuery($setIds, $from, $until, $set, $submissionId = null, $orderBy = 'server_id, submission_id')
{
    // 构建复杂的SQL查询
    // 1. 主查询：已发布的提交
    // 2. 联合查询：已删除记录的墓碑信息
    // 3. 支持时间范围、集合过滤
    // 4. 包含OAI启用状态检查
}
```

**查询特性**：
- 支持时间范围过滤（from/until）
- 集合（set）过滤支持
- 墓碑记录处理（已删除项目）
- 服务器和章节层次过滤
- OAI启用状态检查

##### OAI记录数据设置
```php
public function setOAIData($record, $row, $isRecord = true)
{
    $server = $this->getServer($row['server_id']);
    $section = $this->getSection($row['section_id']);
    $preprintId = $row['submission_id'];
    
    $record->identifier = $oai->preprintIdToIdentifier($preprintId);
    $record->sets = [self::setSpec($server, $section)];
    
    if ($isRecord) {
        $submission = Repo::submission()->get($preprintId);
        $galleys = Repo::galley()->getCollector()
            ->filterByPublicationIds([$submission->getCurrentPublication()->getId()])
            ->getMany();
        
        $record->setData('preprint', $submission);
        $record->setData('server', $server);
        $record->setData('section', $section);
        $record->setData('galleys', $galleys);
    }
}
```

### 3.3 OAI-PMH协议支持

#### 支持的OAI-PMH动词
1. **Identify** - 仓库信息
2. **ListMetadataFormats** - 支持的元数据格式
3. **ListSets** - 可用集合列表
4. **ListIdentifiers** - 记录标识符列表
5. **ListRecords** - 完整记录列表
6. **GetRecord** - 单个记录检索

#### 元数据格式支持
- **Dublin Core (oai_dc)** - 基础元数据格式
- **可扩展格式** - 通过插件支持额外格式

#### 集合（Sets）层次结构
```
服务器级集合：{serverPath}
章节级集合：{serverPath}:{sectionAbbrev}
```

#### 恢复令牌支持
```php
public function resumptionToken($tokenId)
{
    $this->dao->clearTokens();
    $token = $this->dao->getToken($tokenId);
    return $token;
}

public function saveResumptionToken($offset, $params)
{
    $token = new OAIResumptionToken(null, $offset, $params, time() + $this->config->tokenLifetime);
    $this->dao->insertToken($token);
    return $token;
}
```

## 4. 系统集成和依赖关系

### 4.1 模块间集成

#### 文件系统与工作流集成
- **阶段化文件管理** - 文件随工作流阶段移动
- **权限集成** - 基于工作流角色的文件访问
- **通知集成** - 文件操作触发工作流通知
- **搜索集成** - 文件内容索引和搜索

#### DOI与发布流程集成
- **自动DOI生成** - 发布时自动创建DOI
- **版本DOI支持** - 不同文件格式的独立DOI
- **注册机构集成** - 与Crossref等的无缝集成
- **状态跟踪** - DOI注册状态监控

#### OAI-PMH与内容管理集成
- **实时元数据暴露** - 发布内容自动可用
- **删除处理** - 墓碑记录支持
- **多租户支持** - 服务器级和站点级访问
- **元数据同步** - 与核心数据模型同步

### 4.2 数据库架构

#### 文件管理表结构
- `files` - 物理文件存储
- `submission_files` - 提交文件元数据
- `submission_file_revisions` - 文件版本历史
- `submission_file_settings` - 文件多语言设置

#### DOI管理表结构
- `dois` - DOI核心信息
- `doi_settings` - DOI设置和状态
- 与`publications`、`publication_galleys`的外键关联

#### OAI-PMH表结构
- `oai_resumption_tokens` - 恢复令牌存储
- `data_object_tombstones` - 删除记录墓碑
- 利用现有`submissions`、`publications`表结构

### 4.3 性能优化

#### 文件系统优化
- **缓存机制** - 频繁访问文件的缓存
- **延迟加载** - 按需加载文件内容
- **压缩支持** - 大文件的压缩存储
- **CDN集成** - 静态文件的CDN支持

#### DOI系统优化
- **批量操作** - 批量DOI生成和注册
- **异步处理** - 后台DOI注册任务
- **缓存验证** - DOI验证结果缓存
- **重试机制** - 注册失败的自动重试

#### OAI-PMH优化
- **分页查询** - 大数据集的分页处理
- **缓存层** - 频繁查询的结果缓存
- **索引优化** - 数据库查询索引
- **恢复令牌** - 长时间查询的分片处理

## 5. 配置和部署

### 5.1 文件系统配置
- **存储路径** - 文件存储目录配置
- **权限设置** - 文件系统权限配置
- **大小限制** - 上传文件大小限制
- **类型限制** - 允许的文件类型配置

### 5.2 DOI系统配置
- **DOI前缀** - 机构DOI前缀设置
- **后缀模式** - DOI后缀生成模式
- **注册机构** - DOI注册服务配置
- **批量设置** - 批量操作参数

### 5.3 OAI-PMH配置
- **仓库标识** - OAI仓库标识符
- **集合设置** - 集合名称和描述
- **令牌生命期** - 恢复令牌有效期
- **访问控制** - OAI访问权限设置

## 6. 扩展和开发指南

### 6.1 文件系统扩展
1. 自定义文件类型支持
2. 新存储后端集成
3. 文件处理工作流扩展
4. 权限模型定制

### 6.2 DOI系统扩展
1. 新注册机构集成
2. 自定义DOI模式
3. 批量操作扩展
4. 状态监控增强

### 6.3 OAI-PMH扩展
1. 新元数据格式支持
2. 自定义集合定义
3. 高级查询功能
4. 性能优化定制

## 7. 技术架构特点

### 7.1 设计模式
- **仓库模式** - 数据访问抽象
- **策略模式** - 多种DOI生成策略
- **观察者模式** - 文件操作事件处理
- **工厂模式** - 对象创建和管理

### 7.2 安全特性
- **文件类型验证** - 恶意文件上传防护
- **路径遍历防护** - 文件路径安全检查
- **权限验证** - 多层次访问控制
- **数据净化** - 用户输入净化处理

### 7.3 国际化支持
- **多语言元数据** - DOI和OAI-PMH多语言支持
- **本地化文件路径** - 国际化文件名处理
- **字符编码** - UTF-8编码全面支持
- **时区处理** - 国际时间标准支持

这个系统集成架构为OPS提供了完整的学术内容管理基础设施，通过文件管理、DOI标识符管理和OAI-PMH元数据交换的协同工作，构建了一个符合国际标准的现代化学术预印本发布平台。