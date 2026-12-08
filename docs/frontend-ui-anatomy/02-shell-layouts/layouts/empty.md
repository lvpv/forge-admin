# 空布局（SHELL.empty）

> 源码：`forge-admin-ui/src/layouts/empty/index.vue`  
> 加载：`App.vue` **同步** `markRaw(EmptyLayout)`（不进异步 glob）

## 何时使用

- 路由壳：登录、403/404、低代码设计态等需卸掉系统侧栏/顶栏的页面（`meta.layout: 'empty'` / `isEmptyShellPath`）。  
- 个人布局选择器可选「空白」：仅内容，右侧仍可保留外观恢复入口（见 LayoutSetting 注释）。  
- **租户**布局选择器会过滤 empty。

## 结构

```text
<template>
  <slot />
</template>
```

无 chrome、无 padding、无背景声明——完全由页面自身负责。

```mermaid
flowchart TB
  E[empty layout] --> S[页面默认插槽]
```

## 区域与尺寸

无壳层尺寸。页面应自管满高与滚动。

## 交互

| 行为 | 说明 |
|------|------|
| 布局设置 | 路由强制 empty/app-portal 时 `canConfigureLayout` 为 false；用户自选 empty 时行为见产品逻辑 |
| 下载坞 / AI 助手 | `App.vue` 对 empty 不展示 RecentDownloads / AiAssistant |
| 设计态过渡 | `pendingShellLayout === 'empty'` 时可盖 `ApplicationRuntimeSkeleton` 防闪 |

## 动效

无。切入设计态时外层可能有骨架遮罩动画。

## 外观编辑

`AppearanceThemeEditor`：无导航预览；「空白布局没有导航区域，配色用于页面控件」。

## 源码锚点

- `layouts/empty/index.vue`
- `layouts/layout-settings-visibility.js`
- `router/shell-layout`（empty 路径推断）
- `settings.js` → `basePermissions` 403/404 `layout: 'empty'`

## 相关

- [app-portal](./app-portal.md) · [目录](../catalog.md) · [主题运行时](../../01-theme/theme-runtime.md)
