# 侧栏弹出（SHELL.side-flyout）

> 源码：`forge-admin-ui/src/layouts/side-flyout/index.vue`  
> 样式：`side-flyout.css`（并复用 `business-workbench/workbench.css`）

## 何时使用

一级模块多、二级入口深：左侧只放一级图标轨，点击后在轨右侧弹出分组面板；顶栏通栏放品牌与工具，避免侧栏/顶栏两套底色。

## 结构

```mermaid
flowchart TB
  H[SideFlyoutHeader 通栏]
  subgraph body [side-flyout-body]
    R[SideFlyoutRail 一级轨]
    subgraph main [side-flyout-main]
      Tab[AppTab]
      Scrim[scrim 可选]
      Slot[内容 slot]
    end
  end
  H --> body
  R --> main
```

```text
.side-flyout（列 flex，100vh，bg --bg-secondary）
├─ SideFlyoutHeader（narrow / collapsed）
└─ .side-flyout-body
   ├─ aside.side-flyout-rail-wrap（桌面；窄屏卸载）
   │  └─ SideFlyoutRail
   └─ article.side-flyout-main
      ├─ tab-bar → AppTab
      └─ content（flush 条件：流程任务列表）
         ├─ scrim（面板打开时点遮罩关闭）
         └─ slot
```

## 区域与尺寸

| 区域 | 尺寸 |
|------|------|
| 一级轨宽 | `--side-flyout-rail-width: 84px` |
| 折叠 | wrap `width: 0` + rail `translateX(-100%)`，`transition 0.2s` |
| 轨内项 | min-height **62px**，图标约 20px，字 11px，圆角 6 |
| 轨 padding | `8px 6px`，项 gap 2 |
| z-index | rail wrap **40** |
| 弹出层 | 打开时 `overflow: visible`，避免裁切 |

## 交互

| 行为 | 说明 |
|------|------|
| 点一级 | store 打开侧出分组；再点遮罩/`closeMenus` |
| `collapsed` 变化 | 关闭面板 |
| 窄屏 ≤768 | 卸轨，菜单改顶栏抽屉；关闭面板 |
| 路由变化 | `onRouteChange` |
| 外观 scope | 「顶栏放工具和页签，一级与侧出用导航配色」；预览带 flyout 条 |

## 动效

- 轨宽与 `transform`：`0.2s ease`。  
- `prefers-reduced-motion`：应降级（与工作台 CSS 协同）。

## 源码锚点

| 路径 | 角色 |
|------|------|
| `side-flyout/index.vue` | 壳 |
| `components/SideFlyoutHeader.vue` | 顶栏 |
| `components/SideFlyoutRail.vue` | 一级轨 |
| `side-flyout.css` | 轨/面板几何 |

## 相关

- [business-workbench](./business-workbench.md) · [目录](../catalog.md) · [Chrome](../shared-chrome.md)
