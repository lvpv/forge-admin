# 顶部加侧面菜单（SHELL.top-side-menu）

> 源码：`forge-admin-ui/src/layouts/top-side-menu/index.vue`  
> 子组件：`components/TopMenu.vue`、`components/SideMenu.vue`

## 何时使用

一级菜单在顶部，二级及以下在左侧。适合层级清晰、希望顶栏做模块切换、侧栏做模块内导航的场景。

## 结构

```mermaid
flowchart TB
  H[顶栏：Brand | TopMenu 一级 | HeaderTools]
  subgraph row [flex 行]
    S[aside SideMenu<br/>仅有子菜单时]
    subgraph col [主列]
      Tab[AppTab]
      C[内容 slot]
    end
  end
  H --> row
```

```text
列 flex
├─ DemoBanner
├─ header（同 top-menu：56px 量级 chrome）
└─ 行 flex-1
   ├─ aside.side-menu-wrapper（showSidebar && !narrow）
   │  ├─ SideMenu
   │  ├─ RecentDownloads docked（未折叠）
   │  └─ 折叠坞 MenuCollapse
   └─ 主列：页签 + 内容（padding 8 / flush）
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 侧栏 | `--side-menu-width` / `--side-menu-collapsed-width`（`.collapsed`） |
| 顶栏 | 与 top-menu 同类（品牌 max 320、工具区） |
| 页签 | 约 38px |
| 侧栏显示条件 | `useSidebarVisibility`：当前一级下存在子菜单才显示 |

## 交互

| 行为 | 说明 |
|------|------|
| 切顶栏一级 | 侧栏菜单树切换为该一级子树；无子级时可隐藏侧栏 |
| 折叠 | `appStore.collapsed`；折叠时下载坞隐藏或改形态 |
| 窄屏 | 卸侧栏与顶栏横向菜单，统一抽屉，避免双层桌面导航 |
| 外观 | `hasTopMenu=true` |

## 动效

侧栏宽过渡；折叠按钮 line-md 图标（需 Uno safelist）。

## 源码锚点

- `layouts/top-side-menu/index.vue`
- `layouts/composables/useSidebarVisibility.js`
- 公共 `RecentDownloads`、`HeaderTools`、`AppTab`

## 相关

- [top-menu](./top-menu.md) · [normal](./normal.md) · [目录](../catalog.md)
