# 沉浸式布局（SHELL.immersive）

> 源码：`forge-admin-ui/src/layouts/immersive/index.vue`  
> 顶栏：`header/index.vue` · 抽屉：`components/DrawerMenu.vue`

## 何时使用

无常驻侧栏，菜单收入抽屉；顶栏保留品牌、面包屑与工具；**页签在底部**，最大化中部画布。适合阅读/编辑面积优先的场景。

## 结构

```mermaid
flowchart TB
  H[ImmersiveHeader 52px<br/>菜单钮 | Logo | BreadCrumb | HeaderTools | DrawerMenu]
  C[immersive-content slot]
  T[底部 AppTab 38px]
  H --> C --> T
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 壳 | 100vh 列 flex，`bg --bg-primary` |
| 顶栏 | **52px**，padding `0 12`，header 色变量 |
| 菜单触发 | ion-menu 图标按钮 |
| 内容 | flex 1，padding **8px**，滚动；flush 去 padding |
| 底页签 | **38px**，顶边框，无圆角 |
| 滚动条 | 8px；track `--bg-tertiary`；thumb `#cbd5e1`（暗色另适配） |

外观 scope：「导航背景用于展开的菜单面板」。

## 交互

| 行为 | 说明 |
|------|------|
| 打开菜单 | `menuDrawerVisible` 切换 DrawerMenu |
| 面包屑 | 中部 `BreadCrumb` 定位当前路径 |
| 工具 | 标准 `HeaderTools` |
| 页签 | 底部操作，避免占顶 |

## 动效

抽屉滑入（DrawerMenu 内）；内容滚动条悬停加深。

## 源码锚点

- `layouts/immersive/index.vue`
- `layouts/immersive/header/index.vue`
- `layouts/immersive/components/DrawerMenu.vue`（bento 复用）
- `layouts/immersive/menu-search.js`

## 相关

- [bento](./bento.md) · [Chrome](../shared-chrome.md) · [目录](../catalog.md)
