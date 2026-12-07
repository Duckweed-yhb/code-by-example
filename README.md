# Code by Example

《通过例子学 Rust》（Rust By Example 中文版）的完整 mdBook 源码，中英双语收录。可以用来本地构建、离线阅读，也可以作为 Rust 语法点的速查手册。

## 内容概况

上游项目 [rust-lang-cn/rust-by-example-cn](https://github.com/rust-lang-cn/rust-by-example-cn) 的源码快照，按 mdBook 工程整理：中文正文 195 篇，英文原文 193 篇，书内示例可直接在浏览器里编辑运行。

## 在线阅读

| 版本 | 地址 |
| --- | --- |
| 本仓库部署版（中文） | https://duckweed-yhb.github.io/code-by-example/ |
| 上游官方站（中英可切换） | https://rustwiki.org/zh-CN/rust-by-example/ |
| 英文原书 | https://doc.rust-lang.org/rust-by-example/ |

英文源码在 `rust-by-example-cn/english/` 下，是独立的一本 mdBook，需要本地构建查看。

## 目录结构

```
code-by-example/
├── .github/workflows/pages.yml    # 构建并发布到 GitHub Pages
├── .gitignore
├── README.md
└── rust-by-example-cn/
    ├── book.toml                  # 中文版 mdBook 配置
    ├── src/                       # 中文正文，195 篇
    ├── english/                   # 英文原文，独立 mdBook 工程（193 篇）
    ├── language.js                # 中英切换脚本
    ├── README.md                  # 上游项目说明
    ├── CONTRIBUTING.md
    ├── CODE_OF_CONDUCT.md
    ├── LICENSE-APACHE
    └── LICENSE-MIT
```

## 本地构建

需要 Rust 工具链，mdBook 用 0.4 系列（`book.toml` 中的 `author` 字段在 0.5 已改名，用 0.5 会解析失败）。

```bash
cargo install mdbook --version 0.4.40 --locked

# 中文版
cd rust-by-example-cn
mdbook serve --open

# 英文版
cd rust-by-example-cn/english
mdbook serve --open
```

`mdbook build` 会生成静态站点到 `book/`，已被 `.gitignore` 排除。

注意：`mdbook build` 默认会给 SUMMARY.md 里列出但实际缺失的章节自动创建占位文件，排查缺章时留意 `src/` 下是否突然多出只有一行标题的 md。

## 来源与许可

正文与配置来自上游 [rust-lang-cn/rust-by-example-cn](https://github.com/rust-lang-cn/rust-by-example-cn)，译者 Aaran Xu，原作者 Steve Klabnik 与 Carol Nichols。按 MIT 或 Apache-2.0 双协议授权，可任选其一，详见 `LICENSE-MIT` 与 `LICENSE-APACHE`。

本仓库只做结构整理与在线阅读部署，不修改书籍正文。

## 维护记录

- 2026-12-07：压平 `rust-by-example-cn-master/rust-by-example-cn-master/` 双层嵌套；CI 从子目录迁到仓库根并改为 GitHub Pages 部署；删除已停服的 `.travis.yml` 和指向上游仓库 gh-pages 的 `deploy.sh`。
- 2026-12-07：对照上游 master 逐文件校验，本地原有内容与上游完全一致，但 `src/` 缺 62 篇（只有 134 篇）。已按上游补齐至 195 篇，`mdbook build` 不再产生空占位章节。
