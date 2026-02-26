# Agent、Commands、Skills 架构分析

## 目录

1. [总体架构概览](#总体架构概览)
2. [Agent（子代理）架构](#agent子代理架构)
3. [Commands（命令）架构](#commands命令架构)
4. [Skills（技能）架构](#skills技能架构)
5. [三者调用关系](#三者调用关系)
6. [Agent 如何启动](#agent-如何启动)
7. [生命周期与 Hooks](#生命周期与-hooks)

---

## 总体架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                    Plugin Manifest                           │
│              .claude-plugin/plugin.json                      │
│                                                             │
│  "skills": ["./skills/", "./commands/"]                     │
│  "agents": ["./agents/planner.md", "./agents/tdd-guide.md",│
│              ./agents/code-reviewer.md", ...]               │
└──────────────────────┬──────────────────────────────────────┘
                       │ 注册 & 发现
           ┌───────────┼───────────┐
           ▼           ▼           ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │  Skills  │ │ Commands │ │  Agents  │
    │ 29 dirs  │ │ 24 files │ │ 13 files │
    │skills/*/ │ │commands/*│ │agents/*  │
    └────┬─────┘ └────┬─────┘ └────┬─────┘
         │            │            │
         │   Commands 调用 Agents  │
         │      ┌─────┴─────┐     │
         │      ▼           ▼     │
         │  直接执行    委托给Agent│
         │  (工具调用)  (子进程)   │
         └──────────────────┬─────┘
                            ▼
                  ┌─────────────────┐
                  │   Tools 层       │
                  │ Read/Edit/Write  │
                  │ Bash/Grep/Glob   │
                  └─────────────────┘
```

---

## Agent（子代理）架构

### 定义方式

Agent 定义在 `agents/` 目录下，每个 Agent 是一个 Markdown 文件，包含 YAML frontmatter 元数据和详细的指令文本。

**文件格式：**

```yaml
---
name: agent-name              # 唯一标识符
description: 描述信息          # 何时使用、做什么
tools: ["Read", "Grep", ...]  # 允许使用的工具列表
model: opus                   # 使用的模型 (opus/sonnet/haiku)
---

# Agent 指令正文（Markdown）
详细的工作流程、规则、输出格式...
```

### 13 个 Agent 一览

| Agent | 文件 | 工具 | 模型 | 职责 |
|-------|------|------|------|------|
| planner | `agents/planner.md` | Read, Grep, Glob | opus | 需求分析与实现规划 |
| architect | `agents/architect.md` | Read, Grep, Glob, Bash | opus | 系统设计决策 |
| tdd-guide | `agents/tdd-guide.md` | Read, Write, Edit, Bash, Grep | opus | 测试驱动开发 |
| code-reviewer | `agents/code-reviewer.md` | Read, Grep, Glob, Bash | opus | 代码质量与安全审查 |
| security-reviewer | `agents/security-reviewer.md` | Read, Grep, Glob, Bash | opus | 漏洞分析 |
| e2e-runner | `agents/e2e-runner.md` | Read, Write, Edit, Bash, Grep, Glob | opus | E2E 测试（Playwright） |
| build-error-resolver | `agents/build-error-resolver.md` | Read, Edit, Bash, Grep, Glob | opus | 构建错误修复 |
| refactor-cleaner | `agents/refactor-cleaner.md` | Read, Edit, Bash, Grep, Glob | opus | 死代码清除与重构 |
| doc-updater | `agents/doc-updater.md` | Read, Write, Grep, Glob | sonnet | 文档同步更新 |
| go-reviewer | `agents/go-reviewer.md` | Read, Grep, Glob, Bash | opus | Go 代码审查 |
| go-build-resolver | `agents/go-build-resolver.md` | Read, Edit, Bash, Grep, Glob | opus | Go 构建错误修复 |
| python-reviewer | `agents/python-reviewer.md` | Read, Grep, Glob, Bash | opus | Python 代码审查 |
| database-reviewer | `agents/database-reviewer.md` | Read, Grep, Glob, Bash | opus | 数据库架构审查 |

### Agent 的关键特性

1. **工具沙箱**：每个 Agent 只能使用 frontmatter 中声明的工具，形成安全边界
2. **模型选择**：按任务复杂度选择 opus（最强）/ sonnet（平衡）/ haiku（最快）
3. **只读 vs 读写**：planner 只有 Read/Grep/Glob（只读），tdd-guide 有 Write/Edit（读写）
4. **独立上下文**：每个 Agent 作为子进程运行，拥有独立上下文窗口，不消耗主 Agent 上下文

---

## Commands（命令）架构

### 定义方式

Commands 定义在 `commands/` 目录下，每个 Command 是一个 Markdown 文件，用户通过 `/command-name` 斜杠命令调用。

**文件格式：**

```yaml
---
description: 命令的简短描述
name: command-name            # 可选，默认取文件名
command: true                 # 可选，标记为命令
allowed_tools: ["Bash", ...]  # 可选，限制可用工具
disable-model-invocation: true # 可选，不调用 LLM
---

# 命令的详细指令正文
```

### 24 个 Commands 分类

**Agent 委托型**（最常见）—— 将任务委托给子 Agent：

| 命令 | 委托的 Agent | 用途 |
|------|-------------|------|
| `/plan` | planner | 创建实现计划 |
| `/tdd` | tdd-guide | 测试驱动开发 |
| `/e2e` | e2e-runner | E2E 测试 |
| `/code-review` | code-reviewer | 代码审查 |
| `/go-build` | go-build-resolver | Go 构建修复 |
| `/go-review` | go-reviewer | Go 代码审查 |
| `/go-test` | tdd-guide (Go) | Go TDD 测试 |
| `/python-review` | python-reviewer | Python 审查 |
| `/refactor-clean` | refactor-cleaner | 重构清理 |
| `/update-docs` | doc-updater | 文档更新 |
| `/build-fix` | build-error-resolver | 构建修复 |
| `/test-coverage` | tdd-guide | 测试覆盖率 |

**编排型** —— 串联多个 Agent：

| 命令 | Agent 链 | 用途 |
|------|----------|------|
| `/orchestrate feature` | planner → tdd-guide → code-reviewer → security-reviewer | 完整功能开发 |
| `/orchestrate bugfix` | explorer → tdd-guide → code-reviewer | Bug 修复 |
| `/orchestrate refactor` | architect → code-reviewer → tdd-guide | 安全重构 |
| `/orchestrate security` | security-reviewer → code-reviewer → architect | 安全审查 |

**工具型** —— 直接执行不委托 Agent：

| 命令 | 用途 |
|------|------|
| `/setup-pm` | 配置包管理器（disable-model-invocation: true） |
| `/skill-create` | 从 git 历史生成 Skill |
| `/checkpoint` | 创建检查点 |
| `/verify` | 验证构建与测试 |
| `/eval` | 运行评估 |

**学习系统型** —— 持续学习相关：

| 命令 | 用途 |
|------|------|
| `/learn` | 从当前会话学习 |
| `/evolve` | 将 instincts 聚类为 skills/commands/agents |
| `/instinct-status` | 显示已学习的 instincts |
| `/instinct-import` | 导入 instincts |
| `/instinct-export` | 导出 instincts |

---

## Skills（技能）架构

### 定义方式

Skills 定义在 `skills/` 目录下，每个 Skill 是一个子目录，包含 `SKILL.md`（核心）和可选的 `config.json`（配置）。

```
skills/
├── tdd-workflow/
│   └── SKILL.md              # 核心文件
├── continuous-learning-v2/
│   ├── SKILL.md              # 核心文件
│   ├── config.json           # 运行时配置
│   ├── agents/observer.md    # 内嵌子 Agent
│   ├── hooks/observe.sh      # 内嵌 Hook
│   └── scripts/instinct-cli.py
└── security-review/
    └── SKILL.md
```

### 29 个 Skills 分类

**开发模式：** backend-patterns, frontend-patterns, coding-standards

**语言特定：** golang-patterns, golang-testing, python-patterns, python-testing, java-coding-standards

**框架特定：** django-patterns, django-security, django-tdd, django-verification, springboot-patterns, springboot-security, springboot-tdd, springboot-verification

**数据库：** postgres-patterns, jpa-patterns, clickhouse-io

**测试：** tdd-workflow, verification-loop, eval-harness

**工作流：** iterative-retrieval, strategic-compact, security-review

**学习系统：** continuous-learning (v1), continuous-learning-v2

**示例：** project-guidelines-example

### Skills vs Commands 的区别

| 维度 | Skills | Commands |
|------|--------|----------|
| 存储位置 | `skills/*/SKILL.md` | `commands/*.md` |
| 结构 | 目录（可含配置、脚本） | 单个 Markdown 文件 |
| 注册方式 | plugin.json 的 `skills` 字段 | plugin.json 的 `skills` 字段 |
| 调用方式 | 作为上下文加载 / 斜杠命令 | 斜杠命令 `/name` |
| 粒度 | 更广泛的工作流定义 | 更具体的可执行操作 |
| 是否调用 Agent | 一般不直接调用 | 经常委托给 Agent |

**重要：** 在 `plugin.json` 中，Commands 和 Skills 共用 `"skills"` 字段注册：
```json
"skills": ["./skills/", "./commands/"]
```

---

## 三者调用关系

### 核心调用链

```
用户输入
  │
  ├──→ /slash-command ──→ Commands (commands/*.md)
  │                           │
  │                           ├──→ 直接执行（工具型命令）
  │                           │     如 /setup-pm, /checkpoint
  │                           │
  │                           ├──→ 委托单个 Agent（Agent 委托型）
  │                           │     如 /tdd → tdd-guide Agent
  │                           │        /plan → planner Agent
  │                           │
  │                           └──→ 编排多个 Agent（编排型）
  │                                 如 /orchestrate feature
  │                                 planner → tdd-guide → code-reviewer → security-reviewer
  │
  ├──→ Skills（自动激活 / 作为上下文加载）
  │     如 tdd-workflow, coding-standards
  │     提供工作流模板和领域知识
  │
  └──→ Hooks（事件触发）
        SessionStart / PreToolUse / PostToolUse / Stop / SessionEnd
        自动执行验证、格式化、学习
```

### 详细调用流程示例

#### 示例 1：`/tdd` 命令

```
用户: /tdd "实现用户认证功能"
  │
  ▼
Claude Code CLI 路由器
  │  识别 /tdd 斜杠命令
  │  加载 commands/tdd.md
  ▼
Command 解析
  │  解析 frontmatter (description, tools)
  │  读取 Markdown 指令正文
  ▼
主 Claude (Orchestrator)
  │  理解命令要求"调用 tdd-guide Agent"
  │  使用 Task 工具启动子 Agent
  ▼
tdd-guide Agent (子进程)
  │  model: opus
  │  tools: [Read, Write, Edit, Bash, Grep]
  │
  ├─ Step 1: 分析需求
  ├─ Step 2: 编写失败测试 (RED)
  ├─ Step 3: 运行测试确认失败
  ├─ Step 4: 编写实现代码 (GREEN)
  ├─ Step 5: 运行测试确认通过
  ├─ Step 6: 重构 (REFACTOR)
  └─ Step 7: 验证覆盖率 ≥ 80%
  │
  ▼
返回结果给主 Claude
```

#### 示例 2：`/orchestrate feature` 编排命令

```
用户: /orchestrate feature "添加用户认证"
  │
  ▼
加载 commands/orchestrate.md
  │  解析工作流类型: feature
  │  Agent 链: planner → tdd-guide → code-reviewer → security-reviewer
  ▼
Phase 1: planner Agent
  │  分析需求 → 创建实现计划
  │  输出: HANDOFF 文档
  ▼
Phase 2: tdd-guide Agent
  │  读取 planner 的 HANDOFF
  │  编写测试 → 实现代码
  │  输出: HANDOFF 文档
  ▼
Phase 3: code-reviewer Agent
  │  读取 tdd-guide 的 HANDOFF
  │  审查代码质量和安全性
  │  输出: HANDOFF 文档
  ▼
Phase 4: security-reviewer Agent
  │  读取 code-reviewer 的 HANDOFF
  │  安全审计 → 漏洞检查
  │  输出: 最终报告
  ▼
汇总 ORCHESTRATION REPORT
  推荐: SHIP / NEEDS WORK / BLOCKED
```

#### Agent 间的 HANDOFF 文档格式

```markdown
## HANDOFF: [上一个 Agent] -> [下一个 Agent]

### Context (上下文)
[做了什么的总结]

### Findings (发现)
[关键发现或决策]

### Files Modified (修改的文件)
[涉及的文件列表]

### Open Questions (未解问题)
[需要下个 Agent 处理的问题]

### Recommendations (建议)
[下一步建议]
```

---

## Agent 如何启动

### 1. 注册阶段（Plugin 加载时）

```
Claude Code 启动
  │
  ▼
读取 .claude-plugin/plugin.json
  │
  ├──→ "agents" 字段：逐一加载 Agent 文件
  │     必须是显式文件路径（不支持目录通配）
  │     如: "./agents/planner.md", "./agents/tdd-guide.md"
  │
  ├──→ "skills" 字段：扫描目录加载 Skills 和 Commands
  │     支持目录路径: "./skills/", "./commands/"
  │
  └──→ 解析每个 Agent 的 frontmatter
        提取 name, description, tools, model
```

### 2. 触发阶段（用户请求时）

Agent 的启动有以下 **三种途径**：

#### 途径 A：通过 Command 显式调用

```
用户输入 /tdd
  → CLI 加载 commands/tdd.md
  → 指令中写明 "invoke the tdd-guide agent"
  → 主 Claude 使用 Task 工具启动 tdd-guide 子 Agent
```

#### 途径 B：通过 Orchestrate 编排链式调用

```
用户输入 /orchestrate feature "..."
  → CLI 加载 commands/orchestrate.md
  → 指令定义 Agent 链: planner → tdd-guide → code-reviewer → security-reviewer
  → 主 Claude 依序启动每个 Agent，传递 HANDOFF 文档
```

#### 途径 C：主 Claude 主动委托（基于 description 的 PROACTIVE 模式）

```
用户: "帮我重构这个模块"
  → 主 Claude 看到 Agent 列表中 architect 的描述:
     "Use PROACTIVELY when users request ... architectural changes"
  → 主动决定启动 architect Agent
```

### 3. 执行阶段（子进程运行）

```
主 Claude (Orchestrator)
  │
  │  调用 Task 工具:
  │    subagent_type: "general-purpose" 或专用类型
  │    prompt: Agent 的 Markdown 指令 + 用户任务
  │    model: Agent frontmatter 中指定的模型
  │
  ▼
子 Agent 进程启动
  │
  ├── 独立上下文窗口（不消耗主 Agent 上下文）
  ├── 工具权限受限于 frontmatter 声明
  ├── 可前台运行（阻塞等待结果）
  └── 可后台运行（并行执行）
  │
  ▼
Agent 自主执行工作流
  │  使用声明的工具 (Read, Edit, Bash...)
  │  遵循 Markdown 中定义的步骤
  │
  ▼
返回结果给主 Claude
  主 Claude 汇总 / 继续下一步
```

### 4. 并行执行

Agent 可以并行启动以提高效率：

```
/orchestrate 中的并行阶段:

主 Claude
  ├──→ [前台] code-reviewer Agent（质量审查）
  ├──→ [前台] security-reviewer Agent（安全审查）
  └──→ [前台] architect Agent（设计审查）
         │
         ▼
      合并所有结果 → 生成综合报告
```

---

## 生命周期与 Hooks

Hooks 是贯穿整个生命周期的事件驱动自动化，与 Agent、Commands、Skills 深度集成：

```
┌───────────────────────────────────────────────────────────┐
│                     Session Lifecycle                      │
│                                                           │
│  SessionStart ─────────────────────────────── SessionEnd  │
│       │                                           │       │
│  加载会话上下文                              保存会话状态  │
│  检测包管理器                              提取学习模式    │
│  加载已学 Skills                                          │
│       │                                           │       │
│       ▼                                           ▼       │
│  ┌─────────────── Tool 执行循环 ──────────────┐          │
│  │                                             │          │
│  │  PreToolUse ──→ Tool 执行 ──→ PostToolUse   │          │
│  │      │                            │         │          │
│  │  - tmux 提醒       - Prettier 格式化        │          │
│  │  - 阻止 dev 服务器  - TypeScript 检查        │          │
│  │  - 阻止随意 .md    - console.log 警告        │          │
│  │  - git push 审查   - PR URL 记录             │          │
│  │  - compact 建议                              │          │
│  │                                             │          │
│  └─────────────────────────────────────────────┘          │
│       │                                                   │
│       ▼                                                   │
│  PreCompact ──→ 保存状态再压缩上下文                       │
│                                                           │
│  Stop ──→ 检查修改文件中的 console.log                     │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### Hook 与持续学习的集成

```
SessionEnd Hook
  │
  ├──→ session-end.js    持久化会话状态
  └──→ evaluate-session.js  评估会话 → 提取模式
                               │
                               ▼
                         Instincts 系统
                         (continuous-learning-v2)
                               │
                    ┌──────────┼──────────┐
                    ▼          ▼          ▼
               /instinct-  /evolve    /learn
               status    (聚类为     (从会话
               (查看)    skill/cmd/  学习)
                         agent)
```

---

## 总结

### 层次关系

```
Plugin Manifest (注册层)
    │
    ├── Commands (入口层) ── 用户通过 /slash-command 触发
    │       │
    │       ├── 直接执行（工具型）
    │       └── 委托 Agent（委托/编排型）
    │
    ├── Agents (执行层) ── 专业化子进程，独立上下文
    │       │
    │       └── Tools (工具层) ── Read/Edit/Write/Bash/Grep/Glob
    │
    ├── Skills (知识层) ── 工作流模板和领域知识
    │
    ├── Hooks (自动化层) ── 事件驱动的验证和反馈
    │
    └── Rules (约束层) ── 始终遵循的规则
```

### 核心设计原则

1. **关注点分离**：Commands 负责入口路由，Agents 负责专业执行，Skills 提供知识
2. **工具沙箱**：每个 Agent 声明允许的工具，形成最小权限原则
3. **上下文隔离**：子 Agent 有独立上下文窗口，不污染主 Agent
4. **可组合性**：Agent 可单独调用、链式编排、并行执行
5. **持续学习**：通过 Hooks → Instincts → Skills 的反馈循环自我进化
