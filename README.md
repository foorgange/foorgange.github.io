<h1 align="center">foorgange.github.io</h1>

<p align="center">基于 MkDocs 与 Material 主题的个人网站，收录技术学习、文学作品和学习总结。</p>

<p align="center">
  <a href="requirements.txt"><img src="https://img.shields.io/badge/MkDocs-%3E%3D1.5.0-526CFE?style=flat-square&logo=markdown&logoColor=white" alt="MkDocs 1.5.0 及以上"></a>
  <a href="mkdocs.yml"><img src="https://img.shields.io/badge/Theme-Material%20for%20MkDocs-526CFE?style=flat-square&logo=materialformkdocs&logoColor=white" alt="Material for MkDocs"></a>
  <a href=".github/workflows/ci.yml"><img src="https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?style=flat-square&logo=github&logoColor=white" alt="GitHub Pages 部署"></a>
</p>

<p align="center">
  <a href="https://foorgange.github.io">在线站点</a> ·
  <a href="#站点内容">站点内容</a> ·
  <a href="#本地开发">本地开发</a> ·
  <a href="#目录结构">目录结构</a> ·
  <a href="#第三方资源">第三方资源</a>
</p>

## 简介

网站使用 MkDocs 构建，主题为 Material for MkDocs，内容以中文为主。GitHub Actions 在 `main` 或 `master` 分支推送后执行构建，并通过 `mkdocs gh-deploy` 发布到 GitHub Pages。

在线访问：[foorgange.github.io](https://foorgange.github.io)

## 站点内容

| 栏目 | 内容 |
|---|---|
| **技术学习** | 人工智能、前后端、算法与其它技术笔记，见 [docs/技术学习/](docs/技术学习/) |
| **文学作品** | 小说、散文闲谈、诗词古文，见 [docs/文学作品/](docs/文学作品/) |
| **日周记总结** | 学习周报与阶段性总结，见 [docs/日周记总结/](docs/日周记总结/) |
| **关于** | 站点与作者介绍，见 [docs/About/](docs/About/) |

## 技术栈

| 项目 | 说明 |
|---|---|
| **静态站点生成** | MkDocs 1.5.0 及以上 |
| **主题** | Material for MkDocs 9.0.0 及以上 |
| **插件** | callouts、glightbox、git-revision-date-localized、minify、statistics |
| **Markdown 扩展** | pymdown-extensions 10.0.0 及以上 |
| **部署** | GitHub Actions + GitHub Pages |

完整依赖见 [requirements.txt](requirements.txt)，站点配置见 [mkdocs.yml](mkdocs.yml)。

## 本地开发

需要 Python 3，并在仓库根目录执行：

```bash
python -m pip install -r requirements.txt
mkdocs serve
```

本地默认地址为 `http://127.0.0.1:8000`。

构建静态站点：

```bash
mkdocs build
```

构建产物输出到 `site/` 目录。

手动部署到 GitHub Pages：

```bash
mkdocs gh-deploy --force
```

仓库中的 [GitHub Actions 工作流](.github/workflows/ci.yml) 也使用相同命令完成自动部署。

## 目录结构

```text
foorgange.github.io/
├── docs/               # Markdown 内容与静态资源
├── overrides/          # Material 主题覆盖文件
├── .github/workflows/  # 自动构建与同步工作流
├── mkdocs.yml          # MkDocs 站点配置
└── requirements.txt    # Python 依赖
```

## 第三方资源

桌面端点击特效与光标拖尾来自 [ba-click-fx](https://github.com/CialloKing/ba-click-fx)（MIT License，版权归原作者 CialloKing）。

库文件自托管于 `overrides/js/ba-click-fx.js`，由 `overrides/js/cursor-fx.js` 按需加载：仅桌面精确指针设备启用，页面加载后的空闲时段拉取，移动端不加载。主题色、拖尾开关等可调项集中在该文件顶部的“可调项”区块。
