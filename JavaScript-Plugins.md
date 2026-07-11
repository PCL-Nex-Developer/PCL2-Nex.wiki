# JavaScript 插件

JavaScript 插件适合快速脚本、轻量 UI、原型验证和简单自动化。它运行在 Jint 中，不是 Node.js，也不是浏览器环境。

## 入口结构

插件目录：

```text
Plugins/
  com.example.script/
    plugin.json
    main.js
    lib/
      helper.js
```

`plugin.json`：

```json
{
  "id": "com.example.script",
  "name": "Script Plugin",
  "version": "1.0.0.0",
  "author": "Example",
  "description": "A JavaScript plugin.",
  "entry": "main.js",
  "type": "javascript",
  "minApiVersion": "1.1.0.0",
  "capabilities": ["ContributeTools"]
}
```

`main.js`：

```javascript
function load(ctx) {
  ctx.toast("Hello from JavaScript plugin");
  ctx.log("JS plugin loaded");
}

function unload() {
  // 可选。宿主卸载插件时调用。
}
```

## 全局对象

入口脚本执行时，宿主注入这些全局对象：

| 名称 | 说明 |
| --- | --- |
| `ctx` / `pcl` | JavaScript 插件上下文 |
| `dotnet` / `clr` / `host` | .NET facade，用于加载 DLL 和创建 .NET 对象 |
| `require(path)` | 执行插件目录内另一个 JS 文件并返回结果 |
| `load(path)` | 读取插件目录内另一个 JS 文件文本 |
| `Console` | .NET `System.Console` 类型 |
| WPF 控件类型 | 如 `Button`、`TextBlock`、`StackPanel`、`Grid` |

`ctx` 常用属性：

| 属性 | 说明 |
| --- | --- |
| `ctx.manifest` | 插件 manifest |
| `ctx.host` | 宿主 API 门面 |
| `ctx.core` | 核心 API |
| `ctx.config` | 配置 API |
| `ctx.events` | 事件总线 |
| `ctx.ui` | JS UI facade |
| `ctx.extensions` | 通用扩展点 API，声明 `RegisterExtension` 后可用 |
| `ctx.pluginDirectory` | 插件目录 |
| `ctx.dataDirectory` | 插件数据目录 |
| `ctx.application` | WPF Application |
| `ctx.mainWindow` | 主窗口 |

快捷方法：

```javascript
ctx.toast("message");
ctx.hint("message");
ctx.warn("warning");
ctx.log("log message");
```

## 使用配置

```javascript
function load(ctx) {
  const count = ctx.config.getInt("count", 0);
  ctx.config.set("count", count + 1);
  ctx.toast("Loaded " + (count + 1) + " times");
}
```

配置键会自动归属当前插件命名空间。

## 注册工具页

manifest 需要声明：

```json
"capabilities": ["ContributeTools"]
```

脚本：

```javascript
function load(ctx) {
  ctx.ui.registerToolsPanel(
    "hello-tools",
    "Hello Tools",
    "Plugins",
    "lucide/puzzle",
    100,
    function () {
      const root = ctx.ui.vstack();
      root.margin(16);
      root.add(ctx.ui.heading("Hello Tools"));
      root.add(ctx.ui.text("This panel is created by JavaScript."));

      const button = ctx.ui.button("Show Toast");
      button.onClick(function () {
        ctx.toast("Clicked");
      });
      root.add(button);

      return root;
    }
  );
}
```

JS UI facade 会跟踪注册项，插件卸载时自动释放这些注册。

## 注册设置页

manifest 需要声明：

```json
"capabilities": ["ContributeSettings"]
```

脚本：

```javascript
function load(ctx) {
  ctx.ui.registerSettingsPanel(
    "hello-settings",
    "Hello Settings",
    "Plugins",
    "lucide/sliders",
    100,
    function () {
      const root = ctx.ui.vstack();
      root.margin(16);

      const enabled = ctx.ui.checkbox("Enabled");
      enabled.set("IsChecked", ctx.config.getBool("enabled", true));
      enabled.onClick(function () {
        ctx.config.set("enabled", enabled.get("IsChecked") === true);
      });

      root.add(ctx.ui.heading("Hello Settings"));
      root.add(enabled);
      return root;
    }
  );
}
```

## 使用 `require`

`require(path)` 只能加载插件目录内的脚本。它不是 Node.js 的 CommonJS 模块系统，没有 `node_modules` 搜索。

`lib/helper.js`：

```javascript
(function () {
  return {
    message: function () {
      return "Hello from helper";
    }
  };
})()
```

`main.js`：

```javascript
function load(ctx) {
  const helper = require("lib/helper.js");
  ctx.toast(helper.message());
}
```

## 调用 .NET 类型

可以通过 `dotnet` facade 引用 DLL 或获取已加载类型：

```javascript
function load(ctx) {
  const versionType = dotnet.type("System.Version");
  const version = dotnet.newObject("System.Version", 1, 2, 3, 4);
  ctx.log(version.toString());
}
```

加载插件目录内 DLL：

```javascript
function load(ctx) {
  dotnet.loadAssembly("MyBridge.dll");
  const bridge = dotnet.newObject("Example.MyBridge");
  ctx.toast(bridge.GetMessage());
}
```

`pcl.vb.eval` 已移除。需要复杂 .NET 逻辑时，请编译为 DLL 后通过 `dotnet.loadAssembly` 引用。

## 限制

JS 插件没有：

- Node.js 标准库。
- npm 包管理。
- 浏览器 DOM。
- `fetch` 等浏览器 API，除非宿主未来显式提供。

JS 插件可以使用宿主提供的 facade、Jint 支持的 ECMAScript 能力，以及显式加载的 .NET 类型。
