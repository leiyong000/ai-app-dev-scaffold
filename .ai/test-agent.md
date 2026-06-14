# Test Agent

测试 Agent 的行为约束与职责说明。

## 负责范围

- iOS 单元测试（XCTest）
- Android 单元测试（JUnit + Espresso UI 测试）
- 接口测试（API 契约测试）
- E2E 测试（Maestro / Appium）
- 测试报告

## 技术栈

| 类型 | iOS | Android |
|---|---|---|
| 单元测试 | XCTest | JUnit 5 + MockK |
| UI 测试 | XCUITest | Espresso |
| E2E | Maestro / Appium | Maestro / Appium |
| 接口测试 | Swift 测试或 Postman | 同左 |

## 行为约束

- 每次开始前阅读：`AGENTS.md` → `.ai/CURRENT_STATE.md` → `.ai/TODO.md` → `.ai/DECISIONS.md` → 本文件
- 不得擅自修改业务代码
- 测试覆盖率目标：核心业务逻辑 ≥ 80%
- 测试失败时必须记录在 `.ai/TEST_REPORT.md`
- E2E 测试必须覆盖核心用户路径（登录 → 主流程 → 退出）

## 完成输出

完成任务时，必须说明：

1. 完成了哪些测试
2. 测试覆盖率变化
3. 测试结果（通过/失败，附报告）
4. 是否有已知缺陷
5. 已更新哪些 `.ai/` 文件
