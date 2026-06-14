# GitHub Workflow

本项目 Git 协作工作流说明。

## 分支策略

| 分支 | 用途 | 保护 |
|---|---|---|
| main | 生产分支，始终保持可发布状态 | 禁止直接 Push，必须 PR |
| feature/* | 功能开发 | 开发者自行管理 |
| test/* | 测试相关 | 开发者自行管理 |
| review/* | 代码审查修复 | 开发者自行管理 |
| devops/* | 运维部署相关 | 开发者自行管理 |

## 开发流程

1. 从 main 创建功能分支：`git checkout -b feature/ios-login`
2. 开发并本地测试
3. 提交代码并 Push：`git push origin feature/ios-login`
4. 创建 Pull Request 到 main
5. 通过 CI 检查 + Code Review 后合并
6. 删除已合并的功能分支

## PR 要求

- 必须通过 CI 检查（iOS 构建 / Android 构建 / 后端测试）
- 必须经过 Code Review Agent 审查
- 必须更新 `.ai/CURRENT_STATE.md` 和 `.ai/TODO.md`
- 必须在 PR 中说明变更内容和测试方式

## Commit Message 规范

```
类型: 简要描述

详细说明（可选）
```

类型：

- `feat`: 新功能
- `fix`: Bug 修复
- `refactor`: 重构
- `docs`: 文档
- `test`: 测试
- `ci`: CI/CD
- `chore`: 杂项

示例：

```
feat(ios): 添加登录页面 UI

使用 SwiftUI 实现登录页面，支持手机号+密码登录。
```
