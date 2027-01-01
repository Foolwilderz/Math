# 数学笔记

用 [Obsidian](https://obsidian.md/) 写作、用 [Quartz](https://quartz.jzhao.xyz/) 发布到 GitHub Pages 的数学笔记仓库。

站点地址：<https://foolwilderz.github.io/Math/>

## 目录结构

```text
Math/
├─ content/                    # Quartz 读取的笔记目录（可在 Obsidian 中打开）
│  ├─ index.md                 # 首页
│  └─ notes/                   # 所有公开笔记放在这里
│     └─ Weyl等分布准则.md     # 第一篇笔记
├─ quartz.config.yaml          # 站点配置（LaTeX 引擎、标题、字体等）
├─ .github/workflows/deploy.yml# 推送到 main 后自动构建并部署到 GitHub Pages
└─ README.md
```

## 以后怎么上传新笔记

只需把 Obsidian 笔记（Markdown 文件）保存到：

```text
content/notes/<笔记名>.md
```

例如：

```text
content/notes/遍历理论中的Poincaré回归定理.md
```

然后把改动推送到 GitHub 的 `main` 分支，GitHub Actions 会自动重新构建 Quartz 并部署站点。`content/notes/` 下的新笔记会自动出现在：

- 左侧的笔记目录（Explorer）中；
- `notes/` 文件夹列表页中；
- 全站搜索中。

如果要直接把这些笔记和已有的 Obsidian 仓库一起管理，可以把整个 `content/` 目录作为 Obsidian 的一个 vault（或把现有公开笔记复制到 `content/notes/` 后在这个 vault 中继续编辑）。

### 笔记的推荐写法

- 使用标准 Markdown 和 Obsidian 语法；Quartz 支持 `[[双链]]`、标签、Callout 等。
- 公式用标准 LaTeX：

  ```markdown
  行内公式：$E=mc^2$

  $$
  \begin{aligned}
  a &= b \\
  c &= d
  \end{aligned}
  $$
  ```

  块级公式的 `$$` 需要各自独占一行。Quartz 已经配置为 MathJax 渲染，直接按 Obsidian 里的写法写即可；不需要 GitHub 原生 Markdown 的兼容技巧（例如用反引号包裹行内公式，或用 `\cr` 代替换行）。
- 推荐在 frontmatter 里写 `title`，正文中不要再写一遍同名的一级标题（Quartz 会自动把 `title` 显示为文章标题）：

  ```yaml
  ---
  title: "笔记标题"
  description: "一句话简介"
  tags:
    - 数论
    - 遍历论
  ---
  ```

- 图片和附件可以放在 `content/notes/assets/`（或 `content/attachments/`）中，并用相对路径引用。
- 不希望公开的笔记可以放在 `private/` 目录，或放在 `content/` 之外；Quartz 默认会忽略 `private/`、`templates/`、`.obsidian/`。

## 本地预览（可选）

本仓库不包含 Quartz 源码，部署时由 `quartz-community/action` 自动完成。若要在本地预览，可在任意位置准备 Quartz 5.6+ 并指向本仓库的配置与内容：

```bash
git clone https://github.com/jackyzha0/quartz.git
cd quartz
npm install
npx quartz build --serve -d ../Math/content -C ../Math/quartz.config.yaml
```

打开 <http://localhost:8080> 查看。

## 首次部署须知

GitHub Pages 需要进行一次设置：

1. 仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**；
2. 向 `main` 分支推送任意改动，或手动运行 **Actions → Deploy Quartz site to GitHub Pages → Run workflow**；
3. 等待 workflow 完成后，访问 <https://foolwilderz.github.io/Math/>。

之后每次向 `main` 推送提交都会自动更新站点。
