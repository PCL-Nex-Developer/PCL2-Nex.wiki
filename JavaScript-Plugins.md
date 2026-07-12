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
  "runtime": "javascript-v8",
  "entryScript": "main.js",
  "minApiVersion": "1.2.1.0",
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

JavaScript 插件没有 `[Plugin]` attribute，运行时清单直接由 `plugin.json` 转换而来。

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
| `ctx.manifest` / `ctx.Manifest` | 插件 manifest |
| `ctx.host` / `ctx.Host` | 宿主 API 门面 |
| `ctx.core` / `ctx.Core` | 核心 API |
| `ctx.config` / `ctx.Config` | 配置 API |
| `ctx.events` / `ctx.Events` | 事件总线 |
| `ctx.ui` / `ctx.Ui` | JS UI facade |
| `ctx.extensions` / `ctx.Extensions` | 通用扩展点 API，声明 `RegisterExtension` 后可用 |
| `ctx.pluginDirectory` | 插件安装目录 |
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

配置保存在当前插件数据目录下的 `config.ini`。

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
      root.setMargin(16, 16, 16, 16);
      root.append(ctx.ui.heading("Hello Tools"));
      root.append(ctx.ui.text("This panel is created by JavaScript."));

      const button = ctx.ui.button("Show Toast");
      button.on("click", function () {
        ctx.toast("Clicked");
      });
      root.append(button);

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
      root.setMargin(16, 16, 16, 16);

      const enabled = ctx.ui.checkbox("Enabled");
      enabled.value = ctx.config.getBool("enabled", true);
      enabled.on("changed", function (_sender, value) {
        ctx.config.set("enabled", value === true);
      });

      root.append(ctx.ui.heading("Hello Settings"));
      root.append(enabled);
      return root;
    }
  );
}
```

## 常用 UI facade

创建元素：

| 方法 | 说明 |
| --- | --- |
| `ctx.ui.vstack()` / `hstack()` | 垂直或水平 `StackPanel` |
| `ctx.ui.grid()` / `wrap()` | `Grid` 或 `WrapPanel` |
| `ctx.ui.border(child)` | `Border` |
| `ctx.ui.text(text)` / `heading(text)` | 文本或标题 |
| `ctx.ui.button(text)` | 按钮 |
| `ctx.ui.input(text)` / `textarea(text)` | 单行或多行输入 |
| `ctx.ui.checkbox(text)` | 复选框 |
| `ctx.ui.comboBox()` / `listBox()` | 选择控件 |
| `ctx.ui.slider(min, max, value)` | 滑块 |
| `ctx.ui.progress(min, max, value)` | 进度条 |
| `ctx.ui.scroll(child)` | 滚动容器 |
| `ctx.ui.create(typeName)` | 按 WPF 类型名创建控件 |

元素包装对象常用方法：

| 方法 | 说明 |
| --- | --- |
| `append(child)` | 添加子元素 |
| `clear()` | 清空子元素或内容 |
| `set(property, value)` / `get(property)` | 读写 WPF 属性 |
| `setMargin(l, t, r, b)` / `setPadding(l, t, r, b)` | 设置外边距或内边距 |
| `setStyle(name, value)` / `setStyles(object)` / `css(text)` | 设置常见样式 |
| `on(eventName, handler)` | 绑定 `click`、`changed`、`textChanged`、`checked` 等事件 |
| `addItem(item)` / `addItems(items)` | 给 `ItemsControl` 添加项 |
| `removeSelf()` | 从父容器移除自己 |

跨线程执行 UI 操作：

```javascript
ctx.ui.run(function () {
  ctx.toast("running on UI thread");
});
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

`load(path)` 和 `require(path)` 都会限制路径必须位于插件目录内。

## 调用 .NET 类型

可以通过 `dotnet` facade 引用 DLL 或获取已加载类型：

```javascript
function load(ctx) {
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

可用别名包括 `loadAssembly`、`reference`、`addReference`、`type`、`newObject`、`staticMember`。

`pcl.vb.eval` 已移除。需要复杂 .NET 逻辑时，请编译为 DLL 后通过 `dotnet.loadAssembly` 引用。

## 限制

JS 插件没有：

- Node.js 标准库。
- npm 包管理。
- 浏览器 DOM。
- `fetch` 等浏览器 API，除非宿主未来显式提供。

JS 插件可以使用宿主提供的 facade、Jint 支持的 ECMAScript 能力，以及显式加载的 .NET 类型。通过 `dotnet` facade 加载 DLL 后，安全边界与 DLL 插件相同。
