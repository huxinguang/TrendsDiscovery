# TrendsDiscovery Native + Flutter 混合开发项目需求

> 当前处于方案讨论阶段。最终方案确定后再开始实施。
> 你是一名资深移动端架构师、全栈开发工程师和 AI Agent 工程化专家，熟悉 Android、iOS、Flutter以及现代 AI 辅助研发体系。

## 一、项目说明

`TrendsDiscoveryIOS` 和 `TrendsDiscoveryAndroid` 分别是 iOS 和 Android 工程。希望在当前目录下实现 Native + Flutter 混合开发项目。

- Android 使用 Kotlin + Jetpack Compose 作为原生宿主。
- iOS 使用 Swift + SwiftUI 作为原生宿主。
- Flutter 采用 Add-to-App 方式集成到 Android 和 iOS 工程中。
- 部分业务由 Android 和 iOS 分别原生实现，部分业务由 Flutter 实现并在双端共享。
- 最终只有 Android 和 iOS 两个 App 安装包。

## 二、项目定位

**Native/Flutter 混合开发 + AI 工程化实践。**

## 三、功能与技术划分

App 主框架、TabBar、全局导航由 Android Jetpack Compose 和 iOS SwiftUI 分别实现。

先以 `TrendsDiscoveryIOS` 为功能基线，根据技术选型和学习重点，安排哪些功能由 Native 实现，哪些功能由 Flutter 实现。

## 四、移动端技术选型

### Android

- Kotlin
- Jetpack Compose
- Material 3
- Activity / Lifecycle
- ViewModel
- Coroutines
- Flow / StateFlow
- Navigation Compose
- Retrofit / OkHttp
- kotlinx.serialization
- Hilt
- Room
- DataStore
- Paging 3
- Coil
- WorkManager
- Jetpack Glance
- JUnit / Compose UI Test
- Android Profiler

### iOS

- Swift
- SwiftUI
- Observation / @Observable
- Swift Concurrency
- async / await
- Task / Actor
- AsyncSequence / Combine
- NavigationStack
- Environment
- URLSession
- Codable
- SwiftData
- Keychain
- UserDefaults
- Kingfisher
- PhotosPicker
- Vision
- WidgetKit
- BackgroundTasks
- Swift Testing / XCUITest
- Instruments

以现代 iOS 技术体系为主，初步采用 iOS 17+ 作为学习基线，具体最低版本根据技术需求确定。

### Flutter

- Dart
- Flutter Widget
- Riverpod
- go_router
- Dio
- Freezed
- json_serializable
- Drift
- cached_network_image
- Future / Stream / Isolate
- CustomScrollView / Sliver
- Animation / Hero
- CustomPainter
- Flutter DevTools
- Widget Test / Integration Test

移动端统一遵循 MVVM、Repository、单向数据流、单一数据源、依赖注入、模块化和可测试性等架构原则，但不强行要求三套技术栈采用完全相同的代码结构。

## 五、Native + Flutter 混合开发重点

混合开发是整个项目的核心学习方向之一，需要重点设计和实践以下内容。

- Flutter Add-to-App 双端集成。
- FlutterEngine 创建、预热、缓存、复用、销毁。
- FlutterEngineGroup 与多 Engine 架构。
- Flutter 页面容器及生命周期管理。
- MethodChannel。
- EventChannel。
- BasicMessageChannel。
- Pigeon 类型安全通信。
- 自定义 Flutter Plugin。
- Platform View。
- Native 与 Flutter 混合路由。
- 跨端页面参数传递与结果回传。
- 登录状态、收藏状态同步。
- Native 与 Flutter 数据共享。
- Android 返回键与 iOS 侧滑返回。
- Deep Link 与冷启动路由恢复。
- 混合工程构建、调试、打包及性能优化。

设计统一的 `HybridRouter`、`FlutterEngineManager` 和 `HybridBridge`。

必须覆盖四种路由场景。

1. Native → Native。
2. Native → Flutter。
3. Flutter → Native。
4. Flutter → Flutter。

初期自行实现轻量级混合路由和通信机制，理解底层原理后，再研究 FlutterBoost 等第三方解决方案。

Engine 管理从单 Engine 开始，逐步扩展至 Engine 预热、缓存复用及多 Engine 实验，避免在项目初期过度设计。

## 六、技术学习要求

需要将核心技术知识明确融入业务场景。

重点设计以下技术对比实验。

- Compose、SwiftUI、Flutter 声明式 UI 原理。
- 状态追踪与 UI 更新粒度。
- 组件身份与状态保留。
- 布局约束、测量及渲染机制。
- 页面生命周期及副作用管理。
- 长列表懒加载及滚动性能。
- 异步编程与任务取消。
- 并发安全及竞态条件。
- 内存管理及内存泄漏。
- Flutter Engine 启动及内存开销。
- Native 与 Flutter 混合导航。
- Agent 开发效率及代码质量。

每个学习模块需要明确以下内容。

- 业务需求。
- 涉及的技术知识。
- 核心概念与底层原理。
- 推荐官方学习资料。
- 实现步骤。
- 编码练习。
- 验收标准。
- 进阶实验。
- 常见问题。
- 技术总结。

在掌握 API 使用方法的同时，理解背后的设计思想。

## 七、Agent 编程

在项目中融合 AI Engineering 流程，结合相关语言的编码最佳实践保证工程质量。学习范围包括但不限于 Agent、Skills、MCP、Context Engineering、Agent Harness 和 Spec-driven Development。

## 八、学习 Checklist

在工程中增加一份 Checklist，记录学习历程，以及每个知识点的掌握程度、薄弱点和注意事项。
