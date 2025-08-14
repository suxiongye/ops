# OPS 工作流引擎功能文档

## 概述

OPS (Open Preprint Systems) 的工作流引擎是一个简化的预印本发布工作流系统，基于 PKP 框架构建。与传统期刊的复杂多阶段审稿流程不同，OPS 采用了单一生产阶段的简化设计，专注于预印本的快速发布和管理。

## 核心设计理念

### 工作流简化策略
- **单阶段模式**: 仅使用 WORKFLOW_STAGE_ID_PRODUCTION (阶段5)
- **去除审稿流程**: 移除传统的内部审稿、外部审稿和编辑阶段
- **快速发布**: 直接从投稿到生产阶段，适合预印本快速发布需求
- **最小化决策**: 仅支持接受(发布)和拒绝两种决策类型

## 架构组件分析

### 1. 工作流处理器 (WorkflowHandler)

**文件位置**: `/pages/workflow/WorkflowHandler.php`

#### 核心特性
```php
// 限制仅支持生产阶段
if ($stageId !== WORKFLOW_STAGE_ID_PRODUCTION) {
    throw new Exception('Only the production stage is supported in OPS.');
}
```

#### 主要职责
- 继承 PKP 基础工作流处理器
- 强制限制工作流至生产阶段
- 处理预印本发布相关的用户界面
- 管理用户访问权限和角色分配

#### 关键方法
- `authorize()`: 验证用户对工作流阶段的访问权限
- `index()`: 显示工作流主界面
- `access()`: 重定向用户到合适的工作流阶段

### 2. 决策系统 (Decision System)

#### 2.1 基础决策类 (Decision.php)

**文件位置**: `/classes/decision/Decision.php`

```php
namespace APP\decision;
use PKP\decision\Decision as BaseDecision;

class Decision extends BaseDecision
{
    // OPS 的简单包装类，继承 PKP 基础功能
}
```

**设计特点**:
- 最小化扩展，主要依赖 PKP 基础实现
- 保持与 PKP 框架的兼容性
- 支持标准决策属性：ID、类型、编辑者、日期、阶段等

#### 2.2 决策仓库 (Repository.php)

**文件位置**: `/classes/decision/Repository.php`

**核心配置**:
```php
public function getDecisionTypes(): Collection
{
    return new Collection([
        new Decline(),
        new RevertDecline()
    ]);
}

public function isRecommendation(int $decision): bool
{
    return false; // OPS 不支持推荐机制
}
```

**关键特性**:
- 仅支持两种决策类型：拒绝和撤销拒绝
- 禁用推荐机制，所有决策都是最终决策
- 简化的决策工作流，适合预印本快速处理

#### 2.3 拒绝决策 (Decline.php)

**文件位置**: `/classes/decision/types/Decline.php`

```php
class Decline extends InitialDecline
{
    public function getStageId(): int
    {
        return WORKFLOW_STAGE_ID_PRODUCTION;
    }
}
```

**功能特点**:
- 继承 PKP 的初始拒绝决策类型
- 操作阶段：生产阶段 (WORKFLOW_STAGE_ID_PRODUCTION)
- 支持文件附件：上传文件和文档库文件
- 自动更新投稿状态为 STATUS_DECLINED

#### 2.4 撤销拒绝决策 (RevertDecline.php)

**文件位置**: `/classes/decision/types/RevertDecline.php`

```php
class RevertDecline extends RevertInitialDecline
{
    public function getStageId(): int
    {
        return WORKFLOW_STAGE_ID_PRODUCTION;
    }
}
```

**功能特点**:
- 允许编辑撤销之前的拒绝决策
- 将投稿状态从 STATUS_DECLINED 恢复到 STATUS_QUEUED
- 提供决策历史的可逆性操作

### 3. PKP 框架基础组件

#### 3.1 工作流阶段管理 (WorkflowStageDAO)

**文件位置**: `/lib/pkp/classes/workflow/WorkflowStageDAO.php`

**阶段定义**:
```php
const WORKFLOW_STAGE_PATH_SUBMISSION = 'submission';    // 阶段1：投稿
const WORKFLOW_STAGE_PATH_INTERNAL_REVIEW = 'internalReview'; // 阶段2：内部审稿  
const WORKFLOW_STAGE_PATH_EXTERNAL_REVIEW = 'externalReview'; // 阶段3：外部审稿
const WORKFLOW_STAGE_PATH_EDITING = 'editorial';        // 阶段4：编辑
const WORKFLOW_STAGE_PATH_PRODUCTION = 'production';    // 阶段5：生产
```

**OPS 中的应用**:
- 虽然定义了5个阶段，但 OPS 仅使用生产阶段
- 提供阶段ID与路径的双向转换功能
- 支持多语言的阶段名称翻译

#### 3.2 阶段分配管理 (StageAssignment)

**文件位置**: `/lib/pkp/classes/stageAssignment/StageAssignment.php`

**数据模型**:
```php
class StageAssignment extends DataObject
{
    private $submissionId;    // 投稿ID
    private $stageId;         // 阶段ID  
    private $userGroupId;     // 用户组ID
    private $userId;          // 用户ID
    private $dateAssigned;    // 分配日期
    private $recommendOnly;   // 仅推荐权限
    private $canChangeMetadata; // 元数据编辑权限
}
```

**权限控制**:
- `recommendOnly`: 控制用户是否仅能提出推荐而非最终决策
- `canChangeMetadata`: 控制用户是否可以编辑投稿元数据
- 支持基于用户组的角色权限管理

#### 3.3 决策数据模式 (decision.json)

**文件位置**: `/lib/pkp/schemas/decision.json`

**必需字段**:
```json
{
    "required": [
        "dateDecided",    // 决策日期
        "decision",       // 决策类型
        "editorId",       // 编辑者ID
        "stageId",        // 工作流阶段
        "submissionId"    // 投稿ID
    ]
}
```

**可选字段**:
- `actions`: 决策相关的操作列表（如发送邮件）
- `reviewRoundId`: 审稿轮次ID（OPS中不使用）
- `description`: 决策描述
- `label`: 决策标签

## 工作流状态管理

### 投稿状态流转

```
投稿创建 (STATUS_QUEUED)
    ↓
生产阶段处理
    ↓
决策制定:
├── 发布决策 → STATUS_PUBLISHED
└── 拒绝决策 → STATUS_DECLINED
    ↓
撤销拒绝 → STATUS_QUEUED (可选)
```

### 阶段权限控制

**访问控制策略**:
1. **管理员**: 对所有阶段拥有完全访问权限
2. **编辑**: 基于阶段分配的权限
3. **作者**: 仅能访问自己的投稿
4. **匿名用户**: 仅能查看已发布内容

**权限验证流程**:
```php
// 基于 WorkflowStageAccessPolicy 的权限验证
$this->addPolicy(new WorkflowStageAccessPolicy(
    $request, 
    $args, 
    $roleAssignments, 
    'submissionId', 
    $stageId, 
    PKPApplication::WORKFLOW_TYPE_EDITORIAL
));
```

## 用户界面组件

### 工作流页面结构

**主要模板**: `workflow/workflow.tpl`

**核心UI组件**:
- **提交进度条**: 显示当前工作流状态
- **决策按钮**: 提供拒绝/撤销操作
- **发布面板**: 管理预印本发布
- **文件管理**: 处理投稿文件
- **元数据编辑**: 修改投稿信息

### JavaScript 集成

**Vue.js 组件**:
- `WorkflowPage`: 主工作流页面组件
- 表单组件：引用、许可证、标题摘要等
- 列表面板：贡献者管理

**状态管理**:
```javascript
const state = {
    submission: submissionProps,
    currentPublication: currentPublicationProps,
    workingPublication: workingPublicationProps,
    canEditPublication: canEditPublication,
    canPublish: canPublish
};
```

## 扩展机制

### 钩子系统 (Hook System)

OPS 工作流引擎支持通过钩子进行扩展：

**决策处理钩子**:
- `DecisionType::runActions`: 决策执行时触发
- `Publication::publish`: 发布时触发
- `Submission::updateStatus`: 状态更新时触发

**插件扩展点**:
- 自定义决策类型
- 工作流阶段扩展
- 用户界面定制

### 插件开发指南

```php
// 示例：自定义决策类型插件
class CustomDecisionPlugin extends Plugin
{
    public function register($category, $path, $mainContextId = null)
    {
        if (parent::register($category, $path, $mainContextId)) {
            // 注册自定义决策类型
            HookRegistry::register(
                'DecisionType::getDecisionTypes', 
                [$this, 'addCustomDecisionType']
            );
            return true;
        }
        return false;
    }
}
```

## 配置和部署

### 环境配置

**必需配置项**:
```php
// config.inc.php
[workflow]
enabled_stages = "5"  // 仅启用生产阶段
default_decisions = "decline,revert_decline"
```

**数据库配置**:
- `stage_assignments`: 用户阶段分配表
- `editorial_decisions`: 编辑决策记录表
- `submissions`: 投稿状态管理表

### 性能优化

**缓存策略**:
- 工作流状态缓存
- 用户权限缓存
- 决策类型缓存

**数据库优化**:
- 投稿状态索引
- 用户分配索引
- 决策历史索引

## 安全考虑

### 权限验证

**多层权限控制**:
1. 应用层权限策略
2. 工作流阶段访问控制
3. 用户角色权限验证
4. 投稿完整性检查

**安全措施**:
- CSRF 保护
- XSS 防护
- SQL 注入防护
- 用户输入验证

### 审计追踪

**决策历史记录**:
- 完整的决策操作日志
- 用户操作时间戳
- 决策变更历史
- 文件附件记录

## 测试策略

### 单元测试

**核心测试覆盖**:
- 决策类型功能测试
- 工作流状态转换测试
- 权限验证测试
- 数据持久化测试

### 集成测试

**端到端测试场景**:
- 完整投稿到发布流程
- 用户权限交互测试
- 多用户协作测试
- 错误处理测试

### 性能测试

**负载测试指标**:
- 并发用户处理能力
- 决策处理响应时间
- 数据库查询性能
- 内存使用效率

## 故障排除

### 常见问题

**工作流访问问题**:
```php
// 检查用户是否有阶段访问权限
$accessibleStages = $this->getAuthorizedContextObject(
    Application::ASSOC_TYPE_ACCESSIBLE_WORKFLOW_STAGES
);
```

**决策执行失败**:
```php
// 验证决策类型是否支持
$decisionTypes = Repo::decision()->getDecisionTypes();
if (!$decisionTypes->contains('className', $decisionType)) {
    throw new Exception('Unsupported decision type');
}
```

### 调试工具

**日志配置**:
- 工作流操作日志
- 决策执行日志
- 权限验证日志
- 性能监控日志

**开发工具**:
- PKP 调试工具栏
- 数据库查询分析器
- 缓存状态监控
- 内存使用分析

## 最佳实践

### 开发建议

1. **遵循PKP设计模式**: 继承而非重写核心功能
2. **保持向后兼容**: 考虑升级路径
3. **测试驱动开发**: 确保核心功能稳定性
4. **文档完整性**: 维护清晰的API文档

### 部署建议

1. **渐进式部署**: 分阶段上线新功能
2. **监控告警**: 建立完善的监控体系
3. **备份策略**: 定期备份决策历史数据
4. **性能调优**: 根据实际负载调整配置

## 总结

OPS 工作流引擎通过简化传统期刊的复杂审稿流程，专注于预印本的快速发布需求。其核心设计理念是"简单而强大"，通过最小化的决策类型和单一的工作流阶段，实现了高效的预印本管理系统。

系统的可扩展性设计确保了未来功能扩展的灵活性，而基于PKP框架的继承模式保证了系统的稳定性和可维护性。对于希望快速搭建预印本服务器的机构来说，OPS提供了一个理想的解决方案。