# 08_prompt_content 内容设计.md

# Claude Code Prompt 内容设计深度解析

## 一、概述

Claude Code 的 prompt 内容设计是其编码能力卓越的核心秘密之一。本项目展示了如何通过精心设计的 prompt 结构、条件注入机制和分层组装策略，实现高度灵活且高效的 agent 行为控制。

本文档将深入分析：
- System Prompt 的内容结构和组装逻辑
- 条件注入机制的实现原理
- 动态/静态内容的分离策略
- 工具 prompt 的设计模式
- 特殊场景的 prompt 变体处理

---

## 二、System Prompt 内容结构

### 2.1 核心架构

Claude Code 的 system prompt 采用**分层组装**策略，由多个独立模块动态拼接而成：

```typescript
// src/constants/prompts.ts
export async function getSystemPrompt(
  tools: Tools,
  mainLoopModel: string,
  additionalWorkingDirectories: string[],
  mcpClients: MCPServerConnection[],
): Promise<string[]> {
  // 1. 获取基础系统 prompt
  const baseSections = await buildBaseSections(...)
  
  // 2. 添加工具描述
  const toolDescriptions = await buildToolDescriptions(tools, ...)
  
  // 3. 添加 MCP 指令
  const mcpInstructions = getMcpInstructionsSection(mcpClients)
  
  // 4. 添加 Memory 指令
  const memoryPrompt = await loadMemoryPrompt(...)
  
  // 5. 添加 Coordinator 模式指令
  const coordinatorSections = buildCoordinatorSections(...)
  
  // 6. 组装并添加 Boundary Marker
  return assembleWithBoundaryMarker([
    ...baseSections,
    ...toolDescriptions,
    ...mcpInstructions,
    ...memoryPrompt,
    ...coordinatorSections,
  ])
}
```

### 2.2 标准内容模块

| 模块名称 | 文件位置 | 功能描述 | 缓存策略 |
|----------|----------|----------|----------|
| **Intro Section** | `prompts.ts:getSimpleIntroSection()` | 开场白、核心职责定义、URL 限制 | Global |
| **System Section** | `prompts.ts:getSimpleSystemSection()` | 工具执行规则、Permission Mode 说明 | Global |
| **Doing Tasks Section** | `prompts.ts:getSimpleDoingTasksSection()` | 任务执行最佳实践、代码风格指南 | Global |
| **Command Rules Section** | `prompts.ts:getCommandRulesSection()` | Slash Command 使用规则 | Global |
| **Model Override Section** | `prompts.ts:getAntModelOverrideSection()` | Ant 内部模型覆盖配置 | Dynamic |
| **Language Section** | `prompts.ts:getLanguageSection()` | 多语言支持配置 | Dynamic |
| **Output Style Section** | `prompts.ts:getOutputStyleSection()` | 输出风格定制 | Dynamic |
| **MCP Instructions Section** | `prompts.ts:getMcpInstructionsSection()` | MCP 服务器连接和使用说明 | Delta |
| **Memory Section** | `memdir.ts:buildMemoryLines()` | 记忆系统行为指令 | Dynamic |
| **Coordinator Section** | `coordinatorMode.ts` | Coordinator 模式工作流指令 | Dynamic |
| **Tool Descriptions** | `tools/*/prompt.ts` | 各工具的详细描述和使用指南 | Global + Delta |

### 2.3 内容组装流程

```
┌─────────────────────────────────────────────────────────────┐
│                    System Prompt Assembly                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────┐                                       │
│  │  Static Sections │ ←─── Scope: global, TTL: 5min         │
│  │  (Cross-Org Cache)│                                      │
│  │  - Intro         │                                       │
│  │  - System        │                                       │
│  │  - Doing Tasks   │                                       │
│  │  - Command Rules │                                       │
│  │  - Tool Base     │                                       │
│  └────────┬─────────┘                                       │
│           │                                                  │
│           ▼                                                  │
│  ┌──────────────────┐                                       │
│  │  DYNAMIC_BOUNDARY│ ←─── SYSTEM_PROMPT_DYNAMIC_BOUNDARY   │
│  │     MARKER       │                                       │
│  └────────┬─────────┘                                       │
│           │                                                  │
│           ▼                                                  │
│  ┌──────────────────┐                                       │
│  │ Dynamic Sections │ ←─── Scope: org, TTL: 1h              │
│  │  - Model Override│                                       │
│  │  - Language      │                                       │
│  │  - Output Style  │                                       │
│  │  - MCP Instr     │ (via Delta mechanism)                 │
│  │  - Memory        │                                       │
│  │  - Coordinator   │                                       │
│  └──────────────────┘                                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 三、条件注入机制

### 3.1 条件注入的类型

Claude Code 实现了多种条件注入策略，根据运行时状态动态调整 prompt 内容：

#### 3.1.1 Feature Flag 驱动的条件注入

```typescript
// src/constants/prompts.ts
const proactiveModule = feature('PROACTIVE') || feature('KAIROS')
  ? require('../proactive/index.js')
  : null

const BRIEF_PROACTIVE_SECTION = feature('KAIROS') || feature('KAIROS_BRIEF')
  ? require('../tools/BriefTool/prompt.js').BRIEF_PROACTIVE_SECTION
  : null

const DISCOVER_SKILLS_TOOL_NAME = feature('EXPERIMENTAL_SKILL_SEARCH')
  ? require('../tools/DiscoverSkillsTool/prompt.js').DISCOVER_SKILLS_TOOL_NAME
  : null
```

**设计要点**：
- 使用 `feature()` 函数进行运行时特性检查
- 条件导入模块，避免未启用特性的代码打包进 bundle
- 注释标记 `Dead code elimination` 提示构建系统优化

#### 3.1.2 用户类型驱动的条件注入

```typescript
// src/constants/prompts.ts
function getAntModelOverrideSection(): string | null {
  if (process.env.USER_TYPE !== 'ant') return null
  if (isUndercover()) return null
  return getAntModelOverrideConfig()?.defaultSystemPromptSuffix || null
}
```

**应用场景**：
- Anthropic 内部员工特殊配置
- Undercover 模式（隐私保护）下的内容隐藏

#### 3.1.3 环境状态驱动的条件注入

```typescript
// src/constants/prompts.ts
function getLanguageSection(languagePreference: string | undefined): string | null {
  if (!languagePreference) return null
  return `# Language\nAlways respond in ${languagePreference}. ...`
}

function getOutputStyleSection(outputStyleConfig: OutputStyleConfig | null): string | null {
  if (outputStyleConfig === null) return null
  return `# Output Style: ${outputStyleConfig.name}\n${outputStyleConfig.prompt}`
}
```

#### 3.1.4 工具可用性驱动的条件注入

```typescript
// src/constants/prompts.ts
import { hasEmbeddedSearchTools } from '../utils/embeddedTools.js'

// 仅在无嵌入式搜索工具时添加 Glob/Grep 工具描述
if (!hasEmbeddedSearchTools) {
  sections.push(getGlobGrepSection())
}
```

### 3.2 条件注入的优先级体系

```
优先级从高到低：
1. Override Sections（强制覆盖）
   └── 来自环境变量或命令行参数
   
2. Coordinator Sections（协调器模式）
   └── 当启用 coordinator mode 时注入
   
3. Agent-Specific Sections（代理特定）
   └── 根据当前激活的 agent 类型注入
   
4. Custom Sections（用户定制）
   └── 来自 CLAUDE.md 或 settings.json
   
5. Default Sections（默认）
   └── 标准系统 prompt 模块
   
6. Append Sections（追加）
   └── 通过 appendSystemPrompt 参数追加
```

---

## 四、动态/静态内容分离

### 4.1 Boundary Marker 机制

Claude Code 使用特殊的 boundary marker 来分隔静态和动态内容：

```typescript
// src/constants/prompts.ts
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'

// 在 assembly 时使用
const assembledPrompt = [
  ...staticSections,      // 可全局缓存
  SYSTEM_PROMPT_DYNAMIC_BOUNDARY,  // 边界标记
  ...dynamicSections,     // 仅 org 级缓存
]
```

### 4.2 静态内容特征

**可全局缓存（scope: global）**：
- 不依赖用户身份的内容
- 不依赖会话状态的内容
- 不依赖工作目录的内容
- 工具的基础描述（不含动态列表）

**示例**：
```typescript
// 静态：工具的基础行为描述
const BASH_TOOL_BASE_DESCRIPTION = `
## Bash

Run commands in the shell (bash on Linux/macOS, PowerShell on Windows).

### When to Use
- Running system commands
- Installing packages
- Building projects
- Running tests
`
```

### 4.3 动态内容特征

**仅 Org 级缓存（scope: org）**：
- 依赖用户配置的内容
- 依赖工作目录的内容
- 依赖 MCP 连接状态的内容
- 包含动态工具列表的内容

**示例**：
```typescript
// 动态：MCP 工具列表（随连接变化）
function getMcpInstructions(mcpClients: MCPServerConnection[]): string {
  const servers = mcpClients.map(c => c.server.name)
  const resources = mcpClients.flatMap(c => 
    c.resources.map(r => `${r.name}: ${r.description}`)
  )
  
  return `
## MCP Servers Connected

${servers.join('\n')}

### Available Resources
${resources.join('\n')}
`
}
```

### 4.4 Delta 传递机制

对于高频变化的动态内容，Claude Code 使用 Delta 机制避免 bust prompt cache：

```typescript
// src/utils/mcpInstructionsDelta.ts
export function isMcpInstructionsDeltaEnabled(): boolean {
  return feature('MCP_INSTRUCTIONS_DELTA')
}

// Delta 通过 attachment 传递而非 system prompt
const mcpDeltaAttachment = {
  type: 'mcp_instructions_delta',
  content: changedInstructions,
}
```

**优势**：
- System prompt 保持不变 → cache hit 率提升
- Delta 内容通过 message attachment 传递
- 模型仍能获取最新信息

---

## 五、工具 Prompt 设计模式

### 5.1 工具 Prompt 的标准结构

每个工具的 prompt 文件遵循统一的结构模板：

```typescript
// src/tools/FileReadTool/prompt.ts
export const FILE_READ_TOOL_NAME = 'Read'

export const FILE_READ_TOOL_DESCRIPTION = `
## Read

Read the contents of a file.

### When to Use
- Reading configuration files
- Examining source code
- Checking log files
- Reviewing documentation

### Parameters
- path: The path to the file to read
- offset: Optional line offset for large files
- limit: Optional line limit for large files

### Examples

<example>
<tool_use>
<name>Read</name>
<arguments>
{"path": "src/index.ts"}
</arguments>
</tool_use>
</example>

### Notes
- For large files, use offset and limit to read in chunks
- Binary files will be detected and handled appropriately
- Symlinks are followed automatically
`
```

### 5.2 工具 Prompt 的分类

| 分类 | 工具示例 | Prompt 特点 |
|------|----------|-------------|
| **文件操作类** | Read, Write, Edit, Glob, Grep | 强调路径处理、大文件分块 |
| **命令执行类** | Bash, PowerShell | 强调安全性、超时控制 |
| **任务管理类** | TaskCreate, TaskUpdate, TodoWrite | 强调任务层级、状态追踪 |
| **代理协作类** | Agent, SendMessage | 强调 fork 机制、上下文继承 |
| **网络请求类** | WebFetch, WebSearch | 强调 URL 验证、内容过滤 |
| **MCP 集成类** | MCP, ListMcpResources, ReadMcpResource | 强调服务器发现、资源访问 |
| **辅助工具类** | Sleep, Config, Skill | 强调特殊用途说明 |

### 5.3 工具 Prompt 的安全指导

Claude Code 的工具 prompt 采用**指导性安全**而非简单禁止：

```typescript
// ❌ 不好的做法（简单禁止）
"Never run destructive commands"

// ✅ 好的做法（详细指导）
`### Safety Guidelines

Before running any command:
1. Verify the command won't modify or delete important files
2. For commands that modify the filesystem, explain the changes to the user first
3. Use dry-run flags when available (e.g., --dry-run, -n)
4. For rm commands, always confirm the path is correct
5. Avoid running commands with sudo unless explicitly requested

### Dangerous Patterns to Avoid

- \`rm -rf /\` or similar recursive deletions from root
- \`chmod -R 777\` on sensitive directories
- Commands that could expose credentials
- Network commands that could trigger security alerts
`
```

### 5.4 工具组合的协同指导

```typescript
// src/constants/prompts.ts
function getCommandRulesSection(): string {
  return `
## Command and Tool Coordination

### Recommended Workflows

1. **File Modification Workflow**
   - Use Glob to find relevant files
   - Use Read to examine current contents
   - Use Edit for small changes, Write for complete rewrites
   - Use Bash to run tests and verify changes

2. **Code Search Workflow**
   - Use Grep for pattern-based searches
   - Use Glob for filename-based searches
   - Combine results to identify all relevant locations

3. **Task Management Workflow**
   - Use TaskCreate at the start of complex work
   - Use TodoWrite to track subtasks
   - Update task status as work progresses
   - Use TaskUpdate to reflect scope changes
`
}
```

---

## 六、特殊场景的 Prompt 变体

### 6.1 Coordinator 模式变体

当启用 Coordinator 模式时，system prompt 会注入额外的工作流指导：

```typescript
// src/coordinator/coordinatorMode.ts
export function buildCoordinatorSections(mode: CoordinatorMode): string[] {
  switch (mode) {
    case 'research':
      return [getResearchCoordinatorSection()]
    case 'synthesis':
      return [getSynthesisCoordinatorSection()]
    case 'implementation':
      return [getImplementationCoordinatorSection()]
    case 'verification':
      return [getVerificationCoordinatorSection()]
    default:
      return []
  }
}

function getResearchCoordinatorSection(): string {
  return `
# Coordinator Mode: Research

In this mode, your primary objective is to gather information and understand the problem space.

## Expected Behaviors
1. Ask clarifying questions to understand requirements
2. Explore the codebase structure thoroughly
3. Identify relevant files and dependencies
4. Document findings in a structured format
5. Propose multiple solution approaches before implementation

## Tool Usage Priority
- High: Read, Glob, Grep, TaskList
- Medium: Bash (for exploration only)
- Low: Write, Edit (defer implementation)
`
}
```

### 6.2 Compact 模式变体

当触发 auto-compact 时，会使用特殊的 compact prompt：

```typescript
// src/services/compact/prompt.ts
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn — you will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.
`

const BASE_COMPACT_PROMPT = `
Your task is to create a detailed summary of the conversation so far...

[详细的 summary 格式要求]
`
```

### 6.3 Security Review 变体

安全审查命令使用专门的 prompt 模板：

```typescript
// src/commands/security-review.ts
const SECURITY_REVIEW_MARKDOWN = `---
allowed-tools: Bash(git diff:*), Bash(git status:*), Bash(git log:*), ...
description: Complete a security review of the pending changes on the current branch
---

You are a senior security engineer conducting a focused security review...

## CRITICAL INSTRUCTIONS
1. MINIMIZE FALSE POSITIVES: Only flag issues where you're >80% confident
2. AVOID NOISE: Skip theoretical issues, style concerns
3. FOCUS ON IMPACT: Prioritize vulnerabilities with real exploitation potential

## ANALYSIS METHODOLOGY
Phase 1 - Repository Context Research
Phase 2 - Comparative Analysis  
Phase 3 - Vulnerability Assessment

## REQUIRED OUTPUT FORMAT
[详细的漏洞报告格式]
`
```

### 6.4 Fork Subagent 变体

Fork 子代理继承父代理的 prompt，但添加特殊标识：

```typescript
// src/tools/AgentTool/forkSubagent.ts
export function buildForkAgentSystemPrompt(parentPrompt: string[]): string[] {
  return [
    ...parentPrompt,
    `
# Fork Subagent Context

You are a forked subagent created to handle a specific subtask.

## Inheritance
- You inherit all tools and capabilities from the parent agent
- You inherit the parent's conversation context up to the fork point
- You share the parent's prompt cache for efficiency

## Constraints
- Focus only on the assigned subtask
- Report results back to the parent agent via the Agent tool
- Do not attempt tasks outside your scope
`
  ]
}
```

---

## 七、Prompt 内容优化技巧

### 7.1 结构化格式

Claude Code 大量使用 XML-like 标签和 Markdown 结构：

```markdown
# Section Title

Brief introduction paragraph.

## Subsection

- Bullet point 1
- Bullet point 2

### Examples

<example>
<tool_use>
<name>ToolName</name>
<arguments>{"key": "value"}</arguments>
</tool_use>
</example>

### Notes

Important considerations and edge cases.
```

### 7.2 明确的优先级指示

```markdown
**CRITICAL**: This instruction must always be followed.

**IMPORTANT**: This instruction should be followed in most cases.

**NOTE**: Additional context or information.
```

### 7.3 反模式警示

```markdown
### Common Mistakes to Avoid

❌ Don't: Call tools without explaining the purpose
✅ Do: Explain what you're doing before each tool call

❌ Don't: Make assumptions about file contents
✅ Do: Read files before modifying them

❌ Don't: Run destructive commands without confirmation
✅ Do: Use dry-run flags and confirm with the user
```

### 7.4 思维链引导

```markdown
### Before Responding

Take a moment to think through:
1. What is the user's actual goal?
2. What information do I need to gather first?
3. What tools are most appropriate for this task?
4. Are there any safety concerns to consider?
5. How will I verify the results?
```

---

## 八、性能优化策略

### 8.1 Token 效率优化

```typescript
// 使用缩写和紧凑格式
// ❌ 冗长
"The user should be aware that when they are using the Read tool..."

// ✅ 简洁
"Read tool usage: Specify path, optional offset/limit for large files."
```

### 8.2 重复内容消除

```typescript
// 共享常量避免重复
const SHARED_SAFETY_GUIDELINES = `
### Safety Guidelines
[共同的安全指导内容]
`

// 在多个工具 prompt 中引用
export const BASH_TOOL_DESCRIPTION = `
...
${SHARED_SAFETY_GUIDELINES}
`

export const POWERSHELL_TOOL_DESCRIPTION = `
...
${SHARED_SAFETY_GUIDELINES}
`
```

### 8.3 懒加载策略

```typescript
// 仅在需要时加载大型 prompt 模块
let cachedPrompt: string | null = null

export async function getLargePrompt(): Promise<string> {
  if (!cachedPrompt) {
    const module = await import('./largePromptModule.js')
    cachedPrompt = module.buildPrompt()
  }
  return cachedPrompt
}
```

---

## 九、调试和测试

### 9.1 Prompt Dump 功能

```typescript
// src/services/api/dumpPrompts.ts
export function createDumpPromptsFetch(): (params: DumpParams) => void {
  return (params) => {
    const dumpPath = join(getClaudeTempDir(), 'prompt-dump.json')
    writeFileSync(dumpPath, JSON.stringify(params, null, 2))
    logForDebugging(`Prompt dumped to ${dumpPath}`)
  }
}
```

### 9.2 Cache Break 检测

```typescript
// src/services/api/promptCacheBreakDetection.ts
export function detectCacheBreak(currentState: CurrentState, previousState: PreviousState): PendingChanges {
  return {
    systemPromptChanged: currentState.systemHash !== previousState.systemHash,
    toolSchemasChanged: currentState.toolsHash !== previousState.toolsHash,
    modelChanged: currentState.model !== previousState.model,
    // ... 其他检测
  }
}
```

---

## 十、最佳实践总结

### 10.1 设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| **单一职责** | 每个 prompt 模块只负责一个功能 | `getLanguageSection` 只处理语言设置 |
| **条件注入** | 根据运行时状态动态调整 | Feature flag 驱动的模块加载 |
| **静态/动态分离** | 明确区分可缓存和不可缓存内容 | Boundary Marker 分隔 |
| **指导性安全** | 详细指导而非简单禁止 | 安全使用指南代替"Don't" |
| **结构化格式** | 统一的格式便于模型理解 | XML-like 标签 + Markdown |

### 10.2 反模式清单

| 反模式 | 问题 | 替代方案 |
|--------|------|----------|
| 硬编码长文本 | 难以维护和翻译 | 提取到独立模块 |
| 过度嵌套条件 | 逻辑复杂难调试 | 使用策略模式 |
| 忽略 token 成本 | 浪费资源和金钱 | 精简冗余内容 |
| 缺乏版本控制 | 变更难以追踪 | 添加版本标识 |
| 混合关注点 | 职责不清 | 按功能拆分模块 |

### 10.3 可复用经验

1. **模块化设计**：将 prompt 拆分为独立可测试的模块
2. **类型安全**：使用 TypeScript 类型确保 prompt 结构正确
3. **特性开关**：使用 feature flag 控制新功能 rollout
4. **缓存友好**：设计时考虑 prompt cache 命中率
5. **渐进增强**：基础功能 + 可选增强模块

---

## 十一、延伸阅读

### 11.1 相关源码文件

- `src/constants/prompts.ts` - 主 system prompt 组装逻辑
- `src/constants/systemPromptSections.ts` - Section 缓存管理
- `src/tools/*/prompt.ts` - 各工具 prompt 定义
- `src/services/compact/prompt.ts` - Compact 模式 prompt
- `src/commands/security-review.ts` - 安全审查 prompt
- `src/coordinator/coordinatorMode.ts` - Coordinator 模式 prompt

### 11.2 相关设计文档

- [01_system_prompt 系统设计.md](./01_system_prompt 系统设计.md) - 分层优先级体系
- [02_prompt_cache 缓存机制.md](./02_prompt_cache 缓存机制.md) - Cache 分块策略
- [04_tool_system 工具系统.md](./04_tool_system 工具系统.md) - 工具 orchestration

---

*本文档基于 Claude Code 项目源码分析生成，旨在帮助开发者深入理解 prompt 内容设计的最佳实践。*
