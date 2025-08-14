# OPS用户系统功能文档

## 概述

OPS用户系统是基于PKP框架的用户和权限管理核心模块，负责处理用户注册、认证、角色分配、权限控制等功能。该系统支持多租户架构，用户可以在不同服务器（上下文）中拥有不同的角色和权限。

## 模块架构

### 目录结构

```
/pages/user/                     # 用户页面处理层
├── UserHandler.php             # OPS用户页面处理器 (继承PKP)
└── index.php                   # 路由入口

/api/v1/users/                   # REST API 接口层
└── UserHandler.php             # OPS用户API处理器 (继承PKP)

/classes/components/forms/context/  # OPS特定表单组件
└── UserAccessForm.php          # 用户访问控制表单

lib/pkp/classes/user/            # PKP用户系统核心
├── User.php                    # 用户实体类
├── Repository.php              # 用户仓库
├── DAO.php                     # 用户数据访问对象
├── Collector.php               # 用户查询收集器
├── UserStageAssignmentDAO.php  # 用户阶段分配DAO
└── form/                       # 用户相关表单
    ├── RegistrationForm.php    # 用户注册表单
    └── UserFormHelper.php     # 用户表单辅助类

lib/pkp/classes/userGroup/       # 用户组管理
├── UserGroup.php              # 用户组实体类
├── Repository.php             # 用户组仓库
└── relationships/             # 用户组关系
    ├── UserUserGroup.php      # 用户-用户组关系
    └── UserGroupStage.php     # 用户组-阶段关系

/lib/pkp/pages/user/            # PKP用户页面基类
└── PKPUserHandler.php         # PKP用户页面处理器基类

/registry/                      # 配置文件
└── userGroups.xml             # OPS用户组定义

/lib/pkp/schemas/               # 数据架构定义
├── user.json                  # 用户数据架构
└── userGroup.json             # 用户组数据架构
```

### 架构层次

```
前端界面 (Templates/Vue.js)
    ↓
页面处理器 (UserHandler)
    ↓  
API 接口层 (REST API)
    ↓
业务逻辑层 (Repository/Service)
    ↓
权限控制层 (Role/UserGroup)
    ↓
数据访问层 (DAO/Collector)
    ↓
数据库层 (users/user_groups/roles)
```

## 核心类功能分析

### 1. User 类 (/lib/pkp/classes/user/User.php)

**继承关系**: `PKP\user\User extends PKP\identity\Identity`

**主要职责**:
- 表示系统中的用户实体
- 管理用户基本信息和身份验证
- 处理用户角色和权限

**重要属性**:
```php
protected $_roles = [];  // 按上下文分组的用户角色
```

**核心方法**:
- `getUsername()/setUsername()`: 用户名管理
- `getAuthStr()/setAuthStr()`: 外部认证标识符 (如Shibboleth)
- `getSignature()`: 用户签名信息
- `getEmail()`: 用户邮箱地址
- `getFullName()`: 用户全名

**JSON Schema字段**:
```json
{
  "affiliation": "多语言机构信息",
  "biography": "多语言个人简介", 
  "country": "国家代码",
  "dateRegistered": "注册时间",
  "dateValidated": "验证时间",
  "email": "邮箱地址",
  "familyName": "多语言姓氏",
  "givenName": "多语言名字",
  "username": "用户名",
  "phone": "电话号码",
  "mailingAddress": "邮寄地址",
  "signature": "多语言签名"
}
```

### 2. User Repository (/lib/pkp/classes/user/Repository.php)

**主要职责**:
- 用户业务逻辑和数据操作
- 用户权限验证和角色管理
- 用户创建、更新、删除操作

**核心方法**:

#### `get(int $id, $allowDisabled = false): ?User`
根据ID获取用户，支持禁用用户查询

#### `getByApiKey(string $apiKey): ?User`
通过API密钥获取用户：
```php
return $this->getCollector()
    ->filterBySettings(['apiKey' => $apiKey])
    ->getMany()
    ->first();
```

#### `getByUsername(string $username, bool $allowDisabled = false): ?User`
根据用户名获取用户

#### `getByEmail(string $email, bool $allowDisabled = false): ?User` 
根据邮箱获取用户

#### `canCurrentUserRecommendOnly(User $user, int $contextId): bool`
检查当前用户是否只能推荐指定用户：
```php
// 检查被推荐用户是否为审稿人
if (!$roleDao->userHasRole($contextId, $userId, Role::ROLE_ID_REVIEWER)) {
    return false;
}

// 检查当前用户是否有管理权限
if (!$roleDao->userHasRole($contextId, $currentUser->getId(), 
    [Role::ROLE_ID_MANAGER, Role::ROLE_ID_SITE_ADMIN, Role::ROLE_ID_SUB_EDITOR])) {
    return false;
}
```

#### `userHasRole(int $userId, array|int $roleIds, int $contextId = null): bool`
检查用户是否拥有特定角色

#### `getAccessibleWorkflowStages(int $userId, int $contextId, Submission $submission): array`
获取用户在投稿工作流中可访问的阶段

### 3. UserGroup 类 (/lib/pkp/classes/userGroup/UserGroup.php)

**继承关系**: `PKP\userGroup\UserGroup extends PKP\core\DataObject`

**主要职责**:
- 表示用户组实体
- 管理角色ID和权限设置
- 处理用户组与上下文的关联

**核心方法**:
- `getRoleId()/setRoleId()`: 角色ID管理
- `getPath()/setPath()`: 角色路径
- `getContextId()/setContextId()`: 上下文ID
- `getDefault()/setDefault()`: 默认用户组标识
- `getPermitSelfRegistration()`: 是否允许自主注册
- `getPermitMetadataEdit()`: 是否允许编辑元数据

**JSON Schema字段**:
```json
{
  "abbrev": "多语言简称",
  "name": "多语言名称",
  "contextId": "上下文ID",
  "permitSelfRegistration": "允许自主注册",
  "permitMetadataEdit": "允许编辑元数据", 
  "recommendOnly": "仅推荐权限",
  "isDefault": "默认用户组",
  "roleId": "角色ID",
  "showTitle": "显示头衔"
}
```

### 4. UserGroup Repository (/lib/pkp/classes/userGroup/Repository.php)

**主要职责**:
- 用户组业务逻辑和数据操作
- 用户组验证和权限管理
- 用户组与用户的关系维护

**重要常量**:
```php
// 不能修改元数据编辑权限的角色
const NOT_CHANGE_METADATA_EDIT_PERMISSION_ROLES = [Role::ROLE_ID_MANAGER];
```

**核心方法**:
- `validate()`: 用户组数据验证
- `add()`: 添加用户组
- `edit()`: 编辑用户组  
- `delete()`: 删除用户组
- `assignUserToGroup()`: 将用户分配到用户组
- `removeUserFromGroup()`: 从用户组移除用户

### 5. OPS扩展组件

#### UserHandler (/pages/user/UserHandler.php)

**继承关系**: `APP\pages\user\UserHandler extends PKP\pages\user\PKPUserHandler`

**主要职责**:
- 处理OPS特定的用户页面请求
- 验证服务器设置完整性

**核心方法**:
```php
public function _checkIncompleteSetup($server)
{
    // 检查服务器必要设置是否完整
    if ($server->getLocalizedAcronym() == '' || 
        $server->getData('contactEmail') == '' ||
        $server->getData('contactName') == '' || 
        $server->getLocalizedData('abbreviation') == '') {
        return true;
    }
    return false;
}
```

#### UserAccessForm (/classes/components/forms/context/UserAccessForm.php)

**继承关系**: `APP\components\forms\context\UserAccessForm extends PKP\components\forms\context\PKPUserAccessForm`

**主要职责**:
- 扩展PKP用户访问设置表单
- 添加OPS特定的预印本访问控制

**OPS特定字段**:
```php
$this->addField(new FieldOptions('restrictPreprintAccess', [
    'label' => __('manager.setup.siteAccess.viewContent'),
    'value' => (bool) $context->getData('restrictPreprintAccess'),
    'options' => [
        ['value' => true, 'label' => __('manager.setup.restrictPreprintAccess')],
    ],
]));
```

## 用户角色系统

### OPS角色定义 (/registry/userGroups.xml)

```xml
<!-- 管理员角色 -->
<group roleId="0x00000010" stages="1,5" name="default.groups.name.manager" 
       permitMetadataEdit="true" />

<!-- 版块编辑（主持人）角色 -->  
<group roleId="0x00000011" stages="1,5" name="default.groups.name.sectionEditor"
       permitMetadataEdit="true" />

<!-- 作者角色 -->
<group roleId="0x00010000" stages="1,5" name="default.groups.name.author" 
       permitSelfRegistration="true" permitMetadataEdit="true" />

<!-- 读者角色 -->
<group roleId="0x00100000" stages="" name="default.groups.name.reader"
       permitSelfRegistration="true" />
```

### 角色权限说明

1. **Manager (0x00000010)**:
   - 服务器管理员
   - 拥有所有权限
   - 可以访问所有工作流阶段 (1,5)
   - 允许编辑元数据

2. **Section Editor (0x00000011)**:
   - 版块编辑/主持人
   - 管理特定版块内容
   - 可以访问投稿和生产阶段
   - 允许编辑元数据

3. **Author (0x00010000)**:
   - 作者角色
   - 可以自主注册
   - 允许投稿和编辑自己的预印本
   - 允许编辑元数据

4. **Reader (0x00100000)**:
   - 读者角色  
   - 可以自主注册
   - 仅可查看已发布内容
   - 不参与工作流阶段

### 权限验证机制

```php
// 角色检查示例
$roleDao = DAORegistry::getDAO('RoleDAO');

// 检查用户是否为审稿人
$isReviewer = $roleDao->userHasRole($contextId, $userId, Role::ROLE_ID_REVIEWER);

// 检查用户是否有管理权限
$hasManagementRole = $roleDao->userHasRole($contextId, $userId, [
    Role::ROLE_ID_MANAGER, 
    Role::ROLE_ID_SITE_ADMIN, 
    Role::ROLE_ID_SUB_EDITOR
]);

// 获取用户在上下文中的所有角色
$userRoles = $roleDao->getByUserId($userId, $contextId);
```

## 核心业务流程

### 1. 用户注册流程

```
用户访问注册页面
    ↓
填写注册表单 (RegistrationForm)
    ↓
验证用户输入数据
    ↓
检查用户名和邮箱唯一性
    ↓
创建用户记录 (Repository::add)
    ↓
分配默认用户组 (通常为Reader)
    ↓
发送验证邮件 (可选)
    ↓
触发用户注册事件 (UserRegisteredContext)
    ↓
重定向到确认页面
```

### 2. 用户认证流程

```
用户提交登录信息
    ↓  
PKPUserHandler::validate() 验证
    ↓
检查用户名/密码组合
    ↓
验证用户状态 (未禁用/已验证)
    ↓
创建用户会话
    ↓
加载用户角色和权限
    ↓
重定向到目标页面或仪表板
```

### 3. 外部认证流程 (Shibboleth等)

```
外部认证系统重定向
    ↓
PKPUserHandler 接收认证信息
    ↓
检查 authStr 字段匹配
    ↓
如无匹配用户则创建新用户
    ↓
更新用户信息 (可选)
    ↓
创建会话并登录
```

### 4. 角色分配流程

```
管理员访问用户管理页面
    ↓
选择用户和目标用户组
    ↓
UserGroupRepository::assignUserToGroup() 调用
    ↓
验证权限和用户组有效性
    ↓
创建 user_user_groups 关系记录
    ↓
更新用户缓存角色信息
    ↓
触发角色变更事件
```

### 5. 权限检查流程

```
用户访问受保护资源
    ↓
Authorization Policy 拦截请求
    ↓
获取用户当前角色列表
    ↓
检查角色是否满足访问要求
    ↓
验证上下文特定权限
    ↓
检查工作流阶段访问权限
    ↓
允许访问 OR 返回403错误
```

## 数据库关联

### 核心表结构

1. **users** - 用户主表
   - `user_id` (主键)
   - `username` (用户名)
   - `email` (邮箱)
   - `password` (密码哈希)
   - `date_registered` (注册时间)
   - `date_validated` (验证时间)
   - `disabled` (禁用标志)

2. **user_groups** - 用户组表
   - `user_group_id` (主键)
   - `context_id` (上下文ID)
   - `role_id` (角色ID)
   - `is_default` (默认标志)
   - `permit_self_registration` (允许自注册)
   - `permit_metadata_edit` (允许编辑元数据)

3. **user_user_groups** - 用户-用户组关系表
   - `user_group_id` (外键到user_groups)
   - `user_id` (外键到users)

4. **user_settings** - 用户扩展设置表
   - `user_id` (外键到users)
   - `locale` (语言代码)
   - `setting_name` (设置名称)
   - `setting_value` (设置值)

5. **user_group_settings** - 用户组扩展设置表
   - `user_group_id` (外键到user_groups)
   - `locale` (语言代码)  
   - `setting_name` (设置名称)
   - `setting_value` (设置值)

### 关联关系

```
users (1) ←→ (n) user_user_groups (n) ←→ (1) user_groups
  ↓                                           ↓
user_settings                            user_group_settings
  ↓                                           ↓
contexts (servers)                        contexts (servers)
```

### 权限相关表

- **roles**: 系统角色定义
- **user_group_stage**: 用户组与工作流阶段关系
- **stage_assignments**: 用户在特定投稿阶段的分配
- **subeditor_submission_group**: 副编辑的投稿组分配

## API接口设计

### 用户相关API端点

```
GET    /api/v1/users              # 获取用户列表
GET    /api/v1/users/{id}         # 获取特定用户信息
POST   /api/v1/users              # 创建新用户
PUT    /api/v1/users/{id}         # 更新用户信息
DELETE /api/v1/users/{id}         # 删除用户

GET    /api/v1/userGroups         # 获取用户组列表
POST   /api/v1/userGroups         # 创建用户组
PUT    /api/v1/userGroups/{id}    # 更新用户组
DELETE /api/v1/userGroups/{id}    # 删除用户组
```

### 认证和授权

- 支持JWT令牌认证
- API密钥认证
- 会话认证
- 外部认证集成 (OIDC, LDAP等)

## 安全特性

### 密码安全

- 使用PHP password_hash() 进行密码加密
- 支持密码复杂度策略
- 密码重置令牌机制
- 防暴力破解限制

### 会话安全

- 安全的会话管理
- CSRF令牌保护
- 会话超时控制
- 同时登录限制

### 权限控制

- 基于角色的访问控制 (RBAC)
- 上下文相关权限
- 细粒度工作流权限
- API访问权限控制

### 数据保护

- 用户个人信息保护
- GDPR合规支持
- 数据脱敏和匿名化
- 审计日志记录

## 扩展和集成

### 自定义用户字段

通过user_settings表支持自定义字段：
```php
// 添加自定义设置
$user->setData('customField', $value, $locale);

// 读取自定义设置  
$value = $user->getData('customField', $locale);
```

### 外部认证集成

- Shibboleth SSO
- LDAP/Active Directory
- OAuth 2.0 / OpenID Connect
- SAML 2.0

### 插件扩展点

```php
// 用户注册Hook
Hook::call('User::validate', [$user, &$errors]);

// 用户登录Hook
Hook::call('User::login', [$user]);

// 角色分配Hook
Hook::call('UserGroup::assignUser', [$userGroup, $user]);
```

## 开发指导

### 创建自定义用户组

```php
$userGroup = Repo::userGroup()->newDataObject();
$userGroup->setContextId($contextId);
$userGroup->setRoleId(Role::ROLE_ID_AUTHOR);
$userGroup->setDefault(false);
$userGroup->setData('name', ['en' => 'Custom Author Group'], 'en');
$userGroup->setData('abbrev', ['en' => 'CAG'], 'en');

$userGroupId = Repo::userGroup()->add($userGroup);
```

### 用户权限检查

```php
// 检查用户是否可以访问特定功能
if (Repo::user()->userHasRole($userId, Role::ROLE_ID_MANAGER, $contextId)) {
    // 允许管理员操作
}

// 检查复合权限
$hasEditPermission = Repo::user()->userHasRole($userId, [
    Role::ROLE_ID_MANAGER,
    Role::ROLE_ID_SUB_EDITOR
], $contextId);
```

### 自定义认证

```php
class CustomAuthPlugin extends AuthPlugin {
    public function authenticate($username, $password) {
        // 自定义认证逻辑
        return $this->callExternalAuth($username, $password);
    }
}
```

## 性能优化

### 缓存策略

- 用户信息缓存
- 角色权限缓存
- 用户组缓存
- 会话数据缓存

### 数据库优化

- 用户查询索引优化
- 角色检查查询优化
- 分页查询优化
- 批量操作优化

### 安全性能平衡

- 适度的权限检查
- 高效的会话管理
- 优化的认证流程
- 合理的缓存策略

## 总结

OPS用户系统基于PKP框架构建了完善的用户和权限管理体系。系统支持多角色、多上下文的复杂权限模型，同时保持了良好的扩展性和安全性。通过清晰的分层架构和灵活的Hook机制，系统能够很好地适应各种定制需求和外部集成要求。

该系统的主要优势包括：
1. **完整的RBAC模型** - 支持复杂的角色和权限管理
2. **多租户支持** - 用户可在不同上下文中拥有不同角色
3. **灵活的扩展机制** - 支持自定义字段和外部认证
4. **强大的安全特性** - 全面的安全保护和合规支持
5. **优秀的开发体验** - 清晰的API和丰富的Hook扩展点