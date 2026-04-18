# Hermes Agent 架构图集

本文档包含 Hermes Agent 训练课件所需的全部 Mermaid 架构图。
所有图表基于源码实际结构绘制，技术术语保留英文。

---

## 1. 整体架构图

Hermes Agent 采用三层架构：CLI / Gateway / Agent。用户通过命令行或消息平台发起请求，
Gateway 层负责平台适配和会话管理，Agent 层负责 LLM 交互与工具调度。

```mermaid
flowchart TB
    subgraph 用户层["用户层 User Layer"]
        CLI["CLI 命令行<br/>hermes chat"]
        API["API Server<br/>HTTP / SSE"]
    end

    subgraph 平台层["平台层 Platform Adapters — 19+"]
        direction LR
        Feishu["飞书 Feishu"]
        WeChat["微信 WeChat"]
        Telegram["Telegram"]
        Discord["Discord"]
        Slack["Slack"]
        WhatsApp["WhatsApp"]
        WeCom["企业微信 WeCom"]
        DingTalk["钉钉 DingTalk"]
        Signal["Signal"]
        Matrix["Matrix"]
        Email["Email"]
        SMS["SMS"]
        More["...更多平台"]
    end

    subgraph Gateway层["Gateway 层"]
        GR["GatewayRunner<br/>gateway/run.py"]
        SS["SessionStore<br/>会话存储与恢复"]
        DR["DeliveryRouter<br/>消息投递路由"]
        HR["HookRegistry<br/>事件钩子注册"]
    end

    subgraph Agent层["Agent 层"]
        AIAgent["AIAgent<br/>run_agent.py"]
        IB["IterationBudget<br/>迭代预算控制<br/>Parent: 90 / Child: 50"]
        CC["ContextCompressor<br/>上下文压缩"]
    end

    subgraph 工具层["工具层 Tools — 30+"]
        direction LR
        T_Terminal["terminal<br/>终端执行"]
        T_File["file<br/>文件操作"]
        T_Browser["browser<br/>浏览器"]
        T_Web["web<br/>网络请求"]
        T_Memory["memory<br/>记忆管理"]
        T_Delegate["delegation<br/>子 Agent 委派"]
        T_MCP["mcp<br/>外部工具协议"]
        T_Vision["vision<br/>图像识别"]
        T_Code["code_execution<br/>代码执行"]
    end

    CLI --> GR
    API --> GR
    平台层 --> GR
    GR --> SS
    GR --> DR
    GR --> HR
    GR --> AIAgent
    AIAgent --> IB
    AIAgent --> CC
    AIAgent --> 工具层

    HR -.->|"事件触发"| AIAgent
```

---

## 2. 消息处理流程

展示用户消息从平台到达 Agent 并返回响应的完整生命周期。
关键节点包括会话查找/创建、上下文压缩判断、LLM 调用以及响应投递。

```mermaid
sequenceDiagram
    participant U as 用户 User
    participant P as 平台适配器<br/>PlatformAdapter
    participant G as GatewayRunner
    participant S as SessionStore
    participant H as HookRegistry
    participant A as AIAgent
    participant L as LLM API
    participant T as ToolRegistry

    U->>P: 发送消息
    P->>G: on_message(platform, user, text)
    G->>S: get_or_create_session(user_id)
    S-->>G: session + messages history
    G->>H: emit("agent:start", context)
    H-->>G: hooks 执行完毕

    G->>A: run_conversation(user_message, messages)
    A->>A: ContextCompressor.should_compress()
    alt 上下文超出阈值
        A->>A: compress(messages)
    end
    A->>L: chat completions API 调用
    L-->>A: response (可能含 tool_calls)

    loop 工具调用循环
        A->>T: dispatch(tool_name, args)
        T-->>A: tool result JSON
        A->>L: 带工具结果再次调用 API
        L-->>A: response
    end

    A-->>G: final_response + messages
    G->>H: emit("agent:end", context)
    G->>S: save_session(messages)
    G->>P: send_reply(response_text)
    P-->>U: 收到回复
```

---

## 3. AI Agent 工具调用循环

AIAgent 的核心是迭代循环：每次 LLM API 返回后检查是否包含 tool_calls，
如果有则逐个执行工具并将结果追加到消息列表，直到 LLM 不再调用工具或迭代预算耗尽。

```mermaid
flowchart TD
    Start(["开始 run_conversation"]) --> Init["初始化消息列表<br/>system_prompt + history + user_message"]
    Init --> CallLLM["调用 LLM API<br/>chat completions"]

    CallLLM --> CheckTool{"response 包含<br/>tool_calls?"}
    CheckTool -->|"否: 纯文本回复"| Final["提取 final_response"]
    CheckTool -->|"是"| BudgetCheck{"IterationBudget<br/>consume() 成功?"}

    BudgetCheck -->|"否: 预算耗尽"| MaxIter["标记 max_iterations<br/>返回最后回复"]
    BudgetCheck -->|"是"| Loop["遍历 tool_calls"]

    Loop --> Dispatch["ToolRegistry.dispatch(name, args)"]
    Dispatch --> Result["追加 tool result<br/>到消息列表"]
    Result --> HOOK["HookRegistry.emit<br/>agent:step"]
    HOOK --> CallLLM

    Final --> End(["返回结果"])
    MaxIter --> End

    style CallLLM fill:#e1f5fe
    style Dispatch fill:#fff3e0
    style BudgetCheck fill:#fce4ec
```

---

## 4. 工具注册与调度

ToolRegistry 采用模块级单例模式。每个工具文件在导入时调用 `registry.register()` 注册自身，
model_tools.py 按需查询可用工具并生成 OpenAI 格式的 function schema。

```mermaid
flowchart LR
    subgraph 注册阶段["注册阶段 Import Time"]
        direction TB
        T1["tools/terminal_tool.py<br/>registry.register(...)"]
        T2["tools/file_tools.py<br/>registry.register(...)"]
        T3["tools/web_tools.py<br/>registry.register(...)"]
        T4["tools/delegate_tool.py<br/>registry.register(...)"]
        T5["tools/mcp_tool.py<br/>registry.register(...)"]
        T6["tools/browser_tool.py<br/>registry.register(...)"]
        T7["... 其他 30+ 工具"]

        T1 & T2 & T3 & T4 & T5 & T6 & T7 --> Reg["ToolRegistry 单例<br/>tools/registry.py"]
    end

    subgraph 查询阶段["查询阶段 Runtime"]
        direction TB
        MT["model_tools.py<br/>get_tool_definitions()"]
        MT -->|"1. 获取工具名列表"| Reg
        Reg -->|"2. check_fn() 可用性检查"| Check{"工具可用?"}
        Check -->|"是"| Schema["返回 OpenAI 格式<br/>function schema"]
        Check -->|"否"| Skip["跳过该工具"]
    end

    subgraph 调度阶段["调度阶段 Dispatch"]
        direction TB
        Agent["AIAgent"] -->|"dispatch(name, args)"| Reg2["ToolRegistry.dispatch()"]
        Reg2 -->|"查找 ToolEntry"| Entry["entry.handler(args)"]
        Entry -->|"异步工具"| Async["_run_async(handler)"]
        Entry -->|"同步工具"| Sync["直接调用 handler"]
        Async & Sync --> JSON["返回 JSON 字符串"]
    end

    Reg --> MT
```

**导入链（避免循环依赖）：**

```mermaid
flowchart BT
    Registry["tools/registry.py<br/>（无其他工具模块导入）"]
    Tools["tools/*.py<br/>（导入 registry 并调用 register）"]
    ModelTools["model_tools.py<br/>（导入 registry + 所有工具模块）"]
    Runner["run_agent.py / cli.py<br/>（导入 model_tools）"]

    Registry --> Tools --> ModelTools --> Runner
```

---

## 5. Hook 系统生命周期

Hook 系统支持在 Gateway 和 Agent 的关键生命周期节点插入自定义逻辑。
Hook 从 `~/.hermes/hooks/` 目录发现，每个 Hook 由 `HOOK.yaml` 声明元数据，
`handler.py` 提供处理函数。

```mermaid
flowchart TD
    subgraph 发现阶段["发现阶段 Discovery"]
        Scan["扫描 ~/.hermes/hooks/ 目录"]
        Scan --> Dir{"子目录包含<br/>HOOK.yaml + handler.py?"}
        Dir -->|"是"| Parse["解析 HOOK.yaml<br/>提取 name, events"]
        Dir -->|"否"| SkipDir["跳过该目录"]
        Parse --> Load["动态加载 handler.py<br/>importlib.util"]
        Load --> Validate{"存在<br/>handle 函数?"}
        Validate -->|"是"| Register["注册到 HookRegistry<br/>_handlers[event].append(fn)"]
        Validate -->|"否"| SkipHook["跳过该 Hook"]
    end

    subgraph 内置Hook["内置 Hook"]
        Builtin["_register_builtin_hooks()<br/>boot-md: gateway:startup 事件"]
    end

    subgraph 事件触发["事件触发 Emission"]
        Emit["HookRegistry.emit(event_type, context)"]
        Emit --> Exact["精确匹配 handlers<br/>_handlers[event_type]"]
        Emit --> Wildcard["通配符匹配<br/>command:* 匹配 command:xxx"]
        Exact & Wildcard --> Exec["执行 handler(event_type, context)"]
        Exec --> AsyncCheck{"是异步函数?"}
        AsyncCheck -->|"是"| Await["await result"]
        AsyncCheck -->|"否"| Done["同步完成"]
        Await --> Done
    end

    Register --> Emit
    Builtin --> Emit

    style Emit fill:#e8f5e9
    style Register fill:#e3f2fd
```

**支持的事件类型：**

| 事件 | 触发时机 |
|------|----------|
| `gateway:startup` | Gateway 进程启动 |
| `session:start` | 新会话创建 |
| `session:end` | 会话结束 |
| `session:reset` | 会话重置完成 |
| `agent:start` | Agent 开始处理消息 |
| `agent:step` | 工具调用循环每一步 |
| `agent:end` | Agent 处理完成 |
| `command:*` | 任意斜杠命令执行 |

---

## 6. 上下文压缩算法

ContextCompressor 在对话 token 数接近上下文窗口阈值时自动触发。
采用五步有损压缩策略：修剪工具输出、保护头部消息、保护尾部消息、
LLM 生成结构化摘要、支持迭代更新。

```mermaid
flowchart TD
    Start(["should_compress() == True"]) --> Step1

    Step1["步骤 1: 修剪旧工具输出<br/>_prune_old_tool_results()<br/>（无需 LLM 调用，低成本）"]
    Step1 --> Note1["将 >200 字符的旧 tool result<br/>替换为占位符文本"]
    Note1 --> Step2

    Step2["步骤 2: 保护头部消息<br/>protect_first_n 条消息<br/>（system prompt + 首轮对话）"]
    Step2 --> Step3

    Step3["步骤 3: 保护尾部消息<br/>_find_tail_cut_by_tokens()<br/>按 token 预算反向计算边界"]
    Step3 --> Note3["token_budget = threshold * ratio<br/>最少保护 3 条消息<br/>避免切割 tool_call/result 组"]
    Note3 --> Step4

    Step4["步骤 4: 生成结构化摘要<br/>_generate_summary()"]
    Step4 --> CheckPrev{"存在旧摘要?"}
    CheckPrev -->|"是"| Iterative["迭代更新<br/>保留已有信息 + 新增进展"]
    CheckPrev -->|"否"| Fresh["首次压缩<br/>从零生成摘要"]
    Iterative & Fresh --> LLM["调用辅助 LLM 生成摘要<br/>结构化模板: Goal/Progress/<br/>Decisions/Files/Remaining Work"]
    LLM --> Step5

    Step5["步骤 5: 组装压缩结果<br/>head + summary + tail"]
    Step5 --> Sanitize["_sanitize_tool_pairs()<br/>修复孤立的 tool_call/result 对"]
    Sanitize --> Done(["压缩完成"])

    style Step1 fill:#fff3e0
    style Step2 fill:#e8f5e9
    style Step3 fill:#e8f5e9
    style Step4 fill:#e3f2fd
    style Step5 fill:#f3e5f5
```

**压缩摘要模板结构：**

```mermaid
flowchart LR
    subgraph 摘要模板["结构化摘要模板"]
        direction TB
        G["Goal — 用户目标"]
        C["Constraints — 约束与偏好"]
        P["Progress — Done / In Progress / Blocked"]
        D["Key Decisions — 关键技术决策"]
        RQ["Resolved Questions — 已解决问题"]
        PQ["Pending User Asks — 待处理请求"]
        F["Relevant Files — 相关文件"]
        RW["Remaining Work — 剩余工作"]
        CC["Critical Context — 关键上下文"]
        TP["Tools & Patterns — 工具使用模式"]
    end
```

---

## 7. 子 Agent 委派

delegate_task 工具支持创建隔离的子 Agent 处理委派任务。
每个子 Agent 拥有独立的上下文、终端会话和受限工具集，
父 Agent 仅看到最终摘要结果。支持单任务和批量并行模式。

```mermaid
flowchart TD
    Parent["父 Agent<br/>AIAgent (主线程)"]

    Parent -->|"delegate_task(goal, context)"| DepthCheck{"深度检查<br/>_delegate_depth < MAX_DEPTH(2)?"}
    DepthCheck -->|"否"| Reject["返回错误:<br/>超过委派深度限制"]
    DepthCheck -->|"是"| Config["加载委派配置<br/>_load_config()"]

    Config --> Resolve["解析委派凭证<br/>_resolve_delegation_credentials()"]
    Resolve --> BuildPhase

    subgraph 构建阶段["构建阶段 Main Thread"]
        BuildPhase["遍历任务列表"]
        BuildPhase --> BuildChild["_build_child_agent()<br/>构建子 AIAgent"]
        BuildChild --> Props["设置子 Agent 属性:<br/>- 隔离上下文 (无父对话历史)<br/>- 受限工具集 (排除 delegate/clarify/memory)<br/>- 独立终端会话 (task_id)<br/>- 专注 system prompt<br/>- 独立 IterationBudget (默认 50)"]
    end

    BuildPhase --> Mode{"任务数量?"}

    Mode -->|"单个任务"| Direct["_run_single_child()<br/>直接执行 (无线程池)"]
    Mode -->|"批量任务"| Pool["ThreadPoolExecutor<br/>max_workers = max_concurrent_children"]

    Pool --> T1["子 Agent 1<br/>隔离上下文"]
    Pool --> T2["子 Agent 2<br/>隔离上下文"]
    Pool --> T3["子 Agent 3<br/>隔离上下文"]

    T1 & T2 & T3 -->|"as_completed()"| Collect["收集结果<br/>按 task_index 排序"]

    Direct --> Result
    Collect --> Result["返回 JSON 结果<br/>包含 summary + tool_trace + tokens"]

    Result --> Parent

    style Parent fill:#e3f2fd
    style Pool fill:#fff3e0
    style Result fill:#e8f5e9
```

**子 Agent 工具限制（DELEGATE_BLOCKED_TOOLS）：**

| 被禁止的工具 | 原因 |
|-------------|------|
| `delegate_task` | 禁止递归委派 |
| `clarify` | 子 Agent 不能与用户交互 |
| `memory` | 不能写入共享 MEMORY.md |
| `send_message` | 不能跨平台发送消息 |
| `execute_code` | 应逐步推理而非编写脚本 |

---

## 8. 配置系统层级

Hermes 的配置系统以 `~/.hermes/config.yaml` 为核心，支持环境变量覆盖和
运行时 profile 切换。配置加载遵循明确的优先级链。

```mermaid
flowchart TD
    subgraph 配置源["配置源 (优先级从高到低)"]
        direction TB
        L1["命令行参数<br/>hermes --model xxx --provider xxx"]
        L2["环境变量<br/>OPENAI_API_KEY, HERMES_PROVIDER 等"]
        L3["config.yaml<br/>~/.hermes/config.yaml"]
        L4[".env 文件<br/>~/.hermes/.env (密钥存储)"]
        L5["默认值<br/>代码内硬编码的 fallback"]

        L1 --> L2 --> L3 --> L4 --> L5
    end

    subgraph config.yaml结构["config.yaml 主要配置段"]
        direction TB
        Model["model:<br/>  name, base_url, context_length<br/>  fallback_model"]
        Provider["provider:<br/>  name, api_key, routing<br/>  smart_model_routing"]
        Terminal["terminal:<br/>  cwd, shell, timeout<br/>  command_allowlist"]
        Delegation["delegation:<br/>  model, provider, base_url<br/>  max_iterations, max_concurrent_children"]
        Display["display:<br/>  skin, bell_on_complete<br/>  show_reasoning"]
        MCP["mcp_servers:<br/>  server_name:<br/>    command, args, env"]
        Tools["tools:<br/>  enabled_toolsets<br/>  disabled_toolsets"]
        Memory["memory:<br/>  provider, model"]
        Custom["custom_providers:<br/>  name: base_url, api_key"]
    end

    subgraph 运行时解析["运行时解析流程"]
        direction TB
        Load["load_config()<br/>读取 config.yaml"]
        Load --> Merge["合并环境变量<br/>secrets 写入 .env"]
        Merge --> Resolve["resolve_runtime_provider()<br/>解析 provider 凭证"]
        Resolve --> Inject["注入到 AIAgent / GatewayRunner"]
    end

    配置源 --> 运行时解析

    style L1 fill:#fce4ec
    style L2 fill:#fff3e0
    style L3 fill:#e8f5e9
    style L4 fill:#e3f2fd
    style L5 fill:#f5f5f5
```

**配置优先级规则：**

1. **命令行参数** — 最高优先级，覆盖一切
2. **环境变量** — 敏感信息（API Key）通过环境变量注入，自动路由到 `.env`
3. **config.yaml** — 主配置文件，包含所有非敏感设置
4. **.env 文件** — 仅存储密钥，由 config.yaml 引用
5. **代码默认值** — 兜底 fallback，确保系统始终可用

---

## 附录：核心类与源码位置

| 类名 | 源码文件 | 职责 |
|------|---------|------|
| `AIAgent` | `run_agent.py:492` | Agent 核心，管理对话流与工具调用循环 |
| `IterationBudget` | `run_agent.py:170` | 线程安全的迭代计数器，控制工具调用上限 |
| `ToolRegistry` | `tools/registry.py` | 工具注册单例，管理 schema + handler + dispatch |
| `HookRegistry` | `gateway/hooks.py` | 事件钩子注册，支持精确匹配与通配符 |
| `GatewayRunner` | `gateway/run.py:510` | Gateway 主控制器，管理平台适配器生命周期 |
| `BasePlatformAdapter` | `gateway/platforms/base.py` | 平台适配器基类，定义统一接口 |
| `ContextCompressor` | `agent/context_compressor.py` | 上下文压缩引擎，有损摘要压缩 |
| `SessionStore` | `gateway/run.py` (同文件) | 会话持久化存储与恢复 |
| `delegate_task` | `tools/delegate_tool.py` | 子 Agent 委派工具，支持并行任务 |

---

## 9. 配置优先级决策图

配置系统在运行时需要逐级解析配置项。以下流程图展示了单个配置值
（如 `model`）的完整决策链：从最高优先级的 CLI 参数逐级回退到代码默认值。

```mermaid
flowchart TD
    Start(["需要解析配置项<br/>如: model, provider, timeout"]) --> CLI{"CLI 参数<br/>--model / --provider<br/>已提供?"}
    CLI -->|"是"| UseCLI["使用 CLI 参数值<br/>（最高优先级）"]
    CLI -->|"否"| ENV{"环境变量<br/>HERMES_MODEL 等<br/>已设置?"}
    ENV -->|"是"| UseENV["使用环境变量值"]
    ENV -->|"否"| YAML{"config.yaml 中<br/>该配置项存在?"}
    YAML -->|"是"| UseYAML["使用 config.yaml 值"]
    YAML -->|"否"| DotEnv{".env 文件中<br/>包含该 key?"}
    DotEnv -->|"是"| UseDotEnv["使用 .env 文件值<br/>（通常为密钥）"]
    DotEnv -->|"否"| Default["使用代码默认值<br/>（硬编码 fallback）"]

    UseCLI --> Done(["配置解析完成"])
    UseENV --> Done
    UseYAML --> Done
    UseDotEnv --> Done
    Default --> Done

    style CLI fill:#fce4ec
    style ENV fill:#fff3e0
    style YAML fill:#e8f5e9
    style DotEnv fill:#e3f2fd
    style Default fill:#f5f5f5
```

**优先级示例：**

| 配置项 | CLI | 环境变量 | config.yaml | .env | 默认值 | 最终值 |
|--------|-----|---------|-------------|------|--------|--------|
| model | `--model gpt-4o` | — | `model: claude-3` | — | `gpt-3.5-turbo` | `gpt-4o` |
| provider | — | `HERMES_PROVIDER=openrouter` | `provider: openai` | — | `openai` | `openrouter` |
| api_key | — | — | — | `OPENAI_API_KEY=sk-...` | — | `sk-...` |
| timeout | — | — | — | — | `600` | `600` |

---

## 10. 上下文压缩流程图

上下文压缩在每次 LLM 调用前触发检查。当对话 token 数接近上下文窗口阈值时，
ContextCompressor 执行五步有损压缩算法，确保对话可以持续进行而不会溢出。

```mermaid
flowchart TD
    Trigger(["每次 LLM 调用前<br/>should_compress() == True"]) --> S1

    subgraph 压缩五步算法
        S1["步骤 1: 修剪旧工具输出<br/>_prune_old_tool_results()"]
        S1 --> S1Note["将 >200 字符的旧 tool result<br/>替换为 [Tool output truncated]"]
        S1Note --> S2

        S2["步骤 2: 保护头部消息<br/>protect_first_n 条<br/>（system prompt + 首轮对话）"]
        S2 --> S3

        S3["步骤 3: 保护尾部消息<br/>_find_tail_cut_by_tokens()"]
        S3 --> S3Note["按 token 预算反向计算边界<br/>最少保护 3 条消息<br/>避免切割 tool_call/result 组"]
        S3Note --> S4

        S4["步骤 4: 生成结构化摘要<br/>_generate_summary()"]
        S4 --> HasOld{"存在旧摘要?"}
        HasOld -->|"是"| Update["迭代更新: 保留已有信息<br/>+ 合并新进展"]
        HasOld -->|"否"| Fresh["首次压缩: 从零生成"]
        Update --> LLMCall["调用辅助 LLM 生成摘要<br/>模板: Goal / Progress / Decisions / Files"]
        Fresh --> LLMCall
        LLMCall --> S5

        S5["步骤 5: 组装压缩结果<br/>head + summary + tail"]
        S5 --> Fix["修复孤立 tool_call/result 对<br/>_sanitize_tool_pairs()"]
    end

    Fix --> Done(["返回压缩后的消息列表<br/>继续 LLM 调用"])

    style S1 fill:#fff3e0
    style S2 fill:#e8f5e9
    style S3 fill:#e8f5e9
    style S4 fill:#e3f2fd
    style S5 fill:#f3e5f5
```

**压缩前后对比示意：**

| 指标 | 压缩前 | 压缩后 |
|------|--------|--------|
| 消息条数 | 120 条 | ~25 条 |
| Token 数 | ~95,000 | ~35,000 |
| 信息保留 | 全量 | 结构化摘要 + 最近对话 |
| 损失内容 | 无 | 旧工具输出细节、中间推理过程 |
