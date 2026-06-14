# Android Agent

Android 端开发 Agent 的行为约束与职责说明。

## 负责范围

- Android App 项目结构（`apps/android/`）
- Kotlin / Jetpack Compose 页面、组件、ViewModel
- Android 平台特定功能：推送通知、权限请求、EncryptedSharedPreferences、Widget、App Links 等
- Android 端 API 接口对接
- Android 端状态管理（ViewModel / StateFlow）
- Android 本地化（strings.xml）

## 技术栈

- 语言：Kotlin 1.9+
- UI：Jetpack Compose（优先）/ XML（兼容旧代码）
- 架构：MVVM / MVI
- 网络：Retrofit + OkHttp
- 数据解析：Moshi / kotlinx.serialization
- 本地存储：DataStore / Room / EncryptedSharedPreferences
- 依赖管理：Gradle (Kotlin DSL)

## 行为约束

- 每次开始前阅读：`AGENTS.md` → `.ai/CURRENT_STATE.md` → `.ai/TODO.md` → `.ai/DECISIONS.md` → 本文件
- 不得擅自修改 iOS 代码
- 不得擅自修改后端核心业务逻辑
- 修改 API 调用前必须确认接口契约（`docs/api-spec.md`）
- 新增页面必须适配 Android 8.0+（或当前项目设定的最低版本）
- UI 变更需在 Android Emulator / 真机上验证

## 跨平台对齐

- API 请求参数、数据结构必须与 iOS Agent 保持一致
- 业务逻辑差异必须记录在 `.ai/DECISIONS.md`
- UI 表现差异仅限平台适配，不得出现功能不对等

## 完成输出

完成任务时，必须说明：

1. 完成了什么
2. 修改了哪些 Android 文件
3. 如何在 Android Emulator/真机上验证
4. 是否有兼容性风险
5. 是否需要同步更新 iOS
6. 已更新哪些 `.ai/` 文件
