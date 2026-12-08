# 全屏布局（SHELL.full）

> 源码：`forge-admin-ui/src/layouts/full/index.vue`  
> 子模块：`header/index.vue`、`sidebar/index.vue`

## 何时使用

「无外边距缝隙」的侧栏 + 矮顶栏 + 页签 + 内容。相对 `normal` 更强调满屏铺满与页签条，顶栏压到 48px。

## 结构

```mermaid
flowchart LR
  S[aside.sidebar-full → SideBar]
  subgraph M [article.main-content-full]
    H[AppHeader 48px]
    T[AppTab 38px]
    C[content-full slot]
  end
  S --- M
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 壳背景 | `--bg-secondary` |
| 侧栏宽 | `max(240px, var(--side-menu-width))`；折叠 → collapsed 变量 |
| 侧栏边 | 右边框 `--side-menu-border-color` |
| 顶栏 | **48px**，并设 `--layout-header-height: 48px` 对抗全局 `!important` |
| 页签条 | **38px**，水平 padding 8，底边框 |
| 内容 | padding **8px**；滚动条 8px |
| 窄屏 | 卸侧栏（`showSidebar && !isNarrow`） |

## 交互

与 normal 类似：折叠、响应式抽屉、流程页 flush。侧栏显隐另受 `useSidebarVisibility` 约束。

## 动效

内容区自定义滚动条悬停变色；无侧栏位移动画强调。

## 源码锚点

- `layouts/full/index.vue`
- `layouts/full/header/index.vue`
- `layouts/full/sidebar/index.vue`

## 相关

- [normal](./normal.md) · [目录](../catalog.md)
