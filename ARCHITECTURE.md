# Everything Claude Code — 代码架构说明

## 项目概述

**Everything Claude Code** 是一个 Claude Code 插件生态集合，由 Anthropic 黑客松获奖者 Affaan Mustafa 经过 10+ 个月日常高强度使用后沉淀而成。项目以 **Claude Code Plugin** 的形式发布（v1.2.0），提供了一整套生产级的 agents、skills、hooks、commands、rules 和 MCP 配置。

**技术栈**: Node.js (CommonJS) + Markdown，无构建步骤，devDependencies 仅包含 ESLint 和 markdownlint 用于 CI 校验。

---

## 顶层目录结构

```
everything-claude-code/
├── .claude/                  # Claude 本地运行时配置
├── .claude-plugin/           # 插件元数据与市场发布清单
├── .github/                  # GitHub Actions CI 与 PR 模板
├── agents/                   # 13 个专用 AI Agent 定义
├── assets/                   # 静态资源（图片等）
├── commands/                 # 20+ 用户可调用的斜杠命令
├── contexts/                 # 上下文模式定义（dev/research/review）
├── docs/                     # 多语言文档（繁体中文等）
├── examples/                 # 示例配置文件与会话记录
├── hooks/                    # hooks.json — 生命周期钩子配置
├── mcp-configs/              # MCP Server 预置配置模板
├── plugins/                  # 插件扩展说明
├── rules/                    # 8 条代码规范规则
├── schemas/                  # JSON Schema 定义
├── scripts/                  # 运行时脚本（hooks 实现 + CI 验证）
├── skills/                   # 28 个领域知识技能包
├── tests/                    # 测试套件
├── the-longform-guide.md     # 深度指南（Token 优化、内存持久化等）
├── the-shortform-guide.md    # 快速入门指南
├── package.json              # 项目依赖（仅 devDeps）
└── README.md                 # 项目说明（英文 + 中文链接）
```

---

## 核心模块详解

### 1. `.claude-plugin/` — 插件注册入口

| 文件 | 作用 |
|------|------|
| `plugin.json` | 插件元数据：名称、版本、作者、skills 和 agents 路径声明 |
| `marketplace.json` | 插件市场发布信息 |
| `README.md` | 插件安装说明 |

`plugin.json` 是整个插件的核心入口，它声明了：
- `skills`: 指向 `./skills/` 和 `./commands/` 两个目录
- `agents`: 逐个列出 `./agents/` 下的 13 个 agent 文件

### 2. `agents/` — AI Agent 定义（13 个）

每个 Agent 是一个 Markdown 文件，使用 YAML frontmatter 声明元数据：

```yaml
---
name: architect
description: Software architecture specialist...
tools: ["Read", "Grep", "Glob"]
model: opus
---
```

正文部分为该 Agent 的系统指令（角色定义、工作流程、知识域等）。

| Agent | 职责 |
|-------|------|
| `architect.md` | 系统架构设计、技术决策 |
| `build-error-resolver.md` | 构建错误自动修复 |
| `code-reviewer.md` | 通用代码评审 |
| `database-reviewer.md` | 数据库相关评审 |
| `doc-updater.md` | 文档自动更新 |
| `e2e-runner.md` | E2E 测试执行 |
| `go-build-resolver.md` | Go 构建问题解决 |
| `go-reviewer.md` | Go 代码评审 |
| `planner.md` | 实现计划制定 |
| `python-reviewer.md` | Python 代码评审 |
| `refactor-cleaner.md` | 重构清理 |
| `security-reviewer.md` | 安全审计 |
| `tdd-guide.md` | TDD 工作流引导 |

### 3. `commands/` — 斜杠命令（20+ 个）

每个命令是一个 Markdown 文件，使用 YAML frontmatter 定义描述信息，正文为命令执行时的详细指令。命令可通过 `/command-name` 方式调用。

| 命令 | 功能 |
|------|------|
| `/plan` | 制定实现计划（调用 planner agent） |
| `/tdd` | TDD 工作流 |
| `/code-review` | 代码评审 |
| `/build-fix` | 构建错误修复 |
| `/verify` | 验证循环 |
| `/e2e` | E2E 测试 |
| `/eval` | 评估框架 |
| `/evolve` | 技能演化 |
| `/learn` | 从会话中学习 |
| `/orchestrate` | 子 Agent 编排 |
| `/go-build`, `/go-review`, `/go-test` | Go 语言专用 |
| `/python-review` | Python 评审 |
| `/refactor-clean` | 重构清理 |
| `/setup-pm` | 包管理器设置 |
| `/skill-create` | 创建新技能 |
| `/test-coverage` | 测试覆盖率 |
| `/update-docs`, `/update-codemaps` | 文档/代码地图更新 |
| `/checkpoint` | 检查点保存 |
| `/instinct-*` | 直觉模式导入/导出/状态 |

### 4. `skills/` — 领域知识技能包（28 个）

每个 skill 是一个独立目录，内含 `SKILL.md` 文件。部分 skill 还包含配置文件（如 `config.json`）或辅助脚本。

**命名规范**: `<领域>-<类型>`，如 `django-security`、`springboot-tdd`。

按领域分类：

| 领域 | 技能 |
|------|------|
| **通用工作流** | `tdd-workflow`, `verification-loop`, `coding-standards`, `eval-harness`, `strategic-compact`, `continuous-learning`, `continuous-learning-v2`, `iterative-retrieval` |
| **前端** | `frontend-patterns` |
| **后端** | `backend-patterns` |
| **Python/Django** | `python-patterns`, `python-testing`, `django-patterns`, `django-tdd`, `django-security`, `django-verification` |
| **Java/Spring** | `springboot-patterns`, `springboot-tdd`, `springboot-security`, `springboot-verification`, `jpa-patterns`, `java-coding-standards` |
| **Go** | `golang-patterns`, `golang-testing` |
| **数据库** | `postgres-patterns`, `clickhouse-io` |
| **安全** | `security-review`（含 `cloud-infrastructure-security.md` 子文件） |
| **示例** | `project-guidelines-example` |

### 5. `hooks/` — 生命周期钩子

`hooks.json` 定义了 Claude Code 全生命周期的钩子，覆盖 6 个事件阶段：

| 生命周期事件 | 钩子行为 |
|-------------|---------|
| **SessionStart** | 加载上次会话上下文、检测包管理器 |
| **PreToolUse** | 拦截危险操作（dev server 必须在 tmux 中运行）、阻止创建无用 .md 文件、建议手动 compact |
| **PostToolUse** | PR 创建后记录 URL、构建后分析、编辑后自动格式化 (Prettier)、TypeScript 类型检查、console.log 警告 |
| **PreCompact** | 压缩前保存上下文状态 |
| **Stop** | 检查修改文件中的 console.log |
| **SessionEnd** | 持久化会话状态、提取可复用模式 |

钩子的实际实现脚本位于 `scripts/hooks/` 目录。

### 6. `rules/` — 编码规范规则（8 条）

每个规则是一个 Markdown 文件，作为 Claude Code 的 rules 被加载，指导 AI 的编码行为：

| 规则 | 内容 |
|------|------|
| `coding-style.md` | 不可变性、文件组织、错误处理、输入验证 |
| `git-workflow.md` | Git 工作流规范 |
| `testing.md` | 测试规范 |
| `security.md` | 安全规则 |
| `performance.md` | 性能优化 |
| `patterns.md` | 设计模式 |
| `agents.md` | Agent 使用规范 |
| `hooks.md` | Hook 使用规范 |

### 7. `contexts/` — 上下文模式

定义 3 种工作模式，用于切换 Claude 的行为偏好：

| 模式 | 行为 |
|------|------|
| `dev.md` | 开发模式 — 先写代码再解释，偏好可用方案 |
| `research.md` | 研究模式 — 深度分析，多方案比较 |
| `review.md` | 评审模式 — 严格审查，关注质量 |

### 8. `scripts/` — 运行时脚本

```
scripts/
├── lib/
│   ├── utils.js              # 跨平台工具函数库（文件操作、Git、日期等）
│   └── package-manager.js    # 包管理器检测与配置
├── hooks/
│   ├── session-start.js      # SessionStart 钩子实现
│   ├── session-end.js        # SessionEnd 钩子实现
│   ├── pre-compact.js        # PreCompact 钩子实现
│   ├── suggest-compact.js    # 建议 compact 逻辑
│   ├── check-console-log.js  # console.log 检查
│   └── evaluate-session.js   # 会话模式提取
├── ci/
│   ├── validate-skills.js    # CI: 验证 skills 目录结构
│   ├── validate-commands.js  # CI: 验证 commands 格式
│   ├── validate-agents.js    # CI: 验证 agents 格式
│   ├── validate-hooks.js     # CI: 验证 hooks 配置
│   └── validate-rules.js     # CI: 验证 rules 格式
├── setup-package-manager.js  # 包管理器初始化脚本
└── skill-create-output.js    # 技能创建输出脚本
```

**`scripts/lib/utils.js`** 是核心工具库，提供：
- 跨平台目录操作（Windows/macOS/Linux）
- 文件查找、读写、替换
- Git 操作（仓库检测、修改文件获取）
- 会话管理（session ID、项目名称）
- Hook I/O（stdin JSON 读取、stderr 日志输出）

### 9. `schemas/` — JSON Schema 定义

| Schema | 用途 |
|--------|------|
| `plugin.schema.json` | 插件配置校验 |
| `hooks.schema.json` | 钩子配置校验 |
| `package-manager.schema.json` | 包管理器配置校验 |

### 10. `mcp-configs/` — MCP Server 配置模板

`mcp-servers.json` 预配置了 15 个 MCP Server 模板：

| 类别 | 服务 |
|------|------|
| **开发** | GitHub, Filesystem |
| **AI** | Memory, Sequential Thinking, Context7 |
| **部署** | Vercel, Railway, Cloudflare (Docs/Workers/Observability) |
| **数据** | Supabase, ClickHouse |
| **UI** | Magic UI |
| **爬虫** | Firecrawl |

用户按需复制到 `~/.claude.json` 的 `mcpServers` 段。

### 11. `tests/` — 测试套件

```
tests/
├── run-all.js                # 测试运行器入口
├── hooks/
│   └── hooks.test.js         # hooks.json 格式验证测试
├── integration/
│   └── hooks.test.js         # hooks 集成测试
└── lib/
    ├── utils.test.js          # utils.js 单元测试
    └── package-manager.test.js # 包管理器单元测试
```

### 12. `.claude/` — 运行时状态

| 文件 | 用途 |
|------|------|
| `package-manager.json` | 当前项目使用的包管理器（如 `bun`） |

### 13. `examples/` — 示例文件

提供示例配置和会话记录：
- `CLAUDE.md` / `user-CLAUDE.md` — 示例项目配置
- `statusline.json` — 状态栏配置示例
- `sessions/` — 示例会话记录文件

---

## 架构设计模式

### 插件入口机制

```
.claude-plugin/plugin.json
    ├── skills: ["./skills/", "./commands/"]  → 注册所有 skill 和 command
    └── agents: ["./agents/*.md"]              → 注册所有 agent
```

### 生命周期驱动

整个系统围绕 Claude Code 的 **会话生命周期** 设计：

```
SessionStart → PreToolUse → [Tool Execution] → PostToolUse → PreCompact → Stop → SessionEnd
     │              │              │                  │            │         │         │
  加载上下文    拦截危险操作   执行编辑/命令     自动格式化   保存状态  检查质量  持久化+学习
```

### 知识分层体系

```
rules/      → 全局编码规范（始终生效）
contexts/   → 模式切换（dev/research/review）
skills/     → 领域知识（按需激活）
agents/     → 专用 Agent（按任务调用）
commands/   → 用户入口（斜杠命令触发）
hooks/      → 自动行为（事件驱动）
```

### 文件命名约定

| 类型 | 命名规则 | 示例 |
|------|---------|------|
| Agent | `<role>.md` | `architect.md`, `code-reviewer.md` |
| Command | `<action>.md` | `plan.md`, `tdd.md`, `build-fix.md` |
| Skill | `<domain>-<type>/SKILL.md` | `django-security/SKILL.md` |
| Rule | `<topic>.md` | `coding-style.md`, `security.md` |
| Hook 脚本 | `<event>.js` | `session-start.js`, `pre-compact.js` |
| CI 验证 | `validate-<type>.js` | `validate-skills.js` |

---

## CI/CD 流水线

通过 `.github/workflows/` 和 `scripts/ci/` 实现自动化验证：

1. **validate-skills.js** — 检查每个 skill 目录是否包含非空 `SKILL.md`
2. **validate-commands.js** — 检查 commands 格式
3. **validate-agents.js** — 检查 agents 格式
4. **validate-hooks.js** — 检查 hooks.json 结构
5. **validate-rules.js** — 检查 rules 格式
6. **ESLint** — JavaScript 代码质量检查
7. **markdownlint** — Markdown 格式检查

---

## 数据流概览

```
用户输入 /plan "Add auth"
    │
    ├─→ commands/plan.md 被激活
    │       │
    │       └─→ 调用 agents/planner.md
    │               │
    │               ├─→ 参考 rules/ 中的编码规范
    │               ├─→ 参考 skills/ 中的领域知识
    │               └─→ 输出实现计划
    │
    ├─→ hooks/PreToolUse 拦截检查
    │
    ├─→ hooks/PostToolUse 自动格式化 + 类型检查
    │
    └─→ hooks/SessionEnd 保存学习成果到 ~/.claude/skills/learned/
```

---

## 总结

这是一个 **纯配置型插件项目**，几乎没有传统意义上的"业务代码"。它的价值在于将 Claude Code 的最佳实践、工作流、领域知识系统化地组织为可复用的插件。核心设计思想是：

1. **声明式配置** — Markdown + YAML frontmatter + JSON
2. **生命周期钩子** — 自动化质量保障和上下文管理
3. **分层知识体系** — rules → contexts → skills → agents → commands
4. **多语言多领域** — 覆盖 TypeScript、Python/Django、Java/Spring、Go、数据库等
5. **持续学习** — 从会话中自动提取模式，沉淀为可复用 skill
