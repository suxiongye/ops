# OPS 核心业务流程图谱

## 概述

本文档通过Mermaid流程图和泳道图的形式，详细展示了OPS（Open Preprint Systems）的核心业务流程。这些流程图涵盖了从用户投稿到预印本发布的完整生命周期，以及系统各模块间的协作关系。

## 1. 预印本投稿完整流程（泳道图）

```mermaid
graph TB
    %% 定义样式
    classDef authorClass fill:#e1f5fe
    classDef systemClass fill:#f3e5f5
    classDef editorClass fill:#e8f5e8
    classDef readerClass fill:#fff3e0
    
    subgraph "作者操作层"
        A1[用户注册/登录] --> A2[访问投稿页面]
        A2 --> A3[选择用户组和分区]
        A3 --> A4[填写投稿详情]
        A4 --> A5[上传文件]
        A5 --> A6[填写编辑信息]
        A6 --> A7[确认提交]
        A7 --> A8[等待处理结果]
        A8 --> A9[收到通知邮件]
    end
    
    subgraph "系统处理层"
        S1[权限验证] --> S2[表单验证]
        S2 --> S3[创建投稿记录]
        S3 --> S4[文件存储处理]
        S4 --> S5[生成DOI]
        S5 --> S6[更新搜索索引]
        S6 --> S7[发送通知]
        S7 --> S8[触发工作流]
    end
    
    subgraph "编辑操作层"
        E1[接收投稿通知] --> E2[访问工作流页面]
        E2 --> E3[审核投稿内容]
        E3 --> E4{决策}
        E4 -->|接受| E5[发布预印本]
        E4 -->|拒绝| E6[记录拒绝决策]
        E5 --> E7[通知作者发布成功]
        E6 --> E8[通知作者拒绝原因]
    end
    
    subgraph "读者访问层"
        R1[浏览预印本列表] --> R2[查看预印本详情]
        R2 --> R3[下载文件]
        R3 --> R4[引用预印本]
    end
    
    %% 连接各层
    A1 --> S1
    A3 --> S2
    A7 --> S3
    A5 --> S4
    S8 --> E1
    E5 --> R1
    E7 --> A9
    E8 --> A9
    
    %% 应用样式
    class A1,A2,A3,A4,A5,A6,A7,A8,A9 authorClass
    class S1,S2,S3,S4,S5,S6,S7,S8 systemClass
    class E1,E2,E3,E4,E5,E6,E7,E8 editorClass
    class R1,R2,R3,R4 readerClass
```

## 2. 投稿系统核心流程

### 2.1 投稿创建流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant H as SubmissionHandler
    participant F as 表单验证
    participant R as Repository
    participant D as Database
    participant N as 通知系统
    
    U->>H: 访问投稿向导
    H->>H: 检查用户权限
    H->>H: 验证可用分区
    H-->>U: 显示投稿表单
    
    U->>H: 提交投稿数据
    H->>F: 验证表单数据
    F->>F: 检查必填字段
    F->>F: 验证字数限制
    F-->>H: 验证结果
    
    alt 验证成功
        H->>R: 调用Repository::add()
        R->>D: 创建submission记录
        R->>D: 创建publication记录
        R->>R: 生成DOI
        R-->>H: 返回投稿ID
        H->>N: 发送确认通知
        H-->>U: 重定向到成功页面
    else 验证失败
        H-->>U: 显示错误信息
    end
```

### 2.2 投稿验证流程

```mermaid
flowchart TD
    A[投稿数据提交] --> B{基础验证}
    B -->|失败| C[返回错误信息]
    B -->|成功| D{分区验证}
    D -->|无效分区| C
    D -->|有效分区| E{摘要验证}
    E -->|摘要必填但为空| C
    E -->|摘要存在| F{字数验证}
    F -->|超出限制| G[返回字数错误]
    F -->|符合要求| H{文件验证}
    H -->|文件无效| C
    H -->|文件有效| I[通过所有验证]
    I --> J[创建投稿记录]
    
    style A fill:#e3f2fd
    style I fill:#e8f5e8
    style C fill:#ffebee
    style G fill:#fff3e0
```

## 3. 预印本管理核心流程

### 3.1 预印本查看流程

```mermaid
graph LR
    subgraph "用户请求"
        A[用户访问预印本URL] --> B{URL类型识别}
        B -->|ID访问| C[通过ID获取]
        B -->|路径访问| D[通过URL路径获取]
    end
    
    subgraph "权限验证"
        C --> E{权限检查}
        D --> E
        E -->|已发布| F[允许访问]
        E -->|未发布且无权限| G[404错误]
        E -->|未发布但有预览权限| F
    end
    
    subgraph "内容处理"
        F --> H{请求类型}
        H -->|Landing Page| I[加载完整元数据]
        H -->|文件查看| J[验证galley权限]
        I --> K[渲染详情页面]
        J --> L{文件类型}
        L -->|远程URL| M[重定向到外部]
        L -->|本地文件| N[处理文件下载]
    end
    
    subgraph "统计记录"
        K --> O[记录页面访问]
        N --> P[记录文件下载]
        O --> Q[更新使用统计]
        P --> Q
    end
    
    style A fill:#e3f2fd
    style G fill:#ffebee
    style Q fill:#e8f5e8
```

### 3.2 文件下载处理流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant PH as PreprintHandler
    participant AC as 权限控制
    participant FS as 文件服务
    participant US as 统计服务
    
    U->>PH: 点击文件下载链接
    PH->>AC: 检查文件访问权限
    AC->>AC: 验证用户角色
    AC->>AC: 检查预印本状态
    AC-->>PH: 权限验证结果
    
    alt 权限允许
        PH->>PH: 获取文件ID
        PH->>PH: 验证依赖文件权限
        PH->>US: 触发使用统计事件
        PH->>FS: 调用文件下载服务
        FS->>FS: 读取文件内容
        FS-->>U: 返回文件数据
        US->>US: 记录下载统计
    else 权限拒绝
        PH-->>U: 返回403错误
    end
```

## 4. 用户系统核心流程

### 4.1 用户注册认证流程

```mermaid
graph TD
    subgraph "注册流程"
        A[用户访问注册页面] --> B[填写注册表单]
        B --> C{数据验证}
        C -->|失败| D[显示验证错误]
        C -->|成功| E[检查用户名唯一性]
        E -->|重复| F[用户名已存在错误]
        E -->|唯一| G[检查邮箱唯一性]
        G -->|重复| H[邮箱已存在错误]
        G -->|唯一| I[创建用户记录]
        I --> J[分配默认角色Reader]
        J --> K[发送验证邮件]
        K --> L[注册成功]
    end
    
    subgraph "登录流程"
        M[用户提交登录信息] --> N{验证用户名密码}
        N -->|失败| O[显示登录错误]
        N -->|成功| P{检查用户状态}
        P -->|已禁用| Q[账户已禁用错误]
        P -->|正常| R[创建用户会话]
        R --> S[加载用户角色]
        S --> T[登录成功]
    end
    
    D --> B
    F --> B
    H --> B
    O --> M
    Q --> M
    
    style L fill:#e8f5e8
    style T fill:#e8f5e8
    style D,F,H,O,Q fill:#ffebee
```

### 4.2 角色权限管理流程

```mermaid
flowchart LR
    subgraph "角色分配"
        A[管理员选择用户] --> B[选择目标用户组]
        B --> C{权限验证}
        C -->|无权限| D[权限不足错误]
        C -->|有权限| E[验证用户组有效性]
        E --> F[创建用户-用户组关系]
        F --> G[更新用户角色缓存]
        G --> H[触发角色变更事件]
    end
    
    subgraph "权限检查"
        I[用户访问资源] --> J[获取用户角色列表]
        J --> K{角色匹配检查}
        K -->|匹配| L[验证上下文权限]
        K -->|不匹配| M[访问拒绝]
        L -->|通过| N[检查工作流阶段权限]
        L -->|失败| M
        N -->|通过| O[允许访问]
        N -->|失败| M
    end
    
    style H fill:#e8f5e8
    style O fill:#e8f5e8
    style D,M fill:#ffebee
```

## 5. 工作流引擎核心流程

### 5.1 工作流决策流程

```mermaid
graph TB
    subgraph "OPS简化工作流"
        A[投稿创建] --> B[进入生产阶段]
        B --> C{编辑决策}
        C -->|接受| D[发布预印本]
        C -->|拒绝| E[记录拒绝决策]
        D --> F[状态更新为PUBLISHED]
        E --> G[状态更新为DECLINED]
        G --> H{是否撤销拒绝}
        H -->|是| I[撤销拒绝决策]
        H -->|否| J[保持拒绝状态]
        I --> K[状态恢复为QUEUED]
        K --> C
    end
    
    subgraph "系统处理"
        F --> L[生成墓碑记录清理]
        F --> M[触发发布事件]
        G --> N[创建墓碑记录]
        M --> O[发送发布通知]
        N --> P[发送拒绝通知]
    end
    
    style D fill:#e8f5e8
    style F fill:#e8f5e8
    style E fill:#ffecb3
    style G fill:#ffecb3
```

### 5.2 决策执行详细流程

```mermaid
sequenceDiagram
    participant E as 编辑
    participant WH as WorkflowHandler
    participant DR as DecisionRepository
    participant SR as SubmissionRepository
    participant NS as 通知系统
    participant MS as 邮件系统
    
    E->>WH: 选择决策类型
    WH->>WH: 验证决策权限
    WH->>WH: 检查工作流阶段
    
    alt 拒绝决策
        WH->>DR: 创建Decline决策
        DR->>DR: 记录决策信息
        DR->>SR: 更新投稿状态为DECLINED
        SR->>SR: 创建墓碑记录
        DR->>NS: 触发决策通知
        NS->>MS: 发送拒绝通知邮件
    else 撤销拒绝决策
        WH->>DR: 创建RevertDecline决策
        DR->>DR: 记录撤销信息
        DR->>SR: 恢复投稿状态为QUEUED
        SR->>SR: 清理墓碑记录
        DR->>NS: 触发撤销通知
        NS->>MS: 发送状态恢复邮件
    end
    
    DR-->>E: 决策执行完成
```

## 6. 编辑工作流系统

### 6.1 作者仪表板核心流程

```mermaid
graph LR
    subgraph "作者工作台"
        A[作者登录] --> B[访问仪表板]
        B --> C[查看投稿列表]
        C --> D{选择操作}
        D -->|编辑元数据| E[打开标题摘要表单]
        D -->|管理文件| F[打开文件管理界面]
        D -->|查看状态| G[显示工作流状态]
        D -->|发布操作| H{检查发布权限}
        H -->|有权限| I[显示发布按钮]
        H -->|无权限| J[隐藏发布选项]
        I --> K[执行发布操作]
    end
    
    subgraph "系统支持"
        E --> L[Vue.js表单组件]
        F --> M[文件网格组件]
        K --> N[发布处理器]
        N --> O[更新发布状态]
        O --> P[发送发布通知]
    end
    
    style K fill:#e8f5e8
    style P fill:#e8f5e8
    style J fill:#ffecb3
```

### 6.2 通知系统处理流程

```mermaid
sequenceDiagram
    participant S as 系统事件
    participant NM as NotificationManager
    participant ND as 通知委托
    participant DB as 数据库
    participant U as 用户
    participant MS as 邮件系统
    
    S->>NM: 触发通知事件
    NM->>NM: 确定通知类型
    NM->>ND: 获取通知委托
    ND->>ND: 生成通知内容
    ND->>ND: 确定接收用户
    
    loop 每个接收用户
        ND->>DB: 创建通知记录
        ND->>U: 显示界面通知
        alt 邮件通知启用
            ND->>MS: 发送邮件通知
        end
    end
    
    ND-->>NM: 通知处理完成
```

## 7. API系统核心流程

### 7.1 REST API请求处理流程

```mermaid
graph TD
    subgraph "API请求流程"
        A[客户端发送API请求] --> B{请求类型识别}
        B -->|认证API| C[JWT令牌验证]
        B -->|公开API| D[跳过认证]
        C --> E{令牌有效性}
        E -->|无效| F[返回401错误]
        E -->|有效| G[解析用户信息]
        G --> H[权限验证]
        D --> H
        H --> I{权限检查}
        I -->|无权限| J[返回403错误]
        I -->|有权限| K[路由到处理器]
        K --> L[执行业务逻辑]
        L --> M[返回JSON响应]
    end
    
    subgraph "处理器层次"
        K --> N{API类型}
        N -->|提交API| O[SubmissionHandler]
        N -->|用户API| P[UserHandler]
        N -->|统计API| Q[StatsHandler]
        O --> R[调用Repository]
        P --> S[调用UserRepository]
        Q --> T[调用StatsService]
    end
    
    style M fill:#e8f5e8
    style F,J fill:#ffebee
```

### 7.2 预印本关系管理API流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant SH as SubmissionHandler
    participant PR as PublicationRepository
    participant SR as SubmissionRepository
    participant DB as 数据库
    
    C->>SH: PUT /submissions/{id}/publications/{pubId}/relate
    SH->>SH: 验证用户权限
    SH->>SH: 验证参数有效性
    SH->>PR: 获取目标发布版本
    PR-->>SH: 返回发布版本对象
    
    SH->>SH: 验证关系参数
    alt 关系有效
        SH->>PR: 更新版本关系数据
        PR->>DB: 保存关系信息
        SH->>SR: 更新投稿索引
        SH-->>C: 返回200成功响应
    else 关系无效
        SH-->>C: 返回400错误响应
    end
```

## 8. 系统集成流程

### 8.1 文件管理集成流程

```mermaid
graph TB
    subgraph "文件上传流程"
        A[用户上传文件] --> B[文件类型验证]
        B --> C{验证结果}
        C -->|失败| D[返回错误信息]
        C -->|成功| E[文件大小检查]
        E --> F{大小检查}
        F -->|超限| G[返回大小错误]
        F -->|正常| H[生成文件ID]
        H --> I[存储到文件系统]
        I --> J[创建submission_file记录]
        J --> K[关联到galley]
        K --> L[更新搜索索引]
        L --> M[文件上传完成]
    end
    
    subgraph "文件下载流程"
        N[用户请求下载] --> O[权限验证]
        O --> P{权限检查}
        P -->|无权限| Q[返回403错误]
        P -->|有权限| R[记录下载统计]
        R --> S[读取文件内容]
        S --> T[返回文件数据]
    end
    
    style M fill:#e8f5e8
    style T fill:#e8f5e8
    style D,G,Q fill:#ffebee
```

### 8.2 DOI管理集成流程

```mermaid
flowchart LR
    subgraph "DOI生成流程"
        A[预印本发布] --> B[检查DOI配置]
        B --> C{DOI启用状态}
        C -->|未启用| D[跳过DOI生成]
        C -->|已启用| E[生成DOI后缀]
        E --> F{后缀类型}
        F -->|默认| G[系统生成后缀]
        F -->|模式| H[按模式生成后缀]
        F -->|手动| I[使用预设后缀]
        G --> J[创建DOI记录]
        H --> J
        I --> J
        J --> K[关联到发布版本]
        K --> L[生成galley DOI]
        L --> M[注册到Crossref]
        M --> N[更新DOI状态]
    end
    
    subgraph "DOI注册流程"
        M --> O{注册结果}
        O -->|成功| P[状态更新为REGISTERED]
        O -->|失败| Q[状态更新为ERROR]
        Q --> R[记录错误信息]
        R --> S[安排重试任务]
    end
    
    style N fill:#e8f5e8
    style P fill:#e8f5e8
    style Q,R fill:#ffecb3
```

### 8.3 OAI-PMH元数据暴露流程

```mermaid
sequenceDiagram
    participant H as 收割客户端
    participant OAI as OAI-PMH服务
    participant DAO as OAIDAO
    participant DB as 数据库
    participant Cache as 缓存系统
    
    H->>OAI: 发送OAI-PMH请求
    OAI->>OAI: 解析请求参数
    OAI->>OAI: 验证请求格式
    
    alt ListRecords请求
        OAI->>DAO: 查询记录数据
        DAO->>DB: 执行复杂查询
        DB-->>DAO: 返回记录集
        DAO->>Cache: 缓存查询结果
        DAO-->>OAI: 返回记录列表
        OAI->>OAI: 格式化XML响应
        OAI-->>H: 返回OAI-PMH记录
    else GetRecord请求
        OAI->>DAO: 查询单个记录
        DAO->>DB: 根据标识符查询
        DB-->>DAO: 返回记录数据
        DAO-->>OAI: 返回记录对象
        OAI->>OAI: 格式化XML记录
        OAI-->>H: 返回单个记录
    else ListSets请求
        OAI->>DAO: 查询集合列表
        DAO->>Cache: 检查集合缓存
        DAO->>DB: 查询服务器和分区
        DAO-->>OAI: 返回集合列表
        OAI-->>H: 返回集合信息
    end
```

## 9. 搜索和统计系统流程

### 9.1 搜索索引更新流程

```mermaid
graph TD
    subgraph "索引触发事件"
        A[预印本元数据变更] --> B[文件内容更新]
        B --> C[发布状态变更]
        C --> D[SearchIndex事件触发]
    end
    
    subgraph "索引处理"
        D --> E[PreprintSearchIndex处理]
        E --> F[提取预印本内容]
        F --> G{内容类型}
        G -->|元数据| H[处理标题、摘要、关键词]
        G -->|作者| I[处理作者信息]
        G -->|文件| J[提取文件全文内容]
        H --> K[更新搜索关键词表]
        I --> K
        J --> K
        K --> L[清理过期索引]
        L --> M[索引更新完成]
    end
    
    subgraph "搜索查询"
        N[用户搜索请求] --> O[PreprintSearch处理]
        O --> P[解析搜索参数]
        P --> Q[构建查询条件]
        Q --> R[执行数据库查询]
        R --> S[计算相关性评分]
        S --> T[返回搜索结果]
    end
    
    style M fill:#e8f5e8
    style T fill:#e8f5e8
```

### 9.2 统计数据收集流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 页面/文件
    participant E as 事件系统
    participant S as 统计服务
    participant T as 临时表
    participant A as 聚合服务
    
    U->>P: 访问预印本页面
    P->>E: 触发UsageEvent
    E->>S: 记录访问事件
    S->>T: 写入临时统计表
    
    U->>P: 下载文件
    P->>E: 触发下载事件
    E->>S: 记录下载事件
    S->>T: 写入下载统计
    
    Note over A: 定期聚合任务
    A->>T: 读取临时数据
    A->>A: 计算统计指标
    A->>S: 更新统计汇总表
    A->>T: 清理临时数据
```

## 10. 插件系统扩展流程

### 10.1 插件生命周期管理

```mermaid
stateDiagram-v2
    [*] --> 未安装
    未安装 --> 已安装: 安装插件
    已安装 --> 已启用: 启用插件
    已启用 --> 已禁用: 禁用插件
    已禁用 --> 已启用: 重新启用
    已启用 --> 已卸载: 卸载插件
    已禁用 --> 已卸载: 卸载插件
    已卸载 --> [*]
    
    已启用 --> 运行中: register()调用
    运行中 --> Hook处理: Hook事件触发
    Hook处理 --> 运行中: 处理完成
```

### 10.2 Hook系统事件流程

```mermaid
graph LR
    subgraph "事件触发"
        A[系统事件发生] --> B[Hook::call调用]
        B --> C[查找注册的Hook]
        C --> D{是否有监听器}
        D -->|无| E[继续默认处理]
        D -->|有| F[按优先级排序]
    end
    
    subgraph "Hook执行"
        F --> G[调用第一个监听器]
        G --> H{监听器返回值}
        H -->|false| I[继续下个监听器]
        H -->|true| J[停止Hook链]
        I --> K{还有更多监听器}
        K -->|是| L[调用下个监听器]
        K -->|否| M[Hook链结束]
        L --> H
    end
    
    subgraph "结果处理"
        J --> N[使用Hook返回结果]
        M --> O[使用默认处理结果]
        E --> O
        N --> P[继续系统流程]
        O --> P
    end
    
    style P fill:#e8f5e8
```

## 11. 多语言国际化流程

### 11.1 多语言内容处理流程

```mermaid
flowchart TD
    subgraph "内容创建"
        A[用户输入多语言内容] --> B{检查启用语言}
        B --> C[验证必填语言]
        C --> D{验证结果}
        D -->|失败| E[返回验证错误]
        D -->|成功| F[保存到设置表]
        F --> G[标记主要语言]
    end
    
    subgraph "内容展示"
        H[用户访问页面] --> I[获取用户语言偏好]
        I --> J[查询内容设置]
        J --> K{指定语言内容存在}
        K -->|存在| L[返回指定语言内容]
        K -->|不存在| M[查找回退语言]
        M --> N{回退语言内容存在}
        N -->|存在| O[返回回退语言内容]
        N -->|不存在| P[返回主要语言内容]
    end
    
    subgraph "索引和搜索"
        G --> Q[更新多语言搜索索引]
        Q --> R[为每种语言建立索引]
        R --> S[支持跨语言搜索]
    end
    
    style G fill:#e8f5e8
    style L,O,P fill:#e8f5e8
    style E fill:#ffebee
```

## 总结

本文档通过详细的流程图展示了OPS系统的核心业务流程，包括：

1. **投稿到发布的完整生命周期** - 从用户投稿到预印本发布的全流程
2. **用户权限管理** - 用户注册、认证、角色分配的完整流程
3. **工作流引擎** - 简化的单阶段预印本审批流程
4. **文件管理** - 文件上传、存储、下载的安全流程
5. **系统集成** - DOI管理、OAI-PMH、搜索索引的集成流程
6. **扩展机制** - 插件系统和Hook机制的运作流程

这些流程图为理解OPS系统的运作机制提供了清晰的视觉指导，有助于开发者快速掌握系统架构和进行定制开发。每个流程都体现了OPS作为专业学术预印本发布平台的设计理念：**简化而不简单，专业而易用**。