# pi-mono Agent 核心架构分析

## 1. 整体分层架构

```
┌──────────────────────────────────────────────────────────┐
│                     UI / 运行模式                          │
│     InteractiveMode (TUI) │ PrintMode │ RpcMode           │
├──────────────────────────────────────────────────────────┤
│                packages/coding-agent                      │
│    AgentSession + Tools + Extensions + SessionManager     │
├──────────────────────────────────────────────────────────┤
│                packages/agent (Agent Core)                 │
│         Agent 类 + AgentLoop (turn/tool 循环)             │
├──────────────────────────────────────────────────────────┤
│                packages/ai (LLM 抽象层)                    │
│     统一 stream API + 多 Provider + Model Registry        │
├──────────────────────────────────────────────────────────┤
│     packages/tui │ packages/web-ui │ packages/mom/pods    │
│     终端渲染引擎  │   Web 组件库    │  Slack Bot / GPU     │
└──────────────────────────────────────────────────────────┘
```

pi 是一个编码 Agent 系统，采用 monorepo 结构，由 7 个 npm 包组成。
自底向上分为 4 层：LLM 抽象层 → Agent 核心引擎 → 编码 Agent 实现 → UI/运行模式。

---

## 2. packages/ai — LLM 统一抽象层

**核心文件**: `packages/ai/src/`

提供 provider-agnostic 的 LLM 调用接口。

### 关键类型 (types.ts)

- **`Model<TApi>`** — 模型描述符，包含 `id`、`api`（协议类型）、`provider`、`baseUrl`、`cost`、`contextWindow`、`maxTokens`
- **`Context`** — LLM 调用上下文: `{ systemPrompt, messages[], tools[] }`
- **`Message`** — 三种消息角色的联合类型: `UserMessage | AssistantMessage | ToolResultMessage`
- **`AssistantMessageEvent`** — 流式事件: `start → text_delta/thinking_delta/toolcall_delta → done/error`
- **`Tool`** — 工具定义: `{ name, description, parameters: TSchema }`

### Provider 注册机制 (api-registry.ts)

```
registerApiProvider({ api, stream, streamSimple })
          ↓
apiProviderRegistry (Map<string, ApiProvider>)
          ↓
getApiProvider(api) → 按 model.api 字段路由到对应 provider
```

支持 9 种已知 API 协议（`KnownApi`）:
- `openai-completions`, `openai-responses`, `azure-openai-responses`
- `anthropic-messages`, `bedrock-converse-stream`
- `google-generative-ai`, `google-gemini-cli`, `google-vertex`
- `openai-codex-responses`

覆盖 20+ 个 Provider（Anthropic, OpenAI, Google, AWS Bedrock, Azure, xAI, Groq, Mistral 等）。
所有 provider 通过 `register-builtins.ts` 自注册。

### 流式调用入口 (stream.ts)

```typescript
streamSimple(model, context, options?) → AssistantMessageEventStream
completeSimple(model, context, options?) → Promise<AssistantMessage>
```

### EventStream (utils/event-stream.ts)

自定义异步迭代器，支持 `push()` 生产事件 + `for await` 消费事件 + `result()` 获取最终结果。
这是整个系统流式管道的基础设施，从 LLM 流到 Agent 事件到 UI 更新全链路使用。

---

## 3. packages/agent — Agent 核心引擎

**核心文件**: `packages/agent/src/`（仅 5 个文件，非常精简）

与具体工具/UI 无关的执行内核。

### 3.1 AgentTool 接口 (types.ts)

```typescript
interface AgentTool<TParameters, TDetails> extends Tool {
    label: string;
    execute: (toolCallId, params, signal?, onUpdate?) => Promise<AgentToolResult<TDetails>>;
}
```

关键设计:
- **`AgentMessage`** = `Message | CustomAgentMessages[keyof CustomAgentMessages]` — 通过 declaration merging 支持自定义消息类型
- **`AgentState`** — 运行时状态: `systemPrompt`, `model`, `thinkingLevel`, `tools[]`, `messages[]`, `isStreaming`
- **`AgentEvent`** — 生命周期事件: `agent_start/end`, `turn_start/end`, `message_start/update/end`, `tool_execution_start/update/end`

### 3.2 Agent Loop (agent-loop.ts) — 核心执行循环

采用双层循环:

```
agentLoop(prompts, context, config)
    └─ runLoop()
        ├─ 外层循环: 处理 followUp 消息（Agent 空闲后的后续任务）
        │   └─ 内层循环: 处理 tool calls + steering 消息
        │       ├─ streamAssistantResponse() → 调用 LLM
        │       │   ├─ transformContext() — 上下文预处理（扩展注入）
        │       │   ├─ convertToLlm()    — AgentMessage[] → Message[]
        │       │   └─ streamSimple()    — 实际 LLM 调用
        │       ├─ 检查 toolCalls
        │       ├─ executeToolCalls() — 串行执行工具
        │       │   ├─ validateToolArguments() — JSON Schema 校验
        │       │   ├─ tool.execute() — 执行工具
        │       │   └─ getSteeringMessages() — 每个工具后检查用户中断
        │       └─ 返回 toolResults → 下一轮 LLM 调用
        └─ getFollowUpMessages() — 无更多工具时检查后续消息
```

关键设计点:
1. **Steering 机制**: 用户可在 Agent 运行中注入消息中断当前工具链，剩余工具被 skip
2. **FollowUp 机制**: 在 Agent 完全停止前检查后续消息队列，支持自动继续
3. **上下文转换边界**: `AgentMessage[]` 仅在 LLM 调用前才转换为 `Message[]`，应用层可自由扩展消息类型
4. **工具串行执行**: 工具按顺序逐个执行（非并行），每次执行后检查 steering

### 3.3 Agent 类 (agent.ts) — 有状态封装

```typescript
class Agent {
    state: AgentState               // 运行状态
    steeringQueue: AgentMessage[]   // 中断消息队列
    followUpQueue: AgentMessage[]   // 后续消息队列

    prompt(input)    → 发送新提示
    steer(message)   → 注入中断消息
    followUp(message)→ 排队后续消息
    continue()       → 从当前上下文继续
    abort()          → 中止当前执行
    subscribe(fn)    → 订阅 AgentEvent
}
```

事件驱动: Agent 通过 `subscribe()` 发出所有生命周期事件，消费者（如 UI）通过监听事件实时更新。

---

## 4. packages/coding-agent — 编码 Agent 实现

**核心文件**: `packages/coding-agent/src/core/`

面向用户的完整编码 Agent，在 agent core 之上叠加：

### 4.1 SDK 入口 (sdk.ts)

```typescript
createAgentSession(options?) → { session: AgentSession, extensionsResult, modelFallbackMessage }
```

构建过程:
1. 初始化 `AuthStorage`, `ModelRegistry`, `SettingsManager`
2. 创建 `SessionManager` (支持 JSONL 持久化)
3. 创建 `Agent` 实例，注入 `convertToLlm`, `transformContext`, `getApiKey`
4. 恢复/创建 session (模型/消息/思考级别)
5. 构建 `AgentSession` (高层封装)

### 4.2 工具系统 (core/tools/)

7 个内置工具:

| 工具 | 用途 |
|------|------|
| **read** | 读取文件内容 |
| **bash** | 执行 shell 命令 |
| **edit** | 精确文本替换 (old_text → new_text) |
| **write** | 创建/覆盖文件 |
| **grep** | 内容搜索 (respects .gitignore) |
| **find** | 文件名匹配 |
| **ls** | 目录列表 |

默认活跃工具: `[read, bash, edit, write]` (codingTools)。
每个工具支持 `createXxxTool(cwd)` 工厂模式。

### 4.3 AgentSession (core/agent-session.ts)

在 `Agent` 之上的高层会话管理:

- **Session 持久化** — JSONL 格式，支持分支/fork/继续
- **自动 Compaction** — 上下文溢出时自动压缩历史
- **Branch Summarization** — 分支切换时生成摘要
- **Extension 系统** — 插件机制
- **Auto Retry** — 错误自动重试
- **Model Cycling** — 运行时切换模型
- **System Prompt 构建** — 组合工具描述、项目上下文、skills

### 4.4 Extension 系统 (core/extensions/)

扩展可以:
- 订阅 Agent 生命周期事件 (`agent_start/end`, `turn_start/end`, `tool_call`, `tool_result`)
- 注册自定义 LLM 工具
- 注册命令、键盘快捷键、CLI 标志
- 通过 `transformContext` 注入/修改上下文
- 注册自定义 LLM Provider
- 提供 UI 组件

### 4.5 运行模式 (modes/)

三种运行模式共享 `AgentSession`:
- **InteractiveMode** — 全功能 TUI，使用 `packages/tui` 渲染
- **PrintMode** — 非交互式输出（管道/脚本）
- **RpcMode** — JSON-RPC 模式（供外部集成）

### 4.6 启动流程 (main.ts)

```
CLI args 解析
    → 加载 Settings + Auth + ModelRegistry
    → 加载 Extensions (两轮解析: 先发现扩展 CLI flags, 再完整解析)
    → 解析 Model (CLI → scoped → settings → provider defaults)
    → createAgentSession()
    → 选择运行模式 (interactive / print / rpc)
    → 运行
```

---

## 5. 辅助包

| 包 | 用途 |
|---|------|
| **packages/tui** | 终端 UI 引擎，差分渲染，文本编辑器组件，markdown 渲染 |
| **packages/web-ui** | Web 组件库 (Lit-based)，用于 AI 聊天界面 |
| **packages/mom** | Slack Bot，将消息委派给 pi coding agent |
| **packages/pods** | GPU Pod 上的 vLLM 部署管理 CLI |

---

## 6. 核心设计模式

1. **EventStream 管道**: 统一的异步事件流 (`EventStream<T,R>`)，全链路使用
2. **Provider Registry**: 自注册的 API provider 机制，支持运行时动态注册
3. **消息类型分层**: `Message`(LLM) → `AgentMessage`(Agent) → `CustomMessage`(App)，通过 declaration merging 扩展
4. **Steering/FollowUp 双队列**: 支持用户在 Agent 运行中中断或追加任务
5. **Context Transform Pipeline**: `AgentMessage[] → transformContext → convertToLlm → Message[]`
6. **Extension as First-Class**: 扩展系统深度集成到 Agent 生命周期每个阶段
7. **Session Persistence**: JSONL 追加式写入，支持分支、fork、compaction

## 7. 依赖关系图

```
packages/tui          (独立，无内部依赖)
packages/ai           (独立，无内部依赖)
packages/agent        → packages/ai
packages/coding-agent → packages/agent, packages/ai, packages/tui
packages/web-ui       → packages/ai, packages/tui
packages/mom          → packages/agent, packages/ai, packages/coding-agent
packages/pods         → packages/agent
```
