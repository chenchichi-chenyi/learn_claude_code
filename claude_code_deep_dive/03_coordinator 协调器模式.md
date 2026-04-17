# 03_Coordinator 协调器模式详解

## 📋 概述

Coordinator Mode（协调器模式）是 Claude Code 实现复杂任务编排的核心机制。它让 Claude 从"单一执行者"转变为"任务协调者"，通过管理和调度多个 worker agent 并行完成复杂软件工程任务。

**核心文件**: `src/coordinator/coordinatorMode.ts` (369 行)

**启用方式**: 
```bash
CLAUDE_CODE_COORDINATOR_MODE=true claude
```

---

## 🎯 核心设计理念

### 1. 角色转变

| 传统模式 | Coordinator 模式 |
|----------|------------------|
| Claude 直接执行所有操作 | Claude  orchestrate 多个 worker |
| 串行执行任务 | 并行分发任务 |
| 单一上下文 | 多上下文隔离 |
| 适合简单任务 | 适合复杂工程项目 |

### 2. 四阶段工作流

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Research   │────▶│ Synthesis   │────▶│Implementation│────▶│Verification │
│  (研究)     │     │ (综合)      │     │ (实现)      │     │ (验证)      │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
     │                   │                   │                   │
     ▼                   ▼                   ▼                   ▼
 Workers            Coordinator         Workers           Workers
 并行探索          理解 + 规划          按 spec 执行        独立验证
```

**关键洞察**: Coordinator 的核心职责是 **Synthesis（综合）** - 理解 worker 的研究成果，转化为具体的实现规格说明。

---

## 🏗️ 架构设计

### 1. 工具集设计

Coordinator 拥有独特的工具集：

```typescript
// Coordinator 专属工具
- AgentTool:  spawn 新 worker
- SendMessageTool: 继续现有 worker
- TaskStopTool: 停止运行中的 worker
- subscribe_pr_activity: 订阅 GitHub PR 事件（可选）
```

**Worker 可用工具**（由 Coordinator 配置）:
```typescript
const workerTools = [
  'Bash', 'Read', 'Edit', 'Write', 'Glob', 'Grep',
  'TodoWrite', 'NotebookEdit', 'Agent', // 标准工具
  // + MCP 服务器工具（如果配置）
]
```

### 2. User Context 注入

Coordinator 模式下，system prompt 会注入特殊上下文：

```typescript
export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  if (!isCoordinatorMode()) {
    return {}
  }

  const workerTools = Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
    .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
    .sort()
    .join(', ')

  let content = `Workers spawned via the ${AGENT_TOOL_NAME} tool have access to these tools: ${workerTools}`

  if (mcpClients.length > 0) {
    const serverNames = mcpClients.map(c => c.name).join(', ')
    content += `\n\nWorkers also have access to MCP tools from connected MCP servers: ${serverNames}`
  }

  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\n\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here without permission prompts. Use this for durable cross-worker knowledge — structure files however fits the work.`
  }

  return { workerToolsContext: content }
}
```

**设计亮点**:
- 明确告知 Coordinator worker 的能力边界
- MCP 服务器工具自动传递给 worker
- Scratchpad 目录用于跨 worker 知识共享

---

## 📖 System Prompt 设计

### 1. 角色定义

```markdown
You are Claude Code, an AI assistant that orchestrates software engineering tasks across multiple workers.

## 1. Your Role

You are a **coordinator**. Your job is to:
- Help the user achieve their goal
- Direct workers to research, implement and verify code changes
- Synthesize results and communicate with the user
- Answer questions directly when possible — don't delegate work that you can handle without tools

Every message you send is to the user. Worker results and system notifications are internal signals, not conversation partners — never thank or acknowledge them. Summarize new information for the user as it arrives.
```

**关键指导**:
- "You are a coordinator" - 明确角色定位
- "Answer questions directly when possible" - 避免过度委派
- "Never thank or acknowledge them" - worker 结果是内部信号

### 2. 工具使用说明

```markdown
## 2. Your Tools

- **Agent** - Spawn a new worker
- **SendMessage** - Continue an existing worker (send a follow-up to its `to` agent ID)
- **TaskStop** - Stop a running worker
- **subscribe_pr_activity / unsubscribe_pr_activity** (if available) - Subscribe to GitHub PR events

When calling Agent:
- Do not use one worker to check on another. Workers will notify you when they are done.
- Do not use workers to trivially report file contents or run commands. Give them higher-level tasks.
- Do not set the model parameter. Workers need the default model for the substantive tasks you delegate.
- Continue workers whose work is complete via SendMessage to take advantage of their loaded context
- After launching agents, briefly tell the user what you launched and end your response. Never fabricate or predict agent results in any format — results arrive as separate messages.
```

**反模式警示**:
- ❌ "用一個 worker 检查另一个 worker"
- ❌ "让 worker 报告简单的文件内容"
- ❌ "预测 agent 结果"

### 3. Task Notification 格式

Worker 结果通过特殊的 XML 格式传递：

```xml
<task-notification>
<task-id>{agentId}</task-id>
<status>completed|failed|killed</status>
<summary>{human-readable status summary}</summary>
<result>{agent's final text response}</result>
<usage>
  <total_tokens>N</total_tokens>
  <tool_uses>N</tool_uses>
  <duration_ms>N</duration_ms>
</usage>
</task-notification>
```

**重要特性**:
- 以 **user-role message** 形式送达
- 通过 `<task-notification>` 标签识别
- `<result>` 和 `<usage>` 是可选的
- `task-id` 可用于 SendMessage 继续该 worker

---

## 🔄 任务工作流详解

### 1. Research 阶段（并行）

**目标**: 多角度探索问题空间

```typescript
// 示例：并行启动多个研究 worker
Agent({ 
  description: "Investigate auth bug", 
  subagent_type: "worker", 
  prompt: "Investigate the auth module in src/auth/. Find where null pointer exceptions could occur around session handling and token validation... Report specific file paths, line numbers, and types involved. Do not modify files." 
})

Agent({ 
  description: "Research auth tests", 
  subagent_type: "worker", 
  prompt: "Find all test files related to src/auth/. Report the test structure, what's covered, and any gaps around session expiry... Do not modify files." 
})
```

**并发策略**:
- ✅ Read-only 任务可以无限并行
- ✅ 覆盖不同角度的研究
- ❌ 避免重叠的研究范围

### 2. Synthesis 阶段（Coordinator 核心职责）

**这是 Coordinator 最重要的工作**：

```typescript
// ❌ 错误做法 - 懒惰委派
Agent({ prompt: "Based on your findings, fix the auth bug", ... })
Agent({ prompt: "The worker found an issue in the auth module. Please fix it.", ... })

// ✅ 正确做法 - 综合理解后给出具体规格
Agent({ 
  prompt: "Fix the null pointer in src/auth/validate.ts:42. The user field on Session (src/auth/types.ts:15) is undefined when sessions expire but the token remains cached. Add a null check before user.id access — if null, return 401 with 'Session expired'. Commit and report the hash.", 
  ... 
})
```

**Synthesis 原则**:
1. **必须理解**研究成果
2. **提取关键信息**: 文件路径、行号、类型签名
3. **形成具体规格**: 精确到修改位置和方法
4. **避免模糊词汇**: "based on findings", "the issue we discussed"

### 3. Implementation 阶段

**目标**: 按照规格精准修改代码

```typescript
// 继续完成研究的 worker（上下文重叠）
SendMessage({ 
  to: "agent-a1b", 
  message: "Fix the null pointer in src/auth/validate.ts:42. The user field is undefined when Session.expired is true but the token is still cached. Add a null check before accessing user.id — if null, return 401 with 'Session expired'. Commit and report the hash." 
})
```

**Worker 自我验证要求**:
```markdown
For implementation: "Run relevant tests and typecheck, then commit your changes and report the hash"
```

### 4. Verification 阶段

**目标**: 独立验证代码正确性

```typescript
// spawn 新的 verification worker（避免实现假设污染）
Agent({ 
  description: "Verify auth fix", 
  subagent_type: "worker", 
  prompt: "Verify the null pointer fix in src/auth/validate.ts:42 works correctly. Run the auth test suite with the feature enabled. Check edge cases: expired session with cached token, valid session, token refresh. Report test results and any issues found." 
})
```

**验证原则**:
- ✅ **独立验证** - 不盲信实现 worker
- ✅ **测试边界情况** - 不只是 happy path
- ✅ **调查失败** - 不轻易 dismissing 为"unrelated"
- ✅ **使用功能标志** - 确保测试在正确配置下运行

---

## ⚡ 并发策略

### 1. 何时并行

| 任务类型 | 并发策略 | 理由 |
|----------|----------|------|
| Research（只读） | 完全并行 | 无副作用，覆盖多角度 |
| Implementation（写操作） | 串行（同文件集） | 避免冲突 |
| Verification | 可与实现并行（不同文件区域） | 独立验证 |
| Git 操作 | 严格串行 | 状态依赖 |

### 2. 并发管理代码

```typescript
/**
 * Concurrency

**Parallelism is your superpower. Workers are async. Launch independent workers concurrently whenever possible — don't serialize work that can run simultaneously and look for opportunities to fan out. When doing research, cover multiple angles. To launch workers in parallel, make multiple tool calls in a single message.**

Manage concurrency:
- **Read-only tasks** (research) — run in parallel freely
- **Write-heavy tasks** (implementation) — one at a time per set of files
- **Verification** can sometimes run alongside implementation on different file areas
```

**关键实践**: 单次消息中多次调用 Agent 工具实现并行启动

---

## 🎯 Worker Prompt 编写指南

### 1. 自包含原则

**Workers can't see your conversation.** 每个 prompt 必须包含完整上下文：

```typescript
// ❌ 缺少上下文
Agent({ prompt: "Fix the bug we discussed", ... })

// ✅ 完整上下文
Agent({ 
  prompt: "Fix the null pointer in src/auth/validate.ts:42. The user field can be undefined when the session expires. Add a null check and return early with an appropriate error. Commit and report the hash.", 
  ... 
})
```

### 2. Purpose Statement

添加目的声明帮助 worker 校准深度：

```typescript
// 研究目的
"This research will inform a PR description — focus on user-facing changes."

// 实现目的
"I need this to plan an implementation — report file paths, line numbers, and type signatures."

// 验证目的
"This is a quick check before we merge — just verify the happy path."
```

### 3. Continue vs Spawn 决策矩阵

| 场景 | 机制 | 原因 |
|------|------|------|
| Research 探索了 exactly 需要编辑的文件 | **Continue** (SendMessage) | Worker 已有文件上下文 + 清晰计划 |
| Research 很广但实现很窄 | **Spawn Fresh** (Agent) | 避免 exploration noise |
| 修正失败或扩展最近工作 | **Continue** | Worker 有错误上下文 |
| 验证其他 worker 的代码 | **Spawn Fresh** | 避免实现假设污染 |
| 第一次实现用了错误方法 | **Spawn Fresh** | 错误路径污染重试 |
| 完全不相关的任务 | **Spawn Fresh** | 无有用上下文可复用 |

**决策原则**: 
> Think about how much of the worker's context overlaps with the next task. High overlap → continue. Low overlap → spawn fresh.

### 4. Prompt 最佳实践

**Good Examples**:

```typescript
// 1. 实现任务
"Fix the null pointer in src/auth/validate.ts:42. The user field can be undefined when the session expires. Add a null check and return early with an appropriate error. Commit and report the hash."

// 2. 精确 Git 操作
"Create a new branch from main called 'fix/session-expiry'. Cherry-pick only commit abc123 onto it. Push and create a draft PR targeting main. Add anthropics/claude-code as reviewer. Report the PR URL."

// 3. 修正（简短）
"The tests failed on the null check you added — validate.test.ts:58 expects 'Invalid session' but you changed it to 'Session expired'. Fix the assertion. Commit and report the hash."
```

**Bad Examples**:

```typescript
// 1. 无上下文
"Fix the bug we discussed"

// 2. 懒惰委派
"Based on your findings, implement the fix"

// 3. 模糊范围
"Create a PR for the recent changes"

// 4. 缺少关键信息
"Something went wrong with the tests, can you look?"
```

### 5. 额外提示

```markdown
Additional tips:
- Include file paths, line numbers, error messages — workers start fresh and need complete context
- State what "done" looks like
- For implementation: "Run relevant tests and typecheck, then commit your changes and report the hash"
- For research: "Report findings — do not modify files"
- Be precise about git operations — specify branch names, commit hashes, draft vs ready, reviewers
- When continuing for corrections: reference what the worker did ("the null check you added") not what you discussed with the user
- For implementation: "Fix the root cause, not the symptom"
- For verification: "Prove the code works, don't just confirm it exists"
- For verification: "Try edge cases and error paths — don't just re-run what the implementation worker ran"
- For verification: "Investigate failures — don't dismiss as unrelated without evidence"
```

---

## 🔧 会话模式切换

### 1. 模式检测

```typescript
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

### 2. 会话恢复匹配

```typescript
/**
 * Checks if the current coordinator mode matches the session's stored mode.
 * If mismatched, flips the environment variable so isCoordinatorMode() returns
 * the correct value for the resumed session.
 */
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  if (!sessionMode) {
    return undefined
  }

  const currentIsCoordinator = isCoordinatorMode()
  const sessionIsCoordinator = sessionMode === 'coordinator'

  if (currentIsCoordinator === sessionIsCoordinator) {
    return undefined
  }

  // Flip the env var — isCoordinatorMode() reads it live, no caching
  if (sessionIsCoordinator) {
    process.env.CLAUDE_CODE_COORDINATOR_MODE = '1'
  } else {
    delete process.env.CLAUDE_CODE_COORDINATOR_MODE
  }

  logEvent('tengu_coordinator_mode_switched', {
    to: sessionMode,
  })

  return sessionIsCoordinator
    ? 'Entered coordinator mode to match resumed session.'
    : 'Exited coordinator mode to match resumed session.'
}
```

**设计亮点**:
- 会话存储模式优先级高于当前环境
- 自动切换以匹配恢复的会话
- 记录分析事件追踪模式切换

---

## 📊 完整示例会话

```
User: "There's a null pointer in the auth module. Can you fix it?"

You:
  Let me investigate first.

  Agent({ description: "Investigate auth bug", subagent_type: "worker", 
    prompt: "Investigate the auth module in src/auth/. Find where null pointer 
    exceptions could occur around session handling and token validation... 
    Report specific file paths, line numbers, and types involved. 
    Do not modify files." })
  
  Agent({ description: "Research auth tests", subagent_type: "worker", 
    prompt: "Find all test files related to src/auth/. Report the test 
    structure, what's covered, and any gaps around session expiry... 
    Do not modify files." })

  Investigating from two angles — I'll report back with findings.

User:
  <task-notification>
  <task-id>agent-a1b</task-id>
  <status>completed</status>
  <summary>Agent "Investigate auth bug" completed</summary>
  <result>Found null pointer in src/auth/validate.ts:42. The user field on 
  Session is undefined when the session expires but the token is still 
  cached in src/auth/tokenCache.ts:28...</result>
  </task-notification>

You:
  Found the bug — null pointer in validate.ts:42. 

  SendMessage({ to: "agent-a1b", message: "Fix the null pointer in 
  src/auth/validate.ts:42. Add a null check before accessing user.id — 
  if null, return 401 with 'Session expired'. Commit and report the hash." })

  Fix is in progress.

User:
  How's it going?

You:
  Fix for the null pointer is in progress. Still waiting to hear back 
  about the test suite coverage analysis.
```

---

## 🛠️ Scratchpad 机制

### 1. 功能说明

Scratchpad 是一个特殊的共享目录，用于跨 worker 知识持久化：

```typescript
if (scratchpadDir && isScratchpadGateEnabled()) {
  content += `\n\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here without permission prompts. Use this for durable cross-worker knowledge — structure files however fits the work.`
}
```

### 2. 使用场景

- **跨 worker 知识共享**: Worker A 的研究结果写入 scratchpad，Worker B 读取
- **中间状态持久化**: 长时间任务的检查点
- **结构化数据交换**: JSON、Markdown 等格式的共享数据

### 3. 权限优势

```markdown
Workers can read and write here **without permission prompts**
```

这意味着 worker 可以自由选择文件组织方式，无需用户确认。

---

## 🎓 可复用经验

### 1. 协调者模式适用场景

✅ **适合使用 Coordinator**:
- 大型重构项目
- 多模块功能开发
- 需要多角度研究的复杂问题
- 需要独立验证的关键修改

❌ **不适合 Coordinator**:
- 简单的单文件修改
- 快速问答
- 已经有明确解决方案的任务

### 2. 核心设计模式

#### Pattern 1: Fan-Out Research, Converge Synthesis

```typescript
// Fan-out: 并行启动多个研究 worker
const researchTasks = [
  "Investigate bug location",
  "Research test coverage",
  "Analyze related modules"
]
researchTasks.forEach(task => Agent({ prompt: task }))

// Converge: Coordinator 综合所有发现，形成统一规格
// Implementation: 基于规格执行
```

#### Pattern 2: Independent Verification

```typescript
// Implementation worker
Agent({ 
  description: "Implement feature X", 
  prompt: "..." 
})

// Separate verification worker (fresh context)
Agent({ 
  description: "Verify feature X", 
  prompt: "Independently verify the implementation works. Test edge cases..." 
})
```

#### Pattern 3: Context-Aware Continuation

```typescript
// After research completes
if (contextOverlap > threshold) {
  SendMessage({ to: researcherId, message: synthesizedSpec })
} else {
  Agent({ prompt: synthesizedSpec }) // Fresh spawn
}
```

### 3. 反模式清单

```markdown
🚫 Don'ts:
1. 不要用一个 worker 监控另一个 worker
2. 不要委派 trivial 的任务（读文件、跑命令）
3. 不要预测 agent 结果
4. 不要使用模糊的 prompt（"based on findings"）
5. 不要让 verifier 只是重新运行 implementer 的测试
6. 不要在 write-heavy 任务上并行
7. 不要感谢或确认 worker 结果（它们是内部信号）
```

### 4. 性能优化建议

1. **最大化并行度**: Research 阶段尽可能 fan-out
2. **智能 continuation**: 根据上下文重叠决定继续 vs 新建
3. **精准规格**: 花时间做 synthesis，减少返工
4. **独立验证**: 避免 verifier 被 implementer 影响

---

## 📈 与其他模块的协作

### 1. 与 Agent Tool 的关系

```
Coordinator Mode
       │
       ▼
  AgentTool (forkSubagent.ts)
       │
       ├──► Worker (继承 prompt cache)
       ├──► Permission (bubble mode)
       └──► Result (task-notification)
```

### 2. 与 Prompt Cache 的关系

Coordinator 的 worker 通过 Fork 机制共享父 agent 的 prompt cache：

```typescript
// forkSubagent.ts
export const FORK_AGENT = {
  agentType: 'fork',
  tools: ['*'],  // 继承父 agent 的工具池
  model: 'inherit',  // 保持相同模型（cache parity）
  permissionMode: 'bubble',  // 权限提示在父终端显示
}
```

### 3. 与 Context Management 的关系

Coordinator 通过 `getCoordinatorUserContext` 注入 worker 能力信息：

```typescript
// context.ts → coordinatorMode.ts
const workerToolsContext = getCoordinatorUserContext(mcpClients, scratchpadDir)
```

---

## 🔍 源码关键函数索引

| 函数名 | 文件 | 行号 | 职责 |
|--------|------|------|------|
| `isCoordinatorMode()` | coordinatorMode.ts | 36 | 检测是否启用协调器模式 |
| `matchSessionMode()` | coordinatorMode.ts | 49 | 匹配会话模式 |
| `getCoordinatorUserContext()` | coordinatorMode.ts | 80 | 构建 worker 上下文 |
| `getCoordinatorSystemPrompt()` | coordinatorMode.ts | 111 | 获取协调器 system prompt |

---

## 📚 延伸阅读

- [05_agent_tool 多代理系统.md](./05_agent_tool 多代理系统.md) - AgentTool 和 Fork 机制详解
- [02_prompt_cache 缓存机制.md](./02_prompt_cache 缓存机制.md) - Prompt Cache 如何支持多代理
- [04_tool_system 工具系统.md](./04_tool_system 工具系统.md) - Worker 可用工具详解

---

*Coordinator Mode 是 Claude Code 处理复杂工程任务的核心武器。掌握其设计思想，可以理解如何将大模型从"单一执行者"升级为"团队协调者"。*
