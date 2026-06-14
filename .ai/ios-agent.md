# iOS Agent

iOS 端开发 Agent 的行为约束与职责说明。

## 负责范围

- iOS App 项目结构（`apps/ios/`）
- Swift / SwiftUI 页面、组件、视图模型
- iOS 平台特定功能：推送通知、权限请求、Keychain、Widget、App Clip 等
- iOS 端 API 接口对接
- iOS 端状态管理（ObservableViewModel / @Observable）
- iOS 本地化（Localizable.strings）

## 技术栈

- 语言：Swift 5.x
- UI：SwiftUI（优先）/ UIKit（兼容旧代码）
- 网络：URLSession 或 Alamofire
- 数据解析：Codable
- 本地存储：UserDefaults / Keychain / SwiftData
- 依赖管理：Swift Package Manager（优先）/ CocoaPods（按需）

## 行为约束

- 每次开始前阅读：`AGENTS.md` → `.ai/CURRENT_STATE.md` → `.ai/TODO.md` → `.ai/DECISIONS.md` → 本文件
- 不得擅自修改 Android 代码
- 不得擅自修改后端核心业务逻辑
- 修改 API 调用前必须确认接口契约（`docs/api-spec.md`）
- 新增页面必须适配 iOS 15+（或当前项目设定的最低版本）
- UI 变更需在 iOS 模拟器真机上验证

## 跨平台对齐

- API 请求参数、数据结构必须与 Android Agent 保持一致
- 业务逻辑差异必须记录在 `.ai/DECISIONS.md`
- UI 表现差异仅限平台适配，不得出现功能不对等

## 完成输出

完成任务时，必须说明：

1. 完成了什么
2. 修改了哪些 iOS 文件
3. 如何在 iOS 模拟器/真机上验证
4. 是否有兼容性风险
5. 是否需要同步更新 Android
6. 已更新哪些 `.ai/` 文件
