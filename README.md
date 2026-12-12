# Lab4-2024112758-pages — GitHub Actions 静态文档 CD 实践

哈尔滨工业大学《开源软件开发实践》Lab4 实验 2.2：使用 MkDocs 构建 Markdown 文档站点，
由 GitHub Actions 自动构建并部署到 GitHub Pages。

- 站点地址：<https://qtmenxia.github.io/Lab4-2024112758-pages/>
- 仓库地址：<https://github.com/Qtmenxia/Lab4-2024112758-pages>

## 目录结构

```text
.
├── docs/
│   ├── index.md          # 主页（个人简历，含学号与 GitHub 主页链接）
│   └── research.md       # 子页面（科研经历）
├── .github/workflows/deploy.yml   # 自动构建 + 部署工作流
├── mkdocs.yml            # MkDocs 配置（Material 主题 + 导航）
└── README.md
```

## 本地预览与构建

```powershell
pip install mkdocs-material
mkdocs build      # 生成 site/ 静态站点
mkdocs serve      # 本地预览 http://127.0.0.1:8000/
```

## 部署方式

1. 仓库中已存在由部署 Action 维护的 `gh-pages` 分支；
2. `Settings → Actions → General → Workflow permissions` 设为
   *Read and write permissions*，并勾选 *Allow GitHub Actions to create and approve pull requests*；
3. `Settings → Pages` 的发布来源选择 `Deploy from a branch`，分支 `gh-pages`，目录 `/ (root)`；
4. 推送到 `main` 且改动命中 `docs/**`、`mkdocs.yml`、`.github/workflows/deploy.yml` 时，
   `Deploy MkDocs to GitHub Pages` 工作流会执行 `mkdocs build`，
   并用 `JamesIves/github-pages-deploy-action@v4` 把 `site/` 推送到 `gh-pages`。
