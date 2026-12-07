# 业务工作台（SHELL.business-workbench）

> 默认布局 · `defaultLayout`  
> 源码：`forge-admin-ui/src/layouts/business-workbench/index.vue`  
> 样式：`workbench.css` · 导航：`useWorkbenchNavigation.js` / `menu-model.js`

## 何时使用

多模块企业后台默认壳：顶栏品牌 + Mega 一级导航 + 下拉/面板分组，内容区用页签替代面包屑。适合模块多、入口分组清晰的管理台。

## 结构

```mermaid
flowchart TB
  H[WorkbenchHeader<br/>品牌 | Mega 导航 | HeaderTools]
  T[business-tab-bar · AppTab]
  M[main.business-layout-content · slot]
  H --> T --> M
```

```text
.business-workbench（列 flex，高 100%，bg --bg-secondary）
├─ WorkbenchHeader（min-height 58px，底边框，bg surface）
│  ├─ brand（logo 30 + 标题，右边框分隔）
│  ├─ business-mega-navigation（一级触发可横滚）
│  └─ 工具区（HeaderTools / 主题等）
├─ .business-tab-bar → AppTab
└─ main → 默认插槽（页面）
```

## 区域与尺寸

| 区域 | 尺寸 / Token |
|------|----------------|
| 壳背景 | `var(--bg-secondary, #f8fafc)` |
| 顶栏 | min-height **58px**，padding `0 24px`，gap 24 |
| 品牌区 | max-width `min(28vw, 280px)`，logo **30×30** |
| Mega 触发 | padding `0 14px`，与顶栏同高 |
| 页签条 | 见公共 AppTab（约 38px 量级，样式在 workbench.css 续段） |
| 内容 | flex 1，`min-height: 0`，滚动由页面/SystemPageLayout 承接 |

CSS 变量桥：`--workbench-primary` ← `--primary-color`；同步按钮主色变量。

## 交互

| 行为 | 说明 |
|------|------|
| 一级 Mega | 点击/悬停展开分组面板（store `useBusinessWorkbenchStore`） |
| 路由变化 | `store.onRouteChange()`；卸载 `closeMenus()` |
| 焦点 | `:focus-visible` 2px 主色描边 |
| 窄屏 | workbench.css 内响应式收敛 Mega / 抽屉（与 side-flyout 共享部分工作台样式） |
| 外观 | Editor 视为「有顶栏 + 有顶栏菜单」；顶栏与展开菜单共用配色 |

## 动效

- Mega 面板展开/收起：短过渡（见 workbench.css，配合 reduced-motion）。  
- 触发器横滚：隐藏滚动条，保留触控/按钮。  
- 页签：公共拖拽 180ms。

## 源码锚点

| 路径 | 角色 |
|------|------|
| `layouts/business-workbench/index.vue` | 壳入口 |
| `components/WorkbenchHeader.vue` | 顶栏 |
| `workbench.css` | 视觉与间距 |
| `stores/layout/businessWorkbenchStore` | 菜单开关状态 |

## 相关

- [目录对照](../catalog.md) · [side-flyout](./side-flyout.md) · [公共 Chrome](../shared-chrome.md)
