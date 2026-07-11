# 联机扩展点

联机功能通过通用扩展点暴露。插件不再使用专用的 `Host.LobbyTunnels`，而是通过 `Host.Extensions` 注册联机贡献。

## 需要的能力

manifest：

```json
"capabilities": ["RegisterExtension"]
```

C# Attribute：

```csharp
Capabilities = PluginCapabilities.RegisterExtension
```

## 内置联机扩展点

| 扩展点 | 常量 | 贡献类型 |
| --- | --- | --- |
| 联机隧道提供者 | `PluginExtensionPoints.LobbyTunnelProvider` | `ILobbyTunnelProvider` |
| 联机功能服务 | `PluginExtensionPoints.LobbyService` | `ILobbyService` |

通常第三方网络实现只需要注册 `ILobbyTunnelProvider`。如果插件要替换整套联机页面背后的服务逻辑，才需要实现 `ILobbyService`。

## 注册隧道提供者

SDK 提供便捷扩展方法：

```csharp
var extensions = context.Host.Extensions
    ?? throw new InvalidOperationException("Extension API is unavailable.");

_providerRegistration = extensions.RegisterLobbyTunnelProvider(new MyTunnelProvider());
```

完整示例：

```csharp
public sealed class MyLobbyPlugin : PclPluginBase
{
    private IDisposable? _providerRegistration;

    public override Task LoadAsync(IPluginContext context, CancellationToken cancellationToken = default)
    {
        var extensions = context.Host.Extensions
            ?? throw new InvalidOperationException("Extension API is unavailable.");

        _providerRegistration = extensions.RegisterLobbyTunnelProvider(new MyTunnelProvider());
        return Task.CompletedTask;
    }

    public override Task UnloadAsync(CancellationToken cancellationToken = default)
    {
        _providerRegistration?.Dispose();
        _providerRegistration = null;
        return Task.CompletedTask;
    }
}
```

## ILobbyTunnelProvider

```csharp
public interface ILobbyTunnelProvider
{
    string Id { get; }
    string DisplayName { get; }
    string Version { get; }
    bool IsAvailable { get; }
    string? UnavailableReason { get; }
    Task<ILobbyTunnelSession> CreateSessionAsync(
        LobbyTunnelSessionOptions options,
        CancellationToken cancellationToken = default);
}
```

字段建议：

| 成员 | 说明 |
| --- | --- |
| `Id` | 稳定 ID，例如 `easytier` |
| `DisplayName` | 展示名，例如 `EasyTier` |
| `Version` | 提供者版本或底层组件版本 |
| `IsAvailable` | 当前是否可创建会话 |
| `UnavailableReason` | 不可用原因，用于日志或 UI |
| `CreateSessionAsync` | 创建并启动隧道会话 |

## LobbyTunnelSessionOptions

创建会话时宿主传入：

| 字段 | 说明 |
| --- | --- |
| `LobbyCode` | 联机码 |
| `NetworkName` | 网络名称 |
| `NetworkSecret` | 网络密钥 |
| `MachineId` | 当前机器 ID |
| `PlayerName` | 玩家名 |
| `IsHost` | 是否为房主 |
| `MinecraftPort` | Minecraft 本地端口 |
| `ScaffoldingPort` | 宿主辅助端口 |
| `RelayServers` | 中继服务器列表 |
| `PreferredProtocol` | 首选协议，常见值 `tcp` / `udp` |
| `TryPunchSymmetricNat` | 是否尝试对称 NAT 打洞 |
| `EnableIPv6` | 是否启用 IPv6 |
| `UseLatencyFirstMode` | 是否优先低延迟 |
| `EnableDebugOutput` | 是否启用调试输出 |

## ILobbyTunnelSession

```csharp
public interface ILobbyTunnelSession : IAsyncDisposable
{
    string LobbyCode { get; }
    int MinecraftPort { get; }
    LobbyTunnelPeerInfo? HostPeer { get; }
    Task<int> AddPortForwardAsync(string targetIp, int targetPort, CancellationToken cancellationToken = default);
}
```

会话对象负责：

- 管理底层隧道进程或连接。
- 暴露联机码和端口信息。
- 为加入方添加本地端口转发。
- 在 `DisposeAsync` 中关闭连接、停止进程、释放临时文件。

## 注册联机服务

`ILobbyService` 是更高层的完整联机服务接口。它驱动宿主联机页面的数据、状态和操作。

```csharp
_serviceRegistration = extensions.RegisterLobbyService(
    new MyLobbyService(),
    id: "default",
    displayName: "My Lobby Service");
```

`ILobbyService` 涉及：

- 房间发现。
- 创建/加入/离开联机。
- 玩家列表和世界列表。
- 账号登录状态。
- 公告和中继服务器。
- 设置同步。
- 服务状态事件。

如果只是接入新的网络隧道，一般不要实现完整 `ILobbyService`，实现 `ILobbyTunnelProvider` 即可。

## 错误处理建议

- `IsAvailable=false` 时给出清晰的 `UnavailableReason`。
- `CreateSessionAsync` 失败应抛出带上下文的异常，宿主会记录。
- 底层进程启动后，应在取消或异常时清理残留进程。
- `DisposeAsync` 应尽量容忍重复调用。
- 不要在隧道 provider 中直接操作宿主 UI。
