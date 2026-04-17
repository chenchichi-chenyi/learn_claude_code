# 11_design_patterns 设计模式总结

## 一、概述

本文档是对 Claude Code 项目中所有核心设计模式的全面总结。通过深入分析项目源码，我们提炼出一系列可复用的架构模式和最佳实践，这些模式共同构成了 Claude Code 卓越编码能力的基础。

---

## 二、Prompt 工程模式

### 2.1 分层组装模式 (Layered Assembly Pattern)

**问题**：如何构建复杂且灵活的 system prompt？

**解决方案**：将 prompt 拆分为独立模块，按需组装。

```typescript
// 模块定义
const INTRO_SECTION = `...`
const SYSTEM_SECTION = `...`
const TOOLS_SECTION = `...`
const MEMORY_SECTION = `...`

// 动态组装
async function buildSystemPrompt(config: Config): Promise<string[]> {
  const sections = [
    INTRO_SECTION,
    SYSTEM_SECTION,
    
    // 条件注入
    ...(config.language ? [buildLanguageSection(config.language)] : []),
    ...(config.mcpClients?.length ? [buildMcpSection(config.mcpClients)] : []),
    
    // Boundary Marker
    SYSTEM_PROMPT_DYNAMIC_BOUNDARY,
    
    // 动态部分
    ...await buildDynamicSections(config),
  ]
  
  return sections
}
```

**优势**：
- 模块化，易于维护和测试
- 支持条件注入和动态调整
- 便于缓存优化

**应用场景**：任何需要动态构建复杂文本的场景

---

### 2.2 边界标记模式 (Boundary Marker Pattern)

**问题**：如何区分可缓存和不可缓存的 prompt 内容？

**解决方案**：使用特殊标记分隔静态和动态内容。

```typescript
const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'

const prompt = [
  ...staticSections,      // scope: global, TTL: 5min
  SYSTEM_PROMPT_DYNAMIC_BOUNDARY,
  ...dynamicSections,     // scope: org, TTL: 1h
]

// Cache 处理时使用
function buildCacheBlocks(prompt: string[]) {
  const boundaryIndex = prompt.findIndex(s => s === BOUNDARY)
  
  // 静态部分添加 cache_control
  for (let i = 0; i < boundaryIndex; i++) {
    blocks.push({ text: prompt[i], cache_control: { type: 'default' } })
  }
  
  // 动态部分选择性缓存
  for (let i = boundaryIndex + 1; i < prompt.length; i++) {
    blocks.push({ text: prompt[i], cache_control: shouldCache ? { type: 'ephemeral' } : undefined })
  }
}
```

**优势**：
- 明确的缓存边界
- 最大化 cache hit 率
- 简化缓存逻辑

**应用场景**：需要精细控制 API 缓存的场景

---

### 2.3 条件注入模式 (Conditional Injection Pattern)

**问题**：如何根据运行时状态动态调整 prompt？

**解决方案**：多层条件检查，按需注入内容。

```typescript
function buildPrompt(config: Config): string[] {
  return [
    // 1. Feature Flag 驱动
    ...(feature('PROACTIVE') ? [PROACTIVE_SECTION] : []),
    
    // 2. 用户类型驱动
    ...(process.env.USER_TYPE === 'ant' ? [ANT_SECTION] : []),
    
    // 3. 环境状态驱动
    ...(config.language ? [buildLanguageSection(config.language)] : []),
    
    // 4. 工具可用性驱动
    ...(hasEmbeddedSearchTools ? [] : [SEARCH_TOOL_SECTION]),
    
    // 5. Coordinator 模式驱动
    ...buildCoordinatorSections(config.coordinatorMode),
  ]
}
```

**优先级体系**：
```
Override > Coordinator > Agent > Custom > Default > Append
```

**应用场景**：需要灵活适应不同场景的系统

---

### 2.4 Delta 传递模式 (Delta Delivery Pattern)

**问题**：如何更新频繁变化的信息而不 bust prompt cache？

**解决方案**：通过 message attachment 传递增量变化。

```typescript
// 传统方式（会 bust cache）
systemPrompt = [...basePrompt, mcpInstructions]  // MCP 变化 → cache miss

// Delta 方式（保持 cache）
systemPrompt = basePrompt  // 保持不变
message.attachments = [{
  type: 'mcp_instructions_delta',
  content: changedInstructions,
}]
```

**优势**：
- System prompt 保持稳定
- Cache hit 率显著提升
- 模型仍能获取最新信息

**应用场景**：高频变化的上下文信息传递

---

## 三、架构设计模式

### 3.1 分层安全模式 (Layered Security Pattern)

**问题**：如何构建纵深防御的安全体系？

**解决方案**：多层安全检查，每层独立验证。

```
┌─────────────────────────────────────┐
│   Application Layer                 │
│   - Tool permissions                │
│   - Command restrictions            │
│   - User confirmation               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│   Adapter Layer                     │
│   - Settings conversion             │
│   - Path resolution                 │
│   - Rule matching                   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│   Runtime Layer                     │
│   - Sandbox enforcement             │
│   - Violation detection             │
│   - Ask callbacks                   │
└─────────────────────────────────────┘
```

**实现示例**：
```typescript
// Application Layer
if (!checkToolPermission(toolName)) {
  throw new PermissionDeniedError()
}

// Adapter Layer
const resolvedPath = resolvePathPattern(userPath)
if (!matchesAllowedPaths(resolvedPath)) {
  throw new PathViolationError()
}

// Runtime Layer
sandbox.execute({
  path: resolvedPath,
  onViolation: (v) => handleViolation(v),
})
```

**应用场景**：任何需要高安全性的系统

---

### 3.2 Fork 继承模式 (Fork Inheritance Pattern)

**问题**：如何让子代理高效继承父代理的上下文？

**解决方案**：共享 prompt cache，仅传递差异内容。

```typescript
async function forkSubagent(parentContext: Context, task: Task) {
  return await spawnAgent({
    // 继承父代理的 prompt cache
    model: 'inherit',  // 关键：保持 cache parity
    
    // 继承工具集
    tools: parentContext.tools,
    
    // 继承对话历史到 fork 点
    messages: parentContext.messages.slice(0, forkPoint),
    
    // 添加子代理特定指令
    appendSystemPrompt: `
# Fork Subagent Context
You are handling a specific subtask: ${task.description}
Focus only on this subtask and report back results.
`,
    
    // 传递 delta 信息
    attachments: [{
      type: 'fork_metadata',
      parentId: parentContext.id,
      task: task,
    }],
  })
}
```

**优势**：
- 无需重新缓存，启动快速
- 父子代理保持一致性
- 资源利用高效

**应用场景**：多 agent 协作系统

---

### 3.3 Token 预算模式 (Token Budget Pattern)

**问题**：如何有效管理和追踪 token 使用？

**解决方案**：分层预算管理，实时追踪和调整。

```typescript
class TokenBudgetManager {
  private total: number
  private used: number = 0
  private continuationCount: number = 0
  
  getCurrentTurnBudget(): number {
    const base = 500_000
    
    // 根据模型调整
    const modelMultiplier = getModelMultiplier(this.currentModel)
    
    // 根据 continuation 递减
    const continuationFactor = Math.pow(0.8, this.continuationCount)
    
    return Math.floor(base * modelMultiplier * continuationFactor)
  }
  
  checkAndWarn(usage: number): Warning | null {
    const remaining = this.total - this.used - usage
    
    if (remaining < this.total * 0.05) {
      return { level: 'critical', message: 'Budget nearly exhausted' }
    }
    
    if (remaining < this.total * 0.2) {
      return { level: 'warning', message: 'Budget running low' }
    }
    
    return null
  }
}
```

**应用场景**：LLM API 调用管理

---

### 3.4 流式编排模式 (Streaming Orchestration Pattern)

**问题**：如何高效处理 LLM 的流式响应？

**解决方案**：AsyncGenerator + Event-by-event 处理。

```typescript
async function* query(params: QueryParams): AsyncGenerator<StreamEvent> {
  const stream = await anthropic.messages.create({ ...params, stream: true })
  
  let currentBlock: ContentBlock | null = null
  
  for await (const event of stream) {
    switch (event.type) {
      case 'content_block_start':
        currentBlock = event.content_block
        yield { type: 'block_start', block: currentBlock }
        break
        
      case 'content_block_delta':
        if (currentBlock?.type === 'text') {
          yield { type: 'text_delta', text: event.delta.text }
        } else if (currentBlock?.type === 'tool_use') {
          yield { type: 'tool_use_delta', delta: event.delta }
        }
        break
        
      case 'content_block_stop':
        yield { type: 'block_stop' }
        currentBlock = null
        break
        
      case 'message_delta':
        yield { type: 'usage', usage: event.usage }
        break
        
      case 'message_stop':
        yield { type: 'complete' }
        return
    }
  }
}

// 使用
for await (const event of query(params)) {
  handleEvent(event)  // 实时处理每个事件
}
```

**优势**：
- 低延迟，用户体验好
- 内存效率高
- 支持实时反馈

**应用场景**：任何流式数据处理场景

---

## 四、工具系统设计模式

### 4.1 指导性安全模式 (Guided Safety Pattern)

**问题**：如何让模型安全地使用工具？

**解决方案**：详细指导而非简单禁止。

```typescript
// ❌ 不好的做法
"Never run destructive commands"

// ✅ 好的做法
`### Safety Guidelines

Before running any command:

1. **Verify the command's purpose**
   - Explain what the command will do before executing
   - Ensure it aligns with the user's request

2. **Check for destructive operations**
   - Avoid \`rm\` without explicit user approval
   - Never use \`rm -rf /\` or similar patterns

3. **Use safe alternatives when available**
   - Use \`--dry-run\` flags when supported
   - Use version control for reversible changes

### Dangerous Patterns

The following require explicit approval:
- \`rm -rf\` - Recursive deletion
- \`chmod -R 777\` - Overly permissive permissions
- \`curl | bash\` - Piping remote scripts
`
```

**优势**：
- 模型理解为什么某些操作危险
- 提供安全的替代方案
- 减少误报和漏报

**应用场景**：AI 安全指导

---

### 4.2 工具协同模式 (Tool Coordination Pattern)

**问题**：如何指导模型正确使用多个工具的组合？

**解决方案**：提供标准工作流程模板。

```typescript
const TOOL_WORKFLOWS = `
## Recommended Workflows

### File Modification Workflow
1. Use Glob to find relevant files
2. Use Read to examine current contents
3. Use Edit for small changes, Write for complete rewrites
4. Use Bash to run tests and verify changes

### Code Search Workflow
1. Use Grep for pattern-based searches
2. Use Glob for filename-based searches
3. Combine results to identify all relevant locations

### Task Management Workflow
1. Use TaskCreate at the start of complex work
2. Use TodoWrite to track subtasks
3. Update task status as work progresses
4. Use TaskUpdate to reflect scope changes
`
```

**应用场景**：多工具协作场景

---

### 4.3 工具 Prompt 标准化模式 (Standardized Tool Prompt Pattern)

**问题**：如何保持众多工具 prompt 的一致性？

**解决方案**：统一的结构模板。

```typescript
// 标准模板
const TOOL_PROMPT_TEMPLATE = `
## [Tool Name]

[Brief description]

### When to Use
- [Use case 1]
- [Use case 2]

### Parameters
- [param1]: [description]
- [param2]: [description]

### Examples

<example>
<tool_use>
<name>[Tool Name]</name>
<arguments>{"key": "value"}</arguments>
</tool_use>
</example>

### Notes
- [Important note 1]
- [Important note 2]

### Safety Guidelines
- [Safety guideline 1]
- [Safety guideline 2]
`

// 所有工具遵循同一模板
export const READ_TOOL_DESCRIPTION = TOOL_PROMPT_TEMPLATE.replace(...)
export const WRITE_TOOL_DESCRIPTION = TOOL_PROMPT_TEMPLATE.replace(...)
```

**应用场景**：大型工具集管理

---

## 五、性能优化模式

### 5.1 并行准备模式 (Parallel Preparation Pattern)

**问题**：如何减少查询前的准备时间？

**解决方案**：并行执行独立任务。

```typescript
async function prepareQuery(params: QueryParams) {
  // 串行（慢）
  // const systemPrompt = await fetchSystemPrompt()
  // const messages = await normalizeMessages()
  // const tools = await buildToolDefinitions()
  
  // 并行（快）
  const [systemPrompt, messages, tools] = await Promise.all([
    fetchSystemPrompt(params),
    normalizeMessages(params.messages),
    buildToolDefinitions(params.tools),
  ])
  
  return { systemPrompt, messages, tools }
}
```

**优势**：显著减少准备时间

**应用场景**：多独立依赖的准备阶段

---

### 5.2 懒加载模式 (Lazy Loading Pattern)

**问题**：如何避免加载不需要的模块？

**解决方案**：条件导入 + 缓存。

```typescript
// 条件导入（Dead Code Elimination）
const proactiveModule = feature('PROACTIVE')
  ? require('./proactive.js')
  : null

// 懒加载 + 缓存
let cachedPrompt: string | null = null

async function getLargePrompt(): Promise<string> {
  if (!cachedPrompt) {
    const module = await import('./largePromptModule.js')
    cachedPrompt = module.buildPrompt()
  }
  return cachedPrompt
}
```

**优势**：
- 减少初始加载时间
- 降低内存占用
- 构建时自动移除未使用代码

**应用场景**：大型模块化应用

---

### 5.3 批量缓冲模式 (Batch Buffering Pattern)

**问题**：如何减少流式处理的 yield 次数？

**解决方案**：批量处理事件，定时刷新。

```typescript
async function* processStream(stream: AsyncIterable<any>) {
  const buffer: StreamEvent[] = []
  let flushTimer: NodeJS.Timeout | null = null
  
  for await (const event of stream) {
    buffer.push(event)
    
    // 每 N 个事件或 T 毫秒刷新
    if (buffer.length >= 10) {
      yield* flushBuffer(buffer)
    } else if (!flushTimer) {
      flushTimer = setTimeout(() => {
        if (buffer.length > 0) yield* flushBuffer(buffer)
        flushTimer = null
      }, 50)
    }
  }
  
  // 刷新剩余
  if (buffer.length > 0) yield* flushBuffer(buffer)
}
```

**应用场景**：高频事件流处理

---

## 六、错误处理模式

### 6.1 分级恢复模式 (Graded Recovery Pattern)

**问题**：如何处理不同类型的错误？

**解决方案**：分类处理，针对性恢复。

```typescript
enum ErrorType {
  RECOVERABLE = 'recoverable',
  RETRYABLE = 'retryable',
  FATAL = 'fatal',
}

async function handleError(error: Error): Promise<void> {
  switch (error.type) {
    case ErrorType.RECOVERABLE:
      // 调整参数后继续
      await adjustParameters(error)
      break
      
    case ErrorType.RETRYABLE:
      // 指数退避重试
      await retryWithBackoff(error)
      break
      
    case ErrorType.FATAL:
      // 记录并终止
      logFatal(error)
      throw error
  }
}
```

**应用场景**：复杂的错误处理场景

---

### 6.2 连续错误限制模式 (Consecutive Error Limit Pattern)

**问题**：如何防止无限重试循环？

**解决方案**：限制连续错误次数。

```typescript
const MAX_RECOVERY_ATTEMPTS = 3
let consecutiveErrors = 0

async function handleWithRecovery(operation: () => Promise<void>) {
  try {
    await operation()
    consecutiveErrors = 0  // 成功后重置
  } catch (error) {
    consecutiveErrors++
    
    if (consecutiveErrors > MAX_RECOVERY_ATTEMPTS) {
      throw new RecoveryFailedError(
        `Failed after ${MAX_RECOVERY_ATTEMPTS} attempts`
      )
    }
    
    // 尝试恢复
    await attemptRecovery(error)
    // 重试
    await handleWithRecovery(operation)
  }
}
```

**应用场景**：可重试操作的错误处理

---

## 七、记忆和上下文模式

### 7.1 双重截断模式 (Dual Truncation Pattern)

**问题**：如何限制 memory 文件的大小？

**解决方案**：同时限制行数和字节数。

```typescript
const MAX_LINES = 200
const MAX_BYTES = 25_000

function truncateContent(raw: string): TruncatedContent {
  const lines = raw.trim().split('\n')
  const byteCount = raw.trim().length
  
  const wasLineTruncated = lines.length > MAX_LINES
  const wasByteTruncated = byteCount > MAX_BYTES
  
  // 先按行截断
  let truncated = wasLineTruncated 
    ? lines.slice(0, MAX_LINES).join('\n')
    : raw.trim()
  
  // 再按字节截断（在最后一个 newline 处）
  if (truncated.length > MAX_BYTES) {
    const cutAt = truncated.lastIndexOf('\n', MAX_BYTES)
    truncated = truncated.slice(0, cutAt > 0 ? cutAt : MAX_BYTES)
  }
  
  // 添加警告
  if (wasLineTruncated || wasByteTruncated) {
    truncated += `\n\n> WARNING: Content was truncated. Reason: ${
      wasByteTruncated && !wasLineTruncated 
        ? 'index entries too long' 
        : 'too many lines'
    }`
  }
  
  return {
    content: truncated,
    wasLineTruncated,
    wasByteTruncated,
  }
}
```

**应用场景**：大文本内容的限制

---

### 7.2 时效性衰减模式 (Temporal Decay Pattern)

**问题**：如何让记忆随时间自然衰减？

**解决方案**：基于时间的权重衰减。

```typescript
interface Memory {
  content: string
  createdAt: Date
  lastAccessedAt: Date
  accessCount: number
}

function calculateMemoryRelevance(memory: Memory, now: Date): number {
  const HALF_LIFE_DAYS = 30
  
  // 计算天数
  const daysSinceCreation = diffInDays(memory.createdAt, now)
  const daysSinceAccess = diffInDays(memory.lastAccessedAt, now)
  
  // 基础衰减（创建时间）
  const creationDecay = Math.pow(0.5, daysSinceCreation / HALF_LIFE_DAYS)
  
  // 访问衰减（最后访问时间）
  const accessDecay = Math.pow(0.5, daysSinceAccess / HALF_LIFE_DAYS)
  
  // 频率加成（访问次数）
  const frequencyBonus = Math.log2(memory.accessCount + 1) * 0.1
  
  // 综合得分
  return Math.min(1.0, creationDecay * 0.6 + accessDecay * 0.4 + frequencyBonus)
}
```

**应用场景**：需要时效性的记忆系统

---

## 八、调试和监控模式

### 8.1 Prompt Dump 模式 (Prompt Dump Pattern)

**问题**：如何调试 prompt 相关问题？

**解决方案**：将完整 prompt 转储到文件。

```typescript
function createDumpPromptsFetch() {
  return (params: { systemPrompt: string[], messages: Message[], tools: any[] }) => {
    const dumpPath = join(getTempDir(), `prompt-dump-${Date.now()}.json`)
    
    writeFileSync(dumpPath, JSON.stringify({
      timestamp: new Date().toISOString(),
      session_id: getSessionId(),
      ...params,
    }, null, 2))
    
    console.error(`Prompt dumped to ${dumpPath}`)
  }
}
```

**应用场景**：LLM 应用调试

---

### 8.2 结构化日志模式 (Structured Logging Pattern)

**问题**：如何记录有效的调试日志？

**解决方案**：统一的结构化日志格式。

```typescript
function logForDebugging(
  message: string,
  metadata?: Record<string, any>,
  level: 'debug' | 'info' | 'warn' | 'error' = 'debug'
): void {
  if (!isDebugEnabled()) return
  
  const logEntry = {
    timestamp: new Date().toISOString(),
    session_id: getSessionId(),
    user_id: getUserId(),
    message,
    ...metadata,
  }
  
  console.error(JSON.stringify(logEntry))
}

// 使用
logForDebugging('Starting query iteration', {
  turn_count: turnCount,
  message_count: messages.length,
  token_budget: budgetTracker.remaining,
})
```

**应用场景**：分布式系统日志

---

## 九、最佳实践总结

### 9.1 设计原则矩阵

| 原则 | 相关模式 | 重要性 |
|------|----------|--------|
| **模块化** | 分层组装、标准化 | ⭐⭐⭐⭐⭐ |
| **缓存友好** | 边界标记、Delta 传递 | ⭐⭐⭐⭐⭐ |
| **安全性** | 分层安全、指导性安全 | ⭐⭐⭐⭐⭐ |
| **性能** | 并行准备、懒加载 | ⭐⭐⭐⭐ |
| **可维护性** | 标准化、结构化日志 | ⭐⭐⭐⭐ |
| **灵活性** | 条件注入、分级恢复 | ⭐⭐⭐⭐ |

### 9.2 模式选择指南

```
需要构建复杂 prompt？
├─ 是 → 使用 [分层组装模式]
│  └─ 需要缓存优化？→ 添加 [边界标记模式]
│  └─ 需要动态调整？→ 添加 [条件注入模式]
│
需要保证安全？
├─ 是 → 使用 [分层安全模式]
│  └─ 指导 AI 行为？→ 添加 [指导性安全模式]
│
需要处理流式数据？
├─ 是 → 使用 [流式编排模式]
│  └─ 高频事件？→ 添加 [批量缓冲模式]
│
需要多 agent 协作？
├─ 是 → 使用 [Fork 继承模式]
│
需要管理 token 使用？
├─ 是 → 使用 [Token 预算模式]
```

### 9.3 反模式警示

| 反模式 | 问题 | 推荐替代 |
|--------|------|----------|
| 单体 prompt | 难以维护和调试 | 分层组装 |
| 全有或全无缓存 | 命中率低 | 边界标记 + 分块 |
| 简单禁止 | 模型不理解原因 | 指导性安全 |
| 同步等待响应 | 高延迟 | 流式处理 |
| 硬编码配置 | 缺乏灵活性 | 条件注入 |
| 忽略错误恢复 | 体验差 | 分级恢复 |

---

## 十、延伸阅读

### 10.1 本系列其他文档

- [00_架构总览.md](./00_架构总览.md) - 整体架构介绍
- [01_system_prompt 系统设计.md](./01_system_prompt 系统设计.md) - System Prompt 详解
- [02_prompt_cache 缓存机制.md](./02_prompt_cache 缓存机制.md) - Prompt Cache 机制
- [03_coordinator 协调器模式.md](./03_coordinator 协调器模式.md) - Coordinator 工作流
- [04_tool_system 工具系统.md](./04_tool_system 工具系统.md) - 工具编排
- [05_agent_tool 多代理系统.md](./05_agent_tool 多代理系统.md) - Agent 协作
- [06_context_management 上下文管理.md](./06_context_management 上下文管理.md) - 上下文管理
- [07_memory_system 记忆系统.md](./07_memory_system 记忆系统.md) - 记忆系统
- [08_prompt_content 内容设计.md](./08_prompt_content 内容设计.md) - Prompt 内容设计
- [09_query_engine 查询引擎.md](./09_query_engine 查询引擎.md) - Query Engine
- [10_security_sandbox 安全沙箱.md](./10_security_sandbox 安全沙箱.md) - 安全系统

### 10.2 外部资源

- Anthropic Prompt Engineering Guide
- LangChain Best Practices
- LLM Application Architecture Patterns

---

*本文档是 Claude Code 深度学习系列的总结篇，汇总了所有核心设计模式和最佳实践。建议结合具体模块文档一起阅读，以获得更深入的理解。*
