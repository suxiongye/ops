# OPS (Open Preprint Systems) 架构概览文档

## 项目概述

OPS是基于PKP (Public Knowledge Project) 平台开发的开放获取预印本服务器系统，用于托管和管理学术预印本出版物。

## 核心业务流程

### 主要用户角色
- **作者 (Author)**: 提交预印本
- **编辑 (Editor)**: 管理内容和发布流程
- **审稿人 (Reviewer)**: 评审预印本
- **读者 (Reader)**: 浏览和下载预印本
- **管理员 (Admin)**: 系统配置和用户管理

### 核心工作流程
```
作者提交 → 编辑初审 → 同行评议 → 编辑决策 → 发布/拒绝
```

## 目录结构与功能说明

### 根目录核心文件夹

#### `/classes/` - 应用层核心业务逻辑
```
classes/
├── author/           # 作者相关功能
├── components/       # UI组件和表单
├── core/            # 应用核心类（继承PKP）
├── decision/        # 编辑决策系统
├── doi/             # DOI管理
├── file/            # 文件管理
├── mail/            # 邮件系统
├── migration/       # 数据库迁移
├── notification/    # 通知系统
├── oai/             # OAI-PMH协议支持
├── observers/       # 事件观察者
├── plugins/         # 插件基础类
├── preprint/        # 预印本核心功能
├── publication/     # 出版物管理
├── search/          # 搜索功能
├── section/         # 分类管理
├── security/        # 安全认证
├── server/          # 服务器配置
├── services/        # 业务服务层
├── statistics/      # 统计分析
├── submission/      # 投稿管理
├── submissionFile/  # 投稿文件
└── tasks/           # 定时任务
```

#### `/controllers/` - 控制器层
```
controllers/
├── api/             # REST API控制器
├── grid/            # 数据网格控制器
├── tab/             # 标签页控制器
└── wizard/          # 向导式表单控制器
```

#### `/pages/` - 页面处理器
```
pages/
├── authorDashboard/ # 作者工作台
├── index/           # 首页
├── management/      # 后台管理
├── preprint/        # 预印本展示
├── search/          # 搜索页面
├── submission/      # 投稿页面
├── user/            # 用户管理
└── workflow/        # 工作流页面
```

#### `/api/` - API接口
```
api/
└── v1/              # REST API v1版本
    ├── contexts/    # 上下文管理
    ├── submissions/ # 投稿API
    ├── users/       # 用户API
    └── ...
```

#### `/lib/pkp/` - PKP框架核心
这是整个系统的基础框架，包含：
- 核心类库和抽象层
- 共享组件和服务
- 数据库抽象层
- 国际化支持
- 插件系统基础

#### `/plugins/` - 插件系统
```
plugins/
├── importexport/    # 导入导出插件
├── generic/         # 通用插件
├── themes/          # 主题插件
└── blocks/          # 区块插件
```

#### `/templates/` - 模板文件
Smarty模板文件，对应各个页面和组件的视图层

#### `/locale/` - 国际化
多语言支持文件（.po格式）

#### `/tools/` - 命令行工具
各种管理和维护脚本

## 技术架构层次

### 1. 展示层 (Presentation Layer)
- **模板引擎**: Smarty + Vue.js组件
- **前端框架**: jQuery + Vue.js
- **CSS框架**: 自定义CSS + PKP UI Library

### 2. 控制层 (Controller Layer)
- **页面控制器**: `/pages/` 处理用户请求
- **API控制器**: `/controllers/api/` 处理REST API
- **表单控制器**: 处理表单提交和验证

### 3. 业务逻辑层 (Business Logic Layer)
- **服务层**: `/classes/services/` 核心业务逻辑
- **模型层**: `/classes/` 业务实体和规则
- **工作流引擎**: 编辑和发布流程管理

### 4. 数据访问层 (Data Access Layer)
- **Repository模式**: 现代数据访问抽象
- **DAO模式**: 传统数据访问对象（正在迁移）
- **ORM**: Doctrine DBAL + 自定义映射

### 5. 基础设施层 (Infrastructure Layer)
- **PKP框架**: 核心基础设施
- **Laravel组件**: 依赖注入、服务容器
- **插件系统**: 模块化扩展机制

## 关键设计模式

1. **MVC模式**: 标准的Model-View-Controller架构
2. **Repository模式**: 数据访问抽象
3. **Service层模式**: 业务逻辑封装
4. **观察者模式**: 事件驱动的通知系统
5. **策略模式**: 可配置的业务规则
6. **工厂模式**: 对象创建管理
7. **装饰器模式**: 插件系统实现

## 数据库设计

### 核心数据表
- **submissions**: 投稿记录
- **publications**: 出版物版本
- **submission_files**: 投稿文件
- **users**: 用户信息
- **user_groups**: 用户角色组
- **review_assignments**: 审稿分配
- **editorial_decisions**: 编辑决策

## 后续文档梳理建议

为了更好地理解系统并进行迭代开发，建议按以下顺序深入梳理：

### 阶段1: 核心业务理解
1. **投稿流程**: `/classes/submission/` + `/pages/submission/`
2. **预印本管理**: `/classes/preprint/` + `/pages/preprint/`
3. **用户系统**: `/classes/user/` + `/pages/user/`

### 阶段2: 编辑工作流
1. **工作流引擎**: `/pages/workflow/` + `/classes/decision/`
2. **编辑功能**: `/pages/authorDashboard/` + `/classes/services/`
3. **通知系统**: `/classes/notification/` + `/classes/mail/`

### 阶段3: 扩展功能
1. **API系统**: `/api/v1/` + `/controllers/api/`
2. **插件系统**: `/plugins/` + `/lib/pkp/classes/plugins/`
3. **搜索和统计**: `/classes/search/` + `/classes/statistics/`

### 阶段4: 系统集成
1. **文件管理**: `/classes/file/` + `/classes/submissionFile/`
2. **DOI管理**: `/classes/doi/`
3. **OAI-PMH**: `/classes/oai/`

## 开发建议

1. **先读后写**: 在修改代码前，先详细了解现有业务逻辑
2. **遵循PKP模式**: 继承PKP的设计模式和编码规范
3. **测试驱动**: 利用现有测试框架进行开发
4. **插件优先**: 新功能优先考虑以插件形式实现
5. **国际化考虑**: 所有用户界面文本都需要支持多语言

这个架构文档为你提供了OPS系统的全貌。接下来你可以使用Claude Code逐个深入梳理感兴趣的模块，建立详细的功能文档。