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
| 材质层 | `NSVisualEffectView`（`.popover` / behindWindow / active）作为 `_cardContainer` 的子视图铺满；**不能直接作为 window.contentView**，否则窗口阴影和背景层在圆角外留下直角 |
| 内边距 | 水平 **28 pt**、垂直 **24 pt**；行间距 **16 pt** |
| 选择器行 | 高 **32 pt**，pill 间距 10 pt；宽度比例 32% / 44% / 剩余（工作区/模型/思考） |
| 输入区 | 最小高度 **88 pt**，行高 15pt 字体 + 3pt lineSpacing，最多 5 行后内部滚动；圆角 **14 pt** |
| 图片条 | 72×72 pt 缩略图（圆角 10），条高 72 + 上间距 12 |
| 底栏 | 高 **32 pt**；分隔线上方间距见布局（footer 顶 + 8） |
| 空态卡片高度 | 2×24 + 32 + 16 + 88 + 16 + 32 = **232 pt** |
| 位置 | 屏幕可见区域上 1/3 居中；记住上次拖动位置（NSUserDefaults `quickbar.popup.origin`） |

## 3. 材质、层次、颜色

- **材质**：`NSVisualEffectView`，`material = .popover`，`blendingMode = .behindWindow`，
  `state = .active`，置于圆角裁剪容器内。前景全部使用系统语义色。
- **海拔只声明一次**：使用 AppKit 系统窗口阴影（`hasShadow`），圆角外不得出现
  直角阴影/底色。**不添加任何 layer 外边框**。
- **颜色语义**（AppKit 语义色，自动适配深浅色/强调色）：
  - 输入文字 `labelColor`；占位符 `placeholderTextColor`；
  - 次级文字（选择器标签、快捷键提示）`secondaryLabelColor`；禁用 `tertiaryLabelColor`；
  - 强调色只用于：可发送时的发送按钮底色（`controlAccentColor`）、发送中 spinner；
  - 错误 `systemRed`；成功态用 `systemGreen`（仅 150ms 已发送反馈）。
- **输入区不用描边**：比卡片更深一层的填充色标识输入区——浅色 5% 黑、深色 20% 黑；
  聚焦时各再加深 3.5% / 6%，不加边框、不加外层 focus ring。
- **选择器 Pill**：静止 8% `labelColor`，hover 12%；圆角为高度一半（16pt）。
- **缩略图**：72×72、圆角 10、深色底 18% + 1px separator；hover 显示移除按钮。
- **粘图入口**：底栏左侧「⌘V 粘图」是可点击的 borderless 按钮（手动粘贴兜底）。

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
| 成功 | 150ms `systemGreen` checkmark 后关闭 |
| 失败 | 输入区下 10pt 处一行 systemRed 文本（18pt 高），保留文字可重试 |
| 冲突 | 不弹窗，Host/前端提示 |

动效 ≤ 250ms；只表达状态。点击外部/切走 App 关闭并保留草稿；Esc 清空并关闭；
瞬时焦点丢失（IME 候选窗、剪贴板选择器）不关闭。

## 7. 键盘与交互细则

- Enter 发送（IME `hasMarkedText` 时不拦）；Shift+Enter 换行；Esc 关闭清空；⌘V 粘图。
- 选择器菜单打开时的追踪由 `_menuTracking` 排除出"点击外部"判断。
- 记住位置 `quickbar.popup.origin`；多显示器/全屏 Space 正常。

## 8. 禁止项

- 不加外边框；不做装饰性玻璃/渐变文字；不用 emoji 当图标；不做无意义动效；
  不把 `NSVisualEffectView` 直接当 contentView（圆角/阴影直角 bug）。

## 9. 验收

- [ ] 浅/深色系统外观均正确；圆角外无直角阴影或方形底色。
- [ ] 多行输入自动增高至 5 行后内部滚动；IME 安全、Shift+Enter、Enter 发送正常。
- [ ] ⌘V 粘图：缩略图、移除、上限 4；导出 payload 带图片。
- [ ] 发送中/成功/失败三态；失败保留文字。
- [ ] 选择器 pill、输入框、底栏在 720pt 宽度下不拥挤；模型名完整显示（长名截断仅发生在文字层）。
- [ ] `native/check.sh` 全部通过（交互自检的几何常量与设计一致）。
