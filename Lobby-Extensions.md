# 联机扩展点

当前 `PCL.Plugin.Abstractions` `1.2.1` 尚未定义联机专用的公开 SDK 契约。源码中没有 `ILobbyTunnelProvider`、`ILobbyService`、`PluginExtensionPoints.LobbyTunnelProvider` 或 `RegisterLobbyTunnelProvider` 这类类型。

因此，本页只说明现阶段如何为联机场景预留通用扩展点；具体联机 provider 接口需要在 SDK 中新增并由宿主接入后，才能作为稳定插件 API 使用。

## 当前可用基础

插件可以声明 `RegisterExtension`，通过 [通用扩展点](Extension-Points) 注册自定义贡献对象：

```json
"capabilities": ["RegisterExtension"]
```

```csharp
var extensions = context.Host.Extensions
    ?? throw new InvalidOperationException("Extension API is unavailable.");

_registration = extensions.Register(new PluginExtensionDescriptor<IMyLobbyProvider>
{
    ExtensionPoint = "com.example:lobby-provider",
    Id = "default",
    DisplayName = "Example Lobby Provider",
    Order = 100,
    Contribution = new MyLobbyProvider()
});
```

这种写法只能在“贡献方”和“消费方”已经约定同一个 `ExtensionPoint`、同一个贡献接口时工作。当前宿主联机功能不会自动识别上面的示例扩展点。

## 稳定联机扩展点需要补齐什么

若要把联机能力做成正式插件扩展点，至少需要在 SDK 和宿主中补齐：

- 扩展点常量，例如 `pcl:lobby:tunnel-provider`。
- 贡献接口，例如隧道 provider、会话对象、会话参数和错误模型。
- 宿主读取扩展点贡献并接入联机页面或后台服务的实现。
- 生命周期规则，包括创建、取消、释放和异常处理。
- 安全说明，包括网络连接、外部进程、临时文件和用户确认。

在这些契约进入 `PCL.Plugin.Abstractions` 前，不建议公开发布依赖联机专用接口的插件文档或示例。

## 临时约定建议

如果只是多个自有插件之间临时协作，可以使用通用扩展点，但应把接口定义放在独立共享包中，并在 README 中清楚说明：

- 这是插件间私有约定，不是 PCL Nex 稳定 SDK。
- 需要哪些插件同时安装。
- 贡献对象在哪个线程调用。
- 失败、取消和释放时如何处理。

公开生态中的联机 provider 应等待 SDK 提供稳定契约后再发布。
