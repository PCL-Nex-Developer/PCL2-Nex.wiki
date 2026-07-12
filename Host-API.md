# 宿主 API

插件通过 `IPluginContext.Host` 访问宿主能力：

```csharp
public override Task LoadAsync(IPluginContext context, CancellationToken cancellationToken = default)
{
    context.Host.Core.Hint("Loaded");
    return Task.CompletedTask;
}
```

`IPluginHost` 是能力门面。`Core`、`Config`、`Events` 对所有插件可用；其他属性只有声明对应 capability 且宿主桥接就绪时才会返回非 null。

## Core

`Host.Core` 所有插件都可用。

| 成员 | 说明 |
| --- | --- |
| `GetLogger(category)` | 获取插件日志器 |
| `Hint(message, type)` | 显示短提示 |
| `CurrentLanguage` | 当前语言代码 |
| `Localize(key, fallback)` | 获取本地化文本 |
| `HostVersion` | 宿主版本 |

示例：

```csharp
var logger = context.Host.Core.GetLogger("main");
logger.Info("Plugin loaded.");
context.Host.Core.Hint("Done", PluginHintType.Success);
```

日志级别：

```csharp
logger.Trace("trace");
logger.Debug("debug");
logger.Info("info");
logger.Warn("warn");
logger.Error("error", exception);
```

## Config

`Host.Config` 所有插件都可用。当前实现会在插件数据目录下维护 `config.ini`，采用扁平 `key=value` 格式。

```csharp
var enabled = context.Host.Config.GetBool("enabled", true);
var name = context.Host.Config.GetString("name", "Steve");

context.Host.Config.Set("enabled", enabled);
context.Host.Config.Set("name", name);
```

支持类型：

| 方法 | 类型 |
| --- | --- |
| `GetString` / `Set(string)` | string |
| `GetInt` / `Set(int)` | int |
| `GetBool` / `Set(bool)` | bool |
| `GetDouble` / `Set(double)` | double |

其他方法：

```csharp
context.Host.Config.Contains("key");
context.Host.Config.Remove("key");
foreach (var key in context.Host.Config.Keys()) { }
```

## Events

`Host.Events` 提供插件事件总线。插件可在指定通道上发布和订阅 `PluginEvent` 派生类型。

```csharp
private IDisposable? _subscription;

public override Task LoadAsync(IPluginContext context, CancellationToken cancellationToken = default)
{
    _subscription = context.Host.Events.Subscribe<MyPluginEvent>(
        "pcl:plugin:example",
        evt => context.Host.Core.GetLogger("events").Info(evt.Message));

    return Task.CompletedTask;
}

public override Task UnloadAsync(CancellationToken cancellationToken = default)
{
    _subscription?.Dispose();
    return Task.CompletedTask;
}

public sealed class MyPluginEvent : PluginEvent
{
    public required string Message { get; init; }
}
```

发布事件：

```csharp
await context.Host.Events.PublishAsync(
    "pcl:plugin:example",
    new MyPluginEvent { Source = context.Manifest.Id, Message = "Hello" });
```

SDK 定义了标准通道常量：

| 常量 | 值 |
| --- | --- |
| `PluginEventChannels.HostStarted` | `pcl:host:started` |
| `PluginEventChannels.HostStopping` | `pcl:host:stopping` |
| `PluginEventChannels.SelectedInstanceChanged` | `pcl:instance:selected-changed` |
| `PluginEventChannels.InstanceListChanged` | `pcl:instance:list-changed` |
| `PluginEventChannels.LanguageChanged` | `pcl:ui:language-changed` |
| `PluginEventChannels.CustomPrefix` | `pcl:plugin:` |

这些常量用于统一命名。当前宿主版本中，部分标准通道可能尚未由宿主主动发布；插件之间的自定义通道可直接使用。

## Ui

`Host.Ui` 用于贡献 WPF 面板和页面。需要声明对应 capability。宿主会在 UI 线程调用面板工厂。

| 方法 | 需要能力 |
| --- | --- |
| `ContributeSettingsPanel` | `ContributeSettings` |
| `ContributeToolsPanel` | `ContributeTools` |
| `ContributePluginPanel` | `ContributePluginPage` |
| `ContributeNavigationPage` | `ContributeNavigationPage` |
| `ContributeAboutLegalLink` | `ContributeAboutLegal` |
| `InvokeOnUi` / `CheckAccess` | 任一 UI 能力使 `Host.Ui` 可用 |

工具页面板：

```csharp
var ui = context.Host.Ui ?? throw new InvalidOperationException("UI API is unavailable.");

var registration = ui.ContributeToolsPanel(new ToolsPanelDescriptor
{
    Id = "my-tools",
    Title = "My Tools",
    Group = "Plugins",
    Icon = "lucide/wrench",
    Order = 100,
    Factory = () => new TextBlock { Text = "Hello" }
});
```

插件页面板：

```csharp
var registration = ui.ContributePluginPanel(new PluginPanelDescriptor
{
    Id = "my-page",
    Title = "My Page",
    Icon = "lucide/puzzle",
    Order = 100,
    Factory = () => new TextBlock { Text = "Plugin page" }
});
```

跨线程操作 UI：

```csharp
if (!ui.CheckAccess())
{
    ui.InvokeOnUi(() => textBlock.Text = "Updated");
}
```

## Instances

`Host.Instances` 用于读取实例只读信息，需要 `ReadInstanceInfo`。

```csharp
var instances = context.Host.Instances
    ?? throw new InvalidOperationException("Instance API is unavailable.");

foreach (var instance in instances.Instances)
{
    context.Host.Core.GetLogger("instances").Info($"{instance.Name}: {instance.Version}");
}
```

`InstanceInfo` 只包含展示所需的元信息：`Id`、`Name`、`Path`、`Version`、`Loader`、`LoaderVersion`、`IconPath`。公开 SDK 不暴露启动、登录或账户令牌入口。

## Commands

`Host.Commands` 用于注册 CLI 子命令，需要 `RegisterCliCommand`。

```csharp
var commands = context.Host.Commands ?? throw new InvalidOperationException("CLI API is unavailable.");

var registration = commands.RegisterCommand(new CliCommandDescriptor
{
    Name = "hello",
    Description = "Print hello",
    Usage = "PCL.exe hello [name]",
    Handler = args =>
    {
        Console.WriteLine(args.Length > 0 ? $"Hello {args[0]}" : "Hello");
        return 0;
    }
});
```

当前 SDK 和宿主注册表已提供该契约；具体命令行派发是否已在用户使用的宿主版本接入，请以该版本启动参数处理实现为准。

## UriActions

`Host.UriActions` 用于注册外部 URI 动作，需要 `RegisterUriAction`。当前宿主已在 `pcl://plugin?...` 路径接入插件动作派发。

```csharp
var uriActions = context.Host.UriActions ?? throw new InvalidOperationException("URI API is unavailable.");

var registration = uriActions.RegisterAction(new UriActionDescriptor
{
    Name = "open",
    Description = "Open plugin panel",
    Usage = "pcl://plugin?plugin=com.example.tools&action=open",
    Handler = actionContext =>
    {
        var tab = actionContext.GetQueryValue("tab");
    }
});
```

## Extensions

`Host.Extensions` 是通用扩展点 API，需要 `RegisterExtension`。详见 [通用扩展点](Extension-Points)。

## API 边界

公开插件 SDK 有意不暴露 Minecraft 启动、账户登录、主题/品牌资产修改等入口。不要通过引用启动器内部项目绕过这些边界；如果确实需要新能力，应先把能力沉淀为稳定 SDK 契约。
