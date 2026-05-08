# 示例 2：Bug 修复

## 场景

测试报错，需要快速定位并修复 Bug。

## 示例对话

```
你：! npm test

[测试输出显示 3 个失败]

你：帮我修复这 3 个失败的测试

Claude：
我来分析失败的测试...

问题 1：src/utils/date.js 中 formatDate 函数没有处理 null 输入
问题 2：src/api/users.js 第 42 行缺少 await
问题 3：测试期望返回 200，但实际上应该是 201

正在修复...
[Claude 直接修改对应文件]

修复完成，请再运行 npm test 确认。

你：! npm test

All tests passed! ✓
```

## 技巧

- 直接让 Claude 运行测试命令，它可以看到输出结果
- 不需要自己复制粘贴错误信息
- Claude 会同时修复多个相关问题
