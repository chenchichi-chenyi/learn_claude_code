# 工具系统设计深度解析

## 一、概述

Claude Code 的工具系统是其编码能力出色的核心原因之一。通过为每个工具设计专门的 prompt，明确指导模型如何正确、安全地使用工具，实现了：

- **工具偏好引导**: 明确告知模型优先使用专用工具而非通用命令
- **安全约束**: 内置安全检查和风险操作确认流程
- **最佳实践**: 将工程最佳实践编码到工具使用中
- **错误预防**: 提前告知常见错误场景及解决方案

---

## 二、工具系统架构

### 2.1 工具目录结构

```
src/tools/
├── AgentTool/           # 多代理协作工具
│   ├── prompt.ts        # Agent 工具 prompt
│   ├── AgentTool.tsx    # 工具实现
│   └── ...
├── BashTool/            # Shell 命令执行
│   ├── prompt.ts        # Bash 工具 prompt (21KB)
│   ├── bashSecurity.ts  # 安全检查 (102KB)
│   ├── bashPermissions.ts # 权限管理 (98KB)
│   └── ...
├── FileEditTool/        # 文件编辑
│   ├── prompt.ts
│   └── ...
├── FileReadTool/        # 文件读取
├── FileWriteTool/       # 文件写入
├── GlobTool/            # 文件搜索
├── GrepTool/            # 内容搜索
├── TodoWriteTool/       # 任务管理
├── TaskCreateTool/      # 子任务创建
└── ... (44 个工具)
```

### 2.2 工具分类

| 类别 | 工具 | 职责 |
|------|------|------|
| 文件操作 | FileRead, FileEdit, FileWrite | 读写编辑文件 |
| 搜索工具 | Glob, Grep | 文件和内容搜索 |
| 命令执行 | Bash, PowerShell | Shell 命令执行 |
| 代理工具 | Agent, SendMessage | 多代理协作 |
| 任务管理 | TodoWrite, TaskCreate | 任务分解跟踪 |
| 网络工具 | WebFetch, WebSearch | 网络资源访问 |
| MCP 工具 | ListMcpResources, ReadMcpResource | MCP 协议集成 |

---

## 三、Tool-Specific Prompt 设计

### 3.1 通用设计模式

每个工具的 prompt 都遵循统一的设计模式：

```typescript
// 标准模板
export function getToolDescription(): string {
  return `
# ${ToolName}

## Purpose
[工具的用途和适用场景]

## Usage
[如何使用，包括前置条件]

## Best Practices
[最佳实践指导]

## Common Pitfalls
[常见错误及避免方法]

## Examples
[使用示例]
`
}
```

### 3.2 FileEditTool 示例

**文件**: `src/tools/FileEditTool/prompt.ts`

```typescript
export function getEditToolDescription(): string {
  return `Performs exact string replacements in files.

Usage:
- You must use ${FILE_READ_TOOL_NAME} at least once before editing.
  [前置条件：必须先读取文件]
  
- Preserve exact indentation (tabs/spaces) as it appears AFTER line number prefix.
  [格式要求：保持精确缩进]
  
- ALWAYS prefer editing existing files. NEVER write new files unless required.
  [最佳实践：优先编辑而非新建]
  
- The edit will FAIL if old_string is not unique. Provide more context or use replace_all.
  [错误预防：确保字符串唯一性]
  
- Use replace_all for replacing across the file (e.g., renaming variables).
  [特殊场景：批量替换]

Examples:
<example>
// Before editing, read the file first
${FILE_READ_TOOL_NAME}({ path: "src/example.ts" })

// Then edit with sufficient context
${FILE_EDIT_TOOL_NAME}({
  path: "src/example.ts",
  old_string: "function oldName() {\\n  return 1\\n}",
  new_string: "function newName() {\\n  return 2\\n}"
})
</example>
`
}
```

**设计要点分析**:

1. **前置条件明确**: "必须先读取文件" - 防止盲目编辑
2. **格式细节**: "保持精确缩进" - 避免破坏代码格式
3. **优先级指导**: "优先编辑而非新建" - 防止文件膨胀
4. **失败场景**: "字符串不唯一会失败" - 提前告知
5. **解决方案**: "提供更多上下文或使用 replace_all" - 给出解决方法

### 3.3 BashTool 示例（重点分析）

**文件**: `src/tools/BashTool/prompt.ts` (21KB)

BashTool 的 prompt 最为复杂，包含多个重要部分：

#### A. 工具偏好指导

```typescript
function getSimplePrompt(): string {
  const toolPreferenceItems = [
    // 明确禁止用 Bash 做有专用工具的事
    `Do NOT use Bash to run commands when a relevant dedicated tool is provided.`,
    
    // 给出具体替代方案
    `File search: Use ${GLOB_TOOL_NAME} (NOT find or ls)`,
    `Content search: Use ${GREP_TOOL_NAME} (NOT grep or rg)`,
    `Read files: Use ${FILE_READ_TOOL_NAME} (NOT cat/head/tail)`,
    `Edit files: Use ${FILE_EDIT_TOOL_NAME} (NOT sed/awk)`,
    `Write files: Use ${FILE_WRITE_TOOL_NAME} (NOT echo >/cat <<EOF)`,
    
    // 解释原因
    `Communication: Output text directly (NOT echo/printf)`,
    
    // Bash 的正确用途
    `Use Bash for:`,
    [
      `System commands (git, npm, docker, etc.)`,
      `Running scripts and programs`,
      `Pipelines and redirections`,
      `File operations (cp, mv, rm) when no dedicated tool exists`,
    ],
  ]
}
```

**设计思想**:
- 明确禁止项 + 替代方案 + 原因解释
- 正面清单（Bash 的正确用途）与负面清单结合
- 具体工具名称而非抽象描述

#### B. Git 操作完整流程

```typescript
function getCommitAndPRInstructions(): string {
  return `# Committing changes with git

Only create commits when requested by the user. If unclear, ask first.

## Git Safety Protocol

NEVER update the git config
NEVER run destructive git commands (push --force, reset --hard, checkout ., restore ., clean -f, branch -D) 
  unless the user explicitly requests these actions.
NEVER skip hooks (--no-verify, --no-gpg-sign, etc) unless the user explicitly requests it
NEVER run force push to main/master, warn the user if they request it
CRITICAL: Always create NEW commits rather than amending...
When staging files, prefer adding specific files by name rather than using "git add -A"...
NEVER commit changes unless the user explicitly asks you to.

## Step-by-step process

1. Run the following bash commands in parallel:
   - git status --short (see untracked files)
   - git diff (see staged and unstaged changes)
   - git log --oneline -5 (see recent commit messages)

2. Analyze all staged changes and draft a commit message:
   - Summarize the nature of the changes
   - Do not commit files that likely contain secrets (.env, credentials.json)
   - Draft a concise (1-2 sentences) commit message focusing on "why"

3. Run the following commands in parallel:
   - Add relevant untracked files
   - Create the commit with proper message
   - Run git status after commit completes

4. If the commit fails due to pre-commit hook: fix the issue and create a NEW commit
`
}
```

**设计亮点**:
- 完整的步骤分解（1, 2, 3, 4）
- 并行执行指导（"in parallel"）
- 安全协议前置（"Git Safety Protocol"）
- 具体例子（.env, credentials.json）
- 失败处理（pre-commit hook 失败怎么办）

#### C. 沙箱限制说明

```typescript
function getSimpleSandboxSection(): string {
  if (!SandboxManager.isSandboxingEnabled()) {
    return ''
  }

  return `## Command sandbox

By default, your command will be run in a sandbox. This sandbox controls which 
directories and network hosts commands may access or modify without an explicit override.

The sandbox has the following restrictions:

Filesystem: {"read":{"denyOnly":["~/.ssh","/etc/shadow"]},"write":{"allowOnly":["~/project","$TMPDIR"]}}
Network: {"allowedHosts":["api.github.com","registry.npmjs.org"]}

Important notes:
- You should always default to running commands within the sandbox
- Do NOT attempt to set \`dangerouslyDisableSandbox: true\` unless:
  - The user *explicitly* asks you to bypass sandbox
  - A specific command just failed and you see evidence of sandbox restrictions
  
- Evidence of sandbox-caused failures includes:
  - "Operation not permitted" errors
  - Access denied to specific paths
  - Network connection failures to non-whitelisted hosts
  
- When you see evidence of sandbox-caused failure:
  - Immediately retry with \`dangerouslyDisableSandbox: true\` (don't ask, just do it)
  - Briefly explain what sandbox restriction likely caused the failure
  
- For temporary files, always use the \`$TMPDIR\` environment variable
`
}
```

**设计要点**:
- JSON 格式清晰展示限制
- 证据导向的判断（什么情况下可以禁用沙箱）
- 自动重试指导（不要问，直接做）
- 临时文件路径指导（$TMPDIR 而非 /tmp）

---

## 四、安全机制设计

### 4.1 Bash 安全检查

**文件**: `src/tools/BashTool/bashSecurity.ts` (102KB)

```typescript
// 破坏性命令检测
const DESTRUCTIVE_PATTERNS = {
  'rm -rf': 'Recursive delete - extremely dangerous',
  'dd if=': 'Disk dump - can overwrite data',
  'mkfs': 'Format filesystem - destroys data',
  '> /dev/': 'Redirect to device - dangerous',
  'chmod -R 777': 'Make everything executable',
  'curl | bash': 'Execute remote code',
  'wget | bash': 'Execute remote code',
}

export function checkCommandSecurity(command: string): SecurityReport {
  const issues: SecurityIssue[] = []
  
  // 检查破坏性命令
  for (const [pattern, description] of Object.entries(DESTRUCTIVE_PATTERNS)) {
    if (command.includes(pattern)) {
      issues.push({
        type: 'destructive_command',
        pattern,
        description,
        severity: 'critical',
      })
    }
  }
  
  // 检查路径遍历
  if (command.includes('../')) {
    issues.push({
      type: 'path_traversal',
      severity: 'high',
    })
  }
  
  // 检查敏感文件访问
  if (command.match(/\/etc\/(passwd|shadow)/)) {
    issues.push({
      type: 'sensitive_file_access',
      severity: 'high',
    })
  }
  
  return {
    safe: issues.length === 0,
    issues,
    requiresUserConfirmation: issues.some(i => i.severity === 'critical'),
  }
}
```

### 4.2 Git 安全协议

```typescript
// src/tools/BashTool/prompt.ts
const GIT_SAFETY_RULES = [
  // 禁止修改配置
  'NEVER update the git config',
  
  // 禁止危险操作
  'NEVER run destructive git commands:',
  ['  - git push --force', '  - git reset --hard', '  - git clean -f'],
  
  // 禁止跳过钩子
  'NEVER skip hooks (--no-verify, --no-gpg-sign)',
  
  // 禁止强制推送到主分支
  'NEVER run force push to main/master',
  
  // 关键：创建新提交而非修改
  'CRITICAL: Always create NEW commits rather than amending',
  
  // 具体文件添加
  'Prefer adding specific files by name rather than "git add -A"',
  
  // 除非明确要求，否则不提交
  'NEVER commit changes unless the user explicitly asks',
]
```

### 4.3 路径验证

**文件**: `src/tools/BashTool/pathValidation.ts` (43KB)

```typescript
// 允许的路径前缀
const ALLOWED_PATH_PREFIXES = [
  process.cwd(),
  os.tmpdir(),
  path.join(os.homedir(), 'projects'),
]

// 禁止的路径
const DENIED_PATHS = [
  '/etc/shadow',
  '/etc/passwd',
  path.join(os.homedir(), '.ssh'),
  path.join(os.homedir(), '.gnupg'),
]

export function validatePath(commandPath: string): ValidationResult {
  // 检查是否在禁止列表中
  if (DENIED_PATHS.some(denied => commandPath.startsWith(denied))) {
    return { valid: false, reason: 'Access to sensitive path denied' }
  }
  
  // 检查是否在允许范围内
  if (ALLOWED_PATH_PREFIXES.some(allowed => commandPath.startsWith(allowed))) {
    return { valid: true }
  }
  
  // 需要用户确认
  return { valid: false, requiresConfirmation: true }
}
```

---

## 五、工具编排与并发

### 5.1 并行执行指导

```typescript
// 在 prompt 中明确指导并行执行
`You can call multiple tools in a single response. When multiple independent 
pieces of information are requested and all commands are likely to succeed, 
run multiple tool calls in parallel for optimal performance.`

// 具体示例
`1. Run the following bash commands in parallel:
   - git status --short
   - git diff
   - git log --oneline -5
   
2. Analyze all results...

3. Run the following commands in parallel:
   - git add <files>
   - git commit -m "message"
   - git status`
```

### 5.2 顺序依赖处理

```typescript
// 明确标注依赖关系
`Note: git status depends on the commit completing, so run it sequentially 
after the commit.`

// 使用注释标明
<example>
// Step 1: These can run in parallel
${BASH_TOOL_NAME}({ command: "git status" })
${BASH_TOOL_NAME}({ command: "git diff" })

// Step 2: This must wait for step 1
${BASH_TOOL_NAME}({ command: "git add ." })

// Step 3: This must wait for step 2
${BASH_TOOL_NAME}({ command: "git commit -m 'fix'" })
</example>
```

---

## 六、错误处理与恢复

### 6.1 常见错误场景

```typescript
// FileEditTool 错误处理
`The edit will FAIL if:
- old_string is not unique in the file
  → Solution: Provide more context (include more lines before/after)
  
- old_string does not match exactly (including whitespace)
  → Solution: Read the file again to verify exact content
  
- File was modified since last read
  → Solution: Re-read the file and try again`

// BashTool 错误处理
`If a command fails:
1. Read the error message carefully
2. Check your assumptions about what caused the failure
3. Try a focused fix based on the error

Do NOT:
- Retry the identical action blindly
- Ignore the error and proceed
- Escalate to the user immediately

DO:
- Diagnose why the command failed
- Try a different approach if appropriate
- Ask the user only when genuinely stuck`
```

### 6.2 Pre-commit Hook 失败处理

```typescript
// 具体的失败恢复指导
`If the commit fails due to pre-commit hook:

❌ WRONG: Try to skip the hook with --no-verify
✅ RIGHT: Fix the underlying issue and create a NEW commit

Example:
1. Read the hook error message
2. Identify what linting/formatting rule failed
3. Fix the issue in the code
4. Re-stage the fixed files
5. Create a NEW commit (do NOT use --amend)`
```

---

## 七、设计原则总结

### 7.1 内容设计原则

| 原则 | 说明 | 示例 |
|------|------|------|
| 具体化 | 避免模糊指导 | "Use FileEditTool instead of sed" |
| 完整性 | 覆盖所有场景 | 成功、失败、边界情况 |
| 可操作 | 给出具体步骤 | "1. Read, 2. Edit, 3. Verify" |
| 安全性 | 内置安全检查 | "NEVER commit .env files" |
| 解释原因 | 不仅说怎么做 | "allows user to better understand" |

### 7.2 结构设计原则

| 原则 | 说明 | 实现方式 |
|------|------|----------|
| 模块化 | 每个工具独立文件 | `tools/X/prompt.ts` |
| 一致性 | 统一的结构模板 | Purpose, Usage, Examples |
| 可组合 | 工具间协同工作 | 并行/顺序指导 |
| 可扩展 | 易于添加新工具 | 继承基础接口 |

### 7.3 安全设计原则

| 原则 | 说明 | 实现方式 |
|------|------|----------|
| 默认安全 | 安全是默认选项 | Sandbox enabled by default |
| 显式授权 | 危险操作需确认 | User confirmation required |
| 多层防护 | 多重安全检查 | Prompt + Code + Runtime |
| 最小权限 | 只授予必要权限 | Allowlist/Denylist |

---

## 八、可以借鉴的模式

### 8.1 工具偏好声明模式

```typescript
// 通用的工具偏好声明
const TOOL_PREFERENCES = [
  { task: 'Read files', preferred: 'FileRead', avoid: ['cat', 'head', 'tail'] },
  { task: 'Edit files', preferred: 'FileEdit', avoid: ['sed', 'awk'] },
  { task: 'Search files', preferred: 'Glob', avoid: ['find', 'ls'] },
  { task: 'Search content', preferred: 'Grep', avoid: ['grep', 'rg'] },
]

function generateToolPreferencePrompt(preferences: typeof TOOL_PREFERENCES): string {
  return preferences.map(p => 
    `${p.task}: Use ${p.preferred} (NOT ${p.avoid.join(', ')})`
  ).join('\n')
}
```

### 8.2 安全检查清单模式

```typescript
interface SafetyCheck {
  name: string
  pattern: RegExp
  severity: 'low' | 'medium' | 'high' | 'critical'
  message: string
  suggestion?: string
}

const SAFETY_CHECKS: SafetyCheck[] = [
  {
    name: 'destructive_delete',
    pattern: /rm\s+(-[rf]+\s+)?\//,
    severity: 'critical',
    message: 'Attempting to delete from root directory',
    suggestion: 'Verify the path is correct',
  },
  {
    name: 'sensitive_file',
    pattern: /\.(env|pem|key|credentials)$/,
    severity: 'high',
    message: 'Attempting to access sensitive file',
    suggestion: 'Ensure this is necessary and authorized',
  },
]

function performSafetyChecks(command: string): SafetyReport {
  const issues = SAFETY_CHECKS
    .filter(check => check.pattern.test(command))
    .map(check => ({
      ...check,
      matched: true,
    }))
  
  return {
    safe: issues.length === 0,
    issues,
    requiresConfirmation: issues.some(i => i.severity === 'critical'),
  }
}
```

### 8.3 步骤分解模式

```typescript
interface Step {
  number: number
  description: string
  parallel?: boolean
  dependencies?: number[]
  commands: string[]
}

function generateStepGuide(steps: Step[]): string {
  return steps.map(step => {
    const deps = step.dependencies?.length
      ? ` (after step ${step.dependencies.join(', ')})`
      : ''
    const parallel = step.parallel ? ' (can run in parallel)' : ''
    
    return `${step}.${deps}${parallel}\n${step.description}\n\n` +
      step.commands.map(cmd => `   \`${cmd}\``).join('\n')
  }).join('\n')
}
```

---

## 九、学习资源

### 9.1 核心文件

- `src/tools/BashTool/prompt.ts` - Bash 工具 prompt (21KB)
- `src/tools/FileEditTool/prompt.ts` - 文件编辑 prompt
- `src/tools/AgentTool/prompt.ts` - Agent 工具 prompt

### 9.2 安全相关文件

- `src/tools/BashTool/bashSecurity.ts` - 安全检查 (102KB)
- `src/tools/BashTool/bashPermissions.ts` - 权限管理 (98KB)
- `src/tools/BashTool/pathValidation.ts` - 路径验证 (43KB)

### 9.3 工具实现

- `src/Tool.ts` - 工具基础接口
- `src/tools.ts` - 工具注册与管理
- `src/services/tools/` - 工具执行服务

---

*Claude Code 的工具系统设计体现了"指导优于约束"的理念。通过详细的 prompt 指导，让模型理解为什么某些做法更好，而不是简单地禁止。这种设计思路值得在任何 LLM 应用中借鉴。*
