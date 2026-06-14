本文件是所有 AI Agent 在本项目中工作的最高级规则文件。无论使用 Codex、Claude Code、Cursor Agent 或其他 AI 工具，都必须先阅读本文件，再开始任务。

## 1. 项目类型

这是一个移动 App 项目，使用 AI 工具协作开发 iOS 和 Android 应用，包含：

- iOS App：`apps/ios/`
- Android App：`apps/android/`
- 共享模块（业务逻辑/模型）：`services/shared/`
- 后端 API 服务：`services/api/`
- 测试：`tests/`
- 部署与运维：`infra/`、`.github/workflows/`

如实际目录结构或技术栈不同，Agent 开始工作前必须先识别真实结构，并更新 `.ai/CURRENT_STATE.md`。

## 2. 所有 Agent 通用工作流程

每个 Agent 开始工作前必须先阅读：

1. `AGENTS.md`
2. `.ai/CURRENT_STATE.md`
3. `.ai/TODO.md`
4. `.ai/DECISIONS.md`
5. 与自己角色相关的 `.ai/*-agent.md`

每个 Agent 完成工作后必须更新：

1. `.ai/CURRENT_STATE.md`
2. `.ai/TODO.md`
3. `.ai/WORK_LOG.md`

如果产生新的技术决策，必须更新：

- `.ai/DECISIONS.md`

## 3. GitHub 协作规则

禁止直接向 `main` 分支提交代码。

推荐分支命名：

- iOS 开发：`feature/ios-任务名`
- Android 开发：`feature/android-任务名`
- 共享模块：`feature/shared-任务名`
- 后端服务：`feature/backend-任务名`
- 测试：`test/任务名`
- 代码审查修复：`review/任务名`
- 运维部署：`devops/任务名`

所有代码必须通过 Pull Request 合并。

## 4. Agent 分工边界

### iOS Agent

负责：

- iOS App（Swift / SwiftUI）
- iOS UI 页面、组件、导航
- iOS 平台特定功能（推送、权限、Keychain 等）
- iOS 端接口对接

禁止：

- 未经说明修改 Android 代码
- 未经说明修改后端核心业务逻辑
- 未经说明修改数据库结构

### Android Agent

负责：

- Android App（Kotlin / Jetpack Compose）
- Android UI 页面、组件、导航
- Android 平台特定功能（推送、权限、EncryptedSharedPreferences 等）
- Android 端接口对接

禁止：

- 未经说明修改 iOS 代码
- 未经说明修改后端核心业务逻辑
- 未经说明修改数据库结构

### Backend Agent

负责：

- API 接口（FastAPI / Spring Boot / Node.js 等）
- 数据库访问
- 权限认证
- 业务逻辑
- 第三方服务集成

禁止：

- 未经说明大改移动端 UI
- 未经说明修改运维部署配置

### Test Agent

负责：

- iOS 单元测试（XCTest）
- Android 单元测试（JUnit）
- 接口测试
- E2E 测试（Appium / Maestro）
- 测试报告

禁止：

- 未经说明修改业务代码

### Code Review Agent

负责：

- 审查 Pull Request
- 查找安全风险（密钥硬编码、越权访问等）
- 查找性能问题（内存泄漏、主线程阻塞等）
- 查找可维护性问题
- 给出修改建议

禁止：

- 未经说明直接重构大面积代码

### DevOps Agent

负责：

- GitHub Actions（CI/CD）
- Fastlane（自动签名、打包、上架）
- Docker（后端服务容器化）
- 环境变量说明
- 监控与日志建议

禁止：

- 未经说明修改业务功能
- 泄露密钥、Token、签名证书

## 5. 安全规则

- 不允许把 `.env`、密钥、Token、密码、证书文件（.p12/.jks）提交到 GitHub。
- `.env`、`.keystore`、`*.p12`、`google-services.json`（含 API Key）等必须加入 `.gitignore`。
- 如发现密钥泄露，立即在 `.ai/CURRENT_STATE.md` 标记为高风险。
- 数据库迁移必须说明影响范围和回滚方案。
- 涉及用户数据、权限、支付、定位、隐私的修改必须经过 Code Review Agent 审查。

## 6. 移动端特殊规则

### 跨平台一致性

- 两个平台必须保持 API 调用逻辑一致
- 数据结构变更必须同步更新 iOS 和 Android
- UI 差异仅限平台适配，业务逻辑必须对齐

### 证书与签名

- iOS 证书由 DevOps Agent 管理，通过 CI 环境变量注入
- Android Keystore 通过 GitHub Secrets 管理，不入库
- 测试环境可使用调试签名，生产环境必须使用正式签名

### 版本管理

- iOS 版本号（CFBundleVersion / CFBundleShortVersionString）与 Android（versionCode / versionName）必须在 PR 中同步更新
- 版本号变更需记录在 `.ai/DECISIONS.md`

## 7. 完成任务时的固定输出

每个 Agent 完成任务时，必须在最终回复中包含：

- 完成了什么
- 修改了哪些文件
- 如何测试（iOS / Android 分别说明）
- 是否有风险
- 下一步建议
- 已更新哪些 `.ai/` 文件
