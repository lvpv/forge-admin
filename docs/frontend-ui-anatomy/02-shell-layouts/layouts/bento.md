# 便当盒布局（SHELL.bento）

> 源码：`forge-admin-ui/src/layouts/bento/index.vue`  
> 轨：`components/BentoRail.vue`（抽屉复用 immersive `DrawerMenu`）

## 何时使用

超窄图标导航轨 + 右侧（抽屉）完整菜单，极致内容空间。无传统顶栏；工具沉到轨底部。

## 结构

```mermaid
flowchart LR
  R[BentoRail<br/>Logo | 菜单钮 | 快捷一级 | 底工具]
  subgraph C [bento-content]
    T[AppTab]
    P[bento-page slot]
  end
  R --- C
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 壳 | 行 flex，100vh，`bg --bg-primary` |
| Logo / 触发 / 快捷 | 轨内纵向；快捷图标 **20px** |
| 底工具 | `RecentDownloads` compact docked、`MessageNotification`、`CompactLayoutTools` |
| 页签条 | **38px**，padding `0 8`，底边框 |
| 页面 | padding **8px**；滚动条 8px |

外观：`hasHeader=false`，与 simple 相同「仅侧导航」。

## 交互

| 行为 | 说明 |
|------|------|
| 菜单钮 | 打开 DrawerMenu |
| 快捷一级 | `topMenus` 点击直达 / 高亮 `activeKey` |
| 下载坞 | 轨内 compact，避免 App 左下重复（有停靠点） |

## 动效

抽屉；页签拖拽。轨本身固定窄宽（见 BentoRail 样式）。

## 源码锚点

- `layouts/bento/index.vue`
- `layouts/bento/components/BentoRail.vue`
- `layouts/immersive/components/DrawerMenu.vue`

## 相关

- [immersive](./immersive.md) · [simple](./simple.md) · [Chrome](../shared-chrome.md)
