# Vibe Coding Agent 架构设计

## 系统概述

基于 Rust 的智能代码理解聊天工具，可导入仓库代码并进行自然语言交互。
**MVP 目标**: 代码仓库分析 + 智能问答聊天，后期扩展为完整编辑器。

## 架构分层

### 1. 用户交互层 (User Interface Layer)

**职责**: 聊天交互界面

**组件**:

- `CLI Chat`: 命令行聊天界面（MVP 核心）

**核心功能**:

- 自然语言聊天交互
- 代码片段展示和解释
- 聊天历史展示
- 命令行参数处理（指定仓库路径等）

### 2. Agent 核心调度层 (Agent Core Layer)

**职责**: 任务调度、状态管理和系统控制

**组件**:

- `N0 Main Loop Engine`: 主循环引擎（系统心脏）
- `H2A Message Queue`: 消息队列系统（Human to AI 通信）

**核心功能**:

- **主循环控制**: 管理整个 Agent 的生命周期和执行流程
- **消息队列管理**: 处理用户请求和系统内部异步通信

## N0 主循环引擎详细设计

### 主循环架构

N0 Main Loop Engine 采用事件驱动架构：

**1. 初始化阶段**

- 系统组件初始化
- 工具发现和注册
- 状态管理器初始化
- 异常处理器激活

**2. 主事件循环**

- 监听 H2A 消息队列
- 事件分发和处理
- 状态同步和更新
- 心跳检查和维护

**3. 异常恢复机制**

- 异常检测和捕获
- 状态回滚和恢复
- 工具重启和清理
- 系统自愈和继续

### 主循环状态机

```rust
enum N0State {
    Initializing,    // 初始化中
    Ready,           // 准备就绪
    Processing,      // 处理任务中
    Waiting,         // 等待新消息
    Recovering,      // 异常恢复中
    Shutting Down,   // 正在关闭
    Stopped,         // 已停止
}

enum N0Event {
    SystemStart,           // 系统启动
    MessageReceived(Message), // 收到消息
    TaskCompleted(TaskId),    // 任务完成
    TaskFailed(TaskId, Error), // 任务失败
    HealthCheck,           // 健康检查
    SystemShutdown,        // 系统关闭
}
```

### 主循环处理逻辑

```rust
loop {
    match current_state {
        N0State::Initializing => {
            // 1. 初始化系统组件
            initialize_components().await?;

            // 2. 启动工具引擎
            tool_engine.start().await?;

            // 3. 激活消息队列
            h2a_queue.activate().await?;

            // 4. 转入就绪状态
            transition_to(N0State::Ready);
        }

        N0State::Ready | N0State::Waiting => {
            // 从消息队列获取事件（非阻塞）
            if let Some(event) = h2a_queue.poll_event().await {
                transition_to(N0State::Processing);
                process_event(event).await;
            } else {
                // 执行维护任务
                perform_maintenance().await;
                transition_to(N0State::Waiting);
            }
        }

        N0State::Processing => {
            // 处理当前任务
            match current_task.status() {
                TaskStatus::Completed => {
                    handle_task_completion().await;
                    transition_to(N0State::Ready);
                }
                TaskStatus::Failed(error) => {
                    handle_task_failure(error).await;
                    transition_to(N0State::Recovering);
                }
                TaskStatus::InProgress => {
                    // 继续监控任务进度
                    monitor_task_progress().await;
                }
            }
        }

        N0State::Recovering => {
            // 异常恢复处理
            perform_recovery().await?;
            transition_to(N0State::Ready);
        }

        N0State::ShuttingDown => {
            // 优雅关闭
            graceful_shutdown().await;
            transition_to(N0State::Stopped);
            break;
        }

        N0State::Stopped => {
            break;
        }
    }

    // 心跳和健康检查
    health_check().await;

    // 短暂休眠，避免CPU占用过高
    tokio::time::sleep(Duration::from_millis(10)).await;
}
```

### 事件处理机制

```rust
async fn process_event(event: N0Event) -> Result<()> {
    match event {
        N0Event::MessageReceived(message) => {
            // 1. 消息验证和解析
            let parsed_message = validate_and_parse(message)?;

            // 2. 创建任务
            let task = create_task(parsed_message).await?;

            // 3. 调度到工具执行层
            task_scheduler.schedule_task(task).await?;

            // 4. 更新状态
            state_manager.update_task_state(task.id(), TaskStatus::Scheduled).await?;
        }

        N0Event::TaskCompleted(task_id) => {
            // 1. 获取任务结果
            let result = get_task_result(task_id).await?;

            // 2. 更新状态
            state_manager.update_task_state(task_id, TaskStatus::Completed).await?;

            // 3. 发送响应
            send_response_to_user(result).await?;

            // 4. 清理资源
            cleanup_task_resources(task_id).await?;
        }

        N0Event::TaskFailed(task_id, error) => {
            // 1. 记录错误
            log_error(task_id, &error).await;

            // 2. 尝试恢复
            let recovery_result = attempt_task_recovery(task_id, error).await;

            // 3. 根据恢复结果决定下一步
            match recovery_result {
                RecoveryResult::Recovered => {
                    // 重新调度任务
                    reschedule_task(task_id).await?;
                }
                RecoveryResult::Failed => {
                    // 发送错误响应给用户
                    send_error_response(task_id, error).await?;

                    // 清理资源
                    cleanup_failed_task(task_id).await?;
                }
            }
        }

        N0Event::HealthCheck => {
            // 系统健康检查
            perform_system_health_check().await?;
        }

        N0Event::SystemShutdown => {
            // 开始优雅关闭流程
            initiate_graceful_shutdown().await;
        }
    }

    Ok(())
}
```

### 维护和监控

```rust
async fn perform_maintenance() {
    // 1. 清理过期缓存
    cache_manager.cleanup_expired().await;

    // 2. 检查工具健康状态
    tool_engine.health_check().await;

    // 3. 优化内存使用
    optimize_memory_usage().await;

    // 4. 更新系统指标
    update_system_metrics().await;

    // 5. 检查资源使用情况
    monitor_resource_usage().await;
}

async fn health_check() {
    // 检查各个组件的健康状态
    let health_status = SystemHealthStatus {
        n0_loop: check_n0_health(),
        h2a_queue: h2a_queue.health_status(),
        tool_engine: tool_engine.health_status(),
        memory_layer: memory_layer.health_status(),
        timestamp: Utc::now(),
    };

    // 记录健康状态
    state_manager.update_health_status(health_status).await;

    // 如果发现问题，触发相应的修复机制
    if !health_status.is_healthy() {
        trigger_recovery_procedures(health_status).await;
    }
}
```

### 3. 工具执行与管理层 (Tool Execution Layer)

**职责**: 工具管理、调度和执行

**核心管理组件**:

- `Tool Engine`: 工具引擎（工具发现与执行调度）
- `Concurrency Controller`: 并发控制器（并发限制与资源管理）
- `SubAgent Manager`: 子代理管理器（工具任务隔离）
- `MCP Manager`: MCP 管理器（MCP 连接管理）

**工具生态系统**:

- `Cognitive Tools`: 认知工具集
  - `Query Processor`: 用户问题理解器
  - `Task Planner`: 任务规划器
  - `Context Manager`: 上下文管理器
  - `Response Generator`: 回答生成器
- `Code Analyzer`: 代码分析工具集
  - `Repo Scanner`: 仓库扫描器
  - `File Reader`: 文件读取器
  - `AST Parser`: 语法树解析器
  - `Symbol Extractor`: 符号提取器
- `Git Operations`: Git 操作工具
- `Search Engine`: 代码搜索引擎
- `File Manager`: 文件操作工具
- `External APIs`: 外部服务调用工具

**核心功能**:

- **工具发现与调度**: 动态发现可用工具，智能调度工具执行
- **并发控制**: 管理工具执行的并发数量和资源占用
- **任务隔离**: 通过 SubAgent 隔离不同工具任务，防止相互干扰
- **MCP 连接管理**: 管理与外部 MCP 服务器的连接生命周期
- **工具执行**: 调用具体工具完成代码分析、搜索等任务

### 4. 知识存储层 (Memory Layer)

**职责**: 按内容类型组织的多层次知识存储和管理

## 知识存储层架构重构

基于存储内容类型的四大核心存储系统：

**1. 聊天历史存储**

- 主会话历史
- SubAgent 任务历史
- 工具执行日志
- 上下文状态快照

**2. 代码知识索引**

- 文件结构索引
- 符号依赖图
- AST 语法树缓存
- 语义理解结果

**3. 特定知识库**

- 工作流模式库
- 外部知识集成
- 领域事实知识
- 最佳实践经验

**4. 统一缓存系统**

- L1 内存缓存（纳秒级）
- L2 文件缓存（微秒级）
- L3 压缩缓存（毫秒级）

### 核心存储系统设计

#### 4.1 聊天历史存储 (Chat History Storage)

**专注于对话历史的完整记录和智能检索**

##### 核心特性：

- **层次化会话管理**: 支持主会话 + SubAgent 任务会话的树状结构
- **智能存储策略**: 基于访问频率和时效性的热温冷数据分级存储
- **上下文感知检索**: 根据问题相关性智能检索历史对话
- **多维度历史**: 用户输入、Agent 响应、任务执行、工具调用完整链路

##### 存储结构：

```
聊天历史存储结构：
主会话(Session-001)
├── 用户输入: "解释这个函数的作用"
├── Agent响应: "这是一个工具函数，主要作用是..."
├── 任务执行记录:
│   ├── SubAgent-Task-001 (问题理解)
│   │   ├── Query Processor执行日志
│   │   └── 理解结果: 用户询问函数功能
│   ├── SubAgent-Task-002 (代码分析)
│   │   ├── Code Analyzer执行日志
│   │   ├── AST Parser调用记录
│   │   └── 分析结果: 函数定义和用途
│   └── SubAgent-Task-003 (回答生成)
│       ├── Context Manager状态快照
│       ├── Response Generator推理过程
│       └── 生成结果: 最终回答内容
└── 上下文状态: 当前代码位置、相关文件等
```

##### 核心能力：

1. **层次化检索**: 可单独检索主会话或包含完整 SubAgent 执行链路
2. **相关性搜索**: 基于问题内容智能匹配历史对话
3. **时序分析**: 支持按时间顺序追踪对话发展脉络
4. **任务链追溯**: 完整记录每个任务的工具调用和中间结果

**专注于代码仓库的结构化知识索引和快速检索**

##### 核心特性：

- **多层次索引**: 文件级、符号级、依赖级的层次化索引体系
- **增量更新**: 基于文件变更的增量索引维护，高效处理代码修改
- **智能搜索**: 精确匹配 + 模糊搜索 + 语义搜索的多模式检索
- **跨语言支持**: 基于 Tree-sitter 的多编程语言统一解析

##### 索引结构：

```
代码知识索引结构：
项目根目录
├── 文件结构索引
│   ├── src/main.rs
│   │   ├── 语言类型: Rust
│   │   ├── 文件大小: 1024 bytes
│   │   ├── 最后修改: 2024-01-15 10:30
│   │   ├── 哈希值: abc123...
│   │   └── 符号列表: [main函数, Config结构体...]
│   ├── src/lib.rs
│   └── ...
├── 符号依赖图
│   ├── 函数调用关系
│   │   ├── main() → init_config()
│   │   ├── init_config() → read_file()
│   │   └── ...
│   ├── 类型依赖关系
│   │   ├── Config → DatabaseConfig
│   │   ├── User → UserProfile
│   │   └── ...
│   └── 模块导入关系
│       ├── main.rs → config.rs
│       └── ...
└── AST语法树缓存
    ├── main.rs.ast (序列化的语法树)
    ├── lib.rs.ast
    └── ...
```

##### 核心能力：

1. **快速符号定位**: 毫秒级定位函数、类、变量定义位置
2. **依赖关系追踪**: 完整的调用链和依赖关系图谱
3. **代码理解增强**: 结合语义分析提供代码意图理解
4. **智能代码导航**: 支持"跳转到定义"、"查找引用"等 IDE 级功能

#### 4.3 特定知识库 (Specialized Knowledge Base)

**基于图数据库/向量数据库的智能知识图谱系统**

##### 核心特性：

- **实体关系图谱**: 动态构建实体间的语义关系网络
- **向量化知识存储**: 支持语义相似度计算和推理查询
- **冲突检测机制**: 自动识别和解决知识矛盾
- **多模态检索**: 实体中心 + 语义三元组的混合检索策略

##### 系统架构：

**图数据库存储层**

- **实体节点**: 存储概念、对象等实体信息
- **关系边**: 记录实体间的语义关系和属性
- **属性数据**: 实体的详细特征和元数据信息

**向量数据库存储层**

- **实体嵌入**: 实体的高维向量表示，支持相似度计算
- **关系嵌入**: 关系类型的向量编码，支持关系推理
- **三元组嵌入**: 完整三元组的语义向量表示

##### 核心流程设计：

**1. 知识提取 (Knowledge Extraction)**

**实体提取器 (Entity Extractor)**:

- **命名实体识别**: 识别技术概念等
- **实体类型分类**:
  - 技术实体 (函数、类、库、框架)
  - 业务实体 (需求、功能、模块)
  - 概念实体 (设计模式、架构风格)
- **实体标准化**: 消歧和规范化处理

**关系生成器 (Relation Generator)**:

- **显式关系捕捉**:
  - "A 继承于 B" → (A, inherits_from, B)
  - "函数 X 调用 函数 Y" → (X, calls, Y)
- **隐式关系推理**:
  - 上下文共现 → 相关关系
  - 语义相似性 → 相似关系
  - 时序关联 → 依赖关系
- **关系类型体系**:
  - 结构关系: inherits, implements, contains
  - 调用关系: calls, depends_on, uses
  - 语义关系: similar_to, related_to, contradicts

**2. 知识更新 (Knowledge Update)**

**实体嵌入与匹配**:

- **嵌入计算**: 使用预训练模型生成实体的向量表示
- **相似度阈值**: 设置阈值 t (如 0.85) 判断实体相似性
- **节点合并策略**: 超过阈值的高相似度实体自动合并

**冲突检测机制**:

- **关系冲突识别**:
  - 类型冲突: (A, is_a, Class) vs (A, is_a, Interface)
  - 数值冲突: (X, version, "1.0") vs (X, version, "2.0")
  - 逻辑冲突: (A, depends_on, B) vs (B, depends_on, A)
- **LLM 辅助解析**: 由 LLM 分析冲突关系并标记无效关系

**3. 知识检索 (Knowledge Retrieval)**

**实体中心检索法**:

- **查询实体识别**: 从用户问题中提取关键实体
- **节点语义匹配**: 计算查询实体与图中节点的相似度
- **子图构建**: 探索节点的传入和传出关系，构建全面子图

**语义三元组检索法**:

- **查询编码**: 将整个查询转换为密集向量表示
- **三元组相似度**: 计算查询与所有三元组的细粒度相似性分数
- **阈值筛选**: 仅返回超过可配置相关性阈值的结果，按相似性排序

##### 技术实现栈：

**图数据库**: neo4j-embedded-rs
**向量数据库**: Qdrant
**NLP 模型**: spaCy + BERT-based 关系抽取 + Sentence-BERT 编码
**LLM 推理**: GPT-4/Claude 用于冲突解析

##### 核心能力：

1. **动态知识构建**: 从对话中实时提取和更新知识图谱
2. **智能冲突解析**: 自动检测并通过 LLM 辅助解决知识冲突
3. **多策略检索**: 结合实体匹配和语义相似度的混合检索
4. **上下文推理**: 基于图结构进行多跳关系推理和知识发现

**跨所有知识类型的高性能通用缓存层**

##### 核心特性：

- **三级存储架构**: L1 内存缓存 + L2 文件缓存 + L3 压缩存储
- **智能策略选择**: 基于数据特征自动选择最优存储策略
- **跨类型统一**: 为聊天历史、代码索引、特定知识提供统一缓存
- **性能优化**: 纳秒到毫秒级的分层访问延迟优化

##### 缓存架构：

**三级缓存系统**:

**L1 内存缓存**

- 技术: LRU + 哈希表 + 读写锁
- 性能: < 100ns 延迟, 10M+ QPS
- 适用: 热点数据、频繁访问

**L2 文件缓存** (从 L1 自动降级/升级)

- 技术: 分片存储 + 异步 I/O + 原子操作
- 性能: < 1ms 延迟, TB 级容量
- 适用: 温数据、中等访问频率

**L3 压缩缓存** (从 L2 压缩存储)

- 技术: 数据分块 + 多算法压缩 + 并行处理
- 性能: < 10ms 延迟, 10:1 压缩比
- 适用: 冷数据、归档存储

##### 数据流转策略：

**缓存数据流转**:

- 新数据写入 → L1 内存缓存
- L1 数据降级 → L2 文件缓存 (内存压力/访问频率降低)
- L2 数据压缩 → L3 压缩存储 (磁盘压力/长时间未访问)
- L3 数据清理 → 彻底删除 (过期/超出容量限制)

**热数据访问**: L3 → L2 → L1 (自动回填上层缓存)

##### 跨类型缓存应用：

1. **聊天历史缓存**: 活跃会话 → L1，历史对话 → L2，归档记录 → L3
2. **代码索引缓存**: AST 解析结果 → L1，符号索引 → L2，依赖图 → L3
3. **知识库缓存**: 常用模式 → L1，文档资源 → L2，归档知识 → L3
4. **统一管理**: 所有类型数据使用相同的缓存策略和生命周期管理

### 知识存储层特性总结

#### 架构优势：

1. **内容类型分离**: 按存储内容而非存储机制组织，逻辑更清晰
2. **专业化设计**: 每种知识类型都有针对性的优化和特性
3. **统一缓存层**: 跨所有知识类型的高性能缓存系统
4. **可扩展性**: 易于添加新的知识类型和存储策略

#### MVP 实现优先级：

**Phase 1 (MVP 核心)**:

- 聊天历史存储: 基础会话管理 + 简单持久化
- 代码知识索引: 文件索引 + 符号搜索
- 统一缓存系统: L1 内存缓存

**Phase 2 (增强功能)**:

- 聊天历史存储: SubAgent 层次管理 + 智能检索
- 代码知识索引: 依赖关系图 + 语义搜索
- 统一缓存系统: L2 文件缓存

**Phase 3 (完整功能)**:

- 特定知识库: 工作流模式 + 外部知识集成
- 统一缓存系统: L3 压缩存储 + 完整策略优化

## 数据流向

### MVP 四层架构流程

**1. 系统启动**:

- CLI 启动 → N0 主循环引擎初始化 → 工具引擎发现可用工具 → MCP 管理器连接外部服务 → 进入主循环

**2. 请求处理**:

- 用户输入 → H2A 消息队列 → N0 主循环引擎 → 任务调度器分析 → 工具引擎调度认知工具

**3. 工具执行**:

- 工具引擎 → SubAgent 管理器创建隔离环境 → 并发控制器管理资源 → 认知工具集执行
- 认知流程: Query Processor 理解问题 → Task Planner 制定计划 → Context Manager 管理上下文
- 分析流程: Code Analyzer 分析代码 → Response Generator 生成回答 → 结果返回

**4. 知识存储交互**:

- 所有层级 ↔ 知识存储层
  - 聊天历史存储 (对话记录和上下文)
  - 代码知识索引 (文件结构和符号关系)
  - 特定知识库 (工作流和外部知识)
  - 统一缓存系统 (跨类型高性能缓存)

## 技术栈

### MVP 核心技术

**主要语言**: Rust
**CLI 框架**: clap (命令行参数解析)
**数据库**: SQLite (代码索引)
**文件处理**: walkdir, ignore (目录遍历)
**代码解析**: tree-sitter (多语言 AST 解析)
**异步运行时**: Tokio
**序列化**: Serde (JSON 配置)
**向量搜索**: Qdrant (语义搜索，后期)
**MCP 协议**: JSON-RPC 2.0 (第三方工具集成)

## MVP 模块结构（四层架构）

```
user_interface/        # 用户交互层
└── cli_chat/         # 命令行聊天界面（MVP核心）

agent_core/           # Agent核心调度层
├── n0_main_loop/     # N0主循环引擎
├── h2a_message_queue/ # H2A消息队列
├── task_scheduler/   # 任务调度器
├── state_manager/    # 状态管理器
└── exception_handler/ # 异常处理器

tool_execution/       # 工具执行与管理层
├── management/       # 管理层
│   ├── tool_engine/  # 工具引擎（发现与调度）
│   ├── concurrency_controller/ # 并发控制器
│   ├── subagent_manager/ # SubAgent管理器
│   └── mcp_manager/  # MCP管理器
└── tools/            # 工具生态系统
    ├── cognitive_tools/ # 认知工具集
    │   ├── query_processor/ # 问题理解器
    │   ├── task_planner/    # 任务规划器
    │   ├── context_manager/ # 上下文管理器
    │   └── response_generator/ # 回答生成器
    ├── code_analyzer/ # 代码分析工具集
    │   ├── repo_scanner/ # 仓库扫描器
    │   ├── file_reader/  # 文件读取器
    │   ├── ast_parser/   # AST解析器
    │   └── symbol_extractor/ # 符号提取器
    ├── git_operations/ # Git操作工具
    ├── search_engine/  # 搜索引擎
    ├── file_manager/   # 文件操作工具
    └── external_apis/  # 外部服务调用工具

memory/               # 知识存储层
├── chat_history/     # 聊天历史存储
├── code_index/       # 代码知识索引
├── specialized_kb/   # 特定知识库
└── cache_system/     # 统一缓存系统
```

## MVP 核心特性

### 架构特性

1. **N0 主循环引擎**: 类似 Claude Code 的系统心脏，管理整个 Agent 生命周期
2. **H2A 异步消息队列**: Human to AI 通信，支持高并发请求处理
3. **SubAgent 任务隔离**: 每个工具任务运行在独立环境，确保系统稳定
4. **智能工具调度**: 动态发现和调度工具，支持工具组合和链式调用

### 功能特性

5. **代码仓库理解**: 自动扫描、解析和索引整个代码仓库
6. **自然语言交互**: 理解用户对代码的自然语言提问并智能回答
7. **代码导航搜索**: 快速定位函数、类、文件位置和依赖关系
8. **上下文感知**: 基于代码结构和会话历史的智能上下文管理
9. **多语言支持**: 支持主流编程语言的 AST 解析和理解
10. **MCP 生态集成**: 支持第三方工具通过 MCP 协议接入

### 知识管理特性

11. **多类型知识存储**: 聊天历史、代码索引、特定知识的分类管理
12. **智能缓存系统**: 三级缓存架构提供纳秒到毫秒级的访问性能
13. **层次化历史管理**: SubAgent 任务链路的完整追溯和检索
14. **知识图谱构建**: 代码依赖、概念关联的图谱化管理
