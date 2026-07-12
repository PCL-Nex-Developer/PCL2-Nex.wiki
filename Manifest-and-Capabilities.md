# Manifest 与能力声明

`plugin.json` 描述插件身份、入口、兼容范围和需要的宿主能力。宿主会先读取清单进行安装和运行兼容性校验，再决定是否加载插件。

## 基本示例

C# DLL 插件：

```json
{
  "id": "com.example.tools",
  "name": "Example Tools",
  "version": "1.0.0.0",
  "author": "Example",
  "description": "Adds tool panels.",
  "homepageUrl": "https://example.com",
  "runtime": "dotnet",
  "entryAssembly": "Example.Tools.dll",
  "minApiVersion": "1.2.1.0",
  "capabilities": ["ContributeTools"]
}
```

JavaScript 插件：

```json
{
  "id": "com.example.script",
  "name": "Script Plugin",
  "version": "1.0.0.0",
  "author": "Example",
  "runtime": "javascript-v8",
  "entryScript": "main.js",
  "minApiVersion": "1.2.1.0",
  "capabilities": ["ContributePluginPage"]
}
```

## 字段说明

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 插件唯一 ID，建议反向域名格式 |
| `name` | 是 | 显示名称 |
| `version` | 是 | 插件版本号，需能解析为 `System.Version` |
| `author` | 建议 | 作者 |
| `description` | 建议 | 插件描述 |
| `homepageUrl` | 否 | 主页或项目地址 |
| `runtime` | 否 | `dotnet` 或 `javascript-v8`，省略时默认为 `dotnet` |
| `entryAssembly` | C# 必填 | 入口 DLL 相对路径 |
| `entryScript` | JS 必填 | 入口脚本相对路径 |
| `minApiVersion` | 是 | 所需最低 SDK API 版本 |
| `maxApiVersion` | 否 | 最高兼容 SDK API 版本 |
| `minHostVersion` | 否 | 最低启动器版本 |
| `maxHostVersion` | 否 | 最高兼容启动器版本 |
| `capabilities` | 否 | 能力声明数组 |
| `license` | 否 | 许可证标识 |
| `icon` | 否 | 图标相对路径 |
| `startupIcon` | 否 | 启动加载窗口图标相对路径 |
| `windowIcon` | 否 | 主窗口任务栏/标题栏图标相对路径 |
| `titleLogo` | 否 | 标题栏 Logo 图片相对路径 |
| `screenshots` | 否 | 截图相对路径数组 |

JSON 解析大小写不敏感，允许注释和尾随逗号。版本字段可写字符串，能力可写枚举名字符串。

## 能力声明

未声明的能力不会开放给插件。例如没有声明 `ContributeTools`、`ContributeSettings`、`ContributePluginPage`、`ContributeNavigationPage` 或 `ContributeAboutLegal` 时，`context.Host.Ui` 会返回 `null`。

| 能力 | 对应 API | 说明 |
| --- | --- | --- |
| `None` | 基础 API | 不请求额外能力 |
| `ContributeSettings` | `Host.Ui` | 注册设置页面板 |
| `ContributeTools` | `Host.Ui` | 注册工具页面板 |
| `ReadInstanceInfo` | `Host.Instances` | 读取实例只读信息 |
| `SubscribeInstanceEvents` | `Host.Events` | 预留给实例事件订阅语义；当前应以实际事件发布情况为准 |
| `RegisterCliCommand` | `Host.Commands` | 注册 CLI 子命令；当前契约与注册表已存在，实际派发以宿主版本为准 |
| `ContributePluginPage` | `Host.Ui` | 向插件页贡献侧边栏入口和面板 |
| `ContributeNavigationPage` | `Host.Ui` | 向主导航贡献页面 |
| `RegisterExtension` | `Host.Extensions` | 注册通用扩展点贡献 |
| `RegisterUriAction` | `Host.UriActions` | 注册外部 URI 动作 |
| `ContributeAboutLegal` | `Host.Ui` | 向关于页法律信息区域贡献链接 |

基础能力不需要声明：

- `Host.Core`
- `Host.Config`
- `Host.Events` 的插件自定义事件发布与订阅能力

## C# Attribute 与 manifest

C# 插件入口类通常使用 `[Plugin(...)]` 标注：

```csharp
[Plugin(
    id: "com.example.tools",
    name: "Example Tools",
    version: "1.0.0.0",
    Author = "Example",
    Description = "Adds tool panels.",
    MinApiVersion = "1.2.1.0",
    Capabilities = PluginCapabilities.ContributeTools,
    LoadTiming = PluginLoadTiming.WindowCreated)]
public sealed class ExampleToolsPlugin : PclPluginBase
{
}
```

`plugin.json` 仍必须随包提供。它让宿主在加载程序集前就能知道插件元数据、入口 DLL 和能力需求。C# 运行时入口由 DLL 内的 `[Plugin]` 决定，因此两处信息应保持一致。

JavaScript 插件没有 `[Plugin]`，运行时清单直接由 `plugin.json` 转换而来。

## 加载时机

| 值 | 说明 |
| --- | --- |
| `WindowCreated` | 主窗体创建后加载，推荐多数插件使用 |
| `Loaded` | 更早阶段加载，UI 尚未完全就绪，适合不操作 UI 的插件 |

C# 插件可在 `[Plugin]` 中设置 `LoadTiming`。当前结构化插件加载器在 `WindowCreated` 阶段扫描包；需要 UI 的插件应使用 `WindowCreated`。

## 兼容性建议

- 使用新 SDK API 时提高 `minApiVersion`。
- 只有在明确知道某个未来版本不兼容时才设置 `maxApiVersion`。
- 插件 ID 发布后不要随意更改；它会影响配置目录、启用状态和用户识别。
- 能力越少越好，按实际需要声明。
- C# 插件的 `plugin.json` 和 `[Plugin]` 中的身份、版本和能力应同步维护。
