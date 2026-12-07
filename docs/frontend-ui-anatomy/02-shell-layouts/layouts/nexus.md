# Nexus 浮岛布局（SHELL.nexus）

> 源码：`forge-admin-ui/src/layouts/nexus/index.vue`  
> 子模块：`header/index.vue`、`sidebar/index.vue`、本地 `BreadCrumb.vue`

## 何时使用

现代商务「浮岛」：侧栏与顶栏、内容均为圆角描边卡片，坐落在 `--bg-secondary` 底上，阴影刻意关闭。适合强调分区层次的演示/品牌后台。

## 结构

```mermaid
flowchart LR
  S[aside 浮岛侧栏<br/>Transition sidebar-slide]
  subgraph M [nexus-main]
    D[DemoBanner]
    H[Header 浮岛 56px]
    subgraph C [nexus-content 浮岛]
      T[AppTab]
      P[nexus-page slot]
    end
  end
  S --- M
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 壳背景 | `--bg-secondary` |
| 侧栏外垫 | `10px 5px 10px 10px`；宽 `--side-menu-width` |
| 侧栏内卡 | 圆角 **6px**，1px `--side-menu-border-color`，无阴影 |
| 主区垫 | `10px 10px 10px 5px`，gap **10** |
| Header 浮岛 | **56px**，圆角 6，header 色+边框 |
| 内容浮岛 | `--bg-primary`，圆角 6，边框 `--border-light` |
| 页签 | **38px**，底 `--bg-secondary` |
| 页面 | padding 8；滚动条 **6px** |
| ≤1024 | 侧栏宽 200，垫缩小 |
| ≤768 | 卸侧栏；主区 padding 8 |

折叠或窄屏：不挂载侧栏，避免与兜底 Teleport 双挂。

## 交互

| 行为 | 说明 |
|------|------|
| 折叠 | `appStore.collapsed` → Transition 卸侧栏 |
| 窄屏 | 强制无侧栏 |
| 流程 flush | `nexus-page-flush` |

## 动效

| 名称 | 参数 |
|------|------|
| `sidebar-slide` | opacity + `translateX(-20px)`，**160ms ease** |
| reduced-motion | 侧栏与 transition 全关 |

## 源码锚点

- `layouts/nexus/index.vue`
- `layouts/nexus/header/index.vue`
- `layouts/nexus/sidebar/index.vue`

## 相关

- [目录](../catalog.md) · [Token 圆角/阴影](../../01-theme/design-tokens.md) · [Chrome](../shared-chrome.md)
