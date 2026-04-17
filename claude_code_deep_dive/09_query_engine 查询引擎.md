# 09_query_engine 查询引擎深度解析

## 一、概述

Query Engine 是 Claude Code 的核心执行引擎，负责 orchestrating 整个 LLM 交互流程。它处理从用户输入到模型响应再到工具执行的完整循环，是实现高效 agent 行为的中枢系统。

本文档将深入分析：
- Query Engine 的整体架构和执行流程
- Streaming 循环的实现细节
- Token 预算管理机制
- 错误恢复和重试策略
- 与 Prompt Cache 的协同工作

---

## 二、核心架构

### 2.1 主要组件

```
┌─────────────────────────────────────────────────────────────┐
│                      Query Engine                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                 │
│  │   QueryEngine   │───▶│   query.ts      │                 │
│  │   (SDK Entry)   │    │   (Core Loop)   │                 │
│  └─────────────────┘    └────────┬────────┘                 │
│                                  │                           │
│         ┌────────────────────────┼────────────────────────┐ │
│         │                        │                        │ │
│         ▼                        ▼                        ▼ │
│  ┌─────────────┐          ┌─────────────┐          ┌─────────────┐
│  │Token Budget │          │  Streaming  │          │   Tool      │
│  │  Manager    │          │   Executor  │          │  Orchestrator│
│  └─────────────┘          └─────────────┘          └─────────────┘
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 关键文件

| 文件 | 行数 | 核心职责 |
|------|------|----------|
| `src/QueryEngine.ts` | ~800 | SDK 入口、消息转换、状态管理 |
| `src/query.ts` | ~1500 | 核心 streaming 循环、API 调用 |
| `src/query/config.ts` | ~200 | 查询配置构建 |
| `src/query/deps.ts` | ~100 | 依赖注入管理 |
| `src/query/tokenBudget.ts` | ~300 | Token 预算追踪 |
| `src/query/stopHooks.ts` | ~400 | 停止条件处理 |

---

## 三、执行流程详解

### 3.1 完整执行周期

```typescript
// src/QueryEngine.ts:ask() 简化流程
async function ask(params: AskParams): Promise<AskResult> {
  // 1. 准备阶段
  const systemPrompt = await fetchSystemPromptParts({...})
  const messages = prepareMessages(params.messages)
  const tools = buildToolContext(params.tools)
  
  // 2. 执行查询循环
  let turnCount = 0
  while (turnCount < maxTurns) {
    const result = await query({
      messages,
      systemPrompt,
      toolUseContext: tools,
      maxOutputTokens: getCurrentTokenBudget(),
      taskBudget: params.taskBudget,
    })
    
    // 3. 处理响应
    if (result.type === 'assistant') {
      messages.push(result)
      
      // 检查是否有工具调用
      const toolUses = extractToolUses(result)
      if (toolUses.length > 0) {
        // 4. 执行工具
        const toolResults = await runTools(toolUses, tools)
        messages.push(...toolResults)
        turnCount++
        continue
      }
      
      // 无工具调用，返回最终响应
      return { response: result.content }
    }
    
    // 5. 错误处理
    if (result.type === 'error') {
      if (isRecoverableError(result)) {
        await handleRecovery(result)
        continue
      }
      throw result.error
    }
  }
  
  // 达到最大轮次
  return { response: getMaxTurnsMessage() }
}
```

### 3.2 Streaming 循环细节

```typescript
// src/query.ts 核心 streaming 逻辑
export async function* query(params: QueryParams): AsyncGenerator<StreamEvent> {
  const config = buildQueryConfig(params)
  const budgetTracker = createBudgetTracker(params.taskBudget)
  
  let stream: AsyncIterable<any>
  try {
    // 1. 发起 API 流式请求
    stream = await anthropic.messages.create({
      model: config.model,
      max_tokens: config.maxOutputTokens,
      system: buildSystemPromptBlocks(params.systemPrompt),
      messages: normalizeMessagesForAPI(params.messages),
      tools: buildToolDefinitions(params.toolUseContext),
      betas: config.betas,
      stream: true,
    })
  } catch (apiError) {
    // API 错误处理
    yield handleError(apiError)
    return
  }
  
  // 2. 处理流式响应
  let currentBlock: ContentBlock | null = null
  let thinkingContent = ''
  
  for await (const event of stream) {
    switch (event.type) {
      case 'content_block_start':
        currentBlock = event.content_block
        yield { type: 'block_start', block: currentBlock }
        break
        
      case 'content_block_delta':
        if (currentBlock?.type === 'text') {
          yield { type: 'text_delta', text: event.delta.text }
        } else if (currentBlock?.type === 'thinking') {
          thinkingContent += event.delta.thinking
          yield { type: 'thinking_delta', thinking: event.delta.thinking }
        } else if (currentBlock?.type === 'tool_use') {
          yield { type: 'tool_use_delta', delta: event.delta }
        }
        break
        
      case 'content_block_stop':
        yield { type: 'block_stop', block: currentBlock }
        currentBlock = null
        break
        
      case 'message_delta':
        yield { 
          type: 'message_delta', 
          usage: event.usage,
          stop_reason: event.delta.stop_reason 
        }
        
        // 检查 token 预算
        if (budgetTracker.isNearLimit(event.usage.output_tokens)) {
          yield { type: 'token_warning', budget: budgetTracker.getStatus() }
        }
        break
        
      case 'message_stop':
        yield { type: 'message_complete' }
        return
    }
  }
}
```

### 3.3 多轮对话管理

```typescript
// src/query.ts: 多轮循环管理
const MAX_TURNS = params.maxTurns ?? 10
let turnCount = 0
let consecutiveMaxOutputErrors = 0

while (turnCount < MAX_TURNS) {
  const streamingLoop = query({...})
  
  for await (const event of streamingLoop) {
    // 处理流式事件
    yield event
    
    if (event.type === 'message_complete') {
      turnCount++
      break
    }
    
    if (event.type === 'error' && event.apiError === 'max_output_tokens') {
      consecutiveMaxOutputErrors++
      
      // 连续错误恢复限制
      if (consecutiveMaxOutputErrors > MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {
        throw new Error('Too many max_output_tokens errors')
      }
      
      // 尝试增加输出 token 预算后重试
      yield { type: 'recovering', reason: 'max_output_tokens' }
      await increaseOutputTokenBudget()
      continue
    }
  }
  
  // 检查是否需要继续（有工具调用）
  const lastMessage = getLastAssistantMessage()
  const hasToolUse = lastMessage.content.some(b => b.type === 'tool_use')
  
  if (!hasToolUse) {
    // 无工具调用，对话结束
    break
  }
  
  // 执行工具并获取结果
  const toolResults = await executeTools(lastMessage)
  messages.push(...toolResults)
}
```

---

## 四、Token 预算管理

### 4.1 预算层级结构

```typescript
// src/query/tokenBudget.ts
interface TokenBudget {
  // 总预算（整个会话）
  total: number
  
  // 当前轮次预算
  currentTurn: number
  
  // 已使用预算
  used: number
  
  // 剩余预算
  remaining: number
  
  // Auto-continue 计数
  continuationCount: number
}

// 预算检查点
const BUDGET_THRESHOLDS = {
  WARNING: 0.8,      // 80% 时发出警告
  CRITICAL: 0.95,    // 95% 时触发 compact
  EXHAUSTED: 1.0,    // 100% 时终止
}
```

### 4.2 动态预算调整

```typescript
// src/bootstrap/state.ts
export function getCurrentTurnTokenBudget(): number {
  const baseBudget = 500_000  // 基础 500k tokens
  
  // 根据模型类型调整
  const modelMultiplier = getModelTokenMultiplier(currentModel)
  
  // 根据任务复杂度调整
  const complexityMultiplier = getTaskComplexityMultiplier()
  
  // 考虑历史使用情况
  const historicalFactor = getHistoricalUsageFactor()
  
  return Math.floor(
    baseBudget * modelMultiplier * complexityMultiplier * historicalFactor
  )
}

export function incrementBudgetContinuationCount(): void {
  state.continuationCount++
  
  // 每次 continuation 后减少预算
  if (state.continuationCount > 0) {
    state.currentTurnBudget = Math.floor(
      state.currentTurnBudget * 0.8  // 每次减少 20%
    )
  }
}
```

### 4.3 Task Budget 机制

```typescript
// src/query.ts: Task Budget 集成
export async function* query(params: QueryParams) {
  const { taskBudget } = params
  
  if (taskBudget) {
    // Task Budget 模式下，精确追踪剩余预算
    let cumulativeUsage = 0
    
    for await (const event of stream) {
      if (event.type === 'message_delta') {
        cumulativeUsage += event.usage.output_tokens
        
        const remainingBudget = taskBudget.total - cumulativeUsage
        
        if (remainingBudget < taskBudget.total * 0.1) {
          // 剩余预算不足 10%，发出警告
          yield { 
            type: 'budget_warning', 
            remaining: remainingBudget,
            percentage: remainingBudget / taskBudget.total
          }
        }
        
        if (remainingBudget <= 0) {
          // 预算耗尽，提前终止
          yield { type: 'budget_exhausted' }
          break
        }
      }
      
      yield event
    }
  }
}
```

---

## 五、错误恢复机制

### 5.1 可恢复错误类型

```typescript
// src/services/api/errors.ts
enum RecoverableErrorType {
  // Token 相关
  MAX_OUTPUT_TOKENS = 'max_output_tokens',
  PROMPT_TOO_LONG = 'prompt_too_long',
  
  // Rate Limit 相关
  RATE_LIMIT_429 = 'rate_limit_429',
  CAP_EXCEEDED = 'cap_exceeded',
  
  // 网络相关
  TIMEOUT = 'timeout',
  CONNECTION_ERROR = 'connection_error',
  
  // 服务器相关
  SERVER_ERROR_5XX = 'server_error_5xx',
}

// 不可恢复错误
enum FatalErrorType {
  AUTHENTICATION_FAILED = 'authentication_failed',
  INVALID_REQUEST = 'invalid_request',
  CONTENT_FILTER = 'content_filter',
}
```

### 5.2 错误恢复策略

```typescript
// src/query.ts: 错误恢复实现
async function handleRecovery(error: StreamError): Promise<void> {
  switch (error.apiError) {
    case 'max_output_tokens':
      // 策略：增加输出 token 限制后重试
      await increaseMaxOutputTokens()
      break
      
    case 'prompt_too_long':
      // 策略：触发 auto-compact
      if (isAutoCompactEnabled()) {
        await triggerAutoCompact()
      } else {
        throw new Error('Prompt too long and auto-compact disabled')
      }
      break
      
    case 'rate_limit_429':
      // 策略：指数退避重试
      const retryAfter = parseRetryAfterHeader(error.headers)
      await sleep(retryAfter)
      break
      
    case 'timeout':
      // 策略：降低并发度后重试
      reduceConcurrency()
      break
      
    default:
      throw error  // 未知错误，直接抛出
  }
}
```

### 5.3 连续错误限制

```typescript
// src/query.ts
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3
let consecutiveMaxOutputErrors = 0

async function handleMaxOutputTokensError(): Promise<void> {
  consecutiveMaxOutputErrors++
  
  if (consecutiveMaxOutputErrors > MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {
    logError('Too many consecutive max_output_tokens errors')
    throw new RecoveryFailedError(
      `Failed to recover after ${MAX_OUTPUT_TOKENS_RECOVERY_LIMIT} attempts`
    )
  }
  
  // 指数增加输出 token 限制
  const newLimit = currentOutputLimit * Math.pow(2, consecutiveMaxOutputErrors)
  await setMaxOutputTokens(Math.min(newLimit, ABSOLUTE_MAX_OUTPUT_TOKENS))
}
```

---

## 六、与 Prompt Cache 的协同

### 6.1 Cache Key 构建

```typescript
// src/utils/api.ts:buildSystemPromptBlocks
export function buildSystemPromptBlocks(
  systemPrompt: SystemPrompt,
): Array<{ type: 'text'; text: string; cache_control?: { type: string } }> {
  const boundaryIndex = systemPrompt.findIndex(
    s => s === SYSTEM_PROMPT_DYNAMIC_BOUNDARY
  )
  
  if (boundaryIndex === -1) {
    // 无 boundary marker，全部不缓存
    return systemPrompt.map(text => ({ type: 'text', text }))
  }
  
  const blocks = []
  
  // 静态部分：global scope, 5min TTL
  for (let i = 0; i < boundaryIndex; i++) {
    blocks.push({
      type: 'text',
      text: systemPrompt[i],
      cache_control: { type: 'default' },  // 5min TTL
    })
  }
  
  // Boundary marker 本身
  blocks.push({
    type: 'text',
    text: SYSTEM_PROMPT_DYNAMIC_BOUNDARY,
  })
  
  // 动态部分：org scope, 1h TTL
  for (let i = boundaryIndex + 1; i < systemPrompt.length; i++) {
    blocks.push({
      type: 'text',
      text: systemPrompt[i],
      cache_control: shouldCacheDynamicSection(systemPrompt[i]) 
        ? { type: 'ephemeral' }  // 1h TTL
        : undefined,
    })
  }
  
  return blocks
}
```

### 6.2 Cache Hit/Miss 处理

```typescript
// src/services/api/claude.ts
interface CacheMetrics {
  cacheReadInputTokens: number
  cacheWriteInputTokens: number
  uncachedInputTokens: number
}

function processCacheMetrics(metrics: CacheMetrics): void {
  const totalInput = 
    metrics.cacheReadInputTokens + 
    metrics.cacheWriteInputTokens + 
    metrics.uncachedInputTokens
  
  const hitRate = metrics.cacheReadInputTokens / totalInput
  
  logEvent('prompt_cache_metrics', {
    hit_rate: hitRate,
    read_tokens: metrics.cacheReadInputTokens,
    write_tokens: metrics.cacheWriteInputTokens,
    uncached_tokens: metrics.uncachedInputTokens,
  })
  
  // 低命中率告警
  if (hitRate < 0.5) {
    logWarning('Low prompt cache hit rate', { hitRate })
    investigateCacheBreaks()
  }
}
```

### 6.3 Cache Break 检测

```typescript
// src/services/api/promptCacheBreakDetection.ts
class CacheBreakDetector {
  private previousState: PreviousState | null = null
  
  detectBreak(currentState: CurrentState): PendingChanges | null {
    if (!this.previousState) {
      this.previousState = currentState
      return null
    }
    
    const changes: PendingChanges = {
      systemPromptChanged: false,
      toolSchemasChanged: false,
      modelChanged: false,
      // ... 其他检测项
    }
    
    // 检测 system prompt 变化
    if (currentState.systemHash !== this.previousState.systemHash) {
      changes.systemPromptChanged = true
      changes.systemCharDelta = 
        currentState.systemCharCount - this.previousState.systemCharCount
    }
    
    // 检测工具 schema 变化
    if (currentState.toolsHash !== this.previousState.toolsHash) {
      changes.toolSchemasChanged = true
      changes.addedToolCount = countAddedTools(
        currentState.tools, 
        this.previousState.tools
      )
      changes.removedToolCount = countRemovedTools(
        currentState.tools, 
        this.previousState.tools
      )
    }
    
    // 记录变更用于调试
    if (hasAnyChange(changes)) {
      this.logCacheBreak(changes)
      this.writeDiffFile(currentState, this.previousState)
    }
    
    this.previousState = currentState
    return hasAnyChange(changes) ? changes : null
  }
}
```

---

## 七、性能优化策略

### 7.1 并行化优化

```typescript
// src/QueryEngine.ts: 并行系统 prompt 构建
async function prepareQueryInputs(params: QueryParams): Promise<{
  systemPrompt: SystemPrompt
  messages: Message[]
  tools: ToolDefinition[]
}> {
  // 并行执行独立任务
  const [systemPrompt, processedMessages, toolDefinitions] = await Promise.all([
    fetchSystemPromptParts({...}),
    normalizeMessages(params.messages),
    buildToolDefinitions(params.tools),
  ])
  
  return { systemPrompt, messages: processedMessages, tools: toolDefinitions }
}
```

### 7.2 消息预处理

```typescript
// src/utils/messages.ts:normalizeMessagesForAPI
export function normalizeMessagesForAPI(messages: Message[]): SDKMessage[] {
  return messages
    // 过滤空消息
    .filter(msg => !isEmptyMessage(msg))
    
    // 合并连续的 user 消息
    .reduce((acc, msg) => mergeConsecutiveUserMessages(acc, msg), [])
    
    // 移除 in-progress 的 assistant 消息
    .filter(msg => !(msg.type === 'assistant' && msg.inProgress))
    
    // 转换为 SDK 格式
    .map(msg => convertToSDKFormat(msg))
}
```

### 7.3 流式处理优化

```typescript
// src/query.ts: 高效的流式处理
async function* processStream(stream: AsyncIterable<any>) {
  const buffer: StreamEvent[] = []
  let flushTimer: NodeJS.Timeout | null = null
  
  // 批量处理事件，减少 yield 次数
  for await (const event of stream) {
    buffer.push(event)
    
    // 每 10 个事件或 50ms 刷新一次
    if (buffer.length >= 10) {
      yield* flushBuffer(buffer)
    } else if (!flushTimer) {
      flushTimer = setTimeout(() => {
        if (buffer.length > 0) {
          flushBuffer(buffer)
        }
        flushTimer = null
      }, 50)
    }
  }
  
  // 刷新剩余缓冲
  if (buffer.length > 0) {
    yield* flushBuffer(buffer)
  }
}
```

---

## 八、调试和监控

### 8.1 详细日志记录

```typescript
// src/utils/debug.ts
export function logForDebugging(
  message: string, 
  metadata?: Record<string, any>,
  level: 'debug' | 'info' | 'warn' | 'error' = 'debug'
): void {
  if (!isDebugEnabled()) return
  
  const logEntry = {
    timestamp: new Date().toISOString(),
    session_id: getSessionId(),
    message,
    ...metadata,
  }
  
  console.error(JSON.stringify(logEntry))
}

// 在 query 中使用
logForDebugging('Starting query iteration', {
  turn_count: turnCount,
  message_count: messages.length,
  token_budget: budgetTracker.remaining,
})
```

### 8.2 Analytics 事件追踪

```typescript
// src/services/analytics/index.ts
export function logEvent(
  eventName: string,
  metadata: AnalyticsMetadata
): void {
  const event = {
    event: eventName,
    timestamp: Date.now(),
    session_id: getSessionId(),
    user_id: getUserId(),
    ...metadata,
  }
  
  // 发送到分析后端
  analyticsQueue.push(event)
  flushAnalyticsQueue()
}

// Query Engine 关键事件
logEvent('query_started', { model, max_turns, token_budget })
logEvent('query_completed', { duration_ms, turns_used, tokens_used })
logEvent('tool_executed', { tool_name, duration_ms, success })
logEvent('cache_hit', { hit_rate, read_tokens })
logEvent('error_recovered', { error_type, recovery_strategy })
```

### 8.3 Prompt Dump 功能

```typescript
// src/services/api/dumpPrompts.ts
export function createDumpPromptsFetch() {
  return (params: {
    systemPrompt: string[]
    messages: Message[]
    tools: ToolDefinition[]
  }) => {
    const dumpPath = join(getClaudeTempDir(), `prompt-dump-${Date.now()}.json`)
    
    writeFileSync(dumpPath, JSON.stringify({
      timestamp: new Date().toISOString(),
      session_id: getSessionId(),
      ...params,
    }, null, 2))
    
    logForDebugging(`Prompt dumped to ${dumpPath}`)
  }
}
```

---

## 九、最佳实践总结

### 9.1 设计原则

| 原则 | 说明 | 实现方式 |
|------|------|----------|
| **流式优先** | 始终使用流式 API | AsyncGenerator 模式 |
| **渐进处理** | 边接收边处理，减少延迟 | Event-by-event 处理 |
| **优雅降级** | 错误时尝试恢复而非直接失败 | 多级重试策略 |
| **预算感知** | 时刻关注 token 使用 | 实时预算追踪 |
| **缓存友好** | 最大化 prompt cache 命中 | Static/Dynamic 分离 |

### 9.2 反模式清单

| 反模式 | 问题 | 替代方案 |
|--------|------|----------|
| 同步等待完整响应 | 高延迟，用户体验差 | 使用流式处理 |
| 忽略 token 预算 | 可能突然失败 | 实时追踪和预警 |
| 一次性重试所有错误 | 可能浪费资源 | 区分可恢复/致命错误 |
| 硬编码超时时间 | 不适应不同场景 | 动态调整超时 |
| 不记录详细日志 | 难以调试问题 | 结构化日志记录 |

### 9.3 可复用经验

1. **AsyncGenerator 模式**：使用 `async function*` 实现流式处理
2. **预算追踪器**：独立的 budget tracker 管理类
3. **错误分类**：明确区分可恢复和致命错误
4. **指标收集**：内置 analytics 事件追踪
5. **调试支持**：prompt dump 等调试工具

---

## 十、延伸阅读

### 10.1 相关源码文件

- `src/QueryEngine.ts` - SDK 入口和状态管理
- `src/query.ts` - 核心 streaming 循环
- `src/query/tokenBudget.ts` - Token 预算管理
- `src/services/api/claude.ts` - API 调用封装
- `src/services/api/promptCacheBreakDetection.ts` - Cache break 检测

### 10.2 相关设计文档

- [02_prompt_cache 缓存机制.md](./02_prompt_cache 缓存机制.md) - Prompt Cache 详解
- [04_tool_system 工具系统.md](./04_tool_system 工具系统.md) - 工具编排
- [06_context_management 上下文管理.md](./06_context_management 上下文管理.md) - 上下文管理

---

*本文档基于 Claude Code 项目源码分析生成，旨在帮助开发者深入理解 Query Engine 的设计原理和最佳实践。*
