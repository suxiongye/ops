# OPS 开发迭代指引

## 概述

本文档基于完成的7个功能模块文档，为OPS系统的后续开发提供详细的迭代指引。通过标准化的开发流程、代码规范和最佳实践，确保开发工作能够高效进行并保持代码质量。

## 1. 快速开始指南

### 1.1 文档结构导航

**核心功能文档**：
- **DOCS_SUBMISSION.md** - 投稿流程系统 (包含提交管理、发布管理、章节管理)
- **DOCS_PREPRINT.md** - 预印本管理系统 (包含预印本实体、服务层、展示版本)
- **DOCS_USER.md** - 用户系统 (包含用户管理、角色权限、认证授权)
- **DOCS_WORKFLOW.md** - 工作流引擎 (包含决策系统、阶段管理、Hook机制)
- **DOCS_EDITORIAL.md** - 编辑工作流系统 (包含作者仪表板、通知系统、邮件服务)
- **DOCS_EXTENSIONS.md** - 扩展功能系统 (包含API、插件、搜索、统计)
- **DOCS_INTEGRATION.md** - 系统集成功能 (包含文件管理、DOI管理、OAI-PMH)

### 1.2 开发环境准备

**必需工具**：
```bash
# 依赖安装
composer install

# 代码格式化
composer fix

# JavaScript构建
lib/pkp/tools/buildjs.sh

# 数据库迁移
php tools/migration.php
```

**开发服务器**：
```bash
# 启动本地开发服务器
php -S localhost:8000

# 或使用Docker
docker-compose up -d
```

### 1.3 代码结构快速定位

**根据功能需求快速定位相关代码**：

| 功能需求 | 主要目录 | 相关文档 | 关键类 |
|---------|---------|---------|--------|
| 投稿功能 | `/classes/submission/`, `/pages/submission/` | DOCS_SUBMISSION.md | SubmissionDAO, Repository |
| 预印本管理 | `/classes/preprint/`, `/api/v1/submissions/` | DOCS_PREPRINT.md | Submission, Publication |
| 用户权限 | `/classes/user/`, `/classes/security/` | DOCS_USER.md | User, Role, UserGroup |
| 工作流修改 | `/pages/workflow/`, `/classes/decision/` | DOCS_WORKFLOW.md | WorkflowHandler, Decision |
| 编辑功能 | `/pages/authorDashboard/`, `/classes/services/` | DOCS_EDITORIAL.md | AuthorDashboardHandler |
| API开发 | `/api/v1/`, `/controllers/api/` | DOCS_EXTENSIONS.md | SubmissionHandler |
| 插件开发 | `/plugins/`, `/lib/pkp/classes/plugins/` | DOCS_EXTENSIONS.md | Plugin, Hook |
| 文件处理 | `/classes/file/`, `/classes/submissionFile/` | DOCS_INTEGRATION.md | FileManager, Repository |

## 2. 开发迭代模式

### 2.1 功能开发迭代流程

**标准开发流程**：

#### 第一步：需求分析和设计
```bash
# 1. 确定功能模块
# 2. 查阅相关功能文档
# 3. 理解现有架构和依赖
# 4. 设计实现方案
```

#### 第二步：代码实现
```bash
# 1. 创建或修改核心类
# 2. 实现业务逻辑
# 3. 添加API端点（如需要）
# 4. 更新前端组件（如需要）
```

#### 第三步：测试和验证
```bash
# 运行相关测试
lib/pkp/tools/runAllTests.sh -c  # 应用层测试
lib/pkp/tools/runAllTests.sh -C  # 库层测试

# 端到端测试
npx cypress run
```

#### 第四步：代码质量检查
```bash
# 代码格式化
composer fix

# 静态分析（如果可用）
vendor/bin/phpstan analyze
```

### 2.2 常见开发模式

#### 模式1：扩展现有功能
**适用场景**：在现有模块基础上增加新功能

**开发步骤**：
1. **定位相关文档**：根据功能找到对应的文档（如DOCS_SUBMISSION.md）
2. **理解现有架构**：阅读文档中的"核心架构"和"关键类"部分
3. **找到扩展点**：查看"Hook集成点"和"扩展接口"
4. **实现扩展**：继承基类或使用Hook机制

**示例**：扩展投稿管理功能
```php
// 参考 DOCS_SUBMISSION.md 第3.2节 SubmissionDAO
class CustomSubmissionDAO extends SubmissionDAO {
    // 扩展查询方法
    public function getByCustomCriteria($criteria) {
        // 实现自定义查询逻辑
    }
}
```

#### 模式2：新增独立功能模块  
**适用场景**：添加全新的功能模块

**开发步骤**：
1. **架构设计**：参考DOCS_*文档中的架构模式
2. **创建核心类**：按照PKP的命名和结构约定
3. **实现数据层**：创建DAO、Repository、Collector
4. **实现服务层**：创建Service类处理业务逻辑
5. **实现控制层**：创建Handler和API端点
6. **实现视图层**：创建模板和Vue组件

**目录结构模板**：
```
classes/
├── myModule/
│   ├── MyEntity.php
│   ├── MyEntityDAO.php
│   └── Repository.php
pages/
├── myModule/
│   ├── index.php
│   └── MyModuleHandler.php
api/v1/
├── myModule/
│   ├── index.php
│   └── MyModuleHandler.php
```

#### 模式3：插件开发
**适用场景**：开发可选的功能扩展

**开发步骤**：
1. **选择插件类型**：参考DOCS_EXTENSIONS.md第2.1节插件架构
2. **创建插件结构**：按照标准插件目录结构
3. **实现插件类**：继承相应的插件基类
4. **注册Hook**：使用Hook机制集成到核心功能
5. **添加配置**：创建settings.xml和locale文件

**插件模板**：
```php
// 参考 DOCS_EXTENSIONS.md 第2.2节插件开发规范
class MyPlugin extends GenericPlugin {
    public function register($category, $path, $mainContextId = null) {
        if (parent::register($category, $path, $mainContextId)) {
            // 注册Hook
            Hook::add('TemplateManager::display', [$this, 'handleTemplate']);
            return true;
        }
        return false;
    }
}
```

## 3. 核心开发模式

### 3.1 数据层开发模式

#### Repository模式实现
**参考文档**：DOCS_SUBMISSION.md 第1.2节、DOCS_PREPRINT.md 第2.1节

**实现模板**：
```php
class MyEntityRepository extends PKPRepository {
    public function __construct(MyEntityDAO $dao, Request $request, SchemaService $schemaService) {
        parent::__construct($dao, $request, $schemaService);
    }
    
    public function getCollector(): Collector {
        return app(MyEntityCollector::class);
    }
    
    public function getSchemaMap(): SchemaMap {
        return app(MyEntitySchemaMap::class);
    }
}
```

#### Collector模式查询
**参考文档**：DOCS_USER.md 第1.2节、DOCS_PREPRINT.md 第2.2节

**查询实现**：
```php
// 使用Collector进行复杂查询
$collector = Repo::myEntity()->getCollector()
    ->filterByContextIds([$contextId])
    ->filterByStatus([STATUS_PUBLISHED])
    ->orderBy(Collector::ORDERBY_DATE_PUBLISHED);

$entities = $collector->getMany();
```

### 3.2 服务层开发模式

#### 业务逻辑封装
**参考文档**：DOCS_EDITORIAL.md 第1.2节、DOCS_EXTENSIONS.md 第1.1节

**服务类模板**：
```php
class MyEntityService extends PKPService {
    public function get(int $id): ?MyEntity {
        return Repo::myEntity()->get($id);
    }
    
    public function add(MyEntity $entity, Request $request): MyEntity {
        // 业务逻辑验证
        $this->validate($entity);
        
        // 数据持久化
        $id = Repo::myEntity()->add($entity);
        
        // 触发事件  
        event(new MyEntityAdded($id));
        
        return Repo::myEntity()->get($id);
    }
}
```

### 3.3 API开发模式

#### RESTful API实现
**参考文档**：DOCS_EXTENSIONS.md 第1.1节API系统模块

**API Handler模板**：
```php
class MyEntityHandler extends PKPHandler {
    public function get($slimRequest, $response, $args) {
        $entity = Repo::myEntity()->get((int) $args['id']);
        
        if (!$entity) {
            return $response->withStatus(404)->withJsonError('api.404.resourceNotFound');
        }
        
        return $response->withJson(
            Repo::myEntity()->getSchemaMap()->map($entity)
        );
    }
    
    public function add($slimRequest, $response, $args) {
        $params = $slimRequest->getParsedBody();
        
        // 验证输入
        $errors = Repo::myEntity()->validate($params);
        if (!empty($errors)) {
            return $response->withStatus(400)->withJson($errors);
        }
        
        // 创建实体
        $entity = Repo::myEntity()->newDataObject($params);
        $id = Repo::myEntity()->add($entity);
        
        return $response->withJson(
            Repo::myEntity()->getSchemaMap()->map(
                Repo::myEntity()->get($id)
            )
        );
    }
}
```

### 3.4 前端开发模式

#### Vue.js组件开发
**参考文档**：DOCS_EDITORIAL.md 第1.1节作者仪表板

**组件实现模板**：
```javascript
// MyEntityComponent.vue
export default {
    name: 'MyEntityComponent',
    props: {
        entity: {
            type: Object,
            required: true
        }
    },
    data() {
        return {
            isLoading: false,
            errors: {}
        };
    },
    methods: {
        async saveEntity() {
            this.isLoading = true;
            try {
                const response = await this.$http.put(
                    this.entity._href,
                    this.entity
                );
                this.$emit('updated', response.data);
            } catch (error) {
                this.errors = error.response.data;
            } finally {
                this.isLoading = false;
            }
        }
    }
};
```

## 4. 开发最佳实践

### 4.1 代码质量标准

#### 命名约定
**参考文档**：所有DOCS_*文档中的命名模式

**类命名**：
```php
// DAO类
class MyEntityDAO extends DAO

// Repository类  
class Repository extends PKPRepository

// Service类
class MyEntityService extends PKPService

// Handler类
class MyEntityHandler extends PKPHandler
```

**方法命名**：
```php
// CRUD操作
public function get(int $id): ?MyEntity
public function getMany(): Collection  
public function add(MyEntity $entity): int
public function edit(MyEntity $entity, array $params): void
public function delete(MyEntity $entity): void

// 查询方法
public function getByContextId(int $contextId): Collection
public function getPublished(): Collection
```

#### 错误处理
```php
// 使用异常处理
try {
    $result = Repo::myEntity()->add($entity);
} catch (ValidationException $e) {
    return $response->withStatus(400)->withJson($e->getErrors());
} catch (Exception $e) {
    error_log($e->getMessage());
    return $response->withStatus(500)->withJsonError('api.500.internalServerError');
}
```

#### 国际化处理
```php
// 所有用户界面文本必须本地化
$message = __('myPlugin.message.success');

// 模板中使用
{translate key="myPlugin.message.success"}
```

### 4.2 安全开发实践

#### 输入验证
**参考文档**：DOCS_USER.md 第3.2节安全机制

```php
// 使用Validator类
$validator = ValidatorFactory::make(
    $params,
    Repo::myEntity()->getSchemaRules()
);

if ($validator->fails()) {
    return $response->withStatus(400)->withJson($validator->errors());
}
```

#### 权限检查
**参考文档**：DOCS_USER.md 第2节角色和权限系统

```php
// 检查用户权限
if (!$this->getAuthorizedContextObject(ASSOC_TYPE_USER)->hasRole(ROLE_ID_MANAGER)) {
    return $response->withStatus(403)->withJsonError('api.403.unauthorized');
}
```

#### SQL注入防护
```php
// 使用参数化查询
$result = $this->retrieve(
    'SELECT * FROM my_table WHERE id = ?',
    [(int) $id]
);
```

### 4.3 性能优化实践

#### 数据库优化
**参考文档**：DOCS_SUBMISSION.md 第1.2节 Repository模式

```php
// 使用Collector进行高效查询
$collector = Repo::submission()->getCollector()
    ->filterByContextIds([$contextId])
    ->limit(20)
    ->offset(0);

// 预加载关联数据
$submissions = $collector->getMany();
$publications = Repo::publication()->getMany(
    Repo::publication()->getCollector()
        ->filterBySubmissionIds($submissions->keys())
);
```

#### 缓存策略
```php
// 使用Laravel缓存
$result = Cache::remember("myentity.{$id}", 3600, function() use ($id) {
    return Repo::myEntity()->get($id);
});
```

### 4.4 测试策略

#### 单元测试
```php
class MyEntityTest extends PKPTestCase {
    public function testCreate() {
        $entity = new MyEntity();
        $entity->setName('Test Entity');
        
        $id = Repo::myEntity()->add($entity);
        
        $this->assertIsInt($id);
        $this->assertGreaterThan(0, $id);
        
        $retrieved = Repo::myEntity()->get($id);
        $this->assertEquals('Test Entity', $retrieved->getName());
    }
}
```

#### 集成测试
```php
class MyEntityAPITest extends PKPTestCase {
    public function testGetEntity() {
        $response = $this->get('/api/v1/myentities/1');
        
        $response->assertStatus(200);
        $response->assertJsonStructure([
            'id',
            'name',
            'dateCreated'
        ]);
    }
}
```

## 5. 特定场景开发指引

### 5.1 工作流扩展开发

**适用场景**：需要修改或扩展编辑工作流

**参考文档**：DOCS_WORKFLOW.md

**开发步骤**：
1. **理解现有工作流**：阅读DOCS_WORKFLOW.md第1节决策系统
2. **创建新决策类型**：
```php
class MyCustomDecision extends Decision {
    public const MY_CUSTOM_DECISION = 100;
    
    public function getDecision(): int {
        return self::MY_CUSTOM_DECISION;
    }
}
```
3. **注册决策处理器**：
```php
Hook::add('Decision::add', [$this, 'handleMyCustomDecision']);
```

### 5.2 文件处理功能开发

**适用场景**：需要处理文件上传、下载或转换

**参考文档**：DOCS_INTEGRATION.md 第1节文件管理系统

**开发步骤**：
1. **选择文件类型**：根据DOCS_INTEGRATION.md第1.2节选择合适的文件阶段
2. **实现文件处理**：
```php
class MyFileService extends PKPService {
    public function processFile(SubmissionFile $submissionFile): bool {
        $fileManager = new FileManager();
        $filePath = $submissionFile->getData('path');
        
        // 处理文件逻辑
        return $this->doProcessing($filePath);
    }
}
```

### 5.3 DOI集成开发

**适用场景**：需要为新类型内容添加DOI支持

**参考文档**：DOCS_INTEGRATION.md 第2节DOI管理系统

**开发步骤**：
1. **扩展DOI Repository**：
```php
class MyDOIRepository extends Repository {
    public function mintMyEntityDoi(MyEntity $entity, Context $context): ?int {
        $doiSuffix = $this->generateSuffixPattern($entity, $context);
        return $this->mintAndStoreDoi($context, $doiSuffix);
    }
}
```

### 5.4 搜索功能扩展

**适用场景**：需要为新内容类型添加搜索支持

**参考文档**：DOCS_EXTENSIONS.md 第3.1节搜索系统模块

**开发步骤**：
1. **扩展搜索索引**：
```php
class MyEntitySearchIndex extends SubmissionSearchIndex {
    public function myEntityMetadataChanged($myEntity) {
        $this->submissionMetadataChanged($myEntity->getSubmissionId());
    }
}
```

## 6. 调试和故障排除

### 6.1 常见问题诊断

#### 数据库连接问题
```bash
# 检查数据库配置
cat config.inc.php | grep database

# 测试数据库连接
php -r "new PDO('mysql:host=localhost;dbname=ops', 'user', 'pass');"
```

#### 权限问题
```bash
# 检查文件权限
ls -la files/
ls -la cache/

# 修复权限
chmod -R 755 files/
chmod -R 755 cache/
```

#### Hook调试
```php
// 启用Hook调试
define('ENABLE_HOOK_DEBUG', true);

// 查看Hook调用
error_log('Hook called: ' . $hookName);
```

### 6.2 性能分析

#### 查询分析
```bash
# 启用慢查询日志
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
```

#### 内存使用分析
```php
// 监控内存使用
error_log('Memory usage: ' . memory_get_usage(true));
error_log('Peak memory: ' . memory_get_peak_usage(true));
```

## 7. 部署和维护

### 7.1 生产环境部署

#### 代码部署检查清单
- [ ] 运行所有测试：`lib/pkp/tools/runAllTests.sh`
- [ ] 代码格式检查：`composer fix`
- [ ] 构建前端资源：`lib/pkp/tools/buildjs.sh`
- [ ] 数据库迁移：`php tools/migration.php`
- [ ] 清理缓存：`rm -rf cache/*`
- [ ] 检查文件权限
- [ ] 验证配置文件

#### 性能优化配置
```php
// config.inc.php 生产环境配置
[general]
installed = On
base_url = "https://your-domain.com"
enable_cdn = On
compression = On

[cache]
cache = file
cache_dir = cache/

[database]
debug = Off
```

### 7.2 监控和维护

#### 日志监控
```bash
# 检查错误日志
tail -f error_log

# 检查Apache/Nginx日志
tail -f /var/log/apache2/error.log
```

#### 定期维护任务
```bash
# 计划任务配置
0 2 * * * cd /path/to/ops && php tools/runScheduledTasks.php

# 搜索索引重建
php tools/rebuildSearchIndex.php

# 统计数据处理
php tools/processUsageStats.php
```

## 8. 社区和资源

### 8.1 官方资源
- **PKP文档**：https://docs.pkp.sfu.ca/
- **OPS源码**：https://github.com/pkp/ops
- **PKP论坛**：https://forum.pkp.sfu.ca/
- **开发者文档**：https://docs.pkp.sfu.ca/dev/

### 8.2 开发社区
- **GitHub讨论**：参与issues和pull requests讨论
- **开发者邮件列表**：订阅PKP开发者邮件列表
- **Slack频道**：加入PKP开发者Slack工作区

### 8.3 学习资源
- **PKP学校**：在线培训课程
- **代码示例**：GitHub上的示例插件
- **技术博客**：PKP官方技术博客

## 总结

本开发迭代指引基于完整的OPS功能文档分析，提供了：

1. **标准化开发流程**：从需求分析到部署的完整流程
2. **核心开发模式**：Repository、Service、API、前端组件等标准模式
3. **最佳实践指南**：代码质量、安全、性能、测试等方面的实践
4. **特定场景指引**：工作流、文件处理、DOI、搜索等专项开发指引
5. **完整的支持体系**：调试、部署、维护的全方位支持

通过遵循这个指引，开发者可以：
- 快速定位相关代码和文档
- 采用标准化的开发模式
- 保持代码质量和安全性
- 高效完成各种开发任务
- 与OPS生态系统保持一致性

这确保了OPS系统的持续发展和社区贡献的质量。