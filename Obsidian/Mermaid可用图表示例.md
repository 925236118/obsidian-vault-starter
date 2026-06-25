---
tags:
  - 开发工具/Obsidian
date: 2026-03-24
cover:
---

# Mermaid 可用图表示例

> Mermaid 是一个基于 JavaScript 的图表绘制工具，支持在 Markdown 中直接渲染多种类型的图表。本笔记收集整理了 Obsidian 中常用的 Mermaid 图表类型及其语法示例。

---

## 目录

- [饼图](#饼图)
- [类图](#类图)
- [流程图](#流程图)
- [时序图](#时序图)
- [状态图](#状态图)
- [用户旅程图](#用户旅程图)
- [甘特图](#甘特图)
- [象限图](#象限图)
- [需求图](#需求图)
- [Git图](#Git图)
- [思维导图](#思维导图)
- [时间轴](#时间轴)

---

## 饼图

饼图用于展示数据的比例分布。

```mermaid
pie title 编程语言使用分布
    "JavaScript" : 45
    "Python" : 30
    "Java" : 15
    "C++" : 10
```

```mermaid
pie title 项目进度
    "已完成" : 40
    "进行中" : 35
    "待开始" : 25
```

---

## 类图

类图用于展示面向对象编程中的类及其关系。

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +makeSound()
        +eat()
    }

    class Dog {
        +String breed
        +bark()
        +fetch()
    }

    class Cat {
        +boolean indoor
        +meow()
        +scratch()
    }

    class Bird {
        +String color
        +fly()
        +sing()
    }

    Animal <|-- Dog : 继承
    Animal <|-- Cat : 继承
    Animal <|-- Bird : 继承

    note "所有动物都继承自动物基类"
```

```mermaid
classDiagram
    class UserService {
        -UserRepository repository
        +createUser(User): User
        +updateUser(User): boolean
        +deleteUser(id): boolean
        +getUserById(id): User
    }

    class UserRepository {
        -Database db
        +save(User): void
        +findById(id): User
        +findAll(): List~User~
    }

    class User {
        +int id
        +String name
        +String email
    }

    UserService o-- UserRepository : 依赖
    UserRepository o-- User : 操作
```

---

## 流程图

流程图用于展示业务流程或算法的执行步骤。

```mermaid
flowchart TD
    A[开始] --> B{是否登录?}
    B -->|是| C[进入主页]
    B -->|否| D[显示登录页面]
    D --> E{登录成功?}
    E -->|是| C
    E -->|否| F[显示错误信息]
    F --> D
    C --> G[选择功能]
    G --> H{功能选择}
    H -->|查看数据| I[显示数据]
    H -->|修改数据| J[编辑页面]
    H -->|导出数据| K[导出功能]
    I --> L[结束]
    J --> L
    K --> L
```

```mermaid
flowchart LR
    A[输入数据] --> B[数据验证]
    B --> C{验证通过?}
    C -->|是| D[数据处理]
    C -->|否| E[返回错误]
    D --> F[保存结果]
    F --> G[返回成功]
    E --> H[结束]
    G --> H
```

### 流程图方向说明

| 方向 | 说明 |
|------|------|
| `TD` / `TB` | 从上到下 |
| `BT` | 从下到上 |
| `LR` | 从左到右 |
| `RL` | 从右到左 |

### 流程图节点形状

```mermaid
flowchart LR
    A([圆角矩形]) --> B[[子例程]]
    B --> C[(数据库)]
    C --> D{菱形判断}
    D -->|是| E((圆形))
    D -->|否| F[矩形]
    E --> G>不对称形状]
```

---

## 时序图

时序图用于展示对象之间的交互顺序。

```mermaid
sequenceDiagram
    autonumber
    participant 客户端
    participant 网关
    participant 用户服务
    participant 数据库

    客户端->>网关: 登录请求
    网关->>用户服务: 验证用户
    用户服务->>数据库: 查询用户信息
    数据库-->>用户服务: 返回用户数据
    用户服务-->>网关: 返回验证结果
    网关-->>客户端: 返回 Token

    Note over 客户端,数据库: 登录流程完成
```

```mermaid
sequenceDiagram
    participant U as 用户
    participant C as 前端
    participant A as API
    participant D as 数据库

    U->>C: 点击提交按钮
    C->>A: POST /api/submit
    A->>A: 数据验证
    alt 数据有效
        A->>D: INSERT 数据
        D-->>A: 成功
        A-->>C: 201 Created
        C-->>U: 显示成功消息
    else 数据无效
        A-->>C: 400 Bad Request
        C-->>U: 显示错误提示
    end
```

### 时序图标注

```mermaid
sequenceDiagram
    participant A as 客户端
    participant B as 服务器

    rect rgb(191, 223, 255)
        Note over A,B: 正常流程
        A->>B: 发送请求
        B-->>A: 返回响应
    end

    rect rgb(255, 191, 191)
        Note over A,B: 异常处理
        A->>B: 发送无效请求
        B-->>A: 400 错误
    end
```

---

## 状态图

状态图用于展示对象或系统的状态变化。

```mermaid
stateDiagram-v2
    [*] --> 空闲

    空闲 --> 进行中: 开始任务
    进行中 --> 暂停: 用户暂停
    进行中 --> 完成: 任务完成
    暂停 --> 进行中: 继续任务
    暂停 --> 取消: 取消任务
    完成 --> [*]

    state 进行中 {
        [*] --> 执行中
        执行中 --> 等待中: 等待资源
        等待中 --> 执行中: 资源就绪
    }
```

```mermaid
stateDiagram-v2
    [*] --> 未支付
    未支付 --> 已支付: 支付成功
    未支付 --> 已取消: 超时/取消
    已支付 --> 已发货: 商家发货
    已发货 --> 运输中: 物流揽收
    运输中 --> 已到达: 到达目的站
    已到达 --> 已签收: 用户签收
    已签收 --> [*]
    运输中 --> 已退回: 拒收/退换
    已退回 --> [*]
```

---

## 用户旅程图

用户旅程图用于展示用户在完成目标过程中经历的所有阶段。

```mermaid
journey
    title 用户购物流程
    section 搜索阶段
      用户打开APP: 5: 用户
      搜索商品: 4: 用户
      浏览结果: 3: 用户
    section 决策阶段
      查看商品详情: 5: 用户
      对比价格: 4: 用户
      查看评价: 3: 用户
    section 购买阶段
      加入购物车: 5: 用户
      确认订单: 4: 用户
      选择支付: 3: 用户
      完成支付: 5: 用户
    section 售后阶段
      查看物流: 4: 用户
      确认收货: 5: 用户
      评价商品: 3: 用户
```

---

## 甘特图

甘特图用于展示项目进度和时间安排。

```mermaid
gantt
    title 项目开发计划
    dateFormat YYYY-MM-DD
    section 需求分析
    需求调研: done, req1, 2026-01-01, 7d
    需求文档编写: done, req2, after req1, 5d
    section 设计阶段
    系统设计: active, des1, after req2, 10d
    界面设计: des2, after req1, 8d
    section 开发阶段
    前端开发: dev1, after des1, 15d
    后端开发: dev2, after des1, 15d
    接口对接: dev3, after dev1, 5d
    section 测试阶段
    单元测试: test1, after dev1, 7d
    集成测试: test2, after dev2, 7d
    验收测试: test3, after test2, 5d
    section 上线
    部署上线: done, deploy, after test3, 3d
```

```mermaid
gantt
    title 迭代开发周期
    dateFormat  YYYY-MM-DD
    section Sprint 1
    任务A: done, a1, 2026-03-01, 5d
    任务B: active, a2, 2026-03-03, 7d
    任务C: a3, after a1, 3d
    section Sprint 2
    任务D: b1, 2026-03-10, 6d
    任务E: b2, after b1, 4d
```

---

## 象限图

象限图用于展示多维度分析结果。

```mermaid
quadrantChart
    title Reach and engagement of campaigns
    x-axis Low Reach --> High Reach
    y-axis Low Engagement --> High Engagement
    quadrant-1 We should expand
    quadrant-2 Need to promote
    quadrant-3 Re-evaluate
    quadrant-4 May be improved
    Campaign A: [0.3, 0.6]
    Campaign B: [0.45, 0.23]
    Campaign C: [0.57, 0.69]
    Campaign D: [0.78, 0.34]
    Campaign E: [0.40, 0.34]
    Campaign F: [0.35, 0.78]

```

---

## 需求图

需求图用于展示系统需求及其之间的关系。

```mermaid
    requirementDiagram

    requirement test_req {
    id: 1
    text: the test text.
    risk: high
    verifymethod: test
    }

    functionalRequirement test_req2 {
    id: 1.1
    text: the second test text.
    risk: low
    verifymethod: inspection
    }

    performanceRequirement test_req3 {
    id: 1.2
    text: the third test text.
    risk: medium
    verifymethod: demonstration
    }

    interfaceRequirement test_req4 {
    id: 1.2.1
    text: the fourth test text.
    risk: medium
    verifymethod: analysis
    }

    physicalRequirement test_req5 {
    id: 1.2.2
    text: the fifth test text.
    risk: medium
    verifymethod: analysis
    }

    designConstraint test_req6 {
    id: 1.2.3
    text: the sixth test text.
    risk: medium
    verifymethod: analysis
    }

    element test_entity {
    type: simulation
    }

    element test_entity2 {
    type: word doc
    docRef: reqs/test_entity
    }

    element test_entity3 {
    type: "test suite"
    docRef: github.com/all_the_tests
    }


    test_entity - satisfies -> test_req2
    test_req - traces -> test_req2
    test_req - contains -> test_req3
    test_req3 - contains -> test_req4
    test_req4 - derives -> test_req5
    test_req5 - refines -> test_req6
    test_entity3 - verifies -> test_req5
    test_req <- copies - test_entity2

```

---

## Git图

Git图用于展示 Git 分支和提交历史。

```mermaid
gitGraph
    commit id: "初始提交"
    commit id: "添加README"
    branch feature
    checkout feature
    commit id: "新功能开发"
    commit id: "功能完善"
    checkout main
    merge feature id: "合并新功能"
    commit id: "发布v1.0"
    branch hotfix
    checkout hotfix
    commit id: "紧急修复"
    checkout main
    merge hotfix id: "合并修复"
    commit id: "发布v1.1"
```

```mermaid
gitGraph
    commit id: "初始化项目"
    commit id: "配置开发环境"
    branch develop
    checkout develop
    commit id: "开发基础功能"
    branch feature/user-auth
    checkout feature/user-auth
    commit id: "实现登录功能"
    commit id: "实现注册功能"
    checkout develop
    merge feature/user-auth id: "合并用户认证"
    commit id: "集成测试"
    checkout main
    merge develop id: "发布测试版"
```

---

## 思维导图

思维导图用于展示主题及其分支关系。

```mermaid
mindmap
  root((React))
    Hooks
      useState
      useEffect
      useContext
      useReducer
      自定义Hook
    组件
      函数组件
      类组件
      高阶组件
    生态
      React Router
      Redux/Mobox
      Ant Design
      React Query
    性能优化
      React.memo
      useMemo
      useCallback
      虚拟列表
    最佳实践
      组件设计
      状态管理
      代码分割
      TypeScript
```

```mermaid
mindmap
  root((项目管理))
    启动阶段
      需求分析
      可行性评估
      项目立项
    规划阶段
      制定计划
      资源分配
      风险评估
    执行阶段
      任务分配
      进度跟踪
      质量控制
    收尾阶段
      验收测试
      项目交付
      经验总结
```

---

## 时间轴

时间轴用于展示事件的时间顺序。

```mermaid
timeline
    title 项目发展历程

    2024年Q1 : 项目启动
                : 团队组建
                : 技术选型
    2024年Q2 : MVP完成
                : 首批用户测试
                : 收集反馈
    2024年Q3 : 正式发布
                : 市场推广
                : 用户增长
    2024年Q4 : 功能迭代
                : 性能优化
                : 社区建设
    2025年Q1 : 商业化探索
                : 付费功能
                : 企业版开发
```

```mermaid
timeline
    title 技术发展历程

    2009 : Node.js诞生
    2010 : npm发布
    2013 : Docker容器化
    2015 : Kubernetes发布
    2017 : 云原生概念兴起
    2019 : GitOps理念普及
    2021 : WebAssembly成熟
    2023 : AI辅助开发兴起
    2025 : 低代码平台普及
```

---

## 综合示例

### 订单处理完整流程

```mermaid
flowchart TB
    subgraph 下单流程
        A[用户选择商品] --> B{库存检查}
        B -->|有货| C[加入购物车]
        B -->|无货| D[提示缺货]
        C --> E[提交订单]
    end

    subgraph 支付流程
        E --> F{支付方式}
        F -->|在线支付| G[跳转支付]
        F -->|货到付款| H[记录支付方式]
        G --> I{支付结果}
    end

    subgraph 发货流程
        I -->|成功| J[扣减库存]
        I -->|失败| K[订单取消]
        J --> L[生成物流单]
        L --> M[通知发货]
    end

    subgraph 收货流程
        M --> N[物流运输]
        N --> O{签收检查}
        O -->|正常| P[确认收货]
        O -->|异常| Q[售后处理]
    end

    subgraph 评价流程
        P --> R[用户评价]
        R --> S[完成订单]
        Q --> S
    end
```

---

## 常用配置

### 图表主题

```mermaid
---
config:
  theme: 'base'
  themeVariables:
    primaryColor: '#BB2528'
    primaryTextColor: '#fff'
    primaryBorderColor: '#7C0000'
    lineColor: '#F8B229'
    secondaryColor: '#006100'
    tertiaryColor: '#fff'
---
        graph TD
          A[Christmas] -->|Get money| B(Go shopping)
          B --> C{Let me think}
          B --> G[/Another/]
          C ==>|One| D[Laptop]
          C -->|Two| E[iPhone]
          C -->|Three| F[fa:fa-car Car]
          subgraph section
            C
            D
            E
            F
            G
          end

```

常用主题：`default`、`dark`、`forest`、`neutral`、`base`

### 图表方向

```mermaid
%%{init: {'flowchart': {'curve': 'linear'}}}%%
flowchart LR
    A --> B
```

曲线类型：`linear`、`basis`、`cardinal`

---

## 注意事项

1. **语法检查**：Mermaid 对语法要求严格，请确保括号和引号配对正确
2. **复杂图表**：过于复杂的图表可能影响渲染性能，建议适当简化
3. **兼容性**：部分 Mermaid 特性在不同预览器中支持程度不同
4. **中文支持**：Obsidian 对中文的支持较好，但部分特殊字符可能出现渲染问题

---
