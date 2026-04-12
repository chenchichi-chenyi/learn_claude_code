# Claude Code Prompt 设计深度解析

## 一、核心架构：分层与优先级体系

### 1.1 System Prompt 构建流程

Claude Code 的 system prompt 不是静态文本，而是一个**动态组装系统**，遵循严格的优先级层次：

```
优先级从高到低:
1. overrideSystemPrompt    - 强制替换所有 prompt (用于诊断/特殊模式)
2. Coordinator Mode        - 协调者模式 prompt
3. Agent System Prompt     - 特定 agent 的指令
4. Custom System Prompt    - 用户通过 --system-prompt 指定
5. Default System Prompt   - 标准 Claude Code prompt
6. appendSystemPrompt      - 始终追加到末尾
```

**关键文件**: `src/utils/systemPrompt.ts` - `buildEffectiveSystemPrompt()`

### 1.2 设计亮点

```typescript
// src/utils/systemPrompt.ts:41-123
export function buildEffectiveSystemPrompt({
  mainThreadAgentDefinition,
  toolUseContext,
  customSystemPrompt,
  defaultSystemPrompt,
  appendSystemPrompt,
  overrideSystemPrompt,
}: {...}): SystemPrompt {
  // 0. Override 模式：完全替换
  if (overrideSystemPrompt) {
    return asSystemPrompt([overrideSystemPrompt])
  }
  
  // 1. Coordinator 模式：协调整个子代理系统
  if (isCoordinatorMode && !mainThreadAgentDefinition) {
    return asSystemPrompt([getCoordinatorSystemPrompt(), ...append])
  }
  
  // 2. Agent 模式：特定领域指令
  // 3. Proactive 模式：agent prompt 追加到 default 而非替换
  // 4. 默认 fallback
  
  return asSystemPrompt([...])
}
```

---

## 二、Prompt Cache 优化：分块缓存机制

这是 Claude Code **最具工程价值的设计**。

### 2.1 问题背景

每次对话都重新计算完整 system prompt 会导致：
- Token 浪费（重复内容反复计费）
- 响应延迟（每次都要处理大量静态文本）
- API 成本增加

### 2.2 解决方案：Section 分块 + Memoization

**核心文件**: `src/constants/systemPromptSections.ts`

```typescript
// 定义两种 section 类型
type SystemPromptSection = {
  name: string
  compute: () => string | null
  cacheBreak: boolean  // 是否打破缓存
}

// 1. 缓存型 section：计算一次，缓存到 /clear 或 /compact
export function systemPromptSection(name: string, compute: ComputeFn) {
  return { name, compute, cacheBreak: false }
}

// 2. 易变型 section：每轮重新计算，必然打破缓存
export function DANGEROUS_uncachedSystemPromptSection(
  name: string,
  compute: ComputeFn,
  _reason: string  // 必须说明为什么需要打破缓存
) {
  return { name, compute, cacheBreak: true }
}
```

### 2.3 实际应用示例

**文件**: `src/constants/prompts.ts` (560+ 行)

```typescript
const dynamicSections = [
  // === 缓存型 Section ===
  systemPromptSection('session_guidance', () =>
    getSessionSpecificGuidanceSection(enabledTools, skillToolCommands)
  ),
  systemPromptSection('memory', () => loadMemoryPrompt()),
  systemPromptSection('env_info_simple', () => 
    computeSimpleEnvInfo(model, additionalWorkingDirectories)
  ),
  systemPromptSection('output_style', () => 
    getOutputStyleSection(outputStyleConfig)
  ),
  
  // === 易变型 Section (每轮重算) ===
  DANGEROUS_uncachedSystemPromptSection(
    'mcp_instructions',
    () => isMcpInstructionsDeltaEnabled() 
      ? null 
      : getMcpInstructionsSection(mcpClients),
    'MCP servers connect/disconnect between turns'  // 必须说明原因
  ),
  
  // === 条件型 Section ===
  ...(process.env.USER_TYPE === 'ant' ? [
    systemPromptSection('numeric_length_anchors', () =>
      'Length limits: keep text between tool calls to ≤25 words...'
    )
  ] : []),
]

// 解析时自动处理缓存
const resolvedDynamicSections = await resolveSystemPromptSections(dynamicSections)
```

### 2.4 缓存边界标记

```typescript
// src/constants/prompts.ts:114-115
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'

// 在构建最终 prompt 时使用
return [
  // --- 静态内容 (可全局缓存) ---
  getSimpleIntroSection(outputStyleConfig),
  getSimpleSystemSection(),
  getSimpleDoingTasksSection(),
  getActionsSection(),
  getUsingYourToolsSection(enabledTools),
  getSimpleToneAndStyleSection(),
  getOutputEfficiencySection(),
  
  // === 边界标记 ===
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  
  // --- 动态内容 (registry 管理) ---
  ...resolvedDynamicSections,
].filter(s => s !== null)
```

**作用**: 边界前的内容可以使用 `scope: 'global'` 跨会话缓存，边界后包含用户/会话特定信息，不应缓存。

---

## 三、Prompt 内容设计的最佳实践

### 3.1 结构化分层

System prompt 按功能分为清晰的模块：

| Section | 职责 | 示例 |
|---------|------|------|
| Intro | 身份定义 + 核心任务 | "You are an interactive agent..." |
| System | 基础规则 | Tool 执行权限、安全提醒 |
| Doing tasks | 软件工程最佳实践 | "Don't add features beyond what was asked" |
| Actions | 风险操作指南 | "Carefully consider reversibility..." |
| Using your tools | 工具使用偏好 | "Use FileEditTool instead of sed" |
| Tone and style | 输出风格 | "Only use emojis if explicitly requested" |
| Output efficiency | 简洁性要求 | "Go straight to the point" |
| Session-specific | 运行时动态注入 | MCP 状态、技能发现 |

### 3.2 具体指导原则

#### A. 工具使用偏好 (关键！)

```typescript
// src/constants/prompts.ts:269-314
function getUsingYourToolsSection(enabledTools: Set<string>): string {
  const items = [
    `Do NOT use Bash to run commands when a relevant dedicated tool is provided.`,
    `To read files use ${FILE_READ_TOOL_NAME} instead of cat, head, tail, or sed`,
    `To edit files use ${FILE_EDIT_TOOL_NAME} instead of sed or awk`,
    `To create files use ${FILE_WRITE_TOOL_NAME} instead of cat with heredoc`,
    `To search for files use ${GLOB_TOOL_NAME} instead of find or ls`,
    `To search content use ${GREP_TOOL_NAME} instead of grep or rg`,
    `Reserve Bash exclusively for system commands that require shell execution.`,
  ]
  return ['# Using your tools', ...prependBullets(items)].join('\n')
}
```

**设计思想**: 
- 明确禁止用 Bash 做有专用工具的事
- 给出具体替代方案
- 解释为什么（"allows user to better understand and review"）

#### B. 代码风格指导

```typescript
// src/constants/prompts.ts:200-213
const codeStyleSubitems = [
  `Don't add features, refactor code, or make "improvements" beyond what was asked.`,
  `Don't add error handling, fallbacks, or validation for scenarios that can't happen.`,
  `Don't create helpers, utilities, or abstractions for one-time operations.`,
  `Default to writing no comments. Only add one when the WHY is non-obvious.`,
  `Before reporting task complete, verify it actually works: run the test, check the output.`,
]
```

**设计思想**:
- 反对过度工程化
- 强调最小复杂度
- 注释只写 WHY，不写 WHAT

#### C. 风险操作意识

```typescript
// src/constants/prompts.ts:256-267
function getActionsSection(): string {
  return `# Executing actions with care

Carefully consider the reversibility and blast radius of actions...

Examples of risky actions that warrant user confirmation:
- Destructive operations: deleting files/branches, dropping database tables
- Hard-to-reverse operations: force-pushing, git reset --hard
- Actions affecting shared state: pushing code, creating PRs, sending messages
- Uploading content to third-party web tools

When you encounter an obstacle, do not use destructive actions as a shortcut...
Follow both the spirit and letter of these instructions - measure twice, cut once.`
}
```

**设计思想**:
- 明确列出高风险操作类别
- 给出具体例子
- 强调"精神而不仅是字面"遵守

### 3.3 条件化内容注入

根据环境动态调整 prompt：

```typescript
// 1. 用户类型区分 (内部员工 vs 外部用户)
...(process.env.USER_TYPE === 'ant' ? [
  `Report outcomes faithfully: if tests fail, say so with the relevant output...`,
  `Never claim "all tests pass" when output shows failures...`
] : []),

// 2. 功能开关控制
...(feature('TOKEN_BUDGET') ? [
  systemPromptSection('token_budget', () =>
    'When the user specifies a token target, your output token count will be shown...'
  )
] : []),

// 3. 会话类型区分
getIsNonInteractiveSession()
  ? null
  : `If you need the user to run a shell command themselves, suggest '! <command>'...`,
```

---

## 四、Tool-Specific Prompt 设计

每个工具都有自己的 prompt 文件，定义使用规范。

### 4.1 FileEditTool 示例

**文件**: `src/tools/FileEditTool/prompt.ts`

```typescript
export function getEditToolDescription(): string {
  return `Performs exact string replacements in files.

Usage:
- You must use ${FILE_READ_TOOL_NAME} at least once before editing.
- Preserve exact indentation (tabs/spaces) as it appears AFTER line number prefix.
- ALWAYS prefer editing existing files. NEVER write new files unless required.
- The edit will FAIL if old_string is not unique. Provide more context or use replace_all.
- Use replace_all for replacing across the file (e.g., renaming variables).`
}
```

**设计要点**:
- 前置条件（必须先 Read）
- 格式细节（缩进处理）
- 失败场景及解决方案
- 最佳实践指引

### 4.2 BashTool 示例

**文件**: `src/tools/BashTool/prompt.ts` (300+ 行)

这个文件的 prompt 极其详细，包括：

1. **Git 操作完整流程**
   - Commit 步骤分解（并行/串行命令）
   - PR 创建流程
   - 安全协议（NEVER update git config, NEVER run destructive commands）

2. **Sandbox 限制说明**
   ```typescript
   function getSimpleSandboxSection(): string {
     return `## Command sandbox
   All commands run in sandbox mode. The sandbox controls:
   - Filesystem: allowOnly: [...], denyOnly: [...]
   - Network: allowedHosts: [...], deniedHosts: [...]
   
   For temporary files, always use $TMPDIR, not /tmp.`
   }
   ```

3. **超时配置**
   ```typescript
   export function getDefaultTimeoutMs(): number {
     return getDefaultBashTimeoutMs()  // 动态获取
   }
   ```

### 4.3 AgentTool 示例

**文件**: `src/tools/AgentTool/prompt.ts`

```typescript
export async function getPrompt(agentDefinitions: AgentDefinition[]): Promise<string> {
  const forkEnabled = isForkSubagentEnabled()
  
  const whenToForkSection = forkEnabled ? `
## When to fork

Fork yourself (omit subagent_type) when intermediate tool output isn't worth keeping.
- Research: fork open-ended questions
- Implementation: fork work requiring more than a couple of edits

Forks are cheap because they share your prompt cache.
Don't peek: Do not Read the output_file mid-flight.
Don't race: Never fabricate fork results.
` : ''
  
  return `Available agents:
${agentDefinitions.map(a => `- ${a.agentType}: ${a.whenToUse}`).join('\n')}

${whenToForkSection}

Writing the prompt: Since fork inherits your context, be specific about scope.`
}
```

**设计亮点**:
- 动态注入可用 agent 列表
- Fork 语义的清晰解释
- "Don't peek/Don't race" 等反模式警示

---

## 五、上下文感知与动态注入

### 5.1 系统上下文获取

**文件**: `src/context.ts`

```typescript
export async function getSystemContext(): Promise<{
  gitStatus?: string
  gitLog?: string
  gitUser?: string
  mcpServers?: string
}> {
  // 异步获取 Git 状态
  const isGit = await getIsGit()
  if (isGit) {
    gitStatus = await execAsync('git status --short')
    gitLog = await execAsync('git log --oneline -5')
    gitUser = await execAsync('git config user.name')
  }
  
  // MCP 服务器状态
  if (mcpClients.length > 0) {
    mcpServers = mcpClients.map(c => `${c.name}: ${c.status}`).join('\n')
  }
  
  return { gitStatus, gitLog, gitUser, mcpServers }
}
```

### 5.2 记忆系统注入

**文件**: `src/memdir/memdir.js`

```typescript
export async function loadMemoryPrompt(): Promise<string | null> {
  // 从持久化存储加载用户历史记忆
  const memories = await loadMemories()
  if (memories.length === 0) return null
  
  return `# Memory\n\n${memories.map(m => `- ${m.content}`).join('\n')}`
}
```

### 5.3 MCP 指令 Delta

为了避免每次 MCP 连接/断开都 bust prompt cache：

```typescript
// src/utils/mcpInstructionsDelta.ts
export function isMcpInstructionsDeltaEnabled(): boolean {
  return feature('MCP_INSTRUCTIONS_DELTA') && isEnvTruthy(process.env.ENABLE_MCP_DELTA)
}

// 启用时，MCP 指令通过 attachment 传递，而非 system prompt
if (isMcpInstructionsDeltaEnabled()) {
  // 通过 attachments.ts 发送 mcp_instructions_delta attachment
  return null  // system prompt 中不包含
} else {
  return getMcpInstructionsSection(mcpClients)  // 每轮重算
}
```

---

## 六、设计模式总结

### 6.1 异步生成器驱动 (Async Generator Driven)

```typescript
// src/query.ts
async function* queryLoop(): AsyncGenerator<ProgressMessage | FinalMessage> {
  while (!isComplete) {
    // 1. 构建 system prompt
    const systemPrompt = await buildEffectiveSystemPrompt({...})
    
    // 2. 调用 LLM
    const response = await callAnthropicAPI(messages, systemPrompt)
    
    // 3. 流式处理工具调用
    for await (const chunk of response.stream) {
      if (chunk.type === 'tool_use') {
        yield { type: 'progress', message: 'Executing tool...' }
        const result = await executeTool(chunk.tool)
        yield { type: 'progress', message: 'Tool completed' }
      }
    }
    
    // 4. 更新上下文，准备下一轮
    messages.push(response)
  }
}
```

### 6.2 渐进式代理委派 (Progressive Agent Delegation)

```
主 Agent
├── 简单任务：直接执行
├── 复杂搜索：→ Explore Agent
├── 实现任务：→ Implementation Agent
├── 验证需求：→ Verification Agent
└── 后台研究：→ Fork (并行运行)
```

### 6.3 Memoization + Cache Break

```typescript
// 缓存 key 设计
const cacheKey = blake2bHash(staticPrefix + dynamicBoundary)

// 只有 dynamicBoundary 之后的内容变化才会 bust cache
// staticPrefix 可以跨会话复用
```

### 6.4 React for CLI (Ink TUI)

```tsx
// src/main.tsx
<AppState.Provider>
  <ReplLauncher>
    <QueryEngine />
    <ToolExecutor />
    <TUIRenderer />  {/* 基于 Ink 的 React 组件树 */}
  </ReplLauncher>
</AppState.Provider>
```

---

## 七、学习要点

### 7.1 核心文件清单

| 文件 | 职责 | 行数 |
|------|------|------|
| `src/utils/systemPrompt.ts` | Prompt 构建入口 | ~120 行 |
| `src/constants/prompts.ts` | 默认 prompt 定义 | ~914 行 |
| `src/constants/systemPromptSections.ts` | 缓存机制 | ~70 行 |
| `src/tools/*/prompt.ts` | 各工具 prompt | 20-300 行不等 |
| `src/context.ts` | 上下文获取 | - |
| `src/query.ts` | 交互循环引擎 | - |

### 7.2 关键设计原则

1. **分层优先**: 明确 override → coordinator → agent → custom → default 的优先级
2. **缓存友好**: 静态/动态分离，使用 boundary marker
3. **条件注入**: 基于 env/feature flag/会话类型动态调整
4. **工具导向**: 每个工具有独立的 prompt 文件，职责清晰
5. **安全先行**: 风险操作有明确的确认流程和指导
6. **简洁至上**: numeric length anchors (≤25 words between tool calls)

### 7.3 可以借鉴的模式

1. **Section 缓存机制**: 适用于任何需要动态组装大文本的场景
2. **工具偏好指导**: 明确告诉模型"用什么"和"不用什么"
3. **反模式警示**: "Don't peek", "Don't race" 等具体反例
4. **条件化内容**: 根据用户类型/环境动态调整指导
5. **边界标记**: 用特殊标记分隔可缓存/不可缓存内容

---

## 八、实践建议

如果你想设计类似的 prompt 系统：

1. **从分层开始**: 先定义优先级层次，再填充内容
2. **识别静态/动态**: 哪些内容可以缓存，哪些必须每轮重算
3. **模块化**: 每个功能模块独立成函数/文件
4. **具体化**: 避免模糊指导，给出具体例子和反例
5. **测试缓存**: 监控 cache hit rate，优化分块策略
6. **迭代优化**: 根据模型行为调整指导语

