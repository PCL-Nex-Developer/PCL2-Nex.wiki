# GitHub Wiki 上传说明

这个目录是一套可直接上传到 GitHub Wiki 的页面。

## 页面文件

- `Home.md` 是 Wiki 首页。
- `_Sidebar.md` 是 GitHub Wiki 侧边栏。
- 其他 Markdown 文件是拆分后的主题页。

## 上传方式

GitHub Wiki 本质是一个独立 Git 仓库，地址通常是：

```text
https://github.com/<owner>/<repo>.wiki.git
```

可以把本目录内容复制到 Wiki 仓库根目录后提交。

示例：

```powershell
git clone https://github.com/<owner>/<repo>.wiki.git wiki
Copy-Item .\GitHubWiki\* .\wiki\ -Recurse -Force
Set-Location .\wiki
git add .
git commit -m "Add plugin development wiki"
git push
```

如果 GitHub 页面上还没有启用 Wiki，先在仓库设置中启用 Wiki 功能。
