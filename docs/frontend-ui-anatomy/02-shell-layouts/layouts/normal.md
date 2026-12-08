# 默认侧栏布局（SHELL.normal）

> 源码：`forge-admin-ui/src/layouts/normal/index.vue`  
> 子模块：`header/index.vue`、`sidebar/index.vue`

## 何时使用

经典「左侧全树菜单 + 右侧顶栏与内容」后台。无独立顶栏页签条（页签若存在由页内或其它机制处理）；内容区直接滚动。适合传统管理台观感。

## 结构

```mermaid
flowchart LR
  S[aside sidebar-wrapper<br/>SideBar]
  subgraph main [article.main-content]
    H[AppHeader.header-glass]
    C[content-area slot]
  end
  S --- main
```

```text
.modern-layout（行 flex，100vh，bg --bg-primary）
├─ DemoBanner
├─ aside.sidebar-wrapper（≤768 隐藏，改 Responsive 路径由 header 处理）
│  └─ .sidebar-glass → SideBar
└─ article.main-content（bg --bg-secondary）
   ├─ AppHeader.header-glass
   └─ .content-area.cus-scroll（padding 8px；flush 去 padding）
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 侧栏展开 | `var(--side-menu-width)` |
| 侧栏折叠 | `var(--side-menu-collapsed-width)` |
| 侧栏 z | `100` |
| 内容 padding | **8px** |
| 窄屏 header | height/min-height **48px**，左右 padding 收敛 |
| header-glass | 配合 theme.css 可压 header 高度到 50px |

## 交互

| 行为 | 说明 |
|------|------|
| 折叠 | `appStore.collapsed` 改侧栏宽 |
| 窄屏 | 卸侧栏；顶栏内响应式菜单 |
| 流程任务列表 | `content-area-flush`：overflow hidden、无 padding |
| 外观 | 标准「有顶栏 + 侧栏」 |

## 动效

侧栏宽度随 collapsed 切换（依赖菜单宽 CSS 变量）；无浮岛级位移动画。

## 源码锚点

- `layouts/normal/index.vue`
- `layouts/normal/header/index.vue`
- `layouts/normal/sidebar/index.vue`

## 相关

- [full](./full.md)（同结构加页签）· [simple](./simple.md) · [目录](../catalog.md)
