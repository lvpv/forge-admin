# 设计 Token（THEME.token）

> 配方 ID：`THEME.token.*`  
> 源码：`forge-admin-ui/src/styles/design-tokens.css`、`forge-admin-ui/src/styles/theme.css`  
> 约束：[`forge-admin-ui/DESIGN.md`](../../../forge-admin-ui/DESIGN.md) §2

本页描述可迁移的视觉原子：颜色、间距、圆角、阴影、字体、动效、层级与布局尺寸。实现可换组件库，但数值与语义应保持一致。

## 1. Token 分层

```mermaid
flowchart TB
  A["design-tokens.css<br/>:root 静态语义"] --> B["theme.css<br/>壳层运行时变量默认值"]
  C["theme.config.js<br/>applyThemeConfig"] --> B
  B --> D["布局 / 导航 / 控件读取 CSS 变量"]
  A --> E[".dark / prefers-* 媒体查询覆写"]
```

| 层 | 职责 | 是否被 JS 改写 |
|----|------|----------------|
| `design-tokens.css` | 全站语义色板、间距、圆角、阴影、字体、动效、z-index、布局尺寸 | 暗色/高对比/减动效用 CSS；主色阶可由运行时覆盖部分变量 |
| `theme.css` `:root` | Header / 顶栏菜单 / 侧栏菜单的壳层变量默认值；Naive 全局结构样式 | `applyThemeConfig` 运行时 `setProperty` |
| Pinia `themeConfig` | 租户/会话外观草稿 | 见 [theme-runtime.md](./theme-runtime.md) |

## 2. 与 DESIGN.md 的页面底色差异

| 来源 | 页面底色说法 | 实际值 |
|------|--------------|--------|
| `DESIGN.md` §2 | `--bg-secondary` / `#f6f8fb` | **产品语言目标色**（Layout 内容背景） |
| `design-tokens.css` | `--bg-secondary` | `#f7f8fa`（表头/工具栏轻灰） |
| `design-tokens.css` | `--bg-page` | `#f2f3f5`（页面整体背景语义） |
| 多数壳层布局 | `background: var(--bg-secondary)` | 跟随 Token；视觉上接近 `#f6f8fb` 的浅灰页底 |

复刻时：**以 DESIGN.md 的 `#f6f8fb` 作为管理台内容区目标观感**；Token 文件里的 `#f7f8fa` / `#f2f3f5` 是同源浅灰阶。面板/卡片用 `--bg-primary`（`#ffffff`）。暗色下 `--bg-secondary` 变为 `#1e293b`，`--bg-page` / `--bg-primary` 变为 `#0f172a`。

## 3. 颜色系统

### 3.1 主色阶 Primary

| Token | 默认值 |
|-------|--------|
| `--primary-50` | `#e8f3ff` |
| `--primary-100` | `#bedaff` |
| `--primary-200` | `#94bfff` |
| `--primary-300` | `#6aa1ff` |
| `--primary-400` | `#4080ff` |
| `--primary-500` | `#165dff` |
| `--primary-600` | `#0e42d2` |
| `--primary-700` | `#072ca6` |
| `--primary-800` | `#031a79` |
| `--primary-900` | `#000d4d` |
| `--primary-950` | `#000830` |
| `--primary-gradient` | `linear-gradient(135deg, #4080ff 0%, #165dff 100%)` |
| `--primary-gradient-hover` | `linear-gradient(135deg, #6aa1ff 0%, #0e42d2 100%)` |

运行时品牌主色默认是 `settings.js` 的 `#4242F7`（`--primary-color`），与上表静态 Arco 蓝阶并存；按钮扁平主色读 `--button-primary-*`，由 [theme-runtime.md](./theme-runtime.md) 写入。

### 3.2 功能色 Success / Warning / Error / Info

| 阶 | Success | Warning | Error | Info |
|----|---------|---------|-------|------|
| 50 | `#f0fdf4` | `#fffbeb` | `#fef2f2` | `#f0f9ff` |
| 100 | `#dcfce7` | `#fef3c7` | `#fee2e2` | `#e0f2fe` |
| 200 | `#bbf7d0` | `#fde68a` | `#fecaca` | `#bae6fd` |
| 300 | `#86efac` | `#fcd34d` | `#fca5a5` | `#7dd3fc` |
| 400 | `#4ade80` | `#fbbf24` | `#f87171` | `#38bdf8` |
| 500 | `#22c55e` | `#f59e0b` | `#ef4444` | `#0ea5e9` |
| 600 | `#16a34a` | `#d97706` | `#dc2626` | `#0284c7` |
| 700 | `#15803d` | `#b45309` | `#b91c1c` | `#0369a1` |
| 800 | `#166534` | `#92400e` | `#991b1b` | `#075985` |
| 900 | `#14532d` | `#78350f` | `#7f1d1d` | `#0c4a6e` |

### 3.3 中性灰 Neutral

| Token | 值 |
|-------|-----|
| `--gray-50` … `--gray-950` | `#f8fafc` → `#020617`（9+ 级） |

### 3.4 文字 / 边框 / 背景语义

| Token | 浅色默认 | `.dark` |
|-------|----------|---------|
| `--text-primary` | `#1d2129` | `var(--gray-100)` |
| `--text-secondary` | `#4e5969` | `var(--gray-400)` |
| `--text-tertiary` | `#86909c` | `var(--gray-500)` |
| `--text-disabled` | `#c9cdd4` | `var(--gray-600)` |
| `--border-light` | `#e5e6eb` | `var(--gray-800)` |
| `--border-default` | `#c9cdd4` | `var(--gray-700)` |
| `--border-strong` | `#86909c` | `var(--gray-600)` |
| `--bg-primary` | `#ffffff` | `#0f172a` |
| `--bg-secondary` | `#f7f8fa` | `#1e293b` |
| `--bg-tertiary` | `#f2f3f5` | `#334155` |
| `--bg-page` | `#f2f3f5` | `#0f172a` |
| `--bg-hover` | `#f2f3f5` | `#334155` |

DESIGN.md 角色映射：主文字 → `--text-primary`；次要说明倾向 `--text-tertiary`；边框 → `--border-light`；主题强调 → `--primary-color`；危险 → `--error-color` / error 阶。

### 3.5 按钮主色 Token（运行时可改）

| Token | 默认语义 |
|-------|----------|
| `--button-primary-bg` | 等同品牌主色 |
| `--button-primary-bg-hover` / `-active` | 亮度微调 |
| `--button-primary-border` | 与底同色 |
| `--button-primary-shadow*` | `none`（扁平） |
| `--button-primary-focus-ring` | 主色 18% 外环（由 `applyThemeConfig` 计算） |
| `--button-primary-ambient*` | `transparent` |

## 4. 间距（8px 网格）

| Token | 值 | Token | 值 |
|-------|-----|-------|-----|
| `--space-0` | `0` | `--space-8` | `32px` |
| `--space-1` | `4px` | `--space-10` | `40px` |
| `--space-2` | `8px` | `--space-12` | `48px` |
| `--space-3` | `12px` | `--space-16` | `64px` |
| `--space-4` | `16px` | `--space-20` | `80px` |
| `--space-5` | `20px` | `--space-24` | `96px` |
| `--space-6` | `24px` | | |

别名：`--spacing-xs`=`space-2` … `--spacing-2xl`=`space-12`。

壳层约定（DESIGN.md）：Layout 统一 **8px** 页面外边距；控件间距通常 **6–8px**；页面根节点不再叠加大留白。

## 5. 圆角

| Token | 值 | 用途 |
|-------|-----|------|
| `--radius-none` | `0` | |
| `--radius-sm` | `2px` | 按钮默认 |
| `--radius-md` | `4px` | 输入 / Tag |
| `--radius-lg` | `6px` | 卡片、面板（DESIGN 常用） |
| `--radius-xl` | `8px` | 模态 |
| `--radius-2xl` | `12px` | |
| `--radius-3xl` | `16px` | |
| `--radius-full` | `9999px` | 圆点 |

组件别名：`--radius-button` / `--radius-input` / `--radius-card` / `--radius-modal` / `--radius-tag`。

## 6. 阴影

| Token | 值 |
|-------|-----|
| `--shadow-xs` | `0 1px 2px rgba(0,0,0,.04)` |
| `--shadow-sm` | `0 2px 5px rgba(0,0,0,.06)` |
| `--shadow-md` | `0 4px 10px rgba(0,0,0,.08)` |
| `--shadow-lg` | `0 8px 20px rgba(0,0,0,.1)` |
| `--shadow-xl` | `0 16px 40px rgba(0,0,0,.12)` |
| `--shadow-2xl` | `0 24px 48px rgba(0,0,0,.15)` |
| `--shadow-inner` | `inset 0 1px 3px rgba(0,0,0,.06)` |
| `--shadow-card` | 双层轻阴影（暗色更深） |
| `--shadow-card-hover` | 悬停抬升 |
| `--shadow-dropdown` | 下拉 |
| `--shadow-modal` | 模态 |

管理台原则：少用大阴影；浮岛布局（nexus）刻意 `box-shadow: none`，用 1px 边框表达卡片。

## 7. 字体

| Token | 默认 |
|-------|------|
| `--font-family-sans` | Inter / PingFang SC / HarmonyOS Sans / Microsoft YaHei / system |
| `--font-family-mono` | JetBrains Mono / Fira Code / SF Mono / Consolas |
| `--font-size-xs` … `--font-size-5xl` | `12` / `14` / `16` / `18` / `20` / `24` / `30` / `36` / `48` px |
| `--font-weight-normal` … `bold` | `400` / `500` / `600` / `700` |
| `--leading-*` | `1` … `2` |

`theme.css` 会把 `--font-size-base/lg/sm` 改写为 `calc(... * var(--font-scale, 1))`，与响应式字号联动。DESIGN：系统页标题约 14–17px，表格正文 13px，辅助 11–12px。

## 8. 动效

| Token | 默认 |
|-------|------|
| `--transition-fast` | `150ms cubic-bezier(0.4, 0, 0.2, 1)` |
| `--transition-base` | `200ms` 同上 |
| `--transition-slow` | `300ms` 同上 |
| `--transition-smooth` | `400ms cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| `--page-enter-duration` | `300ms` |
| `--page-leave-duration` | `200ms` |
| `--ease-out-smooth` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| `--ease-in-out-smooth` | `cubic-bezier(0.77, 0, 0.175, 1)` |
| `--ease-out-back` | `cubic-bezier(0.34, 1.56, 0.64, 1)` |

原则：动效只服务悬停确认、加载与壳层折叠；列表区避免持续动画。

## 9. Z-Index

| Token | 值 |
|-------|-----|
| `--z-dropdown` | `1000` |
| `--z-sticky` | `1020` |
| `--z-fixed` | `1030` |
| `--z-modal-backdrop` | `1040` |
| `--z-modal` | `1050` |
| `--z-popover` | `1060` |
| `--z-tooltip` | `1070` |
| `--z-toast` | `1080` |

壳层局部常用更高/更低局部值（如工作台 header `z-index: 30`、flyout rail `40`），以组件内声明为准。

## 10. 布局尺寸 Token

| Token | `design-tokens.css` | 运行时常见覆写 |
|-------|---------------------|----------------|
| `--header-height` | `60px` | `--layout-header-height`（theme） |
| `--sidebar-width` | `260px` | 侧栏实际多用 `--side-menu-width` |
| `--sidebar-collapsed-width` | `80px` | `--side-menu-collapsed-width` |
| `--content-max-width` | `1600px` | |
| `--content-padding` | `var(--space-6)` | 壳层内容区常用 `8px` |
| `--breakpoint-sm` … `2xl` | `640` / `768` / `1024` / `1280` / `1536` px | 窄屏布局多用 `768px` / `480px` |

### 10.1 `theme.css` 壳层变量（默认，可被 applyThemeConfig 覆盖）

**Header**

| CSS 变量 | 默认 |
|----------|------|
| `--layout-header-bg-color` | 主色渐变（静态默认）；运行时多为纯色 |
| `--layout-header-text-color` | `#ffffffff` |
| `--brand-title-text-color` | 跟随 header 文字 |
| `--layout-header-font-size` | `var(--font-size-base)` |
| `--layout-header-height` | `60px` |
| `--layout-header-border-color` | `rgba(255,255,255,.1)` |

**顶部菜单**

| CSS 变量 | 语义 |
|----------|------|
| `--top-menu-text-color*` | 默认 / hover / active / active-hover / active-horizontal |
| `--top-menu-active-bar-color` | 顶栏选中横条 |
| `--top-menu-bg-color*` | 默认 / hover / active / active-hover |
| `--top-menu-font-size` / `--top-menu-font-weight` | 字号字重 |
| `--top-menu-icon-color*` | 图标默认 / 选中 |

**侧边菜单**

| CSS 变量 | 默认（theme.css 静态） | `defaultThemeConfig` 运行时倾向 |
|----------|------------------------|----------------------------------|
| `--side-menu-width` | `200px` | `220px` |
| `--side-menu-collapsed-width` | `56px` | `64px` |
| `--side-menu-bg-color` | `var(--bg-primary)` | `#ffffff` |
| `--side-menu-text-color*` / `bg-color*` / `icon-color*` | 见 theme.css | 见 [shell-appearance.md](./shell-appearance.md) |
| `--side-menu-item-padding` | `12px` | |

## 11. 暗色模式

- 根类：`.dark`（`@vueuse/core` `useDark()` → Pinia `app.isDark` → `n-config-provider` 切 `darkTheme`）。
- `design-tokens.css` 的 `.dark` 覆写文字、边框、背景、卡片/模态阴影。
- 导航表面另有 `headerDark` / `topMenuDark` / `sideMenuDark`，见 [shell-appearance.md](./shell-appearance.md)。
- Tag / Tabs / Button 在 `theme.css` 内有 `.dark` 结构覆写。

## 12. 高对比度

```css
@media (prefers-contrast: high) {
  :root { --border-default: var(--gray-400); --text-secondary: var(--gray-700); }
  .dark  { --border-default: var(--gray-500); --text-secondary: var(--gray-200); }
}
```

复刻时至少保证边框与次要文字对比度提升；导航自动配色另有 WCAG 近似对比保护（`navigation-theme.js`）。

## 13. 减少动效

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    --transition-fast/base/slow/smooth: 0ms;
    --page-enter/leave-duration: 0ms;
  }
}
```

`app-portal` 布局额外把子树 `transition-duration` 压到 `0.01ms` 并关闭平滑滚动。

## 14. 状态与交互（Token 级）

| 状态 | 建议 |
|------|------|
| Hover | 背景 `--bg-hover` 或 `color-mix` 主色 6–12%；边框抬到主色 |
| Active / Selected | 主色文字 + 浅主色底（侧栏 `--side-menu-bg-color-active`） |
| Disabled | `--text-disabled`；按钮 `opacity: .58` |
| Focus-visible | 工作台用 `2px solid` 主色描边；按钮 focus-ring Token |
| Danger | error 浅底 + 深字（非实心块），见 Tag 约定 |

## 15. 相关文档

- [主题运行时](./theme-runtime.md)
- [壳层外观与预设](./shell-appearance.md)
- [UnoCSS 与图标](./unocss-and-icons.md)
- [壳层布局目录](../02-shell-layouts/catalog.md)
