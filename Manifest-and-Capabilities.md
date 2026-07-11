# Manifest 与能力声明

`plugin.json` 描述插件身份、入口、兼容范围和需要的宿主能力。宿主会根据 manifest 决定是否加载插件，以及向插件开放哪些 API。

## 基本示例

```json
{
  "id": "com.example.tools",
  "name": "Example Tools",
  "version": "1.0.0.0",
  "author": "Example",
  "description": "Adds tool panels.",
  "homePageUrl": "https://example.com",
  "entry": "Example.Tools.dll",
  "type": "dotnet",
  "minApiVersion": "1.1.0.0",
  "capabilities": ["ContributeTools"]
}
```

JS 插件只需要把 `entry` 和 `type` 换成脚本入口：

```json
{
  "entry": "main.js",
  "type": "javascript"
}
```

## 字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 插件唯一 ID，建议反向域名格式 |
| `name` | 是 | 显示名称 |
| `version` | 是 | 插件版本号 |
| `author` | 建议 | 作者 |
| `description` | 建议 | 插件描述 |
| `homePageUrl` | 否 | 主页或项目地址 |
| `entry` | 是 | 入口 DLL 或 JS 文件 |
| `type` | 是 | `dotnet` 或 `javascript` |
| `minApiVersion` | 建议 | 所需最低 SDK API 版本 |
| `maxApiVersion` | 否 | 最高兼容 SDK API 版本 |
| `minHostVersion` | 否 | 最低启动器版本 |
| `maxHostVersion` | 否 | 最高兼容启动器版本 |
| `capabilities` | 否 | 能力声明数组 |

## 能力声明

未声明的能力不会开放给插件。例如没有声明 `ContributeTools` 时，`context.Host.Ui` 即使存在，也不允许注册工具页。

| 能力 | 对应 API | 说明 |
| --- | --- | --- |
| `ContributeSettings` | `Host.Ui` | 注册设置页面板 |
| `ContributeTools` | `Host.Ui` | 注册工具页面板 |
| `ReadInstanceInfo` | `Host.Instances` | 读取实例只读信息 |
| `SubscribeInstanceEvents` | `Host.Events` | 订阅实例生命周期事件 |
| `RegisterCliCommand` | `Host.Commands` | 注册 CLI 子命令 |
| `RegisterDownloadSource` | 实验性 | 注册下载源适配器 |
| `ContributePluginPage` | `Host.Ui` | 向插件页贡献侧边栏入口和面板 |
| `ContributeNavigationPage` | `Host.Ui` | 向主导航贡献页面 |
| `RegisterExtension` | `Host.Extensions` | 注册通用扩展点贡献 |
| `RegisterUriAction` | `Host.UriActions` | 注册外部 URI 动作 |
| `ContributeAboutLegal` | `Host.Ui` | 向关于页法律信息区域贡献链接 |

基础能力不需要声明：

- `Host.Core`
- `Host.Config`
- `Host.Events` 的基础插件事件能力

## C# Attribute 与 manifest

C# 插件入口类通常使用 `[Plugin(...)]` 标注：

```csharp
[Plugin(
    id: "com.example.tools",
    name: "Example Tools",
    version: "1.0.0.0",
    Author = "Example",
    Description = "Adds tool panels.",
    MinApiVersion = "1.1.0.0",
    Capabilities = PluginCapabilities.ContributeTools,
    LoadTiming = PluginLoadTiming.WindowCreated)]
public sealed class ExampleToolsPlugin : PclPluginBase
{
}
```

`plugin.json` 仍建议随包提供。它让宿主在加载程序集前就能知道插件元数据和能力需求。

## 加载时机

| 值 | 说明 |
| --- | --- |
| `WindowCreated` | 主窗体创建后加载，推荐多数插件使用 |
| `Loaded` | 更早阶段加载，UI 尚未完全就绪，适合不操作 UI 的插件 |

需要 UI 的插件应使用 `WindowCreated`。

## 兼容性建议

- 使用新 SDK API 时提高 `minApiVersion`。
- 只有在明确知道某个未来版本不兼容时才设置 `maxApiVersion`。
- 插件 ID 发布后不要随意更改；它通常会影响配置目录和用户识别。
- 能力越少越好，按实际需要声明。
