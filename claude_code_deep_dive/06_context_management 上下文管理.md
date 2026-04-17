# 06_Context Management 上下文管理详解

## 📋 概述

Context Management（上下文管理）是 Claude Code 高效利用有限 token 预算的核心机制。它负责动态收集、组织和注入系统上下文信息，同时通过智能策略避免 prompt cache 失效。

**核心文件**: 
- `src/context.ts` (~150 行) - 主上下文获取
- `src/utils/context.ts` (~220 行) - 上下文窗口计算
- `src/utils/attachments.ts` - MCP 指令传递
- `src/utils/analyzeContext.ts` - 上下文分析

---

## 🎯 核心设计理念

### 1. 上下文来源多样性

Claude Code 的上下文来自多个维度：

```
┌─────────────────────────────────────────────────────────────┐
│                    Session Context                          │
├─────────────────┬─────────────────┬─────────────────────────┤
│   Git Context   │  MCP Context    │   Environment Context   │
│  - status       │  - servers      │  - USER_TYPE           │
│  - log          │  - instructions │  - CLAUDE_CODE_*       │
│  - user info    │  - delta        │  - working directory   │
│  - branch       │                 │                        │
└─────────────────┴─────────────────┴─────────────────────────┘
```

### 2. Delta 机制

**关键洞察**: MCP 指令变化频繁，如果直接注入 system prompt 会导致 cache bust。

**解决方案**: 使用 attachment 机制传递 delta 信息：

```typescript
// attachments.ts - MCP 指令通过 attachment 传递
// 而不是直接修改 system prompt
const mcpInstructionAttachment = {
  type: 'mcp_delta',
  content: mcpInstructions
}
```

**好处**:
- ✅ System prompt 保持静态，cache hit rate 高
- ✅ MCP 变化只影响当轮 message，不影响缓存
- ✅ 动态信息隔离到可变区域

---

## 🏗️ 架构设计

### 1. 上下文窗口管理

**核心文件**: `src/utils/context.ts`

#### 窗口大小计算

```typescript
export const MODEL_CONTEXT_WINDOW_DEFAULT = 200_000

export function getContextWindowForModel(
  model: string,
  betas?: string[],
): number {
  // 1. 环境变量覆盖（最高优先级）
  if (
    process.env.USER_TYPE === 'ant' &&
    process.env.CLAUDE_CODE_MAX_CONTEXT_TOKENS
  ) {
    const override = parseInt(process.env.CLAUDE_CODE_MAX_CONTEXT_TOKENS, 10)
    if (!isNaN(override) && override > 0) {
      return override
    }
  }

  // 2. [1m] 后缀显式启用 1M 上下文
  if (has1mContext(model)) {
    return 1_000_000
  }

  // 3. 模型能力检测
  const cap = getModelCapability(model)
  if (cap?.max_input_tokens && cap.max_input_tokens >= 100_000) {
    if (
      cap.max_input_tokens > MODEL_CONTEXT_WINDOW_DEFAULT &&
      is1mContextDisabled()
    ) {
      return MODEL_CONTEXT_WINDOW_DEFAULT
    }
    return cap.max_input_tokens
  }

  // 4. Beta header 检测
  if (betas?.includes(CONTEXT_1M_BETA_HEADER) && modelSupports1M(model)) {
    return 1_000_000
  }

  // 5. 实验性治疗
  if (getSonnet1mExpTreatmentEnabled(model)) {
    return 1_000_000
  }

  // 6. ANT 用户特殊配置
  if (process.env.USER_TYPE === 'ant') {
    const antModel = resolveAntModel(model)
    if (antModel?.contextWindow) {
      return antModel.contextWindow
    }
  }

  // 默认值
  return MODEL_CONTEXT_WINDOW_DEFAULT
}
```

**优先级层次**:
```
环境变量 > [1m] 后缀 > 模型能力 > Beta Header > 实验 Treatment > ANT 配置 > 默认值
```

#### 1M 上下文支持

```typescript
// 检测模型是否支持 1M 上下文
export function modelSupports1M(model: string): boolean {
  if (is1mContextDisabled()) {
    return false
  }
  const canonical = getCanonicalName(model)
  return canonical.includes('claude-sonnet-4') || canonical.includes('opus-4-6')
}

// 通过 [1m] 后缀显式启用
export function has1mContext(model: string): boolean {
  if (is1mContextDisabled()) {
    return false
  }
  return /\[1m\]/i.test(model)
}

// HIPAA 合规禁用
export function is1mContextDisabled(): boolean {
  return isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_1M_CONTEXT)
}
```

**使用方式**:
```bash
# 使用 1M 上下文
claude --model claude-sonnet-4-5-20250929[1m]

# 禁用 1M 上下文（HIPAA 合规）
CLAUDE_CODE_DISABLE_1M_CONTEXT=true claude
```

### 2. 输出 Token 管理

```typescript
// 紧凑操作的最大输出 token
export const COMPACT_MAX_OUTPUT_TOKENS = 20_000

// 默认最大输出 token
const MAX_OUTPUT_TOKENS_DEFAULT = 32_000
const MAX_OUTPUT_TOKENS_UPPER_LIMIT = 64_000

//  capped default for slot-reservation optimization
export const CAPPED_DEFAULT_MAX_TOKENS = 8_000
export const ESCALATED_MAX_TOKENS = 64_000

export function getModelMaxOutputTokens(model: string): {
  default: number
  upperLimit: number
} {
  // ANT 用户特殊配置
  if (process.env.USER_TYPE === 'ant') {
    const antModel = resolveAntModel(model.toLowerCase())
    if (antModel) {
      return {
        default: antModel.defaultMaxTokens ?? MAX_OUTPUT_TOKENS_DEFAULT,
        upperLimit: antModel.upperMaxTokensLimit ?? MAX_OUTPUT_TOKENS_UPPER_LIMIT
      }
    }
  }

  // 按模型类型分配
  const m = getCanonicalName(model)

  if (m.includes('opus-4-6')) {
    return { default: 64_000, upperLimit: 128_000 }
  } else if (m.includes('sonnet-4-6')) {
    return { default: 32_000, upperLimit: 128_000 }
  } else if (m.includes('opus-4-5') || m.includes('sonnet-4') || m.includes('haiku-4')) {
    return { default: 32_000, upperLimit: 64_000 }
  }
  // ... 更多模型配置

  return { default: MAX_OUTPUT_TOKENS_DEFAULT, upperLimit: MAX_OUTPUT_TOKENS_UPPER_LIMIT }
}
```

**设计亮点**: 
- BQ p99 output = 4,911 tokens
- 32k/64k 默认 over-reserve 8-16× slot capacity
- Cap  enabled 后 <1% requests hit limit
- Hit limit 时 clean retry at 64k

### 3. 上下文百分比计算

```typescript
/**
 * Calculate context window usage percentage from token usage data.
 */
export function calculateContextPercentages(
  currentUsage: {
    input_tokens: number
    cache_creation_input_tokens: number
    cache_read_input_tokens: number
  } | null,
  contextWindowSize: number,
): { used: number | null; remaining: number | null } {
  if (!currentUsage) {
    return { used: null, remaining: null }
  }

  const totalInputTokens =
    currentUsage.input_tokens +
    currentUsage.cache_creation_input_tokens +
    currentUsage.cache_read_input_tokens

  const usedPercentage = Math.round(
    (totalInputTokens / contextWindowSize) * 100,
  )
  const clampedUsed = Math.min(100, Math.max(0, usedPercentage))

  return {
    used: clampedUsed,
    remaining: 100 - clampedUsed,
  }
}
```

**用途**:
- UI 显示上下文使用进度条
- 触发 auto-compact 决策
- Token 预算分配参考

---

## 📖 上下文获取流程

### 1. 主上下文获取 (`src/context.ts`)

```typescript
// 简化的上下文获取流程
export async function getContext(
  session: Session,
  opts: GetContextOptions
): Promise<ContextData> {
  
  // 1. Git 上下文
  const gitStatus = await getGitStatus(session.cwd)
  const gitLog = await getGitLog(session.cwd)
  const gitUser = await getGitUser(session.cwd)
  
  // 2. MCP 上下文
  const mcpServers = getMcpServers()
  const mcpInstructions = getMcpInstructions()
  
  // 3. 环境上下文
  const userType = process.env.USER_TYPE
  const workingDir = session.cwd
  
  // 4. 会话上下文
  const turnCount = session.turnCount
  const agentType = session.agentType
  
  // 5. 组装上下文
  return {
    git: {
      status: gitStatus,
      log: gitLog,
      user: gitUser,
    },
    mcp: {
      servers: mcpServers,
      instructions: mcpInstructions,
    },
    environment: {
      userType,
      workingDir,
    },
    session: {
      turnCount,
      agentType,
    },
  }
}
```

### 2. Git 上下文详情

```typescript
// Git Status
const gitStatus = `
# Git Status
${statusOutput}

# Branch Information
Current branch: ${branchName}
Upstream: ${upstream}
Ahead/Behind: ${ahead}/${behind}
`

// Git Log (最近 5 次提交)
const gitLog = `
# Recent Commits
${commits.map(c => 
  `${c.hash.substring(0, 7)} ${c.subject} (${c.author}, ${c.relativeDate})`
).join('\n')}
`

// Git User
const gitUser = `
# Git User
Name: ${gitConfig.user.name}
Email: ${gitConfig.user.email}
`
```

**设计原则**:
- ✅ 简洁格式，节省 token
- ✅ 关键信息优先
- ✅ 易于模型解析

### 3. MCP 上下文处理

```typescript
// MCP 服务器状态
const mcpContext = mcpServers.length > 0 ? `
# MCP Servers
${mcpServers.map(s => `- ${s.name}: ${s.status}`).join('\n')}
` : ''

// MCP 指令（通过 attachment 传递，避免 bust cache）
const mcpDelta = {
  type: 'mcp_instruction_delta',
  instructions: mcpInstructions
}
```

---

## 🔧 Delta 机制详解

### 1. 问题背景

**问题**: MCP 指令经常变化，如果直接注入 system prompt：
- ❌ 每次变化都导致 prompt cache invalidation
- ❌ 重新计算整个 system prompt
- ❌ API 成本增加，延迟上升

### 2. Attachment 解决方案

```typescript
// attachments.ts
export interface MCPInstructionAttachment {
  type: 'mcp_delta'
  content: string
  timestamp: number
}

// 在 query loop 中处理
export async function* queryLoop(...) {
  // System prompt 保持静态
  const systemPrompt = buildSystemPrompt(staticSections)
  
  // MCP delta 作为 attachment 添加到 user message
  if (mcpInstructionsChanged) {
    userMessage.attachments.push({
      type: 'mcp_delta',
      content: newMcpInstructions
    })
  }
  
  // 调用 API
  const response = await callLLM(systemPrompt, userMessage)
}
```

### 3. 优势对比

| 方案 | Cache Hit | API Cost | Latency |
|------|-----------|----------|---------|
| 直接注入 system prompt | 低（频繁失效） | 高 | 高 |
| Attachment Delta | 高（保持稳定） | 低 | 低 |

---

## 📊 上下文使用策略

### 1. Token 预算分配

```typescript
// query.ts 中的 token 预算管理
const tokenBudget = {
  systemPrompt: 10_000,      // System prompt 预留
  contextAttachments: 20_000, // 上下文附件
  conversationHistory: 100_000, // 对话历史
  modelResponse: 32_000,     // 模型响应
  buffer: 38_000,            // 安全缓冲
  // Total: 200,000 tokens
}
```

### 2. 自动压缩触发

```typescript
// 当上下文使用超过阈值时触发压缩
const COMPRESSION_THRESHOLD = 0.8  // 80%

if (contextUsage.used / contextWindowSize > COMPRESSION_THRESHOLD) {
  await triggerAutoCompact()
}
```

### 3. 渐进式加载

```typescript
// 不是所有上下文都在首轮加载
// 根据任务复杂度动态添加

// 初始上下文
const initialContext = getBasicContext()

// 复杂任务追加上下文
if (taskComplexity > threshold) {
  const additionalContext = await getDetailedContext()
  context = merge(initialContext, additionalContext)
}
```

---

## 🎯 上下文优化技巧

### 1. 条件注入

```typescript
// 根据用户类型注入不同内容
if (process.env.USER_TYPE === 'ant') {
  context.systemPrompt += antSpecificInstructions
}

// 根据功能标志注入
if (isCoordinatorMode()) {
  context.systemPrompt += getCoordinatorSystemPrompt()
}

// 根据 MCP 服务器存在性注入
if (mcpClients.length > 0) {
  context.userContext += getMcpContext(mcpClients)
}
```

### 2. 懒加载策略

```typescript
// 不是一次性加载所有上下文
// 而是按需加载

class ContextManager {
  private cache = new Map<string, ContextData>()
  
  async getContext(key: string): Promise<ContextData> {
    if (this.cache.has(key)) {
      return this.cache.get(key)
    }
    
    const data = await fetchContext(key)
    this.cache.set(key, data)
    return data
  }
  
  invalidate(key: string) {
    this.cache.delete(key)
  }
}
```

### 3. 上下文去重

```typescript
// 避免重复的上下文信息
function deduplicateContext(contexts: ContextData[]): ContextData {
  const seen = new Set<string>()
  const unique: ContextData = {}
  
  for (const ctx of contexts) {
    const key = hashContext(ctx)
    if (!seen.has(key)) {
      seen.add(key)
      merge(unique, ctx)
    }
  }
  
  return unique
}
```

---

## 🛠️ 实践建议

### 1. 何时使用大上下文

✅ **适合 1M 上下文**:
- 大型代码库探索
- 多文件重构项目
- 需要完整历史对话的场景
- 复杂文档分析

❌ **不需要 1M 上下文**:
- 单文件修改
- 简单问答
- 短对话会话

### 2. 上下文组织最佳实践

```markdown
1. **分层组织**: 
   - Level 1: 核心系统指令（始终存在）
   - Level 2: 会话级上下文（session 期间稳定）
   - Level 3: 轮次级上下文（每轮变化）

2. **静态/动态分离**:
   - 静态内容 → system prompt sections（可缓存）
   - 动态内容 → attachments（不破坏缓存）

3. **增量更新**:
   - 只传递变化的部分（delta）
   - 避免重复传输相同信息
```

### 3. 性能监控指标

```typescript
// 关键指标
const metrics = {
  cacheHitRate: cacheHits / totalRequests,  // 目标：>85%
  contextUtilization: usedTokens / windowSize,  // 目标：<80%
  compressionTriggerRate: compressions / sessions,  // 监控异常
  avgContextSize: totalContextBytes / requests,  // 趋势分析
}
```

---

## 📈 与其他模块的协作

### 1. 与 Prompt Cache 的关系

```
Context Management
       │
       ├──► Static Context → System Prompt Sections → Cache
       │
       └──► Dynamic Context → Attachments → No Cache Impact
```

### 2. 与 Query Engine 的关系

```typescript
// query.ts 中的上下文使用
export async function* queryLoop(...) {
  // 1. 获取上下文
  const context = await getContext(session)
  
  // 2. 构建 system prompt（使用静态上下文）
  const systemPrompt = buildSystemPrompt(context.static)
  
  // 3. 构建 user message（添加动态上下文）
  const userMessage = {
    content: userInput,
    attachments: context.dynamic
  }
  
  // 4. 调用 LLM
  yield* callLLM(systemPrompt, userMessage)
  
  // 5. 更新上下文使用统计
  updateContextMetrics(usage)
}
```

### 3. 与 Coordinator 的关系

```typescript
// coordinatorMode.ts 使用上下文注入
const workerToolsContext = getCoordinatorUserContext(
  mcpClients,
  scratchpadDir
)
// 注入到 system prompt
```

---

## 🔍 源码关键函数索引

| 函数名 | 文件 | 职责 |
|--------|------|------|
| `getContextWindowForModel()` | utils/context.ts | 计算模型上下文窗口 |
| `getModelMaxOutputTokens()` | utils/context.ts | 获取模型最大输出 token |
| `calculateContextPercentages()` | utils/context.ts | 计算上下文使用百分比 |
| `has1mContext()` | utils/context.ts | 检测 1M 上下文启用 |
| `modelSupports1M()` | utils/context.ts | 检测模型是否支持 1M |
| `getContext()` | context.ts | 获取完整会话上下文 |
| `getMcpDelta()` | attachments.ts | 获取 MCP 增量指令 |

---

## 🎓 可复用经验

### 1. 核心设计模式

#### Pattern 1: Static/Dynamic Separation

```typescript
// 静态内容（可缓存）
const staticPrompt = systemPromptSection(() => `
  Core instructions that never change...
`)

// 动态内容（不破坏缓存）
const dynamicAttachment = {
  type: 'delta',
  content: changingData
}

// API 调用
callLLM(staticPrompt, { attachments: [dynamicAttachment] })
```

#### Pattern 2: Hierarchical Context

```typescript
const contextLayers = {
  global: getGlobalContext(),      // 始终存在
  session: getSessionContext(),    // Session 期间稳定
  turn: getTurnContext(),          // 每轮变化
  task: getTaskContext()           // 任务特定
}

// 按需组合
const finalContext = compose(
  contextLayers.global,
  contextLayers.session,
  shouldLoadTurn ? contextLayers.turn : null,
  shouldLoadTask ? contextLayers.task : null
)
```

#### Pattern 3: Lazy Loading with Invalidation

```typescript
class ContextCache {
  private cache = new Map<string, CachedContext>()
  private ttl = 5 * 60 * 1000  // 5 minutes
  
  async get(key: string) {
    const cached = this.cache.get(key)
    if (cached && Date.now() - cached.timestamp < this.ttl) {
      return cached.data
    }
    
    const fresh = await fetchContext(key)
    this.cache.set(key, { data: fresh, timestamp: Date.now() })
    return fresh
  }
  
  invalidate(pattern: string) {
    // 批量失效相关缓存
    for (const key of this.cache.keys()) {
      if (key.match(pattern)) {
        this.cache.delete(key)
      }
    }
  }
}
```

### 2. 反模式清单

```markdown
🚫 Don'ts:
1. 不要将所有内容都放入 system prompt（会 bust cache）
2. 不要一次性加载所有上下文（浪费 token）
3. 不要在每轮重复传输相同信息
4. 不要忽略上下文使用率监控
5. 不要为简单任务启用 1M 上下文（浪费资源）
6. 不要忘记 HIPAA 等合规要求下的禁用选项
```

### 3. 性能优化建议

1. **最大化 Cache Hit**: 静态/动态分离是关键
2. **按需加载**: 根据任务复杂度动态决定上下文量
3. **增量更新**: 只传递变化的部分
4. **监控指标**: 跟踪 cache hit rate、context utilization
5. **合理预算**: 为不同操作类型分配不同 token 预算

---

## 📚 延伸阅读

- [02_prompt_cache 缓存机制.md](./02_prompt_cache 缓存机制.md) - Prompt Cache 如何与上下文协作
- [09_query_engine 查询引擎.md](./09_query_engine 查询引擎.md) - Query Engine 如何使用上下文
- [03_coordinator 协调器模式.md](./03_coordinator 协调器模式.md) - Coordinator 如何注入 worker 上下文

---

*Context Management 是 Claude Code 在有限 token 预算下实现强大功能的秘密武器。掌握其设计思想，可以在自己的项目中实现高效的上下文管理。*
