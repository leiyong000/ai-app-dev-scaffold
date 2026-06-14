# AI App Dev Scaffold

这是一个用于 AI Agent 协作开发移动 App 的项目管理脚手架，适合：

- iOS App（Swift / SwiftUI）
- Android App（Kotlin / Jetpack Compose）
- 后端 API 服务
- GitHub Issue / PR 管理
- Codex、Claude Code、Cursor Agent 等多模型协作

## 使用方法

把本目录复制到你的项目根目录。

然后要求每个 AI Agent 开始任务前先阅读：

```text
AGENTS.md
.ai/CURRENT_STATE.md
.ai/TODO.md
.ai/DECISIONS.md
.ai/对应角色-agent.md
```

每个 AI Agent 完成任务后必须更新：

```text
.ai/CURRENT_STATE.md
.ai/TODO.md
.ai/WORK_LOG.md
```

如有测试，更新：

```text
.ai/TEST_REPORT.md
```

如有重要技术决策，更新：

```text
.ai/DECISIONS.md
```

---

## 🗂️ 核心文件用途索引

### 1. 📜 规则与协作控制 (Rules & Control)

- **`AGENTS.md`**: **[最高指令]** 所有 AI Agent 必须遵守的行为准则、目录结构定义和分工边界。
- **`.ai/CURRENT_STATE.md`**: **[状态快照]** 记录当前代码库的真实状态（Agent 每次开工前必读，干完必写，防止幻觉）。
- **`.ai/TODO.md`**: **[任务看板]** Agent 共享的任务清单，做完打钩，发现新问题往这里加。
- **`.ai/DECISIONS.md`**: **[架构决策]** 记录技术选型和重大变更原因（防止不同 Agent 反复推翻之前的决定）。

### 2. 🤖 Agent 角色定义 (Roles)

- **`.ai/ios-agent.md`**: iOS Agent 的行为约束与技术栈说明。
- **`.ai/android-agent.md`**: Android Agent 的行为约束与技术栈说明。
- **`.ai/backend-agent.md`**: 后端 Agent 的行为约束。
- **`.ai/devops-agent.md`**: 运维/部署 Agent 的行为约束。
- **`.ai/code-review-agent.md`**: 代码审查 Agent 的约束。
- **`.ai/test-agent.md`**: 测试 Agent 的约束。

### 3. 🚀 CI/CD 与自动化 (Automation)

- **`.github/workflows/ci.yml`**: **[构建流水线]** iOS 构建 + Android 构建 + 后端测试的自动化流程。
- **Fastlane**（需配置）：iOS 自动签名打包 + Android 自动打包上架。

### 4. 📚 技术文档 (Docs)

- **`docs/api-spec.md`**: 接口契约文档。
- **`docs/database.md`**: 数据库表结构设计。
- **`docs/github-workflow.md`**: Git 协作工作流。

---

## 📁 目录结构

```
ai-app-dev-scaffold/
├── AGENTS.md                  # 最高指令
├── README.md                  # 使用说明
├── .gitignore                 # 忽略文件
├── .ai/                       # Agent 协作文件
│   ├── CURRENT_STATE.md       # 项目状态
│   ├── TODO.md               # 任务清单
│   ├── DECISIONS.md          # 技术决策
│   ├── WORK_LOG.md           # 工作日志
│   ├── TEST_REPORT.md        # 测试报告
│   ├── ios-agent.md          # iOS Agent 规则
│   ├── android-agent.md      # Android Agent 规则
│   ├── backend-agent.md      # 后端 Agent 规则
│   ├── test-agent.md         # 测试 Agent 规则
│   ├── code-review-agent.md  # 审查 Agent 规则
│   └── devops-agent.md       # 运维 Agent 规则
├── .github/
│   ├── ISSUE_TEMPLATE/       # Issue 模板
│   ├── pull_request_template.md  # PR 模板
│   └── workflows/
│       └── ci.yml            # CI/CD 流水线
├── docs/                     # 技术文档
│   ├── api-spec.md           # API 接口文档
│   ├── database.md           # 数据库设计
│   └── github-workflow.md    # Git 工作流
├── apps/                     # 移动端应用
│   ├── ios/                  # iOS 项目
│   └── android/              # Android 项目
├── services/                 # 服务
│   ├── shared/               # 共享模块（业务逻辑/模型定义）
│   └── api/                  # 后端 API 服务
├── tests/                    # 测试
│   ├── unit/                 # 单元测试
│   ├── integration/          # 集成测试
│   └── e2e/                  # E2E 测试
└── infra/                    # 部署与基础设施
```

---

## 🔄 技术栈迁移指南

如果你决定更换技术栈（例如：iOS 改用 Flutter，Android 改用 React Native），请按以下步骤操作：

1. **更新目录定义**：修改 `AGENTS.md` 中的 "1. 项目类型" 部分。
2. **更新 Agent 规则**：修改对应 `.ai/*-agent.md` 文件中的技术栈和行为约束。
3. **重置状态**：清空 `.ai/CURRENT_STATE.md`，并在 `.ai/DECISIONS.md` 中记录新的技术选型。
4. **修改 CI**：编辑 `.github/workflows/ci.yml`，将构建环境替换为新框架的工具链。
5. **清理旧文件**：删除旧框架对应的依赖文件和构建产物。
