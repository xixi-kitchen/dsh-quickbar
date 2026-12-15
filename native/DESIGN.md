# Quickbar 浮窗 · 视觉与交互规范（native popup）

> 面向 `native/quickbar-hotkey.m` 的 AppKit 实现。方向：**Airy macOS Composer** —
> 一块浮在任意桌面内容之上的圆角材质卡片，视觉主角是输入区；上方是安静、克制的
> 上下文选择器，下方是一条轻盈的操作栏。成功标准是"从容、清晰、消失于任务"。

## 1. 概念方向

**macOS 原生轻量写作卡片**：选择器行 → 大输入区 → 操作栏 三层结构。与 v1 相比：
更宽的卡片、更充足的留白、更大的输入字号与最小高度、32pt 的控件与按钮高度、
模型名不再被"Provider · Model"长串挤到省略号。不做装饰性玻璃、不用渐变文字、
不用 emoji 当图标。

## 2. 尺寸与布局

| 元素 | 规格 |
|---|---|
| 卡片宽度 | **720 pt**（小屏限 `min(720, 屏宽 - 96)`，最小 460，最低 320） |
| 圆角 | **20 pt**；由一层普通 `NSView`（`_cardContainer`，layer-backed、`cornerRadius=20`、`masksToBounds=YES`）负责裁剪与承载系统窗口阴影 |
| 卡片背景 | 普通自绘 `QBCardBackgroundView`（`_cardView`）作为 `_cardContainer` 的子视图铺满，绘制 DSH 的 `bg-layer-1` 纯色 + `border-l2` 0.5pt 细边；**不再使用 `NSVisualEffectView`/vibrancy**，否则桌面颜色会透进卡片，无法与 DSH 实色一致 |
| 内边距 | 水平 **28 pt**、垂直 **24 pt**；行间距 **16 pt** |
| 选择器行 | 高 **32 pt**，pill 间距 10 pt；宽度比例 32% / 44% / 剩余（工作区/模型/思考） |
| 输入区 | 最小高度 **88 pt**，行高 15pt 字体 + 3pt lineSpacing，最多 5 行后内部滚动；圆角 **14 pt** |
| 图片条 | 72×72 pt 缩略图（圆角 10），条高 72 + 上间距 12 |
| 底栏 | 高 **32 pt**；分隔线上方间距见布局（footer 顶 + 8） |
| 空态卡片高度 | 2×24 + 32 + 16 + 88 + 16 + 32 = **232 pt** |
| 位置 | 屏幕可见区域上 1/3 居中；记住上次拖动位置（NSUserDefaults `quickbar.popup.origin`） |

## 3. 颜色：与 DSH 设计 token 死对齐

颜色**不再取 AppKit 语义色**（`controlAccentColor`/`systemGreenColor`/`labelColor` 等），而是从正在运行的
DSH 0.3.0-rc.2 主题源码
`@deepseek-ai/dsh-client-ui-theme/src/styles/design-platform.css`
（`body { … }` 浅色与 `body[data-ds-dark-theme] { … }` 深色）逐项抄录为 `QBPaletteRole` → `qb_dsh_palette(role, appearance)`。
卡片是纯色平涂，不使用 `NSVisualEffectView`，因此不会混入桌面/壁纸颜色。浅/深色由 helper 的有效外观自动选择；
`QUICKBAR_APPEARANCE=light|dark` 可强制预览（仅调试用）。

| 元素 | DSH token（浅色） | 浅色值 | DSH token（深色） | 深色值 |
|---|---|---|---|---|
| 卡片底色 | `bg-layer-1` → `neutral-bluish-00` | `#FFFFFF` | `bg-layer-1` → `neutral-bluish-875` | `rgb(35,35,36)` `#232324` |
| 卡片细边 | `border-l2` | `rgba(0,0,0,.10)` | `border-l2` | `rgba(255,255,255,.12)` |
| 输入区（静息） | `neutral-bluish-60` | `rgb(245,246,247)` | `neutral-bluish-900` | `rgb(27,27,28)` `#1B1B1C` |
| 输入区（聚焦） | `neutral-bluish-75` | `rgb(241,243,245)` | `neutral-bluish-950` | `rgb(21,21,23)` `#151517` |
| 选择器 Pill 静止 / hover | `interactive-bg-hover` / `-active` | `rgba(38,49,72,.06)` / `.10` | `interactive-bg-hover` / `-active` | `rgba(255,255,255,.08)` / `.14` |
| 主文字（输入、pill 选中值） | `label-primary` → `neutral-bluish-1000` | `rgb(15,17,21)` `#0F1115` | `label-primary` → `neutral-bluish-50` | `rgb(249,250,251)` `#F9FAFB` |
| 次级文字（⌘V 粘图/提示） | `label-secondary` → `neutral-bluish-700` | `rgb(97,102,107)` `#61666B` | `label-secondary` → `neutral-bluish-300` | `rgb(207,211,214)` `#CFD3D6` |
| 三级文字（标签、占位符、chevron、底栏提示） | `label-tertiary` → `neutral-bluish-600` | `rgb(129,133,140)` `#81858C` | `label-tertiary` → `neutral-bluish-400` | `rgb(173,178,184)` `#ADB2B8` |
| 发送按钮底色 | `button-primary-fill` = `brand-primary` → `neutral-bluish-1000` | `rgb(15,17,21)` `#0F1115`（黑） | `button-primary-fill` = `brand-primary` → `neutral-bluish-50` | `rgb(249,250,251)` `#F9FAFB`（白） |
| 发送按钮文字 / spinner | `label-primary-foreground` → `neutral-bluish-00` | `#FFFFFF` | `label-primary-foreground` → `neutral-bluish-1000` | `#0F1115` |
| 发送按钮 hover / pressed | `button-primary-hover` → `neutral-bluish-750` / `neutral-bluish-800` | `rgb(67,69,74)` / `rgb(53,54,56)` | `button-primary-hover` → `neutral-bluish-100` / `neutral-bluish-200` | `rgb(235,238,242)` / `rgb(225,229,238)` |
| 发送按钮禁用底色/文字 | `button-primary-dimmed` → `neutral-bluish-100` / `label-tertiary` → `neutral-bluish-600` | `rgb(235,238,242)` / `rgb(129,133,140)` | `button-primary-dimmed` → `neutral-bluish-750` / `label-tertiary` → `neutral-bluish-400` | `rgb(67,69,74)` / `rgb(173,178,184)` |
| 错误文字 | `state-error-primary` → `red-600` | `rgb(236,19,19)` | `state-error-primary` → `red-400` | `rgb(242,90,90)` |
| 成功态 / 发送中 spinner 底色 | `state-success-primary` → `green-500` | `rgb(34,197,94)`（勾为白） | 同左 | 同左 |
| 分隔线 / 缩略图描边 | `border-l2` | `rgba(0,0,0,.10)` | `border-l2` | `rgba(255,255,255,.12)` |

- **海拔只声明一次**：AppKit 系统窗口阴影（`hasShadow`）+ 0.5pt `border-l2` 细边；圆角外不得出现直角阴影/底色。
- **强调色**：DSH 的主按钮是单色（浅色黑底白字 / 深色白底深字），**不是系统蓝**；蓝色在 DSH 里属于
  `--dsw-alias-brand-primary-new-colorprimary-new-color`（`rgb(65,118,230)`），仅用于品牌强调位，不负责任务主按钮。
- **动态属性**：标签文字、popup 项 attributedTitle、输入文字/插入点使用 `qb_dsh_dynamic(role)`（`NSColor colorWithName:dynamicProvider:`），
  自绘视图在 `drawRect:` 中用 `self.effectiveAppearance` 解析，外观切换自动重绘。
- **缩略图**：72×72、圆角 10、中性底（浅 `rgba(0,0,0,.04)` / 深 `rgba(255,255,255,.06)`）+ `border-l2` 0.5pt 描边；hover 显示移除按钮。
- **粘图入口**：底栏左侧「⌘V 粘图」是可点击的 borderless 按钮，文字用 `label-secondary`。

## 4. 排版

- 单一字族：系统字体（SF Pro）。
- 固定字号：
  - 输入文字 **15 pt** regular，`lineSpacing = 3`；
  - 选择器按钮文字 **13 pt** medium；选择器小标签 **11 pt** regular，`secondaryLabelColor`；
  - 底栏快捷键提示 **11.5 pt** regular；错误文案 **13 pt**；
  - 发送按钮文字 **13 pt** medium。
- 模型选择器：选中态只显示**模型名**（如 `DeepSeek-V4-Flash`），不再在窄 pill 里显示
  `Provider · Model`；打开菜单时 provider 作为菜单项副标题（macOS 14.4+ `subtitle`）
  与 tooltip 出现，保证可区分同名模型。

## 5. 组件词汇

1. **选择器 Pill（3 个）**：32pt 高、radius 16；`NSPopUpButton` 无边框、无原生箭头；
   左侧 14pt 内边距放 11pt 标签，右侧 14pt 内边距放 10pt `chevron.down`；
   标签与 popup 文本间隔 8pt；文本超长截断在 text 内部（标签不截断）。
2. **输入区**：`QBInputContainer`（自绘圆角填充 + 占位符）+ `NSScrollView` +
   `QBPasteTextView`（透明纯文本 NSTextView，undo、无智能标点）。
   内边距 16/14 + 文本 inset 2；占位符 `输入问题，回车发送…` 与首行基线对齐。
3. **图像缩略图条**：粘图后出现，72×72 圆角 10，最多 4 张。
4. **发送按钮**：78×32 pt pill；normal=accent/alt text；hover 加 8% 白；pressed 加 8% 黑；
   disabled=8% labelColor 底 + tertiaryLabel 文字；sending=14pt spinner；sent=150ms check。
5. **底栏**：左「⌘V 粘图」；右「Enter 发送 · Shift+Enter 换行 · Esc 关闭」+ 发送按钮；
   上方 1px `separatorColor` 12% 分隔线，位于 footer 顶上方 8pt。

## 6. 状态与动效

| 状态 | 表现 |
|---|---|
| 打开 | 180ms ease-out：opacity 0→1、上移 6pt、scale 0.98→1 |
| 关闭 | 120ms ease-in fade |
| 发送中 | 按钮 spinner；输入禁用；面板不关闭 |
| 成功 | 150ms `state-success-primary`（green-500）checkmark 后关闭 |
| 失败 | 输入区下 10pt 处一行 systemRed 文本（18pt 高），保留文字可重试 |
| 冲突 | 不弹窗，Host/前端提示 |

动效 ≤ 250ms；只表达状态。点击外部/切走 App 关闭并保留草稿；Esc 清空并关闭；
瞬时焦点丢失（IME 候选窗、剪贴板选择器）不关闭。

## 7. 键盘与交互细则

- Enter 发送（IME `hasMarkedText` 时不拦）；Shift+Enter 换行；Esc 关闭清空；⌘V 粘图。
- 选择器菜单打开时的追踪由 `_menuTracking` 排除出"点击外部"判断。
- 记住位置 `quickbar.popup.origin`；多显示器/全屏 Space 正常。

## 8. 禁止项

- 不用 `NSVisualEffectView`/vibrancy（会透出桌面颜色，无法与 DSH 实色一致）；不加额外粗边框；不做渐变文字；
  不用 emoji 当图标；不做无意义动效；不用 AppKit 系统强调色代替 DSH token。

## 9. 验收

- [ ] 浅/深色系统外观均正确；圆角外无直角阴影或方形底色；卡片/输入/文字/按钮颜色与 DSH token 表一致（`--interaction-test` 校验）。
- [ ] 多行输入自动增高至 5 行后内部滚动；IME 安全、Shift+Enter、Enter 发送正常。
- [ ] ⌘V 粘图：缩略图、移除、上限 4；导出 payload 带图片。
- [ ] 发送中/成功/失败三态；失败保留文字。
- [ ] 选择器 pill、输入框、底栏在 720pt 宽度下不拥挤；模型名完整显示（长名截断仅发生在文字层）。
- [ ] `native/check.sh` 全部通过（交互自检的几何常量与设计一致）。
