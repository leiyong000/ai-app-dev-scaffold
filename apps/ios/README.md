# iOS App

iOS 应用项目目录。

## 推荐结构

```
apps/ios/
├── App.xcodeproj/           # Xcode 项目文件
├── App/
│   ├── App.swift            # 入口
│   ├── Info.plist           # 配置
│   ├── Features/            # 功能模块（按业务划分）
│   │   ├── Auth/            #   登录注册
│   │   ├── Home/            #   首页
│   │   └── Profile/         #   个人中心
│   ├── Core/                # 核心模块
│   │   ├── Network/         #   网络层
│   │   ├── Storage/         #   本地存储
│   │   └── Utilities/       #   工具类
│   ├── UI/                  # 公共 UI 组件
│   └── Resources/           # 资源文件
│       ├── Assets.xcassets/ #   图片资源
│       └── Localizable.strings  # 多语言
├── Tests/                   # 单元测试
└── Package.swift            # SPM 依赖（如使用）
```

> 实际结构以 Xcode 创建的项目为准。
