# FORK README

本文件面向后续升级此 fork 的 AI Agent。先读完本文再动代码。

核心原则只有一句：**保留上游的新结构和行为，只把它的颜色重新套成本 fork 的固定浅色样式。**

执行摘要：按第 2 节 cherry-pick；按第 5 节替换冲突文件里的颜色；按第 6 节审计新组件；按第 9 节验证。

## 1. 基线与提交

- 上游基线：`v0.12.0`，父提交 `7fa360ad`。
- fork 提交：`fork/v0.12.0` 分支 tip，提交信息 `FORK：自定义组件样式`。
- 当前分支：`fork/v0.12.0`。
- 规模：189 个文件，`+2858/-2175`，主要集中在 `crates/component`。
- 范围：
  - `crates/component/src/custom_style.rs`：新增的颜色中心。
  - `crates/component/**`：大部分组件的颜色替换，以及少量排版/交互调整。
  - `crates/component/src/grid_layout.rs`（v0.9.1 上游新增）：选中 ring 用 `primary()`、
    焦点 ring 用 `ring()`、拖放占位用 `drag_target()`、grip 用 `muted_text()`。
  - `crates/component/src/input/gutter_style.rs`（v0.11.0 上游新增）：行号颜色默认
    `text()`（当前行）/ `editor_muted_text()`（其余行），与 `custom_highlight_theme_style`
    的 `editor_active_line_number` / `editor_line_number` 保持一致。
  - `crates/component/src/label.rs`：Label 高亮与 `highlight_matches`（Select / Combobox / Command）的匹配文字、`input/popovers/completion_menu.rs` 的补全项统一用 `custom_style::highlighted_text()`。
  - `crates/component/src/menu/**`（v0.12.0 上游新增 `PopupMenuItem::danger()`）：danger 菜单项用 `red_text()`，
    hover/selected 背景用 `red_text()` + `text_to_bg_alpha()`。
  - `crates/component/src/table/state.rs`（v0.12.0 上游新增 `TableRowCells` / `render_scrollable_cell`）：
    选中单元格背景 `common_active_bg()`、边框 `green_text().opacity(0.5)`，右键边框 `green_text().opacity(0.25)`。
  - `crates/component/src/dock/tab_panel.rs`（v0.12.0 上游新增标题行拖放）：拖放高亮用 `drag_target()`。
  - `crates/base/src/calendar.rs`：周一作为一周第一天、区间起止状态（供组件层画圆角）。
  - `crates/story/**`：演示程序的适配和 `custom_style` 热更新入口。
- 不变量：`radius`、`motion`、`font`、`spacing`、`shadow` 仍由上游 `Theme` 控制，不要搬进 `custom_style`。

## 2. 升级流程

```bash
git fetch upstream --tags

# 从上游标签创建新分支
git switch -c fork/<version> <upstream-tag>

# cherry-pick 上一版 fork 分支的 tip
git cherry-pick fork/<previous-version>
```

例如从 `v0.9.0` 升级到下一版：

```bash
git switch -c fork/v0.10.0 v0.10.0
git cherry-pick fork/v0.9.0
```

把命令中的版本换成实际目标；可用 `git tag --sort=-v:refname` 查看最新 tag。

如果找不到上一版分支：

```bash
git log --all --oneline --grep='FORK：自定义组件样式'
```

冲突处理完后：

```bash
git add <resolved-files>
git cherry-pick --continue
```

规则：

- **每个版本只保留一个 `FORK：...` 提交**，不要把冲突修复拆成多个提交。
- 下一次升级时，cherry-pick 上一版 `fork/<version>` 分支的 tip，而不是永远 cherry-pick 首个 fork 提交。这样 fork 补丁会随上游一起更新，冲突更少。
- 如果新分支已存在但还没有 fork 提交，且没有本地改动，可以用 `git reset --hard <upstream-tag>` 重置后再 cherry-pick。
- 不要直接跨多个大版本合并；按上游 tag 逐个升级。

## 3. 冲突处理

| 冲突类型 | 处理方式 |
| --- | --- |
| 纯颜色替换 | 先取上游代码，再按第 5 节重新替换。不要保留旧 fork 的整段颜色代码。 |
| 上游重构/重命名 | 以上游结构为准，只重放 fork 的视觉意图；不要恢复上游已删除的旧实现。 |
| fork 行为改动 | 见第 7 节。若上游也改了同一行为，先保留上游；只有用户明确要求时才恢复 fork 行为。 |
| `cx` 改成 `_cx` | 这是消 unused 警告的噪音。优先保留上游签名，编译器提示时再加 `_`。 |
| `Cargo.lock` | 不要手工合并。清掉冲突标记后运行 `cargo check` 重新生成。 |
| 测试断言颜色 | 改成 `custom_style` 期望，或删除过时断言；不要为了测试通过把颜色改回 `Theme`。 |
| 新文件/新组件 | 不会出现在 cherry-pick 冲突里，但必须按第 6 节单独审计。 |

注意：cherry-pick 时 **`--ours` 是目标分支（上游新版），`--theirs` 是 fork 提交**。不要搞反。纯颜色文件可以 `git checkout --ours -- <file>` 取上游，再重新替换。

`crates/story` 的改色不影响库行为。story 冲突优先采用上游版本，只保留 `custom_style::watch`、必要的 `custom_style` 调用和用户明确要求的演示差异；不要让 story 的冲突阻塞 `crates/component` 的升级。

### 冲突判断顺序

1. 先看 `git show fork/<previous-version> -- <file>`，确认原 fork 在这个文件里到底改了什么。下文用“上一版 fork 提交”指代该分支的 tip。
2. 如果只是 `theme()` 到 `custom_style()` 的替换，直接取上游版本，按映射表重做。
3. 如果包含第 7 节的行为改动，逐段合并，不要整文件取舍。
4. 如果上游已经把同一段代码改得面目全非，以上游为准，只保留 fork 的语义：
   - 背景、文字、边框、状态色来自 `custom_style`。
   - hover/active 使用统一的 `common_hover_bg` / `common_active_bg`。
   - 状态色使用 `*_text()` + `text_to_bg_alpha()` / `text_to_border_alpha()`。

## 4. 颜色系统

唯一入口：`crates/component/src/custom_style.rs`。

- 所有颜色 token 都是无参数函数：`custom_style::text()`、`custom_style::border()`。
- 默认值写在 `custom_style!` 宏里，必须是字符串字面量，格式为 `oklch(L C H)` 或 `oklch(L C H / A)`；默认值无效会在首次访问时 panic。
- 宏会自动生成 `CustomStyle`、`Default`、JSON 解析和 getter。不要手写这些代码。
- 新增 token 只需在 `custom_style!` 列表里加一行：

```rust
custom_style! {
    base: "oklch(0.95 0.01 120)",
    // ...
    my_new_surface: "oklch(0.93 0.01 120)",
}
```

- 调试构建支持热更新：`custom_style::watch(path, cx)` 会读取 JSON，文件变化时刷新窗口。
  - JSON 只接受字符串值，键名就是字段名。
  - 未知键会警告并忽略；非法值会回退到默认值。
  - release 构建忽略 JSON；永久修改必须改 `custom_style.rs`。
  - story 已经调用 watch；应用直接使用 component 时需要自己调用，并照 story 加 `#[cfg(all(debug_assertions, not(target_family = "wasm")))]`。
  - story 在仓库根目录运行时读取根目录的 `custom_style.json`，未写的字段用默认值：

  ```json
  {
    "primary": "oklch(0.5 0.135 150)",
    "base": "oklch(0.95 0.01 120)"
  }
  ```

- 固定浅色配色，不区分明暗模式。只用于选择颜色的 `is_dark()` 分支可以删掉；用于 `ColorName` 调色板或深色资源的 `is_dark()` 要保留。
- 在组件 crate 内优先写全限定路径 `crate::custom_style::text()`，减少 `use` 改动和后续冲突。
- 不要替换：
  - `cx.theme().radius*`、`motion_tokens()`、`font_family`、`font_size`、`spacing_tokens()`、`shadow`
  - `ColorName` 的 `red/green/blue/...` 调色板
  - 用户显式传入的颜色（`ButtonVariant::Custom`、`Tag::Color`、图表 series color 等）
- 新组件的颜色不要加进 `ThemeColor`、`default-theme.json` 或 `.theme-schema.json`；组件层的颜色源是 `custom_style`。只有确实需要新的语义角色时，才扩展 `custom_style!`。
- 新组件选色顺序：
  1. 页面/内容面 → `base()`
  2. 交替面/次级面 → `base_alternative()`
  3. 弱化块 → `muted_bg()`
  4. 输入/控件填充 → `input()`
  5. 浮层 → `popover()`
  6. 文字 → `text()` / `muted_text()`
  7. 边框/分隔/网格 → `border()`
  8. 强调/选中 → `primary()` / `input_selected()`
  9. hover/active → `common_hover_bg()` / `common_active_bg()`
  10. 状态 → `red_text()` / `yellow_text()` / `green_text()` / `cyan_text()` + tint alpha
  11. 深色实心上的文字 → `reversed_text()`
- 状态色 tint 统一用：

```rust
color.opacity(custom_style::text_to_bg_alpha())      // 背景
color.opacity(custom_style::text_to_border_alpha())  // 边框
```

当前两个常量分别是 `0.05` 和 `0.5`。不要在新组件里散落 `0.1/0.2/0.04` 这类魔法数。`popover` 类表面（例如 Notification）用 `custom_style::popover().blend(status_color.opacity(...))`。

## 5. 颜色替换映射

完整字段以 `custom_style.rs` 的 `custom_style!` 为准，下面是升级时最常用的映射。表中的 `tokens.*` 泛指 `theme().tokens.*` 或 `semantic_tokens().colors.*`，按实际代码路径替换。

### 5.1 表面、文字、边框

| 上游写法 | Fork 写法 |
| --- | --- |
| `theme().background`、`tokens.background`、`tokens.accordion`、`tokens.table` | `custom_style::base()` |
| `tokens.secondary`、`tokens.description_list_label`、`tokens.table_even` | `custom_style::base_alternative()` |
| `theme().muted`、`tokens.muted`、`tokens.skeleton`、`tokens.group_box` | `custom_style::muted_bg()` |
| `theme().foreground`、`theme().popover_foreground`、`theme().accent_foreground`、`theme().secondary_foreground`、`description_list_label_foreground`、`table_head_foreground`、`table_foot_foreground` | `custom_style::text()` |
| `theme().muted_foreground` | `custom_style::muted_text()` |
| `theme().border`、`theme().input`（作为边框时）、`theme().table_row_border`、`theme().chart_grid`、`theme().sidebar_border`、`theme().status_bar_border`、`theme().title_bar_border` | `custom_style::border()` |
| `theme().input_background()` | `custom_style::input()` |
| `theme().popover`、`tokens.popover` | `custom_style::popover()` |
| `theme().overlay` | `custom_style::overlay()` |
| `theme().selection` | `custom_style::selection()` |
| `theme().ring` | `custom_style::ring()` |
| `theme().caret` | `custom_style::caret()` |
| `theme().transparent` | `custom_style::transparent()` |
| `theme().title_bar`、`tokens.title_bar` | `custom_style::title_bar()` |
| `theme().status_bar`、`tokens.status_bar` | `custom_style::status_bar()` |
| `theme().table_head`、`tokens.table_head` | `custom_style::table_head()` |
| `theme().table_foot`、`tokens.table_foot` | `custom_style::table_foot()` |
| `tokens.scrollbar_thumb` | `custom_style::scrollbar_thumb()` |
| `tokens.scrollbar_thumb_hover` | `custom_style::scrollbar_thumb_hover()` |
| `tokens.scrollbar_thumb_active` | `custom_style::scrollbar_thumb_active()` |
| `theme().drag_border` | `custom_style::drag_border()` |
| `tokens.drop_target` | `custom_style::drag_target()` |

补充：

- `theme().input` 作为**边框**时映射 `border()`；作为**控件填充**时映射 `input()`。
- `tokens.secondary` 作为普通交替表面时用 `base_alternative()`；作为弱化块/控件底色时用 `muted_bg()`。
- `tokens.tab_active` 用 `base()`；`tokens.tab_bar`、`tokens.tab_bar_segmented` 用 `muted_bg()`。
- `tokens.sidebar` 用 `muted_bg()`；`tokens.sidebar_accent` 的 hover 用 `common_hover_bg()`，选中用 `common_active_bg()`。
- 文本/编辑器相关：inline code 用 `inlined()`；code block background 用 `base_alternative()`；diff gutter/行号用 `editor_muted_text()`。

### 5.2 强调与状态

| 上游写法 | Fork 写法 |
| --- | --- |
| `theme().primary`、`tokens.primary`、`tokens.progress_bar`、`tokens.slider_bar` | `custom_style::primary()` |
| `theme().primary_foreground` | `custom_style::reversed_text()` |
| `theme().danger`、`tokens.colors.destructive` | `custom_style::red_text()` |
| `theme().success` | `custom_style::green_text()` |
| `theme().warning` | `custom_style::yellow_text()` |
| `theme().info` | `custom_style::cyan_text()` |
| `theme().link` | `custom_style::blue_text()` |
| `theme().link_active` | `custom_style::purple_text()` |
| `theme().accent`、`tokens.accent`（hover） | `custom_style::common_hover_bg()` |
| `theme().accent`、`tokens.accent`（按下/选中） | `custom_style::common_active_bg()` |
| `tokens.secondary_hover`、`tokens.list_hover`、`tokens.table_hover` | `custom_style::common_hover_bg()` |
| `tokens.secondary_active`、`tokens.list_active`、`tokens.table_active` | `custom_style::common_active_bg()` |
| `tokens.switch` | `custom_style::border()` |
| `tokens.switch_thumb`、`tokens.slider_thumb` | `custom_style::input()` |
| `tokens.skeleton` | `custom_style::muted_bg()` |
| `theme().list_highlight_foreground`（搜索匹配高亮文字） | `custom_style::highlighted_text()` |
| `theme().green`（作为高亮文字时） | `custom_style::highlighted_text()` |

Checkbox/Radio 的选中填充不要用 `primary()`，用 `input_selected()`；选中图标用 `reversed_text()`。Switch 的选中轨道才用 `primary()`。

Select/Combobox/Command 的 `highlight_matches` 都经由 `label::highlight_matches`，匹配文字统一用 `custom_style::highlighted_text()`（默认 `oklch(0.6 0.165 150)`），与 Label 的 Highlighting、Editor 的补全项保持同一颜色；不要再读 `list_highlight_foreground` 或 `theme.green`，也不要给三个组件各写一份颜色。

状态色的 `*_foreground` 也不一定是 `reversed_text()`：Tag/Alert 这类浅色状态块用对应的 `*_text()`；只有深色实心填充上的文字才用 `reversed_text()`。

### 5.3 按钮

按钮在 fork 中被重做，不要直接恢复上游的 `outline` 配色逻辑。

| 位置 | Fork 规则 |
| --- | --- |
| 所有非 Ghost/Link/Text/Custom 的填充 | `button.bg = custom_style::input()` |
| 默认 hover | `custom_style::button_hover_bg()` |
| 默认 active | `custom_style::button_active_bg()` |
| Primary 边框 | `custom_style::primary_button_border()` |
| Primary hover/active | `primary_button_hover_bg()` / `primary_button_active_bg()` |
| Danger 边框 | `custom_style::danger_button_border()` |
| Danger hover/active | `danger_button_hover_bg()` / `danger_button_active_bg()` |
| Ghost hover/active | `common_hover_bg()` / `common_active_bg()` |
| Link 文字 | `blue_text()`；按下时 `purple_text()` |
| Text 按下文字 | `green_text()` |
| 禁用态 | 未禁用颜色的 `opacity(0.5)` |
| 选中态 | 等同于 active；选中且禁用时用 active 背景 `opacity(0.5)` |
| `.outline()` | 公开 API 保留，但 fork 中不再改变配色；不要重新引入 outline 调色板 |
| 边框 | 除 Ghost/Link/Text 外都有边框；底边是 `border_b_2()`，其余边 1px |

### 5.4 图表、表格与导航

| 上游写法 | Fork 写法 |
| --- | --- |
| `theme().chart_1` 到 `chart_5` | `custom_style::chart_1()` 到 `chart_5()` |
| `theme().chart_bullish` / `chart_bearish` | `custom_style::chart_bullish()` / `chart_bearish()` |
| 图表轴、网格、分隔线 | `custom_style::border()` |
| 图表默认 stroke/fill | `custom_style::chart_2()` |
| 图表圆点描边 | `custom_style::base()` |
| 图表标签 | `custom_style::text()` / `muted_text()` |
| `tokens.table_head` | `custom_style::table_head()` |
| `tokens.table_foot` | `custom_style::table_foot()` |
| `tokens.table_even` | `custom_style::base_alternative()` |
| `tokens.table_hover` | `custom_style::common_hover_bg()` |
| `tokens.table_active` | `custom_style::common_active_bg()` |
| `table_active_border` | `custom_style::green_text().opacity(0.5)` |
| `tokens.tab_bar` / `tab_bar_segmented` | `custom_style::muted_bg()` |
| `tokens.tab_active` | `custom_style::base()` |
| `tokens.list_hover` | `custom_style::common_hover_bg()` |
| `tokens.list_active` | `custom_style::common_active_bg()` |
| `tokens.sidebar_accent`（hover） | `custom_style::common_hover_bg()` |
| `tokens.sidebar_accent`（选中） | `custom_style::common_active_bg()` |

Text 视图的表格由 `base_text_view_style` 统一配色：行 hover 用
`.with_table_row_hover(custom_style::common_hover_bg())`，表头用
`table_head()` + `text()`，inline code 用 `inlined()`。

### 5.5 一个替换示例

上游：

```rust
let tokens = cx.theme().semantic_tokens();
div()
    .bg(tokens.colors.background)
    .border_color(tokens.colors.border)
    .text_color(tokens.colors.foreground)
    .child(div().bg(tokens.colors.muted))
```

Fork：

```rust
div()
    .bg(crate::custom_style::base())
    .border_color(crate::custom_style::border())
    .text_color(crate::custom_style::text())
    .child(div().bg(crate::custom_style::muted_bg()))
```

hover/active 不要复用 `muted_bg()`，分别用 `common_hover_bg()` / `common_active_bg()`。

如果组件先把 `semantic_tokens()` 存进局部变量，不要只改这一行；把后面用到的 `tokens.colors.*` 逐个换成 `custom_style`，`radius/spacing/typography` 继续留在本地变量里使用。

### 5.6 Diff 组件：有意保留主题颜色

`crates/component/src/diff/mod.rs` 是唯一大量保留 `cx.theme()` 颜色读取的组件，不要按 5.1/5.2 的规则全量替换。用户已经确认当前的主题色效果更好。

保留主题读取的部分：

| 位置 | 保留写法 |
| --- | --- |
| 冲突颜色 | `cx.theme().success` / `cx.theme().info` / `cx.theme().muted_foreground` |
| 增删行颜色 | `cx.theme().danger` / `cx.theme().success` |
| `DiffDecoration` 默认背景 | `cx.theme().warning.opacity(0.2)` |
| span 高亮默认背景（v0.11.0 新增） | `cx.theme().warning.opacity(0.5)` |
| 语法高亮 | `cx.theme().highlight_theme` |

这些是 Diff 的语义色，应跟随用户主题。只有当用户明确要求统一到 fork 调色板时，才替换为 `green_text()` / `cyan_text()` / `red_text()` / `yellow_text()` + tint alpha。

Diff 的其余颜色仍按 fork 规则使用 `custom_style`：表面、文字、边框、hover/active、选中背景等继续用 `base` / `text` / `muted_text` / `border` / `common_hover_bg` / `common_active_bg` / `selection`。

## 6. 上游新增组件的审计

新组件不会出现在 cherry-pick 冲突里，这是最容易漏掉的部分。

```bash
# 以上一次基线和本次目标标签为例
git diff --name-status <previous-tag> <target-tag> -- crates/component/src crates/story/src

# 在新/改文件中找直接使用主题颜色的地方
rg -n 'cx\.theme\(\)|semantic_tokens\(\)' crates/component/src crates/story/src
```

`crates/story/src` 的新文件同样要扫：v0.12.0 新增的 `editor_diff_story.rs` 就因为只扫了组件目录，
漏掉了 `theme.border`（neutral-200，`#e5e5e5`），面板边框看起来比 `custom_style::border()`
（`oklch(0.75 0 0)`）淡得多。

处理步骤：

1. 先读新组件源码，判断它是否真的绘制 UI。
2. 找出所有 `cx.theme()`、`tokens.colors.*`、`theme().*` 的颜色用法。
3. 按第 5 节替换；保留 `radius/motion/font/spacing`。Diff 组件是例外，见 5.6。
4. 如果新组件使用 `ThemeStyled`、`input_style`、`popover_style`、`focus_style` 等共享 helper，先确认 helper 已经走 `custom_style`；通常不需要重复改。新增 helper 如果仍取 `theme` 颜色，优先改 helper 本身，不要在每个组件里重复替换。
5. 只用于颜色选择的 `is_dark()` 分支删掉；用于 `ColorName`、图片资源、平台差异的保留。
6. 用户显式传入的颜色不要改。
7. 如果现有 token 不能表达新语义：
   - 优先复用 `base`、`base_alternative`、`muted_bg`、`input`、`popover`、`text`、`muted_text`、`border`、`primary`、`common_hover_bg`、`common_active_bg`。
   - 确实需要新角色时，在 `custom_style!` 中新增字段，名字用语义而不是组件名。
   - 只有 Base 层也绘制它时，才考虑同步修改 `Theme::base_theme()`。
8. 新增 token 后，同步更新本文第 5 节。

不要给每个新组件都新增一组颜色字段。这个 fork 的维护成本取决于 token 数量，而不是组件数量。

## 7. 必须保留的 fork 行为

这些不是纯颜色替换，升级时容易被上游覆盖。

| 文件/区域 | Fork 行为 |
| --- | --- |
| `crates/component/src/lib.rs` | `pub mod custom_style;`；`init()` 中 `set_locale("zh-CN")` |
| `crates/component/Cargo.toml` | `arc-swap = "1.9.2"`，用于调试构建的颜色热更新 |
| `crates/component/src/theme/default-theme.json` | Default Light 字体改为 `Fira Noto SC`，字号 16/14 |
| `crates/component/src/theme/mod.rs` | `pub(crate) mod color`；`Theme::base_theme()` 用 `custom_style` 覆盖 `background` / `selection` / scrollbar thumb |
| `crates/component/src/theme/color.rs` | `oklab` 对 crate 可见；新增 `oklab_to_rgb_unclamped`；`oklab_to_rgb` 仍做 clamp |
| `crates/component/src/theme/schema.rs` | 应用主题配置时，highlight 必须经过 `custom_highlight_theme_style` |
| `crates/component/src/styled.rs` | popover 背景/文字、focus ring 使用 `custom_style` |
| `crates/component/src/highlighter/registry.rs`、`highlighter/wasm_stub.rs` | `ThemeStyle` 派生 `Default`，字段公开；状态背景用 `base()` |
| `crates/component/src/root.rs` | Root 表面背景/文字使用 `base()` / `text()` |
| `crates/component/src/button/button.rs` | 按钮扁平化重做；`.outline()` 不再影响配色；底边 2px；选中=active；禁用半透明 |
| `crates/base/src/calendar.rs` | 周一为第一天；`CalendarItemState` 增加 `range_start/range_end`；月份/年份标签改为年在上、月在下 |
| `crates/base/src/dialog.rs` | `enter → Confirm` 绑定改为 `Dialog && __dialog_focused`；`key_context` 只在 dialog 容器自身聚焦时附带 `__dialog_focused`，焦点在子控件时 Enter 交给控件（输入框换行、按钮点击），Esc 仍绑 `Dialog` 不受影响 |
| `crates/component/src/input/gutter_style.rs` | v0.11.0 新增；行号默认色走 `custom_style`，不接受主题色回退 |
| `crates/component/src/time/calendar.rs` | 周一为第一天；区间首尾圆角；weekday 头不再单独用 muted 色 |
| `crates/component/src/time/date_picker.rs` | 周一为第一天；日期格式改为 `%Y-%m-%d` |
| `crates/component/src/time/time_field.rs` | invalid 边框用 `red_text()` |
| `crates/component/src/checkbox.rs` | 指示器改为 `size_full()`；Checkbox 内容 `items_center()`；`checked_indicator` 按 `mark: Option<IconName>` 画 Check/Minus |
| `crates/component/src/radio.rs` | 自绘圆点并按设备像素对齐；内容 `items_center()` |
| `crates/component/src/switch.rs` | 内容 `items_center()`；未禁用时 `on_mouse_down` 调 `prevent_default()` |
| `crates/component/src/input/group.rs` | 输入组背景改用 `input_style(disabled)`；invalid ring 用 `red_text()`；禁用/普通态不再走暗色分支 |
| `crates/component/src/dock/tab_panel.rs` | 标签页控制按钮从自定义 `ButtonCustomVariant` 改为 `ghost()`，依赖新的按钮样式 |
| `crates/component/src/tag.rs` | 去掉 hover `opacity(0.9)`；状态色用 tint alpha |
| `crates/component/src/title_bar.rs` | 去掉渐变背景，改用纯 `title_bar()`；删除旧渐变测试 |
| `crates/component/src/tab/tab.rs` | 键盘焦点 ring 用 `custom_style::ring()`（内阴影）；首尾标签的边框按 RTL 镜像 |
| `crates/component/src/label.rs` | `highlight_matches` 的匹配文字用 `highlighted_text()`，不再读 `list_highlight_foreground`；`Label` 的 Highlighting 同色 |
| `crates/component/src/input/popovers/completion_menu.rs` | 补全项的匹配文字用 `highlighted_text()` |
| `crates/component/src/dialog/dialog.rs` | `centered` 默认 `true`；`margin_top()` 会关闭 centered |
| `crates/component/src/dialog/entrance.rs` | 默认 entrance 改为 `Fade` |
| `crates/component/src/list/list_item.rs`、`menu/menu_item.rs`、`searchable_list/item.rs` | 移除/调整默认字号（ListItem 用 `text_sm()`，MenuItem/SearchableList 去掉 `text_base()`） |
| `crates/component/src/grid_layout.rs` | 上游新增组件，已按 fork 调色板配色；修改时不要退回 `theme.primary` / `theme.ring` |
| `crates/component/src/table/state.rs` | `TableRowCells` / `render_scrollable_cell`：选中背景 `common_active_bg()`，边框 `green_text().opacity(0.5)`，右键边框 `green_text().opacity(0.25)`；表头圆角保留上游，颜色用 `table_head()` + `text()` |
| `crates/component/src/menu/menu_item.rs` | `danger` 菜单项文字 `red_text()`；hover/selected 背景 `common_hover_bg()`，danger 用 `red_text()` + `text_to_bg_alpha()` |
| `crates/component/src/menu/popup_menu.rs` | `danger_text_color(danger, disabled)` 不再接收 `Theme`，改用 `red_text()` / `muted_text()` |
| `crates/component/src/dock/tab_panel.rs` | 标题行拖放高亮用 `drag_target()`；标签条拖放仍用 `drag_target()` / `drag_border()` |
| `crates/component/src/button/button.rs` | `hover_foreground` 只覆盖 `ButtonVariant::Custom` 的 hover 前景；`normal` / `hovered` / `active` 不接受 `outline` 参数 |
| `crates/component/src/label.rs` | `measure_highlights` 接收全文 `text: &str`；匹配文字 `highlighted_text()` |
| `crates/component/src/text/mod.rs` | `base_text_view_style` 全部取 `custom_style`；表头显式 `text_color(text())`；`link` 用 `blue_text()`，`link_hover` 用 `purple_text()` |
| `crates/component/src/root.rs` | `schedule_initial_focus` 函数体整段注释掉：dialog 打开后不自动聚焦控件，焦点留在容器（v0.11 行为）；恢复条件见第 8 节 |
| `crates/component/src/diff/mod.rs` | pinned header 背景回退用 `base()`；其余主题色例外见 5.6 |
| `crates/story/src/stories/editor_diff_story.rs` | v0.12.0 上游新增 story：面板边框、分隔竖线、标签文字用 `custom_style`；行装饰图标仍跟随主题状态色（与 `editor_story.rs` 一致） |
| `crates/story/src/lib.rs` | 启动时 watch `custom_style.json` |

注意：

- `checkbox::checked_indicator` 接收 `mark: Option<IconName>`：Checkbox 传 `Check` / `Minus` / `None`，Radio 不用它；`indicator_size` 供 Radio 算圆点尺寸。不要恢复硬编码的单个 Check 图标。
- `default_title_bar_background` 已删除；不要恢复渐变。
- `ButtonVariant` 的 `outline_background`、`ButtonStyleState` 已删除；冲突时不要把它们搬回来。
- `crates/component/src/input/input.rs` 的 `input_style` 签名是 `(disabled)`；上游旧代码若仍调用 `(disabled, cx)`，改成新签名。外层容器的 `.text_color(...)` 用 `custom_style::text()`。
- 语法高亮颜色集中在 `custom_highlight_theme_style`；上游新增 syntax 字段时，在那里补 `ThemeStyle { color: Some(...), ..Default::default() }`，不要散落到组件里。
- `schedule_initial_focus` 只保留签名（参数加 `_` 前缀），函数体整段注释，便于升级时对照；上游修好相关缺陷后取消注释即可恢复自动聚焦。
- 这些行为是否继续保留，最终以用户明确要求为准；没有要求时，按本表保留 fork 现状。

## 8. 已知例外与坑

- `crates/component/src/diff/mod.rs` 是唯一大量保留主题颜色的组件，见 5.6。不要按普通组件全量替换它的冲突色、增删行色和 `DiffDecoration` 默认背景。
- `crates/component/src/input/input.rs` 的 code editor 背景仍用 `cx.theme().editor_background()`。这是已知例外。
- Base 层源码除日历外没有跟随 fork 改色；Base 只通过 `Theme::base_theme()` 的 `background` / `selection` / scrollbar thumb 覆盖间接获得一部分 `custom_style`。Base 新组件默认沿用上游实现，可能拿到这些覆盖色，但不会自动获得组件层的 `custom_style`；除非用户明确要求，不要改 Base。
- List/Table 的选中背景不再读取 `theme.list.active_highlight`，统一 `common_active_bg()`；这是 fork 的有意简化，不要为了恢复主题配置而加回分支。
- `Theme::list_highlight_foreground` 仍存在于主题 schema（上游 v0.10.0 新增），但组件层不再读它；所有“高亮匹配文字”统一用 `custom_style::highlighted_text()`（Label 的 Highlighting、Editor 补全项，以及 Select/Combobox/Command 的 `highlight_matches`）。
- `crates/component/src/highlighter/registry.rs` 的 `success()` 与 `crates/component/src/color_picker.rs` 的 featured 调色板仍读 `cx.theme().green`，这是既有例外，不要换成 `highlighted_text()`。
- `Theme` 的 radius、motion、font、spacing、shadow 继续来自上游；不要因为组件颜色改了就把它们也迁到 `custom_style`。
- `custom_style` 是固定浅色方案，没有暗色版本；不要在升级时假设暗色模式会自动匹配。
- 旧测试里可能仍有断言 `Theme` 颜色的代码，尤其是 `button/button.rs` 的测试。它们不代表 fork 的预期；以 `custom_style` 和实际视觉为准，必要时更新测试。
- `custom_style.json` 只是本地调试文件，默认不提交；提交前检查 `git status`。
- `cargo test -p gpui-component --lib` 有 21 个失败断言，都是既存现象（下表在 v0.10.0 时验证；v0.11.0、v0.12.0 均未重跑，数字可能已变），不要为了“跑绿”把颜色改回 `Theme`，
  也不要改动这些上游测试：
  - v0.9.0 起就失败的 17 个：`button::button::tests`（5 个 outline/gradient 配色）、
    `chart::bar_chart::tests::the_tooltip_swatch_follows_the_bar_color`、`dialog::dialog::tests`（5 个 entrance/居中行为）、
    `dock::tab_panel::tests::a_clicked_tab_is_revealed_by_the_tab_bar_not_snapped`、
    `input::editor::tests::the_rows_follow_the_font_size`、
    `input::group::tests::validation_takes_precedence_over_focus_and_remains_visible_when_disabled`、
    `switch::tests::canonical_pointer_activation_fires_once_and_focuses`、
    `theme::base_theme_projection_tests::base_theme_tracks_initialization_and_mode_changes`、
    `theme::update_tests::setting_the_mode_loads_that_modes_theme`。
  - v0.9.1 新增上游测试、因 fork 配色而失败的 4 个：`button::toggle::tests::an_item_unchecked_from_elsewhere_drops_its_hover_color`
    （断言 `accent_foreground`，fork 用 `text()`）和 `text::tests` 的
    `component_theme_adapter_maps_text_colors_without_highlighting`、
    `legacy_default_style_keeps_active_component_theme_colors`、
    `legacy_partial_styles_refine_component_theme_defaults`（断言 `Theme` 颜色，fork 用 `custom_style`）。
  - v0.12.0 新增、同类失败：`chart::tests::candlestick_layer_stays_above_grid_and_below_tooltip_under_reveal`
    （用 `theme.border` 定位网格 quad，fork 用 `custom_style::border()`）。
- `crates/component/src/window_border.rs` 的窗口边框仍读 `theme.window_border`；这是既有例外，没有用户要求不要动。
- `.outline()` 在 fork 中仍可调用，但不再改变按钮配色；不要把它当作上游的 outline 配色行为保留。
- `ThemeStyle` 的公开字段和 `Default` 是 `custom_highlight_theme_style` 的依赖；不要为了少改代码恢复私有字段。
- v0.11.0 起上游把 `chrono` 换成 `jiff`：`Weekday::Sun`/`Weekday::Mon` 改成 `Weekday::Sunday`/`Weekday::Monday`，`civil::Date::month()` 返回 `i8`，和 `offset_year_month()` 的 `u32` 比较时要 `as u32`。
- v0.12.0 上游新增 `TableRowCells` / `render_scrollable_cell`、`PopupMenuItem::danger()`、`live_region.rs`、标题行拖放；前两者需要按 fork 调色板重做颜色（见第 7 节），`live_region.rs` 只做无障碍播报，没有颜色。
- v0.12.0 起 dialog 打开会自动聚焦第一个 tab stop（上游 #4180，已在第 7 节禁用）。恢复自动聚焦前，先确认上游修好下面这个缺陷，否则焦点会落在一个“按 Space 没反应”的按钮上：
  - `DialogClose`（child 模式）、`DialogAction`、`AlertDialogClose`、`AlertDialogCancel`、`AlertDialogAction` 把 `on_click` 挂在外层 div；GPUI 的键盘点击只调用聚焦元素自身的 click listener、不冒泡，内部按钮按 Space 无效（鼠标点击正常）。
- “焦点在控件上按 Enter 意外触发默认按钮”已由 fork 修正：`enter → Confirm` 只在 dialog 容器自身聚焦时生效（第 7 节 `crates/base/src/dialog.rs`），不要退回无条件的 `enter → Confirm`。
- v0.12.0 上游 `cargo fmt --check` 自身不干净，不要顺手修：`crates/base/src/alert_dialog.rs`、`crates/component/src/dialog/dialog.rs`、`crates/component/src/message_scroller.rs`、`crates/component/src/sidebar/group.rs`、`crates/component/src/speech/system/winrt.rs`。
- 上游自身遗留、与 fork 无关的告警，不要顺手修：`cargo check --workspace` 只在 `crates/base/examples/{native,wasm}` 因 `gpui-fast` 与 `gpui` 重复版本失败（v0.12.0 已验证，其余 crate 全部通过）；`crates/component/src/speech/system/winrt.rs` 在 `--deny warnings` 下有 redundant clone。

## 9. 验证清单

```bash
cargo fmt --check
cargo check -p gpui-component
cargo check -p gpui-component-story
cargo clippy -p gpui-component --lib -- --deny warnings
```

注意：`cargo fmt --check` 的剩余差异都属于上游自身（v0.12.0 tag 未 fmt 干净），见第 8 节文件列表；确认 fork 改过的文件不在输出里即可。

按仓库约定，纯视觉调整不要求跑测试；优先 `check` / `clippy` 和 story 目视检查。如果跑测试，注意旧颜色断言可能已经过时。

重点检查：

- 所有新组件的背景、文字、边框、hover/active 是否都来自 `custom_style`。
- 状态色背景/边框是否使用 tint alpha，而不是硬编码透明度。
- 按钮各 variant、禁用态、选中态。
- Checkbox、Radio、Switch 的对齐和选中颜色。
- Select、Combobox、Command 搜索时的匹配高亮文字色（应与 Label 高亮、补全项同为 `custom_style::highlighted_text()`）。
- Tab、Table、List、Menu 的 hover/active。
- Calendar、DatePicker 的周一开头、区间圆角和日期格式。
- Dialog、Popover、Tooltip、Toast 的表面和遮罩。
- TitleBar、StatusBar、Scrollbar。
- 图表默认色、涨跌色、轴/网格色。

残留颜色审计：

```bash
rg -n 'cx\.theme\(\)\.(foreground|background|border|muted|primary|secondary|accent|danger|success|warning|info|link|popover|selection|ring|input|title_bar|status_bar|sidebar|table_|chart_|drag_|scrollbar|tab_|caret|overlay|list_highlight)' crates/component/src
rg -n 'tokens\.colors\.|semantic_tokens\(\)' crates/component/src
```

同时检查 `let theme = cx.theme();` 之后通过 `theme.foreground` 这类局部变量取色的写法。预期仍有少量例外（见第 8 节），但新组件里不应该出现。

Diff 组件命中的状态色、冲突色和 `DiffDecoration` 默认背景属于预期例外（见 5.6），不要为了清空审计结果而替换。

可选：用 `range-diff` 对比两次 fork 补丁，确认没有丢 hunk：

```bash
git range-diff <previous-tag>..fork/<previous-version> <target-tag>..fork/<target-version>
```

## 10. 提交约定

- 提交信息保持 `FORK：<简述>`，方便下次 `git log --grep='FORK：'`。
- 一个版本一个提交，冲突修复 amend 进同一个提交。
- 升级完成后把 `fork/<version>` push 到 origin，下一版从 origin 取；否则下次找不到上一版补丁。
- 只提交 fork 需要的改动，不要夹带上游已有的格式化、重命名或无关重构。
- 每次升级完成后更新本文：
  - 第 1 节的基线版本和父提交。
  - 第 7 节新增/变化的行为。
  - 第 5 节新增的 `custom_style` token。
