# 宿主 API

插件通过 `IPluginContext.Host` 访问宿主能力：

```csharp
public override Task LoadAsync(IPluginContext context, CancellationToken cancellationToken = default)
{
    var host = context.Host;
    host.Core.Hint("Loaded");
    return Task.CompletedTask;
}
```

`IPluginHost` 是能力门面。部分属性只有声明对应 capability 后才可用。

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

`Host.Config` 所有插件都可用。配置键自动归属当前插件命名空间。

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

`Host.Events` 提供事件总线。插件可订阅标准通道，也可以发布插件间自定义事件。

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

标准通道：

| 常量 | 值 |
| --- | --- |
| `PluginEventChannels.HostStarted` | `pcl:host:started` |
| `PluginEventChannels.HostStopping` | `pcl:host:stopping` |
| `PluginEventChannels.SelectedInstanceChanged` | `pcl:instance:selected-changed` |
| `PluginEventChannels.InstanceListChanged` | `pcl:instance:list-changed` |
| `PluginEventChannels.LanguageChanged` | `pcl:ui:language-changed` |
| `PluginEventChannels.CustomPrefix` | `pcl:plugin:` |

## Ui

`Host.Ui` 用于贡献 WPF 面板和页面。需要声明对应 capability。

| 方法 | 需要能力 |
| --- | --- |
| `ContributeSettingsPanel` | `ContributeSettings` |
| `ContributeToolsPanel` | `ContributeTools` |
| `ContributePluginPanel` | `ContributePluginPage` |
| `ContributeNavigationPage` | `ContributeNavigationPage` |
| `ContributeAboutLegalLink` | `ContributeAboutLegal` |
| `InvokeOnUi` / `CheckAccess` | UI 可用时 |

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

设置页面板：

```csharp
var registration = ui.ContributeSettingsPanel(new SettingsPanelDescriptor
{
    Id = "my-settings",
    Title = "My Settings",
    Group = "Plugins",
    Icon = "lucide/sliders",
    Order = 100,
    Factory = () => new CheckBox { Content = "Enabled" }
});
```

跨线程操作 UI：

```csharp
if (!ui.CheckAccess())
{
    ui.InvokeOnUi(() => textBlock.Text = "Updated");
}
```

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

## UriActions

`Host.UriActions` 用于注册外部 URI 动作，需要 `RegisterUriAction`。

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

`Host.Extensions` 是通用扩展点 API，需要 `RegisterExtension`。详见 [通用扩展点](Extension-Points.md)。

## Optional Service

`Host.GetOptionalService(serviceId)` 用于获取宿主暴露的实验性服务。未知服务返回 `null`。

```csharp
var service = context.Host.GetOptionalService("some-service-id");
```

公开插件应优先使用 SDK 中稳定的强类型 API。Optional service 适合宿主与特定插件之间的过渡性功能。
