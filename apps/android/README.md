# Android App

Android 应用项目目录。

## 推荐结构

```
apps/android/
├── app/
│   ├── build.gradle.kts     # 模块构建配置
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/app/
│   │   │   │   ├── App.kt           # Application 入口
│   │   │   │   ├── features/        # 功能模块
│   │   │   │   │   ├── auth/        #   登录注册
│   │   │   │   │   ├── home/        #   首页
│   │   │   │   │   └── profile/     #   个人中心
│   │   │   │   ├── core/            # 核心模块
│   │   │   │   │   ├── network/     #   网络层
│   │   │   │   │   ├── data/        #   数据层
│   │   │   │   │   └── di/          #   依赖注入
│   │   │   │   └── ui/              # 公共 UI 组件
│   │   │   ├── res/                 # 资源文件
│   │   │   └── AndroidManifest.xml
│   │   └── test/                    # 单元测试
│   └── proguard-rules.pro
├── build.gradle.kts         # 项目级构建配置
├── settings.gradle.kts
└── gradle/
    └── wrapper/
```

> 实际结构以 Android Studio 创建的项目为准。
