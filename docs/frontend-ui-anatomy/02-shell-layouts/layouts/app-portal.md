# 应用门户布局（SHELL.app-portal）

> 源码：`forge-admin-ui/src/layouts/app-portal/index.vue`  
> 加载：`App.vue` **同步**导入，不进个人布局选择器

## 何时使用

已发布低代码应用的独立运行壳：与系统后台侧栏/顶栏隔离，由应用门户/运行页自绘导航与骨架。路由 `meta.layout === 'app-portal'` 或门户路径命中时启用。

## 结构

```text
.app-portal-layout
└─ <slot />   ← 门户 / 运行时页面
```

```mermaid
flowchart TB
  A[app-portal-layout] --> P[Application Portal / Runtime 页面]
  P --> Sk[Suspense 骨架<br/>PortalSkeleton / RuntimeSkeleton]
```

## 区域与尺寸

| 项 | 值 |
|----|-----|
| 宽 | `100%`，`min-width: 0` |
| 高 | `min-height: 100vh` |
| 背景 | `var(--portal-surface-muted, #f5f7fa)` |
| 文字 | `var(--portal-text, #1f2329)` |

页面级 chrome（应用内顶栏、菜单）在视图组件内，不在本布局文件。

## 交互

| 行为 | 说明 |
|------|------|
| Suspense | App 对门户/运行路由包骨架 fallback |
| 布局设置 | 禁止（`canConfigureLayout`） |
| 系统下载坞 | 不显示 |
| 账户 | 若运行页使用 `UserAvatar`，可传 `profileRoute` 留在应用内 |

## 动效 / 无障碍

```css
@media (prefers-reduced-motion: reduce) {
  .app-portal-layout *, *::before, *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
```

## 与 empty 的差异

| | empty | app-portal |
|--|-------|------------|
| 背景 | 无 | portal 语义色 |
| 用途 | 登录/错误/设计态等 | 已发布应用运行 |
| 选择器 | 个人可选 | 过滤隐藏 |
| 骨架 | 设计态另有过渡层 | Suspense 门户骨架 |

## 源码锚点

- `layouts/app-portal/index.vue`
- `App.vue`（`AppPortalLayout`、`useRouteSuspense`、`SYNC_LAYOUTS`）
- `views/app-center/components/portal/*Skeleton.vue`
- `router/shell-layout`（`isApplicationPortalPath` 等）

## 相关

- [empty](./empty.md) · [目录](../catalog.md) · [DESIGN 门户](../../../../forge-admin-ui/DESIGN.md)（若有扩展以应用中心文档为准）
