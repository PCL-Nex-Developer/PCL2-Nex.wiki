# PCL 插件开发 Wiki

这里是 PCL 插件开发文档的 Wiki 版，面向公开插件作者。

## 推荐阅读顺序

1. [快速开始](Quick-Start.md)
2. [插件包结构](Plugin-Package.md)
3. [C# DLL 插件](CSharp-Plugins.md)
4. [JavaScript 插件](JavaScript-Plugins.md)
5. [Manifest 与能力声明](Manifest-and-Capabilities.md)
6. [宿主 API](Host-API.md)
7. [通用扩展点](Extension-Points.md)
8. [联机扩展点](Lobby-Extensions.md)
9. [构建、打包与安装](Build-Pack-Install.md)
10. [调试、安全与兼容性](Debugging-Security-Compatibility.md)
11. [常见问题](FAQ.md)

## 两种插件形态

PCL 当前支持两类插件：

| 类型 | 入口 | 适合场景 |
| --- | --- | --- |
| C# DLL 插件 | `.dll` + `IPclPlugin` | UI 扩展、工具页、设置页、长期维护的复杂插件 |
| JavaScript 插件 | `main.js` | 快速脚本、轻量 UI、原型验证、简单自动化 |

C# 插件引用 NuGet.org 上的 SDK 包：

```xml
<PackageReference Include="PlainCraftLauncher.Plugin.Abstractions" Version="1.1.0" ExcludeAssets="runtime" />
```

包地址：<https://www.nuget.org/packages/PlainCraftLauncher.Plugin.Abstractions/1.1.0>

注意：NuGet 包 ID 是 `PlainCraftLauncher.Plugin.Abstractions`，但它提供的程序集和命名空间仍是 `PCL.Plugin.Abstractions`。

## 基本原则

- 插件包必须包含 `plugin.json`。
- DLL 插件入口类实现 `IPclPlugin`，通常也标记 `[Plugin(...)]`。
- JS 插件入口脚本实现全局 `load(ctx)`，可选实现 `unload()`。
- 插件只能使用自己在 manifest 中声明过的能力。
- 所有注册项都应在卸载时释放；JS facade 注册项会由宿主自动跟踪，手动注册的对象仍应注意释放。
- 公开插件应依赖 SDK 包，不要直接引用启动器内部项目。
