# TRNovel 项目结构分析（完整版学习笔记）

> 分析对象：`yexiyue/TRNovel` 最新版（本地工作区已同步，落后 181 个提交已合并）
> 配套文档：[学习计划](../docs/learning-plan.md)
> 验证状态：`cargo build` 通过（dev profile，1m10s）

---

## 一、项目定位

Rust 2024 编写的终端小说阅读器，本地 TXT 与网络书源双修，支持听书与主题定制。
核心思路：接入新站点不靠手写规则，而是把「逆向 → 校验 → 导入」交给 AI 串成闭环。

## 二、技术栈

| 层 | 选型 |
| --- | --- |
| 语言 | Rust 2024 edition，MSRV 1.89 |
| 终端渲染 | ratatui + crossterm（event-stream） |
| UI 框架 | ratatui-kit（React-like：组件宏 / hooks / 路由 / Context / Atom） |
| 配套 | ratatui-kit-themes（调色板）、ratatui-kit-keymap（键位） |
| 异步 | tokio（multi-thread）+ futures |
| 持久化 | serde / serde_json，数据落 `~/.novel/` |
| 网络 | reqwest（rustls） |
| CLI | clap，双 bin：`trnovel`（全功能）、`trn`（快捷命令） |

## 三、代码规模

| 模块 | 行数 | 说明 |
| --- | --- | --- |
| `src/pages/` | 4208 | 页面（量最大） |
| `src/components/` | 1421 | 通用 UI 组件 |
| `src/*.rs` 顶层 | 1212 | doctor / import / gen_fontmap / login / browser_assist 等 |
| `src/cache/` | 1159 | 持久化 |
| `src/novel/` | 869 | 领域层 |
| `src/keymap/` | 287 | 可配置键位 |
| `src/app/` | 275 | 装配与路由 |
| `src/hooks/` | 272 | 复用逻辑 |
| `src/theme/` | 77 | 语义化主题 |
| `crates/parse-book-source` | 10082 | 书源引擎（最难） |
| `crates/novel-tts` | 1359 | TTS 库 |

## 四、目录结构

```
src/
├── lib.rs                    CLI 入口（8 个子命令）+ 模块声明
├── bin/{main.rs, trn.rs}     两个二进制入口
├── state.rs                  ★ 全局 Atom 状态
├── theme/mod.rs              ★ 语义化主题
├── keymap/{mod.rs, tests.rs} ★ 可配置键位
├── doctor.rs / import.rs / gen_fontmap.rs / login.rs / browser_assist.rs
├── app/{mod.rs, layout.rs}   装配层：Atom 初始化 + 10 条路由
├── pages/                    home / select_history / local_novel / network_novel /
│                             read_novel（含 settings、tts）/ theme_setting
├── components/               11 个通用组件 + modal 家族
├── hooks/                    use_init_state / use_scrollbar / use_debounce_effect
├── novel/                    novel_core / local_novel / network_novel / toc_rule
├── cache/                    history/ + book_source / local_novel / network_novel /
│                             setting / tts / source_state
└── utils.rs / errors.rs / file_list.rs

crates/
├── parse-book-source/  model · source/ · eval/ · fetch/ · host/ · engine/ · verify.rs
└── novel-tts/          model · download · chapter · player · queue/
```

## 五、分层与依赖方向

```
入口层   bin ─▶ lib.rs（clap + ctrl_c + fullscreen）
装配层   app/mod.rs：Atom 初始化 → PaletteProvider → ContextProvider×3 → RouterProvider
页面层   pages/* ──▶ components/* ──▶ theme/（语义样式）──▶ keymap/（按键语义）
领域层   novel/  Novel trait
         ├ LocalNovel   ──▶ 文件系统 + toc_rule
         └ NetworkNovel ──▶ parse-book-source ──▶ 网络
支撑层   cache/（~/.novel/ 持久化）  novel-tts（音频队列）
```

依赖严格单向：页面不碰文件系统，领域层不认识 ratatui，库层完全独立。

## 六、启动链路

```
trn / trnovel
 └─▶ try_run()
      ├─ clap 解析：Quick / Clear / Network / Local / History / Doctor / Import / GenFontmap
      ├─ tokio::select!{ 主任务, ctrl_c } → 退出前 shutdown_render_pool()
      └─ App 组件
           ├─ use_future 并行加载缓存与配置
           │    History / BookSourceCache / TTSConfig → use_state（Drop 兜底存档）
           │    AppearanceConfig / ReaderDisplayConfig / KEYMAP → Atom
           ├─ 200ms 后才显示 Loading（避免闪烁）
           └─ PaletteProvider → Border → ContextProvider×3 → RouterProvider
```

路由（10 条）：`/home`、`/select-history`、`/select-file`、`/local-novel`、`/book-source`、`/book-source-login`、`/select-books`、`/book-detail`、`/network-novel`、`/theme-setting`

## 七、三个核心子系统（精华）

### 1. `state.rs` —— 全局 Atom 状态

```rust
pub static APPEARANCE:     Atom<AppearanceConfig>      // 外观/调色板
pub static READER_DISPLAY: Atom<ReaderDisplayConfig>   // 阅读显示偏好
pub static NOVEL_TTS:      Atom<Option<NovelTTS>>      // TTS 模型句柄
pub static KEYMAP:         Atom<AppKeymap>             // 键位表
```

**关键取舍**：需要 `Drop` 兜底存档的缓存（History / BookSourceCache / TTSConfig）**不能**放 Atom —— Rust 的 `static` 析构永不运行，会丢存档，因此它们仍由 `App` 的 `use_state` 持有。

### 2. `theme/` —— 语义化主题（仅 77 行）

不直接写颜色，把 `Palette` 映射成语义样式：

| 结构体 | 语义字段 |
| --- | --- |
| `AppChromeTheme` | logo / text / muted / title / selected / highlight / success / error / border / loading |
| `ReaderTheme` | content / chapter / footer / progress / border / tts_highlight |

都实现 `ComponentTheme::from_palette(&Palette)`：换主题只换调色板，组件代码不动。

### 3. `keymap/` —— 可配置键位

- 基于 `ratatui_kit_keymap`，用 `ReaderAction` 枚举定义 16 个语义动作
- 支持 `~/.novel/keybindings.toml` 覆盖，配置对程序**只读**
- 加载/合并的任何问题**降级为告警**，不阻断启动
- serde 变体名即配置键名，改名属破坏性变更

## 八、领域层：`Novel` trait

`src/novel/novel_core.rs` 定义统一抽象：

```rust
pub trait Novel: Deref<Target = NovelChapters<Self::Chapter>> + DerefMut + Sized + Clone {
    type Chapter: Sync + Send + Clone;
    type Args: Sync + Send + Clone;

    fn init(args: Self::Args) -> impl Future<Output = Result<Self>> + Send;
    fn request_toc(&self) -> impl Future<Output = Result<(Vec<Self::Chapter>, Vec<VolumeMarker>)>> + Send;
    fn get_content(&self) -> impl Future<Output = Result<String>> + Send;
    // 章节导航等通用方法在 trait 内提供默认实现
}
```

效果：阅读页是泛型的 —— `/local-novel` 与 `/network-novel` 复用同一个 `ReadNovel` 组件。

数据模型要点：

- `NovelChapters<T>`：`current_chapter` + `line_percent`（断点）+ `chapters` + `volumes`
- 分卷用「平行元数据」`VolumeMarker`（标题 + 首章索引），不改变扁平章节的导航语义
- 本地 TXT 用字节偏移分页，源文件变动会导致偏移失效

## 九、子 crate 分层

### `parse-book-source`（10082 行）

| 子模块 | 职责 |
| --- | --- |
| `model.rs` | 书源数据类型（schema 由 Rust 类型生成） |
| `source/` | `rule` 规则、`clean` 清洗算子、`op` 加密/编码算子、`http` 配置 |
| `eval/` | 求值后端：`backend` / `xpath` / `transform` / `js`（JS 逃生舱） |
| `fetch/` | 抓取：`browser/{fetcher, escalating}`（浏览器升级）、`cookie` |
| `host/` | JS 宿主环境：`register` / `state` |
| `engine/` | 流程编排 + 内部测试 |
| `verify.rs` | 全链路校验（`trn doctor` 的底层） |

### `novel-tts`（1359 行）

`model` / `download`（HTTP Range 续传）/ `chapter` / `player` / `queue/`（播放队列）

## 十、学习优先级

| 优先级 | 文件 | 行数 | 学什么 |
| --- | --- | --- | --- |
| ★★★ | `src/state.rs` | ~30 | 状态管理取舍（Atom vs Drop 存档） |
| ★★★ | `src/novel/novel_core.rs` | ~131 | trait + 泛型抽象 |
| ★★★ | `src/theme/mod.rs` | 77 | 语义化主题、关注点分离 |
| ★★☆ | `src/keymap/mod.rs` | 287 | 配置化设计、向后兼容契约 |
| ★★☆ | `src/app/mod.rs` | 275 | 应用装配、异步加载时序 |
| ★★☆ | `src/cache/` | 1159 | 持久化模式（serde + Drop） |
| ★☆☆ | `src/pages/` | 4208 | 量大、套路化，按需翻阅 |
| ★☆☆ | `crates/parse-book-source` | 10082 | 最深，最后再啃 |

## 十一、一句话总结

> 用 **trait** 抹平数据源差异，用 **Atom / Context** 分离状态生命周期，用**语义化主题与键位**把配置从代码里抽出来 —— 这是完整版相对早期版本多出来的 181 个提交主要在做的事。
>
> 真功夫在 `src/novel/` 的 869 行与 `src/state.rs` 的 30 行里，而不在 `src/pages/` 的 4208 行里。
