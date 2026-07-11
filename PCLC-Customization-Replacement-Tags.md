# 替换标记

> **注意：🚧 文档尚未完善**
> 本文档仍在持续完善中，部分内容可能不完整、未验证或暂未覆盖最新实现。
> 
> 如果你有兴趣，欢迎提交 Pull Request 来完善本文档。


> **作者**: 龙腾猫跃

在部分设置、自定义主页和帮助中，可以使用类似 `{time}` 的替换标记，它可以动态替换设置和文件中的某些部分。

例如，在 设置 → 启动选项 → 游戏窗口标题 中输入 `现在是 {time}`，在启动游戏后就能在游戏窗口看到当前时间。

你也可以在 XAML 中直接使用替换标记，例如：

```xaml
<TextBlock Text="现在是 {time}" />
```

就会被自动替换为：

现在是 <CurrentTime />

## 替换标记 - PCL Wiki

---

> 来源：本页移植自 [PCLC Docs](https://docs.pclc.cc/ce/customization/replacement-tags)，原文按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans) 发布。为适配 GitHub Wiki，已转换部分内部链接、资源链接和提示块格式。
