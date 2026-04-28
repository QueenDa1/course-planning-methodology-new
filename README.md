# GitHub Pages 发布包

这个文件夹已经整理成 GitHub Pages 可直接发布的结构。

## 对应的链接形式

如果 GitHub 用户名是 `yourname`，仓库名是 `course-planning-methodology-new`，发布后的地址会是：

`https://yourname.github.io/course-planning-methodology-new/`

这和你提供的：

`https://queenda1.github.io/course-planning-methodology/`

是同一种生成方式，只是仓库名不同，不会覆盖原链接。

## 当前文件

- `index.html`：网页首页
- `.nojekyll`：避免 GitHub Pages 误处理静态文件

## 最短发布步骤

1. 在 GitHub 新建仓库 `course-planning-methodology-new`
2. 把这个文件夹里的内容上传到仓库根目录
3. 打开仓库 `Settings -> Pages`
4. Source 选择 `Deploy from a branch`
5. Branch 选择 `main` 和 `/root`
6. 保存后等待 GitHub Pages 发布

## 说明

当前这台电脑没有已经登录可直接发 GitHub Pages 的命令行工具，所以我先把发布包准备好了。只要登录 GitHub 并上传，就能得到一个新的长期链接。
