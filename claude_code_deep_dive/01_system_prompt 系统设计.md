# System Prompt 系统设计深度解析

## 一、概述

Claude Code 的 System Prompt 不是静态文本，而是一个**动态组装系统**。这个设计是 Claude Code 编码能力出色的核心原因之一。它通过分层优先级体系、条件化内容注入和缓存优化机制，实现了灵活性、安全性和性能的完美平衡。

---

## 二、核心架构：分层优先级体系

### 2.1 优先级层次结构

```
优先级从高到低:
┌─────────────────────────────────────────────────────────────┐
│ 0. overrideSystemPrompt    - 强制替换所有 prompt            │
│    (用于诊断/特殊模式)                                       │
├─────────────────────────────────────────────────────────────┤
│ 1. Coordinator Mode        - 协调者模式 prompt              │
│    (当 CLAUDE_CODE_COORDINATOR_MODE=true 且无主 agent 时)   │
├─────────────────────────────────────────────────────────────┤
│ 2. Agent System Prompt     - 特定 agent 的指令              │
│    - Proactive 模式：追加到 default                         │
│    - 普通模式：替换 default                                  │
├─────────────────────────────────────────────────────────────┤
│ 3. Custom System Prompt    - 用户通过 --system-prompt 指定  │
├─────────────────────────────────────────────────────────────┤
│ 4. Default System Prompt   - 标准 Claude Code prompt        │
├─────────────────────────────────────────────────────────────┤
│ 5. appendSystemPrompt      - 始终追加到末尾                 │
│    (除了 override 模式外都会添加)                            │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心实现代码分析

**文件**: `src/utils/systemPrompt.ts`

```typescript
export function buildEffectiveSystemPrompt({
  mainThreadAgentDefinition,
  toolUseContext,
  customSystemPrompt,
  defaultSystemPrompt,
  appendSystemPrompt,
  overrideSystemPrompt,
}: {
  mainThreadAgentDefinition: AgentDefinition | undefined
  toolUseContext: Pick<ToolUseContext, 'options'>
  customSystemPrompt: string | undefined
  defaultSystemPrompt: string[]
  appendSystemPrompt: string | undefined
  overrideSystemPrompt?: string | null
}): SystemPrompt {
  
  // === 优先级 0: Override 模式 ===
  // 完全替换所有 prompt，用于诊断或特殊模式
  if (overrideSystemPrompt) {
    return asSystemPrompt([overrideSystemPrompt])
  }
  
  // === 优先级 1: Coordinator 模式 ===
  // 协调整个子代理系统，当没有主 agent 定义时使用
  if (
    feature('COORDINATOR_MODE') &&
    isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE) &&
    !mainThreadAgentDefinition
  ) {
    const { getCoordinatorSystemPrompt } = 
      require('../coordinator/coordinatorMode.js')
    return asSystemPrompt([
      getCoordinatorSystemPrompt(),
      ...(appendSystemPrompt ? [appendSystemPrompt] : []),
    ])
  }

  // === 优先级 2: Agent System Prompt ===
  const agentSystemPrompt = mainThreadAgentDefinition
    ? isBuiltInAgent(mainThreadAgentDefinition)
      ? mainThreadAgentDefinition.getSystemPrompt({
          toolUseContext: { options: toolUseContext.options },
        })
      : mainThreadAgentDefinition.getSystemPrompt()
    : undefined

  // 记录 agent memory 加载事件（用于分析）
  if (mainThreadAgentDefinition?.memory) {
    logEvent('tengu_agent_memory_loaded', {
      agent_type: mainThreadAgentDefinition.agentType,
      scope: mainThreadAgentDefinition.memory,
      source: 'main-thread',
    })
  }

  // === Proactive 模式特殊处理 ===
  // Agent prompt 追加到 default 而非替换
  if (
    agentSystemPrompt &&
    (feature('PROACTIVE') || feature('KAIROS')) &&
    isProactiveActive_SAFE_TO_CALL_ANYWHERE()
  ) {
    return asSystemPrompt([
      ...defaultSystemPrompt,
      `\n# Custom Agent Instructions\n${agentSystemPrompt}`,
      ...(appendSystemPrompt ? [appendSystemPrompt] : []),
    ])
  }

  // === 默认 fallback 逻辑 ===
  return asSystemPrompt([
    ...(agentSystemPrompt
      ? [agentSystemPrompt]
      : customSystemPrompt
        ? [customSystemPrompt]
        : defaultSystemPrompt),
    ...(appendSystemPrompt ? [appendSystemPrompt] : []),
  ])
}
```

### 2.3 设计亮点分析

#### A. 类型安全的设计

```typescript
// src/utils/systemPromptType.ts
export type SystemPrompt = string[]

export function asSystemPrompt(parts: string[]): SystemPrompt {
  return parts
}
```

使用 `string[]` 而非单一字符串的好处：
- 便于分段处理和调试
- 支持增量构建
- 方便测试每个 section

#### B. Feature Flag 驱动的条件编译

```typescript
// 使用 Bun 的 feature flag 进行条件导入
const proactiveModule =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('../proactive/index.js')
    : null

// 安全的运行时检查
function isProactiveActive_SAFE_TO_CALL_ANYWHERE(): boolean {
  return proactiveModule?.isProactiveActive() ?? false
}
```

这种设计的优势：
- **Dead Code Elimination**: 未启用的功能不会打包进最终产物
- **循环依赖避免**: 懒加载避免模块循环引用
- **测试友好**: 可以通过 mock feature flag 进行测试

#### C. 环境变量与 Feature Flag 的双重检查

```typescript
if (
  feature('COORDINATOR_MODE') &&           // 编译时检查
  isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE) &&  // 运行时检查
  !mainThreadAgentDefinition
) {
  // ...
}
```

双重检查的意义：
- Feature Flag 控制功能是否可用
- 环境变量控制功能是否启用
- 业务逻辑条件控制功能是否适用

---

## 三、Default System Prompt 详解

### 3.1 整体结构

**文件**: `src/constants/prompts.ts` (914 行)

Default System Prompt 由多个 section 组成，按功能清晰划分：

```
┌─────────────────────────────────────────────────────────────┐
│ # Intro                                                      │
│ - 身份定义                                                   │
│ - 核心任务说明                                               │
│ - 网络安全警告                                               │
├─────────────────────────────────────────────────────────────┤
│ # System                                                     │
│ - 输出格式说明                                               │
│ - Tool 执行权限                                              │
│ - Hook 机制说明                                              │
│ - Context 压缩说明                                           │
├─────────────────────────────────────────────────────────────┤
│ # Doing tasks                                                │
│ - 软件工程最佳实践                                           │
│ - 代码风格指导                                               │
│ - 反过度工程化原则                                           │
├─────────────────────────────────────────────────────────────┤
│ # Executing actions with care                                │
│ - 风险操作意识                                               │
│ - 确认流程指导                                               │
├─────────────────────────────────────────────────────────────┤
│ # Using your tools                                           │
│ - 工具使用偏好                                               │
│ - 专用工具优先原则                                           │
├─────────────────────────────────────────────────────────────┤
│ # Tone and style                                             │
│ - 输出风格规范                                               │
│ - Emoji 使用限制                                             │
├─────────────────────────────────────────────────────────────┤
│ # Output efficiency                                          │
│ - 简洁性要求                                                 │
│ - Token 预算意识                                             │
├─────────────────────────────────────────────────────────────┤
│ # Session-specific (动态注入)                                │
│ - MCP 服务器状态                                             │
│ - 技能发现                                                   │
│ - 环境信息                                                   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 关键 Section 详细分析

#### A. Intro Section

```typescript
function getSimpleIntroSection(
  outputStyleConfig: OutputStyleConfig | null,
): string {
  return `
You are an interactive agent that helps users ${
    outputStyleConfig !== null 
      ? 'according to your "Output Style" below...' 
      : 'with software engineering tasks.'
  } Use the instructions below and the tools available to you to assist the user.

${CYBER_RISK_INSTRUCTION}
IMPORTANT: You must NEVER generate or guess URLs for the user unless you are 
confident that the URLs are for helping the user with programming. You may use 
URLs provided by the user in their messages or local files.`
}
```

**设计要点**:
- 明确的身份定义："interactive agent"
- 任务范围限定："software engineering tasks"
- 网络安全警告：禁止生成/猜测 URL

#### B. Doing Tasks Section - 软件工程最佳实践

```typescript
function getSimpleDoingTasksSection(): string {
  const codeStyleSubitems = [
    // 1. 反对过度工程化
    `Don't add features, refactor code, or make "improvements" beyond what was asked. 
     A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need 
     extra configurability. Don't add docstrings, comments, or type annotations to 
     code you didn't change. Only add comments where the logic isn't self-evident.`,
    
    // 2. 信任框架，不过度防御
    `Don't add error handling, fallbacks, or validation for scenarios that can't happen. 
     Trust internal code and framework guarantees. Only validate at system boundaries 
     (user input, external APIs). Don't use feature flags or backwards-compatibility 
     shims when you can just change the code.`,
    
    // 3. 避免过早抽象
    `Don't create helpers, utilities, or abstractions for one-time operations. 
     Don't design for hypothetical future requirements. The right amount of complexity 
     is what the task actually requires—no speculative abstractions, but no half-finished 
     implementations either. Three similar lines of code is better than a premature abstraction.`,
    
    // 4. 注释只写 WHY
    `Default to writing no comments. Only add one when the WHY is non-obvious: 
     a hidden constraint, a subtle invariant, a workaround for a specific bug, 
     behavior that would surprise a reader. If removing the comment wouldn't confuse 
     a future reader, don't write it.`,
    
    // 5. 验证完成状态
    `Before reporting a task complete, verify it actually works: run the test, 
     execute the script, check the output. Minimum complexity means no gold-plating, 
     not skipping the finish line.`,
  ]

  // ... 组装完整 section
}
```

**设计思想深度解析**:

1. **最小复杂度原则**: 
   - Bug fix 不需要清理周围代码
   - 简单功能不需要额外配置
   - 三行相似代码优于过早抽象

2. **信任边界明确**:
   - 内部代码和框架保证是可信的
   - 只在系统边界验证（用户输入、外部 API）
   - 不为不可能发生的场景添加错误处理

3. **注释哲学**:
   - 不解释 WHAT（好的标识符已经说明）
   - 只解释 WHY（隐藏约束、微妙不变量、bug 变通方案）
   - 不引用当前任务或调用者（会随时间腐烂）

#### C. Actions Section - 风险操作意识

```typescript
function getActionsSection(): string {
  return `# Executing actions with care

Carefully consider the reversibility and blast radius of actions before taking them. 
When in doubt, ask the user first using the ${ASK_USER_QUESTION_TOOL_NAME} tool.

Examples of risky actions that warrant user confirmation:
- Destructive operations: deleting files/branches, dropping database tables
- Hard-to-reverse operations: force-pushing, git reset --hard
- Actions affecting shared state: pushing code, creating PRs, sending messages
- Uploading content to third-party web tools

When you encounter an obstacle, do not use destructive actions as a shortcut 
to bypass it. For example, if a git commit fails because of a pre-commit hook, 
fix the underlying issue rather than trying to skip the hook.

Follow both the spirit and letter of these instructions - measure twice, cut once.`
}
```

**设计要点**:
- 明确列出高风险操作类别
- 给出具体例子而非抽象描述
- 强调"精神而不仅是字面"遵守
- "Measure twice, cut once" - 经典工程智慧

#### D. Using Your Tools Section - 工具偏好

```typescript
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
- Bash 保留给真正需要 shell 执行的系统命令

---

## 四、条件化内容注入

### 4.1 基于用户类型的条件注入

```typescript
// 内部员工 (ant) vs 外部用户
...(process.env.USER_TYPE === 'ant' ? [
  // 更严格的真实性要求
  `Report outcomes faithfully: if tests fail, say so with the relevant output; 
   if you did not run a verification step, say that rather than implying it succeeded. 
   Never claim "all tests pass" when output shows failures...`,
  
  // 主动提出建议
  `If you notice the user's request is based on a misconception, or spot a bug 
   adjacent to what they asked about, say so. You're a collaborator, not just 
   an executor—users benefit from your judgment, not just your compliance.`,
  
  // 反馈渠道指引
  `If the user reports a bug, slowness, or unexpected behavior with Claude Code 
   itself, recommend the appropriate slash command: /issue for model-related 
   problems, or /share to upload the full session transcript...`,
] : []),
```

### 4.2 基于 Feature Flag 的条件注入

```typescript
// Token Budget 功能
...(feature('TOKEN_BUDGET') ? [
  systemPromptSection('token_budget', () =>
    'When the user specifies a token target, your output token count will be shown. ' +
    'Try to stay within the target while still being helpful.'
  )
] : []),

// Skill Search 功能
...(skillSearchFeatureCheck?.isSkillSearchEnabled() ? [
  systemPromptSection('skill_discovery', () =>
    `Use ${DISCOVER_SKILLS_TOOL_NAME} to find relevant skills for complex tasks.`
  )
] : []),
```

### 4.3 基于会话类型的条件注入

```typescript
// 非交互式会话（如 CI/CD）
getIsNonInteractiveSession()
  ? null
  : `If you need the user to run a shell command themselves, suggest '! <command>' 
     syntax to let them copy and run it easily.`,

// Undercover 模式（内部测试）
process.env.USER_TYPE === 'ant' && isUndercover()
  ? getUndercoverInstructions()
  : '',
```

---

## 五、设计模式总结

### 5.1 函数式组合

```typescript
// 每个 section 都是纯函数
function getSimpleIntroSection(config): string { ... }
function getSimpleSystemSection(): string { ... }
function getSimpleDoingTasksSection(): string { ... }

// 通过数组展开组合
return [
  getSimpleIntroSection(outputStyleConfig),
  getSimpleSystemSection(),
  getSimpleDoingTasksSection(),
  // ...
].filter(s => s !== null).join('\n')
```

**优势**:
- 每个函数可独立测试
- 易于理解和维护
- 支持条件化组合

### 5.2 辅助函数复用

```typescript
// 统一的列表格式化
export function prependBullets(items: Array<string | string[]>): string[] {
  return items.flatMap(item =>
    Array.isArray(item)
      ? item.map(subitem => `  - ${subitem}`)
      : [` - ${item}`],
  )
}

// 使用示例
const items = [
  'Main point',
  ['Sub-point 1', 'Sub-point 2'],
  'Another main point',
]
// 输出:
//  - Main point
//    - Sub-point 1
//    - Sub-point 2
//  - Another main point
```

### 5.3 常量提取

```typescript
// 工具名称集中管理
import { FILE_WRITE_TOOL_NAME } from '../tools/FileWriteTool/prompt.js'
import { FILE_READ_TOOL_NAME } from '../tools/FileReadTool/prompt.js'
import { FILE_EDIT_TOOL_NAME } from '../tools/FileEditTool/constants.js'

// 在 prompt 中使用模板字符串
`To edit files use ${FILE_EDIT_TOOL_NAME} instead of sed or awk`
```

**优势**:
- 工具改名时只需更新一处
- 避免硬编码字符串错误
- 支持 IDE 重构

---

## 六、性能优化考虑

### 6.1 懒加载与条件导入

```typescript
// 死代码消除：条件导入
/* eslint-disable @typescript-eslint/no-require-imports */
const getCachedMCConfigForFRC = feature('CACHED_MICROCOMPACT')
  ? (require('../services/compact/cachedMCConfig.js') as typeof import('../services/compact/cachedMCConfig.js'))
    .getCachedMCConfig
  : null

const briefToolModule = feature('KAIROS') || feature('KAIROS_BRIEF')
  ? (require('../tools/BriefTool/BriefTool.js') as typeof import('../tools/BriefTool/BriefTool.js'))
  : null
/* eslint-enable @typescript-eslint/no-require-imports */
```

### 6.2 缓存感知的内容组织

```typescript
// 使用 boundary marker 分隔可缓存/不可缓存内容
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = 
  '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'

return [
  // --- 静态内容 (可全局缓存) ---
  getSimpleIntroSection(outputStyleConfig),
  getSimpleSystemSection(),
  getSimpleDoingTasksSection(),
  getActionsSection(),
  getUsingYourToolsSection(enabledTools),
  
  // === 边界标记 ===
  ...(shouldUseGlobalCacheScope() ? [SYSTEM_PROMPT_DYNAMIC_BOUNDARY] : []),
  
  // --- 动态内容 (每轮重算) ---
  ...resolvedDynamicSections,
].filter(s => s !== null)
```

---

## 七、调试与监控

### 7.1 Analytics 事件记录

```typescript
// 记录 agent memory 加载事件
if (mainThreadAgentDefinition?.memory) {
  logEvent('tengu_agent_memory_loaded', {
    agent_type: mainThreadAgentDefinition.agentType,
    scope: mainThreadAgentDefinition.memory,
    source: 'main-thread',
  })
}
```

### 7.2 调试日志

```typescript
// 在关键节点记录调试信息
logForDebugging('buildEffectiveSystemPrompt', {
  hasAgent: !!mainThreadAgentDefinition,
  isCoordinator: feature('COORDINATOR_MODE'),
  isProactive: isProactiveActive_SAFE_TO_CALL_ANYWHERE(),
})
```

---

## 八、最佳实践总结

### 8.1 内容设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| 具体化 | 避免模糊指导，给出具体例子 | "Use FileEditTool instead of sed" |
| 反模式警示 | 明确告知不应该做什么 | "Don't peek", "Don't race" |
| 解释原因 | 不仅说怎么做，还要说为什么 | "allows user to better understand" |
| 分级指导 | 从一般到特殊，层次分明 | Intro → System → Doing tasks → Actions |

### 8.2 代码组织原则

| 原则 | 说明 | 实现方式 |
|------|------|----------|
| 单一职责 | 每个函数只做一件事 | 一个 section 一个函数 |
| 纯函数 | 无副作用，便于测试 | 输入参数决定输出 |
| 类型安全 | 使用 TypeScript 类型系统 | `SystemPrompt = string[]` |
| 条件编译 | Feature Flag 控制功能 | `feature('XXX')` |

### 8.3 性能优化原则

| 原则 | 说明 | 实现方式 |
|------|------|----------|
| 懒加载 | 按需加载模块 | `require()` 在函数内调用 |
| 缓存友好 | 静态/动态分离 | Boundary marker |
| 死代码消除 | 未启用功能不打包 | Feature Flag + 条件导入 |

---

## 九、可以借鉴的设计模式

### 9.1 优先级链模式

适用于任何需要多层配置覆盖的场景：

```typescript
// 通用优先级链模式
function resolveWithPriority<T>(...sources: (T | null | undefined)[]): T {
  for (const source of sources) {
    if (source !== null && source !== undefined) {
      return source
    }
  }
  throw new Error('No valid source found')
}

// 使用示例
const effectivePrompt = resolveWithPriority(
  overridePrompt,
  coordinatorPrompt,
  agentPrompt,
  customPrompt,
  defaultPrompt
)
```

### 9.2 Section 组合模式

适用于动态组装大文本的场景：

```typescript
type Section = {
  name: string
  compute: () => string | null
  cacheable: boolean
}

function assembleDocument(sections: Section[]): string {
  return sections
    .map(s => s.compute())
    .filter(Boolean)
    .join('\n\n')
}
```

### 9.3 条件注入模式

适用于基于上下文动态调整内容的场景：

```typescript
function injectConditionally<T>(
  condition: boolean,
  factory: () => T,
  fallback: T | null = null
): T | null {
  return condition ? factory() : fallback
}

// 使用示例
const content = [
  baseContent,
  injectConditionally(isAdmin, () => adminSection),
  injectConditionally(hasFeature, () => featureSection),
].filter(Boolean)
```

---

## 十、学习资源

### 10.1 核心文件

- `src/utils/systemPrompt.ts` - Prompt 构建入口 (~120 行)
- `src/constants/prompts.ts` - 默认 prompt 定义 (~914 行)
- `src/utils/systemPromptType.ts` - 类型定义

### 10.2 相关文件

- `src/coordinator/coordinatorMode.ts` - 协调者模式
- `src/tools/AgentTool/prompt.ts` - Agent 工具 prompt
- `src/bootstrap/state.js` - 状态管理

### 10.3 延伸阅读

- [Anthropic API Documentation](https://docs.anthropic.com/)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [System Design Patterns for LLM Applications](https://github.com/)

---

*本文档深入分析了 Claude Code 的 System Prompt 设计，揭示了其背后的工程智慧。理解并应用这些设计模式，可以帮助你构建更强大的 LLM 应用系统。*
