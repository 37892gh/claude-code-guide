# Claude Code 完整使用指南

> Claude Code 是 Anthropic 官方推出的 AI 编程助手 CLI 工具，让你在终端中直接与 Claude 协作完成软件开发任务。

---

## 目录

- [安装](#安装)
- [快速开始](#快速开始)
- [核心功能](#核心功能)
- [常用命令](#常用命令)
- [实用技巧](#实用技巧)
- [高级用法](#高级用法)
- [常见问题](#常见问题)

---

## 安装

### 前置要求

- Node.js 18+
- macOS / Linux / Windows (WSL)

### 安装步骤

```bash
npm install -g @anthropic-ai/claude-code
```

### 验证安装

```bash
claude --version
```

---

## 快速开始

### 1. 启动 Claude Code

```bash
# 在你的项目目录下启动
cd your-project
claude
```

### 2. 首次登录

启动后会自动打开浏览器进行 Anthropic 账号授权，完成后即可使用。

### 3. 第一个任务

在对话框中直接输入你想做的事：

```
帮我理解这个项目的结构
```

```
找出 src/auth.js 里的 bug 并修复
```

```
给这个函数写单元测试
```

---

## 核心功能

### 代码理解与分析

Claude Code 可以读取你的整个代码库，理解项目结构、依赖关系和业务逻辑。

```
# 示例对话
你：解释一下这个项目是怎么运行的
Claude：[分析项目结构，解释各模块功能和数据流]
```

### 代码编写与修改

直接让 Claude 写代码、修改文件，它会使用工具直接操作文件：

```
你：在 utils/ 目录下创建一个格式化日期的工具函数
Claude：[直接创建文件并写入代码]
```

### Bug 修复

```
你：运行 npm test 后有 3 个测试失败，帮我修复
Claude：[读取测试文件，找到问题，修改代码]
```

### Git 操作

```
你：把这些修改提交，写一个规范的 commit message
Claude：[自动 git add, git commit，生成描述性提交信息]
```

---

## 常用命令

### 斜杠命令（在对话中使用）

| 命令 | 作用 |
|------|------|
| `/help` | 查看所有可用命令 |
| `/clear` | 清空当前对话上下文 |
| `/compact` | 压缩对话历史，节省上下文空间 |
| `/review` | 代码审查当前分支的改动 |
| `/init` | 初始化 CLAUDE.md 项目文档 |
| `/commit` | 生成并执行 git commit |
| `/quit` | 退出 Claude Code |

### 快捷键

| 快捷键 | 作用 |
|--------|------|
| `Ctrl+C` | 中断当前操作 |
| `Ctrl+L` | 清屏 |
| `↑ / ↓` | 浏览历史输入 |
| `Shift+Enter` | 输入多行内容 |

---

## 实用技巧

### 技巧 1：用 CLAUDE.md 定制项目规范

在项目根目录创建 `CLAUDE.md`，Claude 每次启动都会读取它：

```markdown
# 项目规范

## 技术栈
- 后端：Node.js + Express
- 数据库：PostgreSQL
- 测试框架：Jest

## 代码规范
- 使用 ES Module 语法
- 函数命名用驼峰式
- 所有 API 接口必须有错误处理

## 禁止事项
- 不要修改 legacy/ 目录下的文件
- 不要直接 push 到 main 分支
```

### 技巧 2：使用 `!` 前缀运行 Shell 命令

在对话中可以直接执行终端命令，结果会进入上下文：

```
! npm test
! git log --oneline -10
! docker ps
```

### 技巧 3：指定文件范围

任务越具体，结果越好：

```
# 模糊（效果差）
你：优化代码

# 具体（效果好）
你：优化 src/api/users.js 中 getUserList 函数的数据库查询，目前有 N+1 问题
```

### 技巧 4：多步骤任务拆解

对于复杂任务，Claude 会自动规划步骤并逐一执行：

```
你：帮我实现用户登录功能：
    1. POST /api/login 接口
    2. JWT token 生成
    3. 密码 bcrypt 加密验证
    4. 写对应的单元测试
```

### 技巧 5：权限模式控制

```bash
# 自动接受所有操作（适合信任的任务）
claude --dangerously-skip-permissions

# 只允许读取，不允许写入
claude --permission-mode read-only
```

---

## 高级用法

### 在 CI/CD 中使用（无头模式）

```bash
# 非交互式执行单个任务
claude -p "检查代码中是否有安全漏洞并输出报告" --output-format json
```

### 配置 MCP 服务器

MCP（Model Context Protocol）可以扩展 Claude 的能力，连接数据库、API 等外部服务：

```json
// ~/.claude/settings.json
{
  "mcpServers": {
    "mysql": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-mysql"],
      "env": {
        "MYSQL_URL": "mysql://localhost/mydb"
      }
    }
  }
}
```

### 自定义钩子（Hooks）

在特定事件触发时自动执行脚本：

```json
// ~/.claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $FILE"
          }
        ]
      }
    ]
  }
}
```

### 多 Agent 并行工作

Claude Code 支持同时开启多个实例处理不同任务：

```bash
# 终端 1：处理前端
cd frontend && claude

# 终端 2：处理后端
cd backend && claude
```

---

## 常见问题

### Q：Claude Code 会不会误删我的文件？

默认情况下，每次涉及文件写入、删除或执行命令时，Claude Code 都会先询问你确认。你可以随时按 `Ctrl+C` 中断操作。

### Q：如何让 Claude 记住我的偏好？

在 `CLAUDE.md` 里写明你的偏好，或者使用 `~/.claude/settings.json` 配置全局设置。

### Q：上下文窗口用完了怎么办？

使用 `/compact` 命令压缩对话历史，或者 `/clear` 重新开始一个干净的对话。

### Q：能用于团队协作吗？

可以。在项目根目录的 `CLAUDE.md` 中定义团队规范，所有成员的 Claude Code 都会遵守相同的规则。

### Q：支持哪些编程语言？

支持所有主流编程语言：Python、JavaScript/TypeScript、Go、Rust、Java、C/C++、Ruby、PHP 等。

---

## 相关资源

- [Claude Code 官方文档](https://docs.anthropic.com/claude-code)
- [Anthropic 官网](https://anthropic.com)
- [GitHub Issues 反馈](https://github.com/anthropics/claude-code/issues)
- [MCP 协议文档](https://modelcontextprotocol.io)

---

> 如果这个指南对你有帮助，欢迎 Star 本仓库！
