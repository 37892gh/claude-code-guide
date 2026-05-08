# 示例 1：基础对话与代码理解

本示例展示如何用 Claude Code 快速理解一个陌生项目。

## 场景

你刚接手一个新项目，需要快速了解它的结构和逻辑。

## 操作步骤

```bash
# 进入项目目录
cd /path/to/your-project

# 启动 Claude Code
claude
```

## 示例对话

```
你：这个项目是做什么的？帮我梳理一下整体架构

Claude：我来分析这个项目的结构...
[Claude 会自动读取文件，分析目录结构、package.json、主要模块]

结构如下：
- src/api/      - REST API 路由层
- src/services/ - 业务逻辑层
- src/models/   - 数据模型
- src/utils/    - 工具函数

主要流程：请求 → 路由 → Service → Model → 数据库
```

```
你：src/services/userService.js 里的 createUser 函数是怎么工作的？

Claude：[读取文件后解释]
createUser 函数做了以下几件事：
1. 验证邮箱格式
2. 检查邮箱是否已注册
3. 用 bcrypt 加密密码（cost factor: 12）
4. 写入数据库并返回不含密码的用户对象
```

## 关键点

- Claude 会主动读取相关文件，无需你手动指定
- 可以针对具体函数、模块提问
- 提问越具体，回答越精准
