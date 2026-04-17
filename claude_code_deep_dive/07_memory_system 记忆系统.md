# 07_Memory System 记忆系统详解

## 📋 概述

Memory System（记忆系统）是 Claude Code 实现跨会话学习和知识持久化的核心机制。它允许 Claude 记住用户偏好、项目知识和历史经验，在后续会话中复用这些知识，提供个性化的编码体验。

**核心目录**: `src/memdir/`

**核心文件**:
- `memdir.ts` (~507 行) - 记忆管理核心逻辑
- `memoryTypes.ts` (~271 行) - 记忆类型定义
- `paths.ts` (~278 行) - 存储路径管理
- `findRelevantMemories.ts` (~141 行) - 相关记忆检索
- `memoryScan.ts` (~94 行) - 记忆扫描
- `memoryAge.ts` (~53 行) - 记忆时效性

---

## 🎯 核心设计理念

### 1. 记忆层次结构

```
┌─────────────────────────────────────────────────────────────┐
│                    Memory Hierarchy                         │
├─────────────────────────────────────────────────────────────┤
│  Level 1: Individual Memory (MEMORY.md)                     │
│  - 用户偏好、工作习惯、项目特定知识                          │
│  - 位置：~/.claude/memory/<project>/MEMORY.md               │
├─────────────────────────────────────────────────────────────┤
│  Level 2: Team Memory (TEAM_MEMORY.md)                      │
│  - 团队规范、共享知识、协作约定                              │
│  - 位置：~/.claude/team-memory/<team>/TEAM_MEMORY.md        │
├─────────────────────────────────────────────────────────────┤
│  Level 3: Auto Memory (auto/)                               │
│  - 自动提取的项目知识、代码模式                              │
│  - 位置：~/.claude/memory/<project>/auto/                   │
└─────────────────────────────────────────────────────────────┘
```

### 2. 记忆生命周期

```
创建 → 存储 → 检索 → 使用 → 老化 → 清理
  │      │      │      │      │      │
  ▼      ▼      ▼      ▼      ▼      ▼
用户    写入   语义   注入   时间   删除
指令    文件   搜索   prompt 衰减   过期
```

---

## 🏗️ 架构设计

### 1. 记忆文件格式

#### MEMORY.md 标准格式

```markdown
---
created: 2024-01-15
updated: 2024-01-20
tags: [preferences, workflow, testing]
---

# User Preferences

## Coding Style
- Prefer TypeScript with strict mode
- Use functional programming patterns
- Always write tests before implementation

## Project Structure
- Keep components in `/components` directory
- Utilities go in `/utils`
- Tests alongside source files (`*.test.ts`)

## Workflow
- Run `npm run typecheck` before committing
- Use conventional commits format
- Create draft PRs for WIP changes

## Tools & Commands
- Preferred test runner: vitest
- Linting: `npm run lint --fix`
- Build: `npm run build`
```

#### 前缀示例 (来自源码)

```typescript
// memoryTypes.ts
export const MEMORY_FRONTMATTER_EXAMPLE = `---
created: ${new Date().toISOString().split('T')[0]}
updated: ${new Date().toISOString().split('T')[0]}
tags: [workflow, preferences, project-structure]
---
`
```

### 2. 记忆截断机制

**问题**: MEMORY.md 可能变得过大，影响 token 预算

**解决方案**: 双重截断策略

```typescript
// memdir.ts
export const MAX_ENTRYPOINT_LINES = 200
export const MAX_ENTRYPOINT_BYTES = 25_000

export function truncateEntrypointContent(raw: string): EntrypointTruncation {
  const trimmed = raw.trim()
  const contentLines = trimmed.split('\n')
  const lineCount = contentLines.length
  const byteCount = trimmed.length

  const wasLineTruncated = lineCount > MAX_ENTRYPOINT_LINES
  const wasByteTruncated = byteCount > MAX_ENTRYPOINT_BYTES

  if (!wasLineTruncated && !wasByteTruncated) {
    return {
      content: trimmed,
      lineCount,
      byteCount,
      wasLineTruncated,
      wasByteTruncated,
    }
  }

  // 先按行截断
  let truncated = wasLineTruncated
    ? contentLines.slice(0, MAX_ENTRYPOINT_LINES).join('\n')
    : trimmed

  // 再按字节截断（在最后一个 newline 处切割）
  if (truncated.length > MAX_ENTRYPOINT_BYTES) {
    const cutAt = truncated.lastIndexOf('\n', MAX_ENTRYPOINT_BYTES)
    truncated = truncated.slice(0, cutAt > 0 ? cutAt : MAX_ENTRYPOINT_BYTES)
  }

  // 添加警告信息
  const reason =
    wasByteTruncated && !wasLineTruncated
      ? `${formatFileSize(byteCount)} (limit: ${formatFileSize(MAX_ENTRYPOINT_BYTES)}) — index entries are too long`
      : wasLineTruncated && !wasByteTruncated
        ? `${lineCount} lines (limit: ${MAX_ENTRYPOINT_LINES})`
        : `${lineCount} lines and ${formatFileSize(byteCount)}`

  return {
    content:
      truncated +
      `\n\n> WARNING: MEMORY.md is ${reason}. Only part of it was loaded. Keep index entries to one line under ~200 chars; move detail into topic files.`,
    lineCount,
    byteCount,
    wasLineTruncated,
    wasByteTruncated,
  }
}
```

**设计亮点**:
- ✅ 先行截断保证自然边界
- ✅ 字节截断在 newline 处切割，避免切断单词
- ✅ 清晰警告告知用户哪种限制触发
- ✅ 建议将详情移入主题文件

### 3. 记忆检索机制

```typescript
// findRelevantMemories.ts - 简化的检索逻辑
export async function findRelevantMemories(
  query: string,
  options: MemorySearchOptions
): Promise<MemoryResult[]> {
  
  // 1. 获取所有记忆文件
  const memoryFiles = await scanMemoryDirectory()
  
  // 2. 语义相似度评分
  const scored = await Promise.all(
    memoryFiles.map(async file => {
      const similarity = await computeSemanticSimilarity(query, file.content)
      return { file, similarity }
    })
  )
  
  // 3. 时效性衰减
  const withAgeBonus = scored.map(result => ({
    ...result,
    score: applyAgeDecay(result.similarity, result.file.updatedAt)
  }))
  
  // 4. 排序并返回 top-K
  return withAgeBonus
    .sort((a, b) => b.score - a.score)
    .slice(0, options.maxResults)
}

// 时效性衰减函数
function applyAgeDecay(similarity: number, updatedAt: Date): number {
  const ageInDays = (Date.now() - updatedAt.getTime()) / (1000 * 60 * 60 * 24)
  const decayFactor = Math.exp(-ageInDays / 30)  // 30 天半衰期
  return similarity * decayFactor
}
```

---

## 📖 记忆类型系统

### 1. 记忆类型定义

```typescript
// memoryTypes.ts
export interface MemoryMetadata {
  created: string
  updated: string
  tags: string[]
  confidence?: number  // 自动记忆的置信度
  source?: 'user' | 'auto' | 'team'
}

export interface MemoryFile {
  path: string
  content: string
  metadata: MemoryMetadata
  size: number
}

export enum MemoryType {
  USER_PREFERENCES = 'user_preferences',
  PROJECT_KNOWLEDGE = 'project_knowledge',
  WORKFLOW_PATTERNS = 'workflow_patterns',
  CODE_CONVENTIONS = 'code_conventions',
  TOOL_CONFIGURATIONS = 'tool_configurations',
  TEAM_NORMS = 'team_norms',
}
```

### 2. 不应保存的内容

```typescript
// memoryTypes.ts
export const WHAT_NOT_TO_SAVE_SECTION = `
## What NOT to Save

Do not save the following to memory:

1. **Sensitive Information**
   - API keys, passwords, credentials
   - Personal identifiable information (PII)
   - Proprietary code or business logic

2. **Temporary State**
   - Current branch name
   - Uncommitted changes
   - Debug sessions

3. **Volatile Context**
   - Specific error messages (save the fix pattern, not the error)
   - One-off commands
   - Session-specific paths

4. **Redundant Information**
   - Things already in package.json or config files
   - Standard conventions (assume common defaults)
   - Information that changes frequently
`
```

### 3. 何时访问记忆

```typescript
// memoryTypes.ts
export const WHEN_TO_ACCESS_SECTION = `
## When to Access Memory

Access memory in these situations:

1. **Session Start**
   - Load user preferences automatically
   - Review project structure guidelines

2. **Before Major Operations**
   - Check workflow preferences before running commands
   - Verify code conventions before making changes

3. **When Uncertain**
   - If unsure about project conventions, check memory
   - When user mentions "as usual" or "like before"

4. **Periodic Review**
   - Every few turns, check if new patterns should be saved
   - Review outdated memories for updates
`
```

---

## 🔧 记忆管理命令

### 1. 记忆命令行接口

```typescript
// commands/memory/memory.tsx - 简化的命令处理
export const memoryCommands = {
  // 查看记忆
  '/memory view': async () => {
    const memories = await listMemories()
    displayMemories(memories)
  },
  
  // 添加记忆
  '/memory add <content>': async (content) => {
    await appendToMemory(content)
    logEvent('memory_added', { length: content.length })
  },
  
  // 搜索记忆
  '/memory search <query>': async (query) => {
    const results = await findRelevantMemories(query)
    displaySearchResults(results)
  },
  
  // 清理过期记忆
  '/memory cleanup': async () => {
    const removed = await removeOutdatedMemories()
    console.log(`Removed ${removed} outdated memories`)
  },
  
  // 导出记忆
  '/memory export': async () => {
    const allMemories = await getAllMemories()
    exportToFile(allMemories, 'claude-memories.json')
  },
}
```

### 2. 自动记忆启用

```typescript
// paths.ts
export async function isAutoMemoryEnabled(): Promise<boolean> {
  const settings = await getInitialSettings()
  return settings.autoMemory === true
}

export function getAutoMemPath(projectDir: string): string {
  return join(getMemoryBasePath(), projectDir, 'auto')
}
```

---

## 📊 记忆扫描与索引

### 1. 记忆扫描流程

```typescript
// memoryScan.ts
export async function scanMemories(
  projectDir: string
): Promise<MemoryScanResult> {
  
  const result: MemoryScanResult = {
    individual: [],
    team: [],
    auto: [],
    errors: [],
  }
  
  // 1. 扫描个人记忆
  try {
    const individualPath = getIndividualMemoryPath(projectDir)
    const files = await fs.readdir(individualPath)
    for (const file of files) {
      if (file.endsWith('.md')) {
        const content = await fs.readFile(join(individualPath, file))
        result.individual.push(parseMemoryFile(file, content))
      }
    }
  } catch (error) {
    result.errors.push({ path: individualPath, error })
  }
  
  // 2. 扫描团队记忆（如果启用）
  if (feature('TEAMMEM')) {
    try {
      const teamPath = getTeamMemoryPath(projectDir)
      // ... 类似处理
    } catch (error) {
      result.errors.push({ path: teamPath, error })
    }
  }
  
  // 3. 扫描自动记忆
  try {
    const autoPath = getAutoMemPath(projectDir)
    // ... 类似处理
  } catch (error) {
    // 自动记忆可选，错误不阻断
  }
  
  return result
}
```

### 2. 记忆年龄计算

```typescript
// memoryAge.ts
export interface MemoryAge {
  days: number
  category: 'fresh' | 'recent' | 'aging' | 'stale'
  shouldReview: boolean
}

export function calculateMemoryAge(updatedAt: Date): MemoryAge {
  const now = new Date()
  const diffMs = now.getTime() - updatedAt.getTime()
  const days = Math.floor(diffMs / (1000 * 60 * 60 * 24))
  
  let category: MemoryAge['category']
  let shouldReview = false
  
  if (days < 7) {
    category = 'fresh'
  } else if (days < 30) {
    category = 'recent'
  } else if (days < 90) {
    category = 'aging'
    shouldReview = true
  } else {
    category = 'stale'
    shouldReview = true
  }
  
  return { days, category, shouldReview }
}
```

---

## 🎯 记忆注入机制

### 1. Prompt 构建时的记忆注入

```typescript
// 简化的记忆注入流程
export async function buildMemoryPrompt(
  session: Session
): Promise<string> {
  
  // 1. 扫描记忆文件
  const scanResult = await scanMemories(session.projectDir)
  
  // 2. 截断主入口文件
  const entrypoint = scanResult.individual.find(f => f.name === 'MEMORY.md')
  const truncatedEntrypoint = entrypoint 
    ? truncateEntrypointContent(entrypoint.content)
    : null
  
  // 3. 检索相关记忆
  const relevantMemories = await findRelevantMemories(
    session.currentContext,
    { maxResults: 5 }
  )
  
  // 4. 组装记忆 prompt
  let memoryPrompt = ''
  
  if (truncatedEntrypoint) {
    memoryPrompt += `# Memory Index\n\n${truncatedEntrypoint.content}\n\n`
  }
  
  if (relevantMemories.length > 0) {
    memoryPrompt += `# Relevant Memories\n\n`
    for (const mem of relevantMemories) {
      memoryPrompt += `## ${mem.file.name}\n\n${mem.content}\n\n`
    }
  }
  
  return memoryPrompt
}
```

### 2. 记忆 Delta 更新

```typescript
// 避免每次重新加载完整记忆
// 使用 delta 机制更新变化的部分
export async function getMemoryDelta(
  previousHash: string,
  currentMemories: MemoryFile[]
): Promise<MemoryDelta> {
  
  const changes: MemoryChange[] = []
  
  for (const memory of currentMemories) {
    const hash = await hashContent(memory.content)
    if (hash !== previousHash) {
      changes.push({
        path: memory.path,
        type: 'modified',
        content: memory.content,
      })
    }
  }
  
  return { changes, hasChanges: changes.length > 0 }
}
```

---

## 🛠️ 实践建议

### 1. 何时使用记忆系统

✅ **适合使用记忆**:
- 重复的用户偏好（编辑器设置、测试框架）
- 项目特定的工作流程
- 团队协作规范
- 常见的代码模式

❌ **不适合记忆**:
- 一次性任务细节
- 敏感信息
- 频繁变化的配置
- 已在配置文件中的信息

### 2. 记忆组织最佳实践

```markdown
1. **分层组织**:
   - MEMORY.md: 核心索引和常用内容
   - topics/*.md: 详细主题文档
   - auto/*.md: 自动提取的知识

2. **标签系统**:
   - 使用一致的标签命名
   - 每个记忆 3-5 个标签
   - 标签用于快速过滤

3. **定期维护**:
   - 每月审查过期记忆
   - 合并重复内容
   - 删除不再适用的记忆
```

### 3. 性能优化建议

```typescript
// 1. 懒加载记忆
const memoryCache = new Map<string, MemoryFile>()

async function loadMemory(path: string) {
  if (memoryCache.has(path)) {
    return memoryCache.get(path)
  }
  const memory = await fs.readFile(path)
  memoryCache.set(path, memory)
  return memory
}

// 2. 增量扫描
async function incrementalScan(lastScanTime: number) {
  const modifiedFiles = await findModifiedSince(lastScanTime)
  return modifiedFiles.map(loadMemory)
}

// 3. 批量操作
async function batchUpdateMemories(updates: MemoryUpdate[]) {
  // 合并多个更新为一次写入
  const merged = mergeUpdates(updates)
  await fs.writeFile(MEMORY_PATH, merged)
}
```

---

## 📈 与其他模块的协作

### 1. 与 System Prompt 的关系

```
Memory System
     │
     ▼
buildMemoryPrompt()
     │
     ├──► Static Sections (cached)
     │
     └──► Dynamic Memory Content (per-session)
           │
           ▼
     Injected into System Prompt
```

### 2. 与 Context Management 的关系

```typescript
// context.ts 中使用记忆
const context = {
  git: gitContext,
  mcp: mcpContext,
  memory: await buildMemoryPrompt(session),  // 记忆作为上下文一部分
}
```

### 3. 与 Skill Tool 的关系

```typescript
// Skill 可以读取和写入记忆
export const skillPrompts = {
  savePreference: `
    Save this preference to memory:
    - Category: {{category}}
    - Content: {{content}}
    - Tags: {{tags}}
  `,
  
  recallPreference: `
    Recall relevant memories for:
    - Query: {{query}}
    - Context: {{context}}
  `,
}
```

---

## 🔍 源码关键函数索引

| 函数名 | 文件 | 职责 |
|--------|------|------|
| `truncateEntrypointContent()` | memdir.ts | 截断 MEMORY.md 内容 |
| `findRelevantMemories()` | findRelevantMemories.ts | 检索相关记忆 |
| `calculateMemoryAge()` | memoryAge.ts | 计算记忆年龄 |
| `scanMemories()` | memoryScan.ts | 扫描记忆目录 |
| `getAutoMemPath()` | paths.ts | 获取自动记忆路径 |
| `isAutoMemoryEnabled()` | paths.ts | 检查自动记忆是否启用 |
| `buildMemoryPrompt()` | memdir.ts | 构建记忆 prompt |

---

## 🎓 可复用经验

### 1. 核心设计模式

#### Pattern 1: Hierarchical Memory Storage

```typescript
class MemoryHierarchy {
  private layers: MemoryLayer[] = [
    new IndividualMemory(),  // 个人偏好
    new TeamMemory(),        // 团队规范
    new AutoMemory(),        // 自动提取
  ]
  
  async retrieve(query: string): Promise<MemoryResult[]> {
    const results = await Promise.all(
      this.layers.map(layer => layer.search(query))
    )
    return this.mergeAndRank(results)
  }
  
  async store(content: string, layer: string): Promise<void> {
    await this.getLayer(layer).write(content)
  }
}
```

#### Pattern 2: Age-Based Decay

```typescript
class MemoryRanker {
  private halfLifeDays = 30
  
  rank(memories: Memory[], query: string): Memory[] {
    return memories.map(m => ({
      ...m,
      score: this.computeScore(m, query)
    })).sort((a, b) => b.score - a.score)
  }
  
  private computeScore(memory: Memory, query: string): number {
    const relevance = semanticSimilarity(memory.content, query)
    const ageFactor = this.ageDecay(memory.updatedAt)
    return relevance * ageFactor
  }
  
  private ageDecay(updatedAt: Date): number {
    const ageInDays = (Date.now() - updatedAt.getTime()) / DAY_MS
    return Math.exp(-ageInDays / this.halfLifeDays)
  }
}
```

#### Pattern 3: Dual-Cap Truncation

```typescript
function truncateWithDualCap(content: string): TruncatedContent {
  // Cap 1: Line limit
  const lines = content.split('\n')
  const lineLimited = lines.slice(0, MAX_LINES)
  
  // Cap 2: Byte limit (at newline boundary)
  const joined = lineLimited.join('\n')
  if (joined.length <= MAX_BYTES) {
    return { content: joined, truncated: lines.length > MAX_LINES }
  }
  
  const cutAt = joined.lastIndexOf('\n', MAX_BYTES)
  return {
    content: joined.slice(0, cutAt),
    truncated: true,
    reason: 'byte_limit'
  }
}
```

### 2. 反模式清单

```markdown
🚫 Don'ts:
1. 不要保存敏感信息（API keys、密码）
2. 不要保存临时状态（当前分支、未提交更改）
3. 不要保存冗余信息（已在配置文件中的内容）
4. 不要让 MEMORY.md 无限增长（定期清理）
5. 不要保存频繁变化的信息
6. 不要忘记时效性衰减（旧记忆需要审查）
```

### 3. 记忆质量指标

```typescript
const memoryMetrics = {
  hitRate: memoryHits / totalQueries,  // 目标：>60%
  avgAge: averageAgeInDays,  // 监控：>90 天需要清理
  stalenessRate: staleMemories / totalMemories,  // 目标：<20%
  userSatisfaction: positiveFeedback / totalFeedback,  // 目标：>80%
}
```

---

## 📚 延伸阅读

- [01_system_prompt 系统设计.md](./01_system_prompt 系统设计.md) - System Prompt 如何注入记忆
- [06_context_management 上下文管理.md](./06_context_management 上下文管理.md) - 记忆作为上下文的一部分
- [04_tool_system 工具系统.md](./04_tool_system 工具系统.md) - Skill Tool 如何与记忆交互

---

*Memory System 让 Claude Code 具备了持续学习和个性化服务的能力。掌握其设计思想，可以为自己的 AI 应用添加持久的知识记忆功能。*
