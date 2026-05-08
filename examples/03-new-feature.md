# 示例 3：开发新功能

## 场景

需要添加一个用户搜索功能，包含 API、业务逻辑和测试。

## 示例对话

```
你：实现一个用户搜索接口：
    - GET /api/users/search?q=关键词
    - 支持按用户名和邮箱搜索
    - 结果分页，每页 20 条
    - 需要登录才能使用
    - 写好单元测试

Claude：好的，我来实现这个功能。

计划步骤：
1. 在 src/models/User.js 添加 search 方法
2. 在 src/services/userService.js 添加 searchUsers 方法  
3. 在 src/api/users.js 添加路由
4. 添加 auth 中间件
5. 在 tests/api/users.test.js 写测试

开始执行...

[Claude 依次创建/修改文件，每步完成后继续下一步]

全部完成！新增了以下文件/改动：
- src/models/User.js（添加 search 方法）
- src/services/userService.js（添加 searchUsers）
- src/api/users.js（添加 GET /search 路由）
- tests/api/users.test.js（新增 5 个测试用例）

你：! npm test

All 23 tests passed ✓
```

## 技巧

- 在需求中说明技术细节（分页大小、认证要求等）
- Claude 会自动规划步骤并按序执行
- 完成后验证测试是好习惯
