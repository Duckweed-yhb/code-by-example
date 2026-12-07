# Code by Example

九本编程教程的 mdBook 源码集合。每一本都能独立构建、离线阅读，push 后自动发布到 GitHub Pages。

目录名统一为 `<语言>-by-example` 的句式。

## 收录内容

| 书 | 目录 | md 文件 | 说明 |
|---|---|---:|---|
| 通过例子学 Rust（中文版） | `rust-by-example-cn/` | 195 + 193 | 上游 Rust By Example 的官方中文翻译，含英文原文 |
| Rust 100 天 | `rust-by-example/` | 104 | 自编教程，六阶段，语法到系统编程 |
| Python 100 天 | `python-by-example/` | 122 | 含爬虫、数据分析、机器学习与项目实战 |
| Java 100 天 | `java-by-example/` | 102 | 八阶段，SE 基础到分布式与高并发 |
| C 语言 100 天 | `c-by-example/` | 102 | 指针、内存与工程实践 |
| C++ 100 天 | `cpp-by-example/` | 102 | 基础语法到现代 C++ |
| C# 100 天 | `csharp-by-example/` | 102 | 语言基础到 .NET 应用 |
| Go 100 天 | `go-by-example/` | 102 | 并发模型与工程化 |
| MoonBit 100 天 | `moonbit-by-example/` | 14 | 100days 教程与 by-example 示例集 |

前两本名字接近但不是一回事：`rust-by-example-cn` 是逐篇翻译的 Rust By Example，`rust-by-example` 是自编的 100 天教程，内容独立。

`python-by-example/` 的配图（`res/` 下 452 个文件，约 101 MB）已从仓库移除以控制体积，正文插图会显示成破图。需要完整图文版请到 [100-days-code](https://github.com/Duckweed-yhb/100-days-code) 仓库查看。

## 在线阅读

https://duckweed-yhb.github.io/code-by-example/

首页是九本书的索引，每本部署在各自的子路径下。

## 目录结构

```
code-by-example/
├── .github/workflows/pages.yml    # 构建全部书籍并发布
├── .gitignore
├── index.html                     # 站点首页
├── README.md
├── rust-by-example-cn/
│   ├── book.toml
│   ├── src/                       # 中文正文
│   └── english/                   # 英文原文，独立 mdBook
└── <lang>-by-example/
    ├── book.toml
    └── src/
        ├── SUMMARY.md
        └── ...                    # 原课程内容
```

八本教程的 `book.toml` 与 `SUMMARY.md` 是后加的，正文内容保持原样；`SUMMARY.md` 由脚本按目录与文件名生成，`DayNN.` 前缀的数字顺序决定章节顺序。

## 本地构建

需要 Rust 工具链。mdBook 用 0.4 系列（`book.toml` 中的 `author` 字段在 0.5 已改名，用 0.5 会解析失败）。

```bash
cargo install mdbook --version 0.4.40 --locked
```

单本预览：

```bash
cd rust-by-example
mdbook serve --open
```

全部构建：

```powershell
Get-ChildItem -Directory | Where-Object { Test-Path "$($_.FullName)/book.toml" } |
  ForEach-Object { Push-Location $_.FullName; mdbook build; Pop-Location }
```

产物在各目录的 `book/` 下，已被 `.gitignore` 排除。

两个踩过的坑：`mdbook build` 默认会给 SUMMARY.md 里列出但实际缺失的章节自动创建占位文件，排查缺章时留意 `src/` 下是否突然多出只有一行标题的 md；`--dest-dir` 是相对**书根目录**解析的，想输出到统一位置必须传绝对路径。

## 来源与许可

- `rust-by-example-cn/`：来自 [rust-lang-cn/rust-by-example-cn](https://github.com/rust-lang-cn/rust-by-example-cn)，译者 Aaran Xu，原作者 Steve Klabnik 与 Carol Nichols，MIT 或 Apache-2.0 双授权。
- 其余八本：作者本人的学习整理，其中 Python 100 天部分内容改编自骆昊（jackfrued）的公开课程。

## 维护记录

- 2026-12-07：压平 `rust-by-example-cn-master/rust-by-example-cn-master/` 双层嵌套；CI 迁到仓库根并改用 GitHub Pages 部署；删除已停服的 `.travis.yml` 和指向上游仓库 gh-pages 的 `deploy.sh`。
- 2026-12-07：对照上游 master 逐文件校验，本地原有内容与上游完全一致，但 `src/` 缺 62 篇（只有 134 篇）。已按上游补齐至 195 篇。
- 2026-12-07：收录八本 100 天教程，各自补 `book.toml` 与 `SUMMARY.md`，转为独立 mdBook 工程；新增首页 `index.html`，Pages 改为部署九本书。
- 2026-12-07：移除 `python-by-example` 的 452 个配图（约 101 MB）控制体积，仓库从 138 MB 降到约 37 MB，正文插图断链。
- 2026-12-07：八本教程目录统一改名为 `<lang>-by-example`，同步更新 CI、首页与本文档。
