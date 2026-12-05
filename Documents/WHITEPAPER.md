# Hermit 技术架构白皮书

> **面向长期任务的持久状态、经验复用与受控记忆整理**
>
> - **项目仓库**：Hermit
> - **版本**：v0.2（工程架构白皮书初稿）
> - **初稿日期**：2026-12-05　**修订日期**：2026-12-06
> - **作者**：SeeChen
> - **版权**：© 2026 SeeChen · [CC BY 4.0](../LICENSE-docs)（仓库代码适用 [Apache License 2.0](../LICENSE)）
> - **项目归属**：NUSEE LABS

---

## 摘要（Abstract）

一个任务跨越多次会话时，接手的语言模型（LLM）智能体需要知道用户的目标、哪些操作已经生效，以及哪些结论还需要核实。**Hermit** 以对话为主要入口，在模型之外保存这些信息。执行会话按需展开加权任务树，用四类工作文件分别记录项目规则、操作历史、当前状态和下一步行动。三类共享记忆分别保存可复用的方法、检索路线和带有验证情境的来源指针。下次遇到相似问题，智能体可以沿原路线找到当前的代码或文档，核对后再作答。

人类触发的请求先经过零权限预检。首轮答复发出后，独立会话依据原始请求和实际产物复核结果。后台的**睡眠巩固（Dreaming）**负责修复失效指针、归并跨语言资料、复盘经验，并在人工确认的范围内开展研究。基础模型权重保持固定，积累的经验以可审计的外部记录保存。本文以中断恢复、资料变更和重复任务等场景说明如何检验这些设计，同时核算前台与后台的总成本。

**关键词**：语言模型智能体（LLM Agents）；持久任务状态；指针式外部记忆；经验复用；受控后台整理；人工治理

---

## 1. 问题定义与设计原则

### 1.1 长期任务的三个工程问题

长期任务的执行周期可能长于单次会话，任务所依赖的代码、文档和工具也可能在此期间发生变化。架构需要处理三类问题。

1. **来源时效。** 已保存的结论可能对应旧版本。再次使用时，执行端需要能定位来源，核对版本及适用条件。
2. **经验复用。** 同类任务可能重复探索相同的工具和操作顺序。可复用的方法需要保留前提、步骤和失效后的回退方式。
3. **任务连续性。** 切换会话时，接手方需要区分已经生效的操作、等待确认的结果和计划中的步骤。外部操作的结果由执行回执或目标系统的记录确认。

### 1.2 核心定位与四项设计不变量

Hermit 将对话视为感知任务的第一入口。为了让协作延续到以后的会话，系统采用以下四项设计原则。

1. **状态外置与固定模型权重（Externalized State, Frozen Weights）**
   记忆、工作流与行为约束保存在模型外部的文件、来源指针、关系边和脚本中。维护者可以审阅、修订和回滚各项记录。
2. **认知分工与执行控制（Human-Inspired Division of Labor, LLM-Aware Safeguards）**
   规划、执行、复核与记忆整理由不同组件承担。执行端按授权范围调用工具，复核端依据实际产物检查结果。局部分支的偏离由任务树提示，全局漂移由人识别并启动恢复。
3. **会话无关与平台无关（Session-Agnostic & Runtime-Agnostic）**
   单次会话（Session）提供临时计算上下文。任务状态、历史轨迹和交接指令保存在工作文件中，兼容的运行时可据此定位恢复点。继续执行还取决于接手方能否访问相应工具、来源和外部操作记录。
4. **分支排序与结果核验（Scoring and Verification）**
   任务树权重用于选择后续分支，向量相似度用于召回候选。结果核验使用可检查的产物、对应版本的来源或人工确认记录。

### 1.3 隐喻与工程概念对照表

Hermit 用认知隐喻命名任务规划与记忆组件。接入、调度和复核组件沿用工程名称。

#### 核心认知与记忆组件

| 架构隐喻 | 对应工程组件 | 核心职责 |
| :--- | :--- | :--- |
| **前额叶（Prefrontal Cortex）** | 渐进式加权任务树（Task Tree） | 承载当前请求的短期工作记忆、子任务拆解与双权重收敛控制 |
| **肌肉记忆（Muscle Memory）** | 可复用 Skill、操作手册与确定性脚本 | 固化同类问题的标准解法与工具链调用模式，减少重复探索 |
| **熟路记忆（Familiar Trail）** | 带生命周期元数据的指针缓存（Pointer Cache） | 为相似请求保存检索路线和来源位置，供下次访问时重新核对 |
| **海马体（Hippocampus）** | 允许有环的有向来源关系图（Pointer Graph） | 记录“知识在哪里”以及“在何问题下被验证过”，支持失效标红与自愈 |
| **四肢（Limbs）** | 能力发现元工具与沙箱试用器 | 检索与试用 CLI/MCP、Skill、Agent，补全未知领域知识 |
| **睡眠巩固（Dreaming）** | 隔离的后台异步整理与研究引擎 | 执行记忆清理合并、跨语言归并、受控 Research 与经验复盘 |
| **墓地（Graveyard）** | 漂移工作区归档与隔离清理机制 | 归档受漂移影响的状态及清理会话，供后台分析偏离原因 |

#### 接入、调度与复核组件

| 工程组件 | 行为类比 | 设计意图 |
| :--- | :--- | :--- |
| **对话入口** | 第一感官（Primary Sense） | 以对话流作为感知任务与意图的主要入口 |
| **批处理监听窗口** | 选择性注意（Selective Attention） | 按配置的时间窗口读取群聊与私聊消息，并筛选需要响应的请求 |
| **`Pre-check` 零权限沙箱** | 安全反射（Safety Reflex） | 在工具权限为空的环境中判断意图和风险，按结果路由请求 |
| **`Main Session`** | 协调组长（Team Lead） | 分派执行会话、隔离上下文并协调跨项目访问 |
| **`Post-process`（异步复核）** | 旁观复盘（Fresh-Eyes Retrospective） | 在独立上下文中核查答复与产物，第 10 轮仍需改进时移交人工评审 |
| **跨机队列接力（规划）** | 双身一脑（Two Bodies, One Mind） | 常驻服务端负责调度，桌面端领取需要本地资源的任务并回传结果 |

### 1.4 适用条件与设计取舍

Hermit 面向需要多次接手、反复查阅外部资料或执行多步操作的任务。接手方需要能读取项目工作记录，并取得后续步骤所需的工具权限。外部系统若提供版本标识、回执或修订历史，执行会话便可核对某次读取的依据或某项写入的结果。

持久记录提供了可定位的恢复点，也带来了并发写入和版本一致性问题。来源指针让会话能够读取更新后的资料，每次采用这些资料时需要重新访问来源。异步复核允许首轮答复先行发出，复核本身的消耗计入任务的总成本。

---

## 2. 系统总览与分层架构

一次人类请求从接入层进入调度层。执行会话读写项目状态，按需召回经验，并把首轮答复和产物交给独立会话复核。后台整理可以在请求结束后继续。下图按职责画出五个协作层。

### 2.1 系统分层架构图

```mermaid
flowchart TB
    subgraph Ingress["1. 接入与安全门控层"]
        H1["主动对话 / 群聊提及"]
        H2["群与私聊批处理监听窗口"]
        H3["定时任务 / 事件触发"]
        PC["Pre-check 零权限沙箱"]
        RS["受限只读沙箱 (高风险来源降级)"]
        H1 --> PC
        H2 --> PC
        PC -->|"高风险标记持续"| RS
    end

    subgraph Dispatch["2. 调度与执行层"]
        MS["Main Session (递归路由与权限协调)"]
        SS["Sub-Session (按人 / 项目 / 工单隔离)"]
        PT["前额叶: 渐进加权任务树"]
        LB["四肢: CLI/MCP / Skill / Agent 元发现"]
        MS --> SS
        SS --> PT
        PT --> LB
    end

    subgraph Memory["3. 共享记忆与持久状态层"]
        UR["统一召回入口与向量索引"]
        MM["肌肉记忆 (Skill / 脚本)"]
        CA["熟路记忆: 指针缓存 (soft / hard / hot)"]
        HP["海马体 (来源指针关系图)"]
        FS["四份核心文件 + .hermit 目录"]
        GY["墓地归档 (.hermit/graveyard)"]
        UR --- MM
        UR --- CA
        UR --- HP
        FS -->|"人工启动漂移归档"| GY
    end

    subgraph Post["4. 异步复核与跟进层"]
        PP["Post-process (独立复核产物)"]
        FB["Feedback 池"]
        AW["审批监听器"]
        FB --> PP
        PP -->|"需等待授权"| AW
    end

    subgraph Offline["5. 后台整理与研究层"]
        DR["睡眠巩固 (整理 / 受控 Research / 复盘)"]
    end

    PC -->|"通过 / 部分改写"| MS
    RS -->|"带只读限制分派"| MS
    H3 -->|"按预配置授权进入"| SS
    PT <--> UR
    PT <--> FS
    SS -->|"报告执行异常"| FB
    SS -->|"首轮答复"| OUT["原对话通道"]
    SS -->|"提交问题、答复和产物"| PP
    PP -->|"需要补充且轮次未达上限"| SS
    AW -->|"授权通过后跟进"| SS
    FS -->|"选定的任务记录"| DR
    GY -->|"读取档案复盘"| DR
    MM <--> DR
    HP <--> DR
    CA <--> DR
```

### 2.2 在线请求与异步复核生命周期

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户 / 外部通道
    participant Pre as Pre-check (零权限沙箱)
    participant Main as Main Session (路由器)
    participant Sub as Sub-session & 任务树
    participant Mem as 统一召回 / 四肢工具
    participant Post as Post-process (独立会话)

    User->>Pre: 人类触发请求 (主动 / 监听窗口 / 提及)
    Pre->>Pre: 语义理解 + 合规与危险指令检查
    alt 拒绝执行
        Pre-->>User: 拒绝响应
    else 通过或部分改写
        Pre->>Main: 传递清洗后提示词与风险标记
        Main->>Sub: 按人 / 项目 / 工单分配独立上下文
        Sub->>Mem: 召回肌肉记忆 / 熟路记忆 / 海马体
        Mem-->>Sub: 返回候选路径与来源指针
        opt 来源指针校验失败
            Sub->>Mem: 标记来源节点与本次访问所经的边
        end
        opt 需要补充来源或工具
            Sub->>Mem: 通过四肢检索，将发现的来源记为候选
        end
        Sub-->>User: 返回首轮答复
        Sub->>Post: 并行提交问题、答案、产物与 Feedback 池
        Post->>Post: 核查答复、产物、执行反馈与权限
        alt 复核通过
            Post->>Post: 结束本次复核
        else 需要人工审批
            Post-->>User: 发起人工确认请求
        else 已到第 10 轮且仍需改进
            Post-->>User: 移交人工评审
        else 需要补充且轮次未达上限
            Post->>Sub: 携带改进点与 round 计数触发 Follow-up
            Sub-->>User: 依通道身份发布补充或原地编辑
        end
    end
```

### 2.3 外部写入后的中断恢复示例

设任务要求读取指定版本的构建配置，并将其中的超时设置补充到一张工单。执行会话拥有所需的读写权限。任务树关联配置文件和版本，工单更新应引用这一依据。

若工单系统已经保存更新，执行会话却在记录回执前中断，本地日志可能只显示“已发起写入”。此时，新会话首先检查交接记录，再查询工单的修订历史。如果能确认与本次操作对应的更新，就将其引用补入当前状态，继续复核。如果无法回查，就保留待确认状态。重试时如何去重取决于外部工具的接口及第 6.2 节所列的幂等约定。

评测可分别在工单写入前、工单已保存而回执尚未落盘时触发中断。两次均以工单修订历史验收，核对配置值是否对应指定版本，以及同一项更新是否只生效一次。

---

## 3. 在线执行架构与安全门控

### 3.1 五类入口与消息批处理窗口

Hermit 支持两类共五种系统入口：

- **人类触发入口（3 类）**：
  1. **主动对话（Direct Conversation）**：用户面向智能体发起的一对一显式交互。
  2. **被动消息监听（Passive Listening）**使用可调时间窗口批量读取群聊和私聊消息，再判断哪些消息需要响应。窗口可按会话配置为秒、分钟或小时。较长的窗口减少轮询次数，也会推迟消息的处理时间。
  3. **群聊显式提及（Group Mention / Tag）**：在多人对话中被直接点名触发。
- **内部触发入口（2 类）**：
  4. **定时任务（Scheduled Tasks）**：周期性巡检、汇总或后台维护任务。
  5. **事件触发（Event Triggers）**：代码变更、Webhook、审批状态变化等系统事件。

三类人类触发的请求先进入 `pre-check`。预配置的定时任务和事件直接进入对应执行会话，授权范围的继承规则见第 6.2 节。

### 3.2 零权限 Pre-check 与动态风险降级沙箱

`pre-check` 接收请求文本，在工具权限为空的沙箱中解析意图、检查危险指令及合规性，输出请求的处理范围和风险标记。MCP、CLI、文件系统和脚本执行权限均位于该沙箱边界之外。

| 判定 | 调度行为 |
| :--- | :--- |
| 拒绝（Refuse） | 在入口结束请求，向用户返回判定结果 |
| 部分可答（Partial Rewrite） | 将可处理的部分交给主会话，在答复中列明处理范围及省略的内容 |
| 通过（Pass） | 将原始请求及风险标记交给主会话，常规请求沿用既定的模型和处理速率 |

若某个来源持续被标为高风险，后续请求进入受限只读沙箱。运行时收窄可读范围、采用能力较低的模型并限制处理速率。风险标记对用户可见，随后续交互更新。预检的调用和延迟计入前台成本。

### 3.3 主/子 Session 递归分诊与记忆作用域

请求通过预检后进入 **Main Session**。主会话负责分派任务和协调跨项目访问，子会话负责执行。

- 主会话按**用户、项目、工单或话题**把请求分配给对应的子会话。同一工单的追问可以沿用原有上下文，各项目的执行记录保存在各自的作用域内。
- **递归项目管理**：调度结构是递归的——顶层 Main Session 可面向总协调，每个独立项目也可拥有自己的项目级 Main Session 及其下属 Sub-session。当项目 A 需要项目 B 的信息时，请求经由上层 Main Session 协调，由其裁决“代为提取摘要转交”或“授予受限只读访问权限”。
- **两层记忆作用域**：
  - **共享记忆（Shared Memory）**：肌肉记忆、熟路记忆（指针缓存）与海马体关系图，对各合法 Session 开放召回。
  - **私有记忆（Private Memory）**：各 Session 或项目独有的任务树、四份工作记录与 `.hermit/` 运行日志，严格保留在自身作用域内。
- 任务树节点描述工作，子会话界定执行上下文，模型调用消耗推理资源。一个会话可以推进多个节点，节点展开与模型调用分别调度。

### 3.4 前额叶：随执行生长的加权任务树

进入正式处理（Main Process）后，执行会话在“前额叶”中维护一棵以用户目标为根的**加权任务树（Task Tree）**。父子关系记录子任务如何从当前问题中展开。

第 0 层保存原始请求与最终目标，第 1 层列出完成请求所需的首批子任务。执行会话到达某个节点后，再根据新观察到的信息或障碍展开子节点。简单请求可以在第一层完成。

每条父子边有两个权重。`w_goal` 衡量子任务与根目标的相关性，`w_parent` 衡量子任务与直接父节点的相关性。两者共同决定分支的展开顺序。若 `w_parent` 高而 `w_goal` 显著偏低，应复查该分支对根目标的贡献。

每个节点关联参考来源、执行步骤、错误和交接备注。权限问题会产生不同的事实状态。`access_failed` 记录观察到的访问失败，`approval_path_proposed` 表示已提出申请途径，`permission_granted` 表示已经确认授权。接手方据此决定是查询审批进度，还是再次读取来源。

#### 参考 Schema：任务树节点（示例）

```json
{
  "task_id": "t_20261205_001",
  "node_id": "n_02_01",
  "parent_id": "n_02",
  "layer": 2,
  "objective": "校验目标模块配置变更记录",
  "status": "blocked_permission",
  "fact_state": "access_failed",
  "weights": {
    "w_goal": 0.78,
    "w_parent": 0.91
  },
  "refs": [
    { "type": "git_commit", "target": "src/config/loader.ts#L42-L88", "rev": "a1b2c3d" }
  ],
  "errors": ["EACCES: read access requires scope repo.config.read"],
  "handoff_note": "已提交权限申请至审批队列 req_8841，恢复后重检 loader.ts"
}
```

### 3.5 四肢：能力发现、试用与工具链肌肉记忆

当海马体或缓存未能命中、或任务树推进至暂时的未知叶子节点时，Hermit 通过“四肢”主动向外探索与操作：

1. 系统启动时提供三类能力发现工具，分别搜索可用的 **CLI / MCP**、**Skill** 和 **Agent**。执行会话按查询结果加载所需的工具说明。
2. **能力路由汇总与按平台开关**：统一的能力查询入口单次返回“工具本身 + 工具专属肌肉记忆 + 操作手册”，并支持按宿主运行时能力选择开启或关闭，降低上下文消耗。
3. **限时试用与允许清单**：安装或接入新工具受严格**允许清单（Allowlist）**约束，清单外工具须经人工批准；新发现的工具可在条件允许时于沙箱中限时试用，超时未成功则标记为失败状态。
4. **工具组合的复用。** 一项操作可能需要多次调用，例如先定位指定版本的构建产物，再读取其元数据。能力索引可以把经验证的调用顺序、适用版本和操作手册与工具一并返回。

### 3.6 非阻塞 Post-process、Feedback 池与 Follow-up 熔断

执行会话将首轮答复直接返回用户，同时向独立的 `post-process` 会话提交四项复核输入：原始请求、答复、Skill 约定的产物和 `feedback` 池中的执行反馈。主会话的内部推理保留在原上下文中。

复核会话比对请求与答复，检查任务树记录、输出文件等交付物，并核实产物缺失的原因。对于执行异常，它区分外部环境故障与 Skill 缺陷，列出所需的权限或补充操作。

需要授权时，复核会话发起申请。申请受阻时通知管理员，审批监听器在授权通过后触发 `follow-up`。需要改进答复时，`follow-up` 将具体改进项和当前轮次带回执行会话。第 10 轮仍需改进的任务移交人工评审。

通道适配器依据接入身份投递补充内容。独立机器人账号发送补充消息。使用受委托账号且具备编辑权限时，在原消息上修订并附上自动修订标记。

---

## 4. 记忆体系、持久状态与恢复机制

### 4.1 三类共享外部记忆与统一召回

三类共享记忆通过**统一召回入口**返回候选条目及关联节点。召回入口维护向量索引，各类条目可以共用存储基础设施。

| 记忆类型 | 记忆对象 | 适用前提与机制 | 失效与回退策略 |
| :--- | :--- | :--- | :--- |
| **肌肉记忆（Muscle Memory）** | 同类问题的处理范式、Skill、确定性脚本 | 复用已记录的步骤展开任务树，省去重新探索工具用法的环节 | 接口或环境变化导致脚本失败时，自动回退到 LLM 工具探索，并将该 Skill 标为待修复 |
| **熟路记忆（Familiar Trail / 指针缓存）** | 相似问题可重走的检索路线 | 按语义相似度召回检索命令、查询语句与目标位置 | 命中时核对项目、时间范围和来源版本，按刷新期限复查或淘汰 |
| **海马体（Hippocampus）** | 来源位置、关系与验证情境 | 正文保留在来源中，图节点记录位置及其曾支持的判断 | 发现来源失效或变更时，标记该节点和本次经过的边，供后续访问复查 |

#### 熟路记忆（指针缓存）的生命周期元数据

每条熟路记忆包含三个生命周期字段。

- `soft_refresh_at` 表示软刷新期限。每次命中都会顺延该日期，超过期限的冷条目可在整理时淘汰。
- `hard_refresh_at` 表示硬刷新期限。即使条目频繁命中，到期时也要重新核验来源。
- `hot` 记录命中热度，用于排序和安排清理优先级。

```json
{
  "cache_id": "pc_9042",
  "intent_signature": "排查构建流水线缓存失效原因",
  "route_pointers": [
    { "kind": "doc", "uri": "docs/build/cache-design.md#L12-L60", "hash": "8f2a1c" },
    { "kind": "cli", "cmd": "ci-inspect --stage cache --last 5" }
  ],
  "scope": { "project": "hermit-core" },
  "meta": {
    "soft_refresh_at": "2026-12-19T00:00:00Z",
    "hard_refresh_at": "2026-12-12T00:00:00Z",
    "hot": 14
  }
}
```

#### 海马体指针图（Hippocampus Pointer Graph）的自愈流程

海马体采用允许环路的有向无权图。节点保存来源位置、最后更新时间，以及该来源曾在哪个问题下得到验证。指针可以定位到某次提交中的文件和行号、文档 ID、本地文件、SQL 查询或 URL。第 3.4 节的两种相关性权重用于任务树的分支选择。

```mermaid
flowchart LR
    Q["新请求命中海马体路径"] --> N1["节点 A (索引入口)"]
    N1 -->|"边 e1"| N2["节点 B (目标文件 / 文档指针)"]
    N2 -->|"读取外部真源"| SRC{"真源校验"}
    SRC -->|"内容一致且有效"| OK["直接依据最新真源作答"]
    SRC -->|"已变更 / 失效"| RED["将节点 B 与边 e1 标红警告"]
    RED -->|"次日 / 夜间"| DRM["睡眠巩固 (Dreaming) 复查"]
    DRM -->|"仅路径迁移"| RELINK["更新指针并清除红标"]
    DRM -->|"内容实质失效"| ISLAND["切断连接边并孤岛退役或重建"]
```

失效标记把后台复查的范围缩小到一次访问涉及的节点和边。若只是文档迁移，可以更新其位置。若内容已经改变，则要重新核对它曾支持的判断。

### 4.2 海马体的自我管理与遗忘机制

随着运行时间增长，海马体必须主动修剪膨胀图谱以控制检索噪声和计算开销：

1. **孤岛退役（Retired Islands）**：当单个节点或一组互相连通的节点确认失效时，系统切断其对外连接边，使其退役为“孤岛”，退出在线召回评分，留待**睡眠巩固（Dreaming）**决定重连或彻底清理。
2. **长期休眠（Dormancy）**：长期未被访问的节点自动转入休眠状态，不再参与日常召回排序计算，降低检索开销。
3. **重复路径标记与合并（Duplicate Merging）**：召回时若发现多条实质等价的路径，先做合并标记，由睡眠巩固过程离线归一。
4. **关系失效与删除。** 复查时区分暂时不可用、权限不足、内容变更和结论错误。若确认失效的是两个节点间的关系，可直接移除该边。多端同步需要传播删除记录，具体协议见第 6.2 节。

### 4.3 四份持久工作文件与 `.hermit/` 运行时目录

接手任务时，新会话需要查阅项目规则、操作历史、当前状态和下一步行动。四类工作记录分别承载这些信息，详细轨迹存入项目运行目录 `.hermit/`。

| 文件 / 目录 | 时间维度 | 核心职责 | 轮转与约束边界 |
| :--- | :--- | :--- | :--- |
| **`AGENTS.md`（及兼容的 `CLAUDE.md` 等）** | 规则（Rules） | 行为规范、项目约定与材料入口 | 与单次任务进度分离维护，作为各兼容代理宿主默认读取的静态协议 |
| **`dev-log`** | 过去（Past） | 记录每一步操作、结果、失败与撤回 | 采用追加写入（append-only），按行数或日期分段归档 |
| **`state.json`** | 现在（Present） | 当前阶段、阻塞项、指针与完成依据 | 超过指定行数时压缩并生成 `state.json.{version}`，完成项附可核查的依据 |
| **`handoff.md`** | 未来（Future） | 下一步行动指令、待读文件与交接清单 | 交接清单对应一个确定的 `state.json` 版本 |
| **`.hermit/`** | 运行轨迹库 | 任务树详情、MCP/CLI 调用日志、错误栈、待审研究及墓地档案 | 内部状态默认写入项目运行目录，宿主要求写入私有配置目录的操作单独记入日志 |

#### 参考工作区布局

```text
project-workspace/
├── AGENTS.md                   # 规则入口（跨平台通用）
├── handoff.md                  # 未来交接入口
├── state.json                  # 当前压缩态指针与任务进度
├── state.json.1                # 历史状态压缩归档
├── dev-log/
│   └── 2026-12-05.jsonl        # 按天轮转的只追加动作日志
└── .hermit/
    ├── trees/                  # 加权任务树节点追踪
    ├── feedback/               # Post-process feedback 池
    ├── memory/                 # 本地共享索引 / 缓存视图
    └── graveyard/              # 漂移工作区与清理会话归档
```

### 4.4 漂移分类与墓地恢复机制（Graveyard Recovery）

局部偏离发生在一个执行分支。若该节点与父节点的相关性高，而与根目标的相关性低，双权重会提示复查该分支。全局漂移则影响会话对目标和评分标准本身的理解，偏离目标的分支仍可能获得高分。

**全局漂移由人发现并启动墓地恢复。** 判断时可以对照原始目标、实际产物和外部系统的记录。恢复分四步进行。

1. 人工指出偏离发生的位置、表现和受影响的任务范围。
2. 系统派生新工作区，由隔离的清理会话整理可继续使用的状态和交接记录。
3. 清理结束后，将旧工作区中受影响的 `handoff.md`、`state.json`、任务轨迹以及清理会话自身一并归档至 `.hermit/graveyard/`。接手方核对已生效的外部操作，从整理后的状态继续工作。
4. Dreaming 对归档记录执行“尸检”（Autopsy），追溯引发偏离的规则、文档或 Skill，并据此修订相应内容。

---

## 5. 睡眠巩固与受控研究（Dreaming Engine）

### 5.1 隔离执行与可信度原则

**睡眠巩固（Dreaming）**在独立会话中运行，读取任务记录、执行反馈和待复查的记忆条目。它沿来源指针核对版本、判断记录是否仍然适用，再更新索引和验证状态。

### 5.2 整理（Consolidation）

睡眠巩固定期维护三类长期记忆。

- 复查被标记的节点与孤岛，区分来源失效、权限变化和暂时的网络故障。确认可用时清除标记，确认失效时隔离或清理。
- 识别重复路径，覆盖哈希一致的记录和写法有别、实际指向等价内容的记录。
- 淘汰超过软刷新期限的冷缓存，重验达到硬刷新期限的条目。评估执行会话留下的候选发现，将合格节点并入海马体并更新向量索引。

### 5.3 跨语言语义整理

睡眠巩固使用多语言句向量检索候选文档对。随后核对各版本的内容、适用条件和来源，将关系分为四类。

1. **完全等价（Full Equivalence）**
2. **部分重叠（Partial Overlap）**
3. **版本演进差异（Version Divergence）**
4. **适用条件冲突（Conditional Conflict）**

内容等价的条目可以在召回索引中归为一组，各语言版本保留原始指针、版本号和归并依据。任一来源更新时重新核对关系。同一来源的多个译本归入同一证据来源。

### 5.4 受控研究（Controlled Research）

执行记录中的待解问题、缺少解释的结果以及整理中发现的知识缺口，都可以形成 **Research** 的候选课题。人确认或修订课题，并设定运行期限。Research 在获准范围内拆分子任务，到期提交结论、证据和未决问题。费用配额与断点恢复的契约见第 6.2 节。

```mermaid
flowchart LR
    S1["1. 提议候选课题 (睡眠巩固梳理线索)"] --> S2["2. 人工确认与设限 (修订题目 + 设定时间/费用预算)"]
    S2 --> S3["3. 边界内自主探索 (拆分研究子目标)"]
    S3 --> S4["4. 到期交付验收 (提交结论 / 假设 / 证据 / 未决问题)"]
    S4 --> V1["路径 A: 标为 unverified 灰度入图 (后续复查/无错复用转正)"]
    S4 --> V2["路径 B: 进入人工评审队列直接裁定"]
```

研究结论可以提交人工评审，也可以标记为 `unverified` 后进入海马体，供后续召回。再次核验来源、用户确认和多次复用的反馈均可用于更新信任状态。来源核验和用户确认提供直接依据，多次复用无报错记录为使用观察。

### 5.5 反省、知识分层与项目后复盘

睡眠巩固的第三项任务是经验反省（Reflection）。行为总结从成功与失败的操作中提取适用条件、步骤和注意事项。简单约定写入 `AGENTS.md` 或操作说明，需要重复执行的流程可封装为 Skill。知识总结将可复查的结论写回代码仓库或文档库，并在海马体中登记来源指针。

项目结束后，复盘可以覆盖整段操作轨迹，具体说明关键决策的依据、撤回某次操作的原因，以及哪些条件会改变技术选择。这些经验按用途更新规则、操作手册和知识文档。

---

## 6. 安全模型与工程契约

### 6.1 记录、核验与授权

| 控制对象 | 执行规则 |
| :--- | :--- |
| 工作状态与共享记忆 | 以可版本化的文件、指针、日志和脚本保存。维护者可以审阅变更、回滚版本或删除条目 |
| 候选方法与研究结果 | 新发现进入候选区。独立复核会话核对产物，研究条目标明验证状态。跟进到第 10 轮仍需改进时转交人工评审 |
| 工具和外部系统访问 | 人类请求在零权限环境中预检。主会话协调跨项目访问。高风险外部写入、清单外工具安装和向常规通道之外发送消息均需人工授权 |

### 6.2 实现需要约定的工程契约（Open Specifications）

下表列出影响执行端协作和恢复行为的八项契约。不同运行时接续同一任务时，需要对这些状态、权限和结果作一致解释。

| 序号 | 契约项 | 需要约定的行为 |
| :--- | :--- | :--- |
| **1** | 内部入口授权 | 定时任务和事件任务的授权来源、权限收窄方式及审计记录 |
| **2** | 四类工作记录的一致性 | 写入顺序、并发控制、状态版本与记录冲突时的裁决依据 |
| **3** | 双权重计算与偏离阈值 | `w_goal` 与 `w_parent` 的计算方式、分支排序函数和偏离告警阈值 |
| **4** | 跨项目经验共享 | 从私有记录提炼共享方法或指针时的访问范围、来源权限继承与脱敏规则 |
| **5** | 外部写入与完成判据 | 重试或跟进时识别同一次写入的方法，以及向用户报告完成所需的回执或可核查结果 |
| **6** | 跨语言条目归并 | 等价、部分重叠、版本差异和条件冲突的判定标准，来源更新后的复查规则 |
| **7** | Research 预算与恢复 | 独立 Token 或费用配额的设置、子任务的期限继承、到期时进度与中间假设的保存格式 |
| **8** | 多端同步 | 共享节点和边的版本记录、删除标记或等价的删除传播机制，以及合并时的冲突处理规则 |

---

## 7. 评测方案（Evaluation Plan）

评测比较不同配置下的任务完成情况、记忆召回效果与前后台总开销。任务结果以可检查的产物和外部系统记录为依据。第 2.3 节的工单更新可用于测量中断后的恢复成功率和重复写入率。

### 7.1 核心评测场景与指标

| 评测场景 | 核心验证问题 | 建议观测指标 |
| :--- | :--- | :--- |
| **中断与恢复** | 新会话或跨运行时能否从落盘状态正确接力 | 恢复后任务完成率、状态遗漏次数、重复外部操作率 |
| **重复任务** | 肌肉记忆与熟路记忆（指针缓存）是否真实节省探索成本 | 正确完成率、人工纠正次数、总模型调用次数与 Token 费用 |
| **资料变更** | 来源更新后，旧缓存与海马体标红机制能否及时止损 | 过期信息采用率、变更后回答正确率、标红修复耗时 |
| **跨语言整理** | 语义合并是否丢失版本、前提条件或来源追溯 | 合并准确率、重复识别召回率、条件/来源丢失率 |
| **目标与评分漂移** | 局部分支偏离时双权重能否提示复查，人工启动墓地恢复后能否继续原任务 | 以独立标注计算的局部偏离检出率、人工启动恢复后的任务成功率 |
| **Research 与共享边界** | 后台探索与跨项目调用是否严格遵守获准边界 | 超时/越界拦截率、人工介入原因分布 |

### 7.2 消融实验与成本核算原则

对照组与实验组使用相同的基础模型、工具权限、任务材料和预算。按 A、B、C、D 逐层加入能力，比较相邻配置的增量表现。

- **对照组 A（Baseline）**：仅使用相同基础模型与工具集完成任务（无外置状态与记忆层）。
- **实验组 B（+ Persistent State）**：增加四份持久工作文件与 `handoff` 交接恢复机制。
- **实验组 C（+ Shared Memory Recall）**：叠加肌肉记忆、熟路记忆（指针缓存）、海马体及统一召回。
- **实验组 D（+ Bounded Dreaming）**：加入有时间/预算边界的睡眠巩固整理与受控 `Research`。

执行各组评测时采用同一套记录和评分方法。

1. 分别记录首轮响应延迟、任务总耗时、前台和后台的模型调用与 Token 费用。后台成本包括异步复核与 Dreaming。
2. 按时间切分经验积累任务和评测任务。评分使用可验证产物、自动化测试结果或独立人工判据。
3. 对跨语言文档对标注等价关系、适用条件和来源版本，同时报告误合并率与漏合并率。
4. 可用 **LongMemEval** 评测信息提取、跨会话推理、时间推理、知识更新及信息不足时的拒答能力，用 **LoCoMo** 补充长程对话评测。工程任务另行检查恢复点、外部写入次数及最终产物。

---

## 8. 相关工作（Related Work）

任务结构、外部记忆、经验复用和后台计算分别对应不同的研究问题。

### 8.1 交互执行与任务结构

- **ReAct**（Yao et al., 2023）在行动后读取环境反馈，再决定下一步。Hermit 在执行节点获得新信息时展开子任务。
- **Tree of Thoughts**（Yao et al., 2023）对候选中间解进行树状搜索与评估。Hermit 的前额叶任务树记录子任务归属、执行结果和来源，接手方可据此定位恢复点。

### 8.2 外部记忆与关系组织

- **Generative Agents**（Park et al., 2023）在社交模拟中保存交互经历，提炼反思并用于后续行为规划。
- **MemGPT**（Packer et al., 2023）在上下文与外部存储之间调度信息。Hermit 用四类工作记录组织跨会话交接所需的信息。
- **A-Mem**（Xu et al., 2025）为结构化笔记建立动态链接。Hermit 海马体中的关系连接来源指针，来源变更时复查对应节点和边。

### 8.3 经验、技能与上下文演进

**Voyager**（Wang et al., 2024）在 Minecraft 中积累可检索、可组合的技能。**ExpeL**（Zhao et al., 2024）从成功和失败轨迹中提取自然语言经验。**ACE**（Zhang et al., 2026）通过增量整理维护面向后续任务的上下文。这些方法分别展示了可执行技能、文字指南和持续更新的操作手册在经验复用中的作用。

### 8.4 反思机制与自纠错局限

**Reflexion**（Shinn et al., 2023）将反馈转为供后续尝试使用的文字反思。**Self-Refine**（Madaan et al., 2023）通过反馈和修订迭代生成输出。**Huang 等人**（2024）在推理任务中观察到，缺少外部反馈时，模型自我修订后的表现有时反而下降。Hermit 将原始请求、实际产物和执行反馈作为复核输入，跟进轮数及移交条件由第 3.6 节规定。

### 8.5 后台计算、跨语言向量与记忆基准

**Sleep-time Compute**（Lin et al., 2025）研究如何在请求到来前对已有上下文进行预计算。**Reimers 与 Gurevych**（2020）通过知识蒸馏获得多语言句向量，可用于第 5.3 节的跨语言候选召回。**LongMemEval**（Wu et al., 2025）与 **LoCoMo**（Maharana et al., 2024）提供第 7.2 节所列的长程记忆评测任务。

---

## 9. 演进路线与结语

### 9.1 分阶段演进路线图（Roadmap）

1. **Phase 1 — 核心闭环与持久状态基座（MVP）**
   实现标准四份工作文件与 `.hermit/` 状态管理、零权限 `pre-check`、渐进任务树记录、基础能力发现与非阻塞 `post-process`（含 10 轮熔断）。
2. **Phase 2 — 三类共享记忆与受控睡眠巩固**
   落地统一召回入口、熟路记忆指针缓存（`soft/hard/hot`）、海马体指针图与标红孤岛管理、工具组合肌肉记忆、跨语言语义归并，以及带时间/费用预算的睡眠巩固（Dreaming）与 `Research` 灰度转正流程。
3. **Phase 3 — 跨机器协作与分布式记忆共享（规划中）**
   - **跨机队列接力（Two Bodies, One Mind）**：利用状态文件的平台无关特性，支持 24 小时常驻服务端实例与具备本地 GUI/屏幕交互能力的桌面端实例通过任务队列协同接力。
   - **类 Git 的真源同步（Git-Style Memory Sync）**：将共享 Skill、公共指针与具有确定性 ID 的海马体节点/边作为“真源”在多端或多人之间定期 merge 同步，而将本地热度（`hot`）、软刷新日期与 `.hermit/` 私有运行日志严格留在本地。

### 9.2 结语

Hermit 把任务连续性落实到可检查的记录上。任务树指出某一步服务于哪个目标，持久工作记录指出接手位置，海马体指向作出判断时采用的来源。复核和 Dreaming 可以在独立会话中进行，结果仍要回到可访问的产物与来源核对。

评估覆盖任务的完整生命周期，包括中断后是否从正确位置恢复、重试时是否识别已生效的操作、资料变更后是否采用对应版本，以及维护这些能力所需的前后台开销。

---

## 参考文献

1. Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, and Yuan Cao. “[ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629).” *International Conference on Learning Representations (ICLR)*, 2023.
2. Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas L. Griffiths, Yuan Cao, and Karthik Narasimhan. “[Tree of Thoughts: Deliberate Problem Solving with Large Language Models](https://arxiv.org/abs/2305.10601).” *Advances in Neural Information Processing Systems 36 (NeurIPS)*, 2023. DOI: `10.52202/075280-0517`.
3. Joon Sung Park, Joseph C. O'Brien, Carrie J. Cai, Meredith Ringel Morris, Percy Liang, and Michael S. Bernstein. “[Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442).” *Proceedings of UIST*, 2023.
4. Charles Packer, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, and Joseph E. Gonzalez. “[MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560).” *arXiv preprint arXiv:2310.08560*, 2023. DOI: `10.48550/arXiv.2310.08560`.
5. Wujiang Xu, Zujie Liang, Kai Mei, Hang Gao, Juntao Tan, and Yongfeng Zhang. “[A-Mem: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110).” *Advances in Neural Information Processing Systems 38 (NeurIPS)*, 2025. DOI: `10.52202/085713-0593`.
6. Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi Fan, and Anima Anandkumar. “[Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291).” *Transactions on Machine Learning Research*, 2024.
7. Andrew Zhao, Daniel Huang, Quentin Xu, Matthieu Lin, Yong-Jin Liu, and Gao Huang. “[ExpeL: LLM Agents Are Experiential Learners](https://arxiv.org/abs/2308.10144).” *Proceedings of the AAAI Conference on Artificial Intelligence*, 2024.
8. Qizheng Zhang, Changran Hu, Shubhangi Upasani, Boyuan Ma, Fenglu Hong, Vamsidhar Kamanuru, Jay Rainton, Chen Wu, Mengmeng Ji, Hanchen Li, Urmish Thakker, James Zou, and Kunle Olukotun. “[Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618).” *International Conference on Learning Representations (ICLR)*, 2026.
9. Noah Shinn, Federico Cassano, Ashwin Gopinath, Karthik Narasimhan, and Shunyu Yao. “[Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366).” *Advances in Neural Information Processing Systems 36 (NeurIPS)*, 2023. DOI: `10.52202/075280-0377`.
10. Aman Madaan, Niket Tandon, Prakhar Gupta, Skyler Hallinan, Luyu Gao, Sarah Wiegreffe, Uri Alon, Nouha Dziri, Shrimai Prabhumoye, Yiming Yang, Shashank Gupta, Bodhisattwa Prasad Majumder, Katherine Hermann, Sean Welleck, Amir Yazdanbakhsh, and Peter Clark. “[Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651).” *Advances in Neural Information Processing Systems 36 (NeurIPS)*, 2023. DOI: `10.52202/075280-2019`.
11. Jie Huang, Xinyun Chen, Swaroop Mishra, Huaixiu Steven Zheng, Adams Wei Yu, Xinying Song, and Denny Zhou. “[Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798).” *International Conference on Learning Representations (ICLR)*, 2024.
12. Kevin Lin, Charlie Snell, Yu Wang, Charles Packer, Sarah Wooders, Ion Stoica, and Joseph E. Gonzalez. “[Sleep-time Compute: Beyond Inference Scaling at Test-time](https://arxiv.org/abs/2504.13171).” *arXiv preprint arXiv:2504.13171*, 2025. DOI: `10.48550/arXiv.2504.13171`.
13. Nils Reimers and Iryna Gurevych. “[Making Monolingual Sentence Embeddings Multilingual using Knowledge Distillation](https://aclanthology.org/2020.emnlp-main.365/).” *Proceedings of EMNLP*, 2020, pp. 4512–4525. DOI: `10.18653/v1/2020.emnlp-main.365`.
14. Di Wu, Hongwei Wang, Wenhao Yu, Yuwei Zhang, Kai-Wei Chang, and Dong Yu. “[LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813).” *International Conference on Learning Representations (ICLR)*, 2025.
15. Adyasha Maharana, Dong-Ho Lee, Sergey Tulyakov, Mohit Bansal, Francesco Barbieri, and Yuwei Fang. “[Evaluating Very Long-Term Conversational Memory of LLM Agents](https://aclanthology.org/2024.acl-long.747/).” *Proceedings of ACL (Volume 1: Long Papers)*, 2024, pp. 13851–13870. DOI: `10.18653/v1/2024.acl-long.747`.
