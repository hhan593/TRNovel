# TRNovel 模仿学习计划书

> 目标：以 TRNovel（Rust 终端小说阅读器）为蓝本，从零动手写一个精简版终端小说阅读器「TRNovel Lite」，在实操中理解其核心架构设计。
> 定位：**学习练手**，非产品复刻。时间跨度约 6~8 周（业余时间）。

---

## 一、背景与目标

TRNovel 是一个功能完整、架构清晰的 Rust TUI 项目，包含三层结构：UI 框架层（ratatui-kit）、应用层（页面/组件/状态/领域）、能力库层（书源引擎、TTS）。它的许多设计决策极具学习价值：

1. 用 `Novel` trait 抽象统一本地与网络小说，实现「一套阅读 UI 服务多种内容来源」；
2. 状态管理区分「可丢弃状态」与「需 Drop 兜底存档的缓存」，规避 Rust `static` 析构不执行的陷阱；
3. 阅读断点用字节偏移 + 行进度百分比，分卷采用「平行元数据」；
4. 持久化统一为 serde_json + `save()` + `Drop` 模式；
5. 异步事件循环用 `tokio::select!` 优雅处理 Ctrl-C 退出。

**学习目标**：6 周内独立完成 Lite 版的本地 TXT 阅读闭环（选书 → 分章 → 阅读 → 历史续读 → 主题），并通过回炉精读理解 TRNovel 的进阶设计。

## 二、范围界定

| 模块 | TRNovel | Lite 版（本次要做） | 说明 |
| --- | --- | --- | --- |
| 本地 TXT 阅读 | ✅ | ✅ | 核心：编码检测、分章、分页 |
| `Novel` trait + 卷/断点 | ✅ | ✅ | 核心：领域抽象一课 |
| 历史记录 + Drop 存档 | ✅ | ✅ | 核心：持久化一课 |
| 主题系统 | ✅ | ✅（2~3 套调色板） | 简化 |
| UI 框架 | ratatui-kit（外部依赖） | **自建迷你组件层** | 学习重点，见「技术选型」 |
| 网络书源 + 反爬 | ✅ | ❌ | 仅精读学思路，不实现 |
| TTS 听书 | ✅ | ❌ | 不做 |
| 字体反爬 / doctor / import / gen_fontmap | ✅ | ❌ | 不做 |

## 三、参照项目解剖（精读索引）

### 3.1 技术栈

| 层 | TRNovel 选型 |
| --- | --- |
| 语言 | Rust 2024 edition，MSRV 1.89 |
| 终端渲染 | ratatui + crossterm（event-stream） |
| UI 框架 | ratatui-kit（React-like：组件宏 / hooks / 路由 / Context / Atom） |
| 异步 | tokio（multi-thread）+ futures |
| 持久化 | serde / serde_json，数据落 `~/.novel/` |
| 网络 | reqwest（rustls） |
| CLI | clap，双 bin：`trnovel`（全功能）、`trn`（快捷命令） |

### 3.2 三层结构

```
能力库层（crates/，可独立复用）
  parse-book-source   书源引擎：Legado 兼容 + v2 JSON DSL、规则求值、抓取、反爬
  novel-tts           Kokoro 中文 TTS：模型下载(断点续传) + 流式播放

应用层（src/，主 crate）
  app/         App 组件 + 路由 + Layout；缓存加载与 ContextProvider 链
  pages/       home、选书、网络书源、泛型阅读页 ReadNovel、历史、主题
  components/  列表 / 多选 / 文件选择 / 搜索输入 / loading / modal / 设置项
  hooks/ keymap/ theme/ state/   自定义 hooks、键位、主题调色板、全局 Atom
  cache/       历史 / 书源 / 设置 / 阅读断点 / TTS 持久化
  novel/       Novel trait + LocalNovel + NetworkNovel + toc_rule
  bin/         main.rs（trnovel）与 trn.rs（快捷命令）

工程化资产（不在二进制内）
  docs/（Starlight 文档站） openspec/（变更管理） dev-notes/（知识沉淀）
  skills/（booksource-generator 等） tests/ lefthook cargo-dist
```

### 3.3 必须精读的核心文件

| 文件 | 学习要点 |
| --- | --- |
| `src/novel/novel_core.rs` | trait + 泛型抽象：`Deref<Target=NovelChapters<Chapter>>`、关联类型、默认实现 |
| `src/state.rs` | 全局状态取舍：Atom vs `use_state` + Drop 存档（注释即教程） |
| `src/app/mod.rs` | App 组件、路由表、ContextProvider 链 |
| `src/cache/` | serde_json + `save()` + `Drop` 兜底、MRU 去重 |
| `src/theme/` | 调色板与主题切换 |
| `src/pages/read_novel/` | 泛型阅读页如何服务本地/网络两种来源 |
| `dev-notes/knowledge/tui-ratatui-kit.md` | 作者踩坑记录：渲染时机、键盘处理、路由约定 |

## 四、技术选型（关键决策）

- **不直接依赖 ratatui-kit**：练手阶段若直接用现成 React-like 框架，只能学会「调用」，学不到「设计」。改为基于 ratatui 原语自建一个最小组件层（页面枚举 + 状态 + 按键分发 + 重绘循环）。
- **跑通后再回炉**：等 Lite 完成，再精读 TRNovel 中 ratatui-kit 的用法与源码，理解 hooks / Atom / Context 解决的痛点，形成对照。
- **独立目录开发**：新建 `~/novel-lite`，与 TRNovel 仓库物理隔离，保留参照物干净，可随时 diff 对照。

## 五、里程碑计划（周为单位）

### 第 1 周 · 环境与最小 TUI
- **读**：`src/bin/trn.rs`、`src/lib.rs`（`try_run`、`tokio::select!` Ctrl-C）、`src/app/mod.rs`
- **写**：`~/novel-lite` 初始化 cargo 项目；ratatui + crossterm 画一帧文字，响应按键（方向键/退出）
- **验收**：`cargo run` 出全屏 TUI，按键退出、Ctrl-C 干净退出

### 第 2 周 · 页面状态与导航
- **学**：如何组织页面（`enum Screen { Home, SelectFile, Read }` + 应用 State）
- **读**：`src/app/layout.rs`（Layout 按键分发）、`src/pages/home.rs`
- **写**：页面栈 + 状态，Home → 假阅读页 → 返回
- **验收**：多页面自由导航

### 第 3~4 周 · 本地小说领域层（核心一课）
- **学 trait 抽象**：精读 `novel_core.rs` 全文（约 131 行），理解通用方法默认实现与实现者特殊逻辑的分工
- **读**：`src/novel/local_novel.rs`（编码检测 / 分章 / 字节偏移）、`src/cache/local_novel.rs`（断点存什么）
- **写**：
  - 目录扫描 → 选 TXT → `encoding_rs` 检测 UTF-8/GBK
  - 正则切「卷/章」→ 扁平章节 + 卷标记
  - 正文分页（先按行实现，再理解字节偏移的失效场景）
- **验收**：打开真实 TXT，章节列表 + 翻章 + 定位到某章某行

### 第 5 周 · 持久化与续读
- **读**：`src/cache/history/`、`src/cache/mod.rs`（Drop 兜底、MRU 去重）
- **写**：读写历史「书 / 章 / 行进度」到 `~/.novel-lite/history.json`；启动提示续读
- **验收**：中途退出后重启可续读

### 第 6 周 · 主题与打磨
- **读**：`src/theme/`、`src/state.rs` 注释
- **写**：2~3 套主题切换，整页配色统一走调色板
- **验收**：观感接近「小 TRNovel」；`cargo clippy -- -D warnings` 与 `cargo fmt` 全绿

### 第 7~8 周（可选）· 回炉精读 + 扩展
- 以 Lite 为「词典」精读 TRNovel 复杂部分：泛型 `ReadNovel`、Atom/Context 设计
- 挑战项：硬编码 1 个站点的网络章节抓取（不用书源 DSL），理解 `parse-book-source` 为何存在

## 六、学习方法

对每个模块采用**三遍法**：先读注释与骨架 → 抄着写一遍 → 关掉原码自己重写一遍。
TRNovel 关键文件的注释（尤其 `state.rs`、`novel_core.rs`）质量很高，逐字阅读本身就是教程。

## 七、工程实践

- 每完成一周即 `git commit`，message 写明「本周学会了 X」
- 全程保持 `cargo fmt` / `cargo clippy` 通过，养成 Rust 工程习惯
- 遇到的问题与解法记入 `dev-notes` 式知识文档，沉淀为自己的笔记

## 八、风险与对策

| 风险 | 对策 |
| --- | --- |
| 范围失控（想做网络书源/TTS） | 严格按第二节范围表，新想法先记录后评审 |
| 自建组件层陷入深水区 | 仅做「够用」的最小实现，遇到边界需求用最简方案绕过 |
| ratatui 版本 API 变动 | 锁版本，参考官方 examples |
| 时间不连续导致遗忘 | 每周末用 30 分钟回顾 + 更新本计划书 |

## 九、参考资源

- TRNovel 源码（本仓库）：精读清单见 3.3 节
- ratatui 官方 examples（crates.io / GitHub）
- Rust 官方《The Book》相关章节（trait、生命周期、异步）
