# 顶部菜单布局（SHELL.top-menu）

> 源码：`forge-admin-ui/src/layouts/top-menu/index.vue`  
> 顶栏菜单：`components/TopMenu.vue`

## 何时使用

菜单集中在顶部，子级通过下拉面板展开；无常驻侧栏。适合一级导航较少、希望内容区全宽的后台。

## 结构

```mermaid
flowchart TB
  H[header.layout-header<br/>Toggle | Brand | Refresh | TopMenu | HeaderTools]
  Tab[AppCard 页签条 AppTab]
  C[layout-page-content slot]
  H --> Tab --> C
```

```text
列 flex wh-full
├─ DemoBanner
├─ header.top-layout-header（layout-chrome-header）
│  ├─ ResponsiveMenuToggle（≤768）
│  ├─ brand-section（Logo + Title，max-width 320）
│  ├─ PageRefresh
│  ├─ TopMenu.main-top-menu（桌面）
│  └─ HeaderTools
├─ AppCard 页签（高 38，无边框阴影）
└─ .layout-page-content（bg --bg-secondary，padding 8）
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 顶栏高 | **56px**（`!important` 压过变量） |
| 顶栏 padding | 左右 16，gap 10 |
| 品牌 | max-width 320，gap 10 |
| 页签条 | **38px** |
| 内容 | padding 8；flush 类用于流程任务 |

颜色：刷新/工具跟随 `--top-menu-text-color` / header 文字。

## 交互

| 行为 | 说明 |
|------|------|
| 一级点击 / 下拉 | TopMenu 展开子级（见布局内 TopMenu） |
| 窄屏 | 隐藏横向 TopMenu，抽屉访问 |
| 外观 | `hasTopMenu=true`；可选顶栏选中横条 |

## 动效

顶栏菜单悬停下拉；页签拖拽 180ms。无侧栏宽动画。

## 源码锚点

- `layouts/top-menu/index.vue`
- `layouts/top-menu/components/TopMenu.vue`
- 公共：`HeaderTools`、`AppTab`、`ResponsiveMenuToggle`

## 相关

- [top-side-menu](./top-side-menu.md) · [Chrome](../shared-chrome.md) · [外观](../../01-theme/shell-appearance.md)
