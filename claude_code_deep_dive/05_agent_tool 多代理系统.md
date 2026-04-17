# AgentTool 多代理系统深度解析

## 一、概述

Claude Code 的多代理系统是其处理复杂任务的核心能力。通过动态委派给专用 agent、fork 机制和并行执行，实现了：

- **专业化分工**: 不同 agent 专注不同领域
- **上下文隔离**: 避免污染主对话上下文
- **并行加速**: 多个 agent 同时工作
- **成本优化**: Fork 共享 prompt cache

---

## 二、Agent 架构设计

### 2.1 Agent 类型

**内置 Agent**:

| Agent | 职责 | 适用场景 |
|-------|------|----------|
| Explore Agent | 探索性研究 | 开放式问题调研 |
| Implementation Agent | 代码实现 | 需要多次编辑的任务 |
| Verification Agent | 验证测试 | 运行测试、验证结果 |
| Plan Agent | 规划分析 | 任务分解、方案设计 |

**Fork Agent**:
- 复制当前 agent 的完整上下文
- 用于中间输出不需要保留的场景
- 共享父 agent 的 prompt cache

### 2.2 核心文件结构

```
src/tools/AgentTool/
├── prompt.ts              # Agent 工具 prompt (~300 行)
├── AgentTool.tsx          # 工具实现 (233KB)
├── UI.tsx                 # 用户界面 (125KB)
├── built-in/              # 内置 agent 定义
│   ├── exploreAgent.ts
│   ├── implementationAgent.ts
│   └── ...
├── forkSubagent.ts        # Fork 机制实现
├── loadAgentsDir.ts       # 加载自定义 agents
└── runAgent.ts            # Agent 执行逻辑
```

---

## 三、AgentTool Prompt 设计

### 3.1 核心 Prompt 结构

**文件**: `src/tools/AgentTool/prompt.ts`

```typescript
export async function getPrompt(
  agentDefinitions: AgentDefinition[],
  isCoordinator?: boolean,
  allowedAgentTypes?: string[],
): Promise<string> {
  
  // === Fork 机制说明（条件启用）===
  const forkEnabled = isForkSubagentEnabled()
  
  const whenToForkSection = forkEnabled ? `
## When to fork

Fork yourself (omit \`subagent_type\`) when the intermediate tool output 
isn't worth keeping in your context. The criterion is qualitative — 
"will I need this output again" — not task size.

- **Research**: fork open-ended questions. If research can be broken into 
  independent questions, launch parallel forks in one message.
  
- **Implementation**: prefer to fork implementation work that requires more 
  than a couple of edits. Do research before jumping to implementation.

Forks are cheap because they share your prompt cache. Don't set \`model\` on 
a fork — a different model can't reuse the parent's cache.

**Don't peek.** The tool result includes an \`output_file\` path — do not Read 
or tail it unless the user explicitly asks for a progress check. You get a 
completion notification; trust it.

**Don't race.** After launching, you know nothing about what the fork found. 
Never fabricate or predict fork results in any format.

**Writing a fork prompt.** Since the fork inherits your context, the prompt 
is a *directive* — what to do, not what the situation is.
` : ''

  // === 编写 Prompt 指导 ===
  const writingThePromptSection = `
## Writing the prompt

${forkEnabled ? 'When spawning a fresh agent (with a \`subagent_type\`), it starts with zero context. ' : ''}Brief the agent like a smart colleague who just walked into the room — it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters.

- Explain what you're trying to accomplish and why.
- Describe what you've already learned or ruled out.
- Give enough context about the surrounding problem that the agent can make judgment calls.
- If you need a short response, say so ("report in under 200 words").
- Lookups: hand over the exact command. Investigations: hand over the question.

**Never delegate understanding.** Don't write "based on your findings, fix the bug" 
or "based on the research, implement it." Those phrases push synthesis onto the agent 
instead of doing it yourself. Write prompts that prove you understood: include file 
paths, line numbers, what specifically to change.
`

  // === Agent 列表（支持 attachment 方式注入）===
  const listViaAttachment = shouldInjectAgentListInMessages()
  
  const agentListSection = listViaAttachment
    ? `Available agent types are listed in <system-reminder> messages.`
    : `Available agent types and the tools they have access to:
${effectiveAgents.map(agent => formatAgentLine(agent)).join('\n')}`

  // === 组装最终 prompt ===
  const shared = `Launch a new agent to handle complex, multi-step tasks autonomously.

The ${AGENT_TOOL_NAME} tool launches specialized agents (subprocesses) that 
autonomously handle complex tasks. Each agent type has specific capabilities 
and tools available to it.

${agentListSection}

${forkEnabled
  ? `When using the ${AGENT_TOOL_NAME} tool, specify a subagent_type to use a 
     specialized agent, or omit it to fork yourself — a fork inherits your full 
     conversation context.`
  : `When using the ${AGENT_TOOL_NAME} tool, specify a subagent_type parameter 
     to select which agent type to use.`
}`

  if (isCoordinator) {
    return shared  // Coordinator 模式使用简化版
  }

  // 非 Coordinator 模式使用完整版
  return `${shared}
${whenNotToUseSection}
${usageNotesSection}
${writingThePromptSection}
${whenToForkSection}
${examplesSection}`
}
```

### 3.2 关键设计亮点

#### A. Fork 语义清晰解释

```
**Don't peek.** 
- 不要读取 output_file 中途检查进度
- 完成时会收到通知，相信它
- 读取会破坏 fork 的意义（把噪声带入上下文）

**Don't race.**
- 启动后对 fork 的发现一无所知
- 永远不要编造或预测 fork 的结果
- 如果用户在通知前追问，给出状态而非猜测

**Forks are cheap.**
- 共享父 agent 的 prompt cache
- 不要在 fork 上设置 model（不同 model 无法复用缓存）
- 传递短 name 让用户在 teams panel 看到
```

#### B. Prompt 编写指导

```
像 briefed 一个刚走进房间的聪明同事：
- 它没看过这个对话
- 不知道你尝试过什么
- 不理解为什么这个任务重要

要做的事：
✓ 解释要完成什么以及为什么
✓ 描述已经学到或排除的内容
✓ 提供足够的上下文让 agent 做判断
✓ 如果需要短回复，明确说明（"under 200 words"）

不要做的事：
✗ "based on your findings, fix the bug" ← 把综合推给 agent
✗ "based on the research, implement it" ← 逃避理解责任

正确做法：
✓ 包含文件路径、行号、具体要改什么
✓ 证明你已经理解了问题
```

#### C. 何时不使用 Agent

```typescript
const whenNotToUseSection = `
When NOT to use the ${AGENT_TOOL_NAME} tool:
- If you want to read a specific file path, use ${FILE_READ_TOOL_NAME} instead
- If you are searching for a specific class definition like "class Foo", 
  use grep instead
- If you are searching for code within a specific file or set of 2-3 files, 
  use ${FILE_READ_TOOL_NAME} instead
- Other tasks that are not related to the agent descriptions above
`
```

---

## 四、Fork 机制详解

### 4.1 Fork vs Fresh Agent

| 特性 | Fork | Fresh Agent |
|------|------|-------------|
| 上下文 | 继承父 agent 完整上下文 | 从零开始 |
| Cache | 共享父 agent cache | 独立 cache |
| 成本 | 低 | 高 |
| 适用场景 | 中间输出不需要保留 | 需要专业 agent |
| Model | 必须与父 agent 相同 | 可以指定不同 model |

### 4.2 Fork 使用示例

```typescript
// ✅ 正确的 Fork 使用
<example>
user: "What's left on this branch before we can ship?"

assistant: <thinking>
Forking this — it's a survey question. I want the punch list, 
not the git output in my context.
</thinking>

${AGENT_TOOL_NAME}({
  name: "ship-audit",
  description: "Branch ship-readiness audit",
  prompt: `Audit what's left before this branch can ship. Check:
    - uncommitted changes
    - commits ahead of main
    - whether tests exist
    - whether the GrowthBook gate is wired up
    - whether CI-relevant files changed
  
  Report a punch list — done vs. missing. Under 200 words.`
})

assistant: Ship-readiness audit running.
// Turn 结束 here

// [later turn — notification arrives as user message]
assistant: Audit's back. Three blockers: no tests for the new prompt path, 
GrowthBook gate wired but not in build_flags.yaml, and one uncommitted file.
</example>
```

### 4.3 错误使用示例

```typescript
// ❌ 错误：Peeking
${AGENT_TOOL_NAME}({ prompt: "..." })
// 立即读取 output_file 检查进度 ← 破坏了 fork 的意义

// ❌ 错误：Racing
${AGENT_TOOL_NAME}({ prompt: "Research best practices" })
// 在 fork 返回前就写："Based on my research..." ← 编造结果

// ❌ 错误：Model mismatch
${AGENT_TOOL_NAME}({
  prompt: "...",
  model: "claude-opus-4"  // ← 父 agent 用的是 claude-sonnet
})
// 不同 model 无法复用 cache，失去 fork 的优势
```

---

## 五、并发执行策略

### 5.1 并行 Launch 多个 Agent

```typescript
// 单次消息中调用多个 agent 实现并行
<example>
user: "Review both the frontend and backend changes"

assistant: I'll launch two reviewers in parallel.

${AGENT_TOOL_NAME}({
  name: "frontend-review",
  subagent_type: "code-reviewer",
  prompt: "Review frontend changes in src/components/..."
})

${AGENT_TOOL_NAME}({
  name: "backend-review",
  subagent_type: "code-reviewer",
  prompt: "Review backend changes in src/api/..."
})

Both reviews are running concurrently.
</example>
```

### 5.2 订阅限制处理

```typescript
// Pro 用户可以并行 launch 多个 agent
// 非 Pro 用户需要串行
const concurrencyNote =
  getSubscriptionType() !== 'pro'
    ? `\n- Launch multiple agents sequentially (one at a time)`
    : `\n- Launch multiple agents concurrently whenever possible`
```

---

## 六、Agent 显示与交互

### 6.1 Teams Panel

```
┌─────────────────────────────────────────────────────────────┐
│ Teams Panel                                                 │
├─────────────────────────────────────────────────────────────┤
│ Main Agent (running)                                        │
│ ├─→ ship-audit (fork) ✓ completed                          │
│ ├─→ frontend-review (code-reviewer) ✓ completed            │
│ └─→ backend-review (code-reviewer) ⏳ running              │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 背景运行 vs 前台运行

```typescript
// 前台运行（默认）- 需要结果才能继续
${AGENT_TOOL_NAME}({
  prompt: "Research best practices for X",
  // 不设置 run_in_background
})

// 背景运行 - 有独立工作时使用
${AGENT_TOOL_NAME}({
  prompt: "Run the full test suite",
  run_in_background: true,
  // 不需要主动检查进度，完成时会通知
})

/**
 * 使用指导：
 * - 前台：需要 agent 结果才能继续（如研究 agent）
 * - 背景：有真正独立的平行工作可做
 */
```

---

## 七、Agent 内存管理

### 7.1 Agent Memory

**文件**: `src/tools/AgentTool/agentMemory.ts`

```typescript
// Agent 记忆持久化
interface AgentMemory {
  id: string
  agentType: string
  scope: 'session' | 'permanent'
  content: string
  createdAt: Date
  lastAccessedAt: Date
}

// 保存 agent 记忆
export async function saveAgentMemory(
  agentId: string,
  memory: AgentMemory
): Promise<void> {
  const memoryPath = getMemoryPath(agentId)
  await fs.writeFile(memoryPath, JSON.stringify(memory))
  
  logEvent('tengu_agent_memory_saved', {
    agent_type: memory.agentType,
    scope: memory.scope,
  })
}

// 加载 agent 记忆
export async function loadAgentMemory(agentId: string): Promise<AgentMemory | null> {
  const memoryPath = getMemoryPath(agentId)
  try {
    const data = await fs.readFile(memoryPath, 'utf-8')
    return JSON.parse(data)
  } catch {
    return null
  }
}
```

### 7.2 记忆作用域

| 作用域 | 生命周期 | 用途 |
|--------|---------|------|
| session | 会话期间 | 临时记忆，会话结束清除 |
| permanent | 永久 | 跨会话学习，手动清理 |

---

## 八、设计模式总结

### 8.1 渐进式代理委派

```
主 Agent
├── 简单任务 → 直接执行
├── 复杂搜索 → Explore Agent
├── 实现任务 → Implementation Agent
├── 验证需求 → Verification Agent
└── 后台研究 → Fork (并行运行)
```

### 8.2 上下文隔离模式

```typescript
// 每个 agent 有独立的上下文
interface AgentContext {
  id: string
  messages: Message[]
  systemPrompt: string[]
  tools: Set<string>
  memory: AgentMemory | null
}

// 主 agent 和子 agent 上下文隔离
// 避免相互污染
```

### 8.3 Cache 共享模式

```
Parent Agent Context
├── System Prompt (cached)
│   ├── Static sections (global cache)
│   └── Dynamic sections (session cache)
└── Conversation History

Fork Agent
├── Inherits Parent's cache ✓
└── No duplicate computation ✓

Fresh Agent
├── Independent cache ✗
└── Full recomputation ✗
```

---

## 九、最佳实践

### 9.1 何时使用 Fork

✅ 适合 Fork 的场景：
- 探索性问题（"What's the best way to...?"）
- 调查研究（"Research options for..."）
- 审计检查（"Check if..."）
- 中间输出不需要保留

❌ 不适合 Fork 的场景：
- 需要特定 agent 的专业知识
- 需要使用不同 model
- 需要保留中间输出

### 9.2 如何编写好的 Agent Prompt

```typescript
// ✅ 好的 Prompt
{
  prompt: `Refactor the authentication module to use JWT tokens.
  
  Context:
  - Current auth uses session cookies stored in Redis
  - We need stateless auth for the mobile app
  - User model already has 'email' and 'password_hash' fields
  
  Changes needed:
  1. Add jwt package to dependencies
  2. Create src/auth/jwt.ts with generate/verify functions
  3. Update src/auth/index.ts to use JWT
  4. Add JWT_SECRET to .env.example
  
  Keep changes minimal. Don't add refresh tokens yet.`
}

// ❌ 差的 Prompt
{
  prompt: "Improve authentication"  // ← 太模糊
}

// ❌ 差的 Prompt
{
  prompt: "Based on your research, fix the issues"  // ←  delegating understanding
}
```

### 9.3 并发策略

```typescript
// ✅ 并行 launch 独立任务
[
  ${AGENT_TOOL_NAME}({ prompt: "Review frontend changes" }),
  ${AGENT_TOOL_NAME}({ prompt: "Review backend changes" }),
  ${AGENT_TOOL_NAME}({ prompt: "Check test coverage" }),
]

// ❌ 串行依赖任务
${AGENT_TOOL_NAME}({ prompt: "Find all bugs" })
// 等待完成后
${AGENT_TOOL_NAME}({ prompt: "Fix the bugs found" })  // ← 应该在前一个 prompt 中包含
```

---

## 十、学习资源

### 10.1 核心文件

- `src/tools/AgentTool/prompt.ts` - Agent 工具 prompt (~300 行)
- `src/tools/AgentTool/AgentTool.tsx` - 工具实现 (233KB)
- `src/tools/AgentTool/forkSubagent.ts` - Fork 机制

### 10.2 相关文件

- `src/tools/AgentTool/built-in/` - 内置 agent 定义
- `src/tools/AgentTool/agentMemory.ts` - Agent 记忆
- `src/tools/AgentTool/runAgent.ts` - Agent 执行

### 10.3 延伸阅读

- [Anthropic Multi-Agent Patterns](https://docs.anthropic.com/)
- [CrewAI Documentation](https://docs.crewai.com/)
- [AutoGen Framework](https://microsoft.github.io/autogen/)

---

*Claude Code 的多代理系统展示了如何通过专业化分工和上下文隔离来处理复杂任务。Fork 机制的创新设计，在保持上下文连贯性的同时实现了成本优化，值得深入学习借鉴。*
