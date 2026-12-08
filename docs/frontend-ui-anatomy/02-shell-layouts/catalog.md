# 壳层布局目录（SHELL.catalog）

> 配方 ID：`SHELL.*`  
> 配置：`forge-admin-ui/src/settings.js` → `layoutSettings.layouts`  
> 加载：`forge-admin-ui/src/App.vue`（`import.meta.glob('./layouts/*/index.vue')`）  
> 选择器：`LayoutPicker.vue`

## 1. 默认与加载规则

| 项 | 值 |
|----|-----|
| 默认布局 | `business-workbench`（`defaultLayout`） |
| 环境覆盖 | `VITE_DEFAULT_LAYOUT` |
| 非法名 | `normalizeLayout` → 默认 |
| 同步壳 | `empty`、`app-portal`（避免异步白屏） |
| 其它壳 | 异步 `defineAsyncComponent`，Map 缓存防闪烁 |
| 路由优先 | `resolveShellLayoutName`：`meta.layout` / 门户路径 / pending / `appStore.layout` |

内容区统一约 **8px** 外边距；流程任务列表页多用 `*-flush` 取消 padding。

## 2. 对照表

| name | 标题 | 顶栏 | 侧栏 | 页签 | 导航形态 | 落地目录 |
|------|------|------|------|------|----------|----------|
| `business-workbench` | 业务工作台 | ✅ Mega | ❌（面板） | 顶下 | 顶部分组 Mega | ✅ |
| `side-flyout` | 侧栏弹出 | ✅ | 一级轨 84px | 顶下 | 轨 + 侧出面板 | ✅ |
| `normal` | 默认布局 | ✅ | 全树侧栏 | ❌（内容上） | 经典侧栏 | ✅ |
| `top-menu` | 顶部菜单 | ✅ 一级 | ❌ | 顶下 | 顶栏 + 下拉 | ✅ |
| `top-side-menu` | 顶+侧 | ✅ 一级 | 二级+ | 顶下 | 顶一级 / 侧下级 | ✅ |
| `dropdown-menu` | 下拉菜单布局 | — | — | — | **仅配置项** | ❌ **无** `layouts/dropdown-menu` |
| `full` | 全屏布局 | ✅ 矮 | 全树 | 顶下 | 侧栏+顶栏+页签 | ✅ |
| `simple` | 简洁布局 | 仅窄屏 | 全树 | ❌ | 无桌面顶栏 | ✅ |
| `immersive` | 沉浸式 | ✅ | 抽屉 | **底栏** | 抽屉菜单 | ✅ |
| `bento` | 便当盒 | ❌ | 超窄图标轨 | 顶下 | 轨快捷 + 抽屉 | ✅ |
| `nexus` | Nexus 浮岛 | ✅ 浮岛 | 浮岛侧栏 | 内容内 | 双边框卡片 | ✅ |
| `empty` | 空布局 | ❌ | ❌ | ❌ | 纯插槽 | ✅ |
| `app-portal` | 应用门户 | 自管 | 自管 | 自管 | 低代码运行壳 | ✅ |

## 3. 结构示意

```mermaid
flowchart LR
  subgraph picker [LayoutPicker 可见]
    BW[business-workbench]
    SF[side-flyout]
    N[normal]
    TM[top-menu]
    TS[top-side-menu]
    F[full]
    S[simple]
    I[immersive]
    B[bento]
    X[nexus]
    E[empty]
  end
  subgraph hidden [选择器过滤]
    DM[dropdown-menu 无实现]
    AP[app-portal 路由专用]
  end
  App[App.vue getLayout] --> picker
  App --> AP
  App -.->|normalize 若误选| BW
```

## 4. 选择器过滤（必读）

`LayoutPicker`：

```js
!['dropdown-menu', 'app-portal'].includes(item.name)
&& (!tenant || item.name !== 'empty')
```

- **`dropdown-menu`**：`settings.js` 仍列出，但**没有** `layouts/dropdown-menu/index.vue`；文档与选择器均不得伪造成可切换壳。若用户会话里残留该名，`normalizeLayout` 仍认其为 validLayoutNames 成员，但 `App.vue` 的 `layoutModules` 找不到文件时会 **回退 `defaultLayout`**。  
- **`app-portal`**：仅路由/门户路径使用，不进个人/租户布局卡片。  
- **租户设置**：额外隐藏 `empty`。

## 5. 何时选用（产品向）

| 场景 | 推荐 |
|------|------|
| 多模块企业后台（默认） | `business-workbench` |
| 一级模块多、入口深 | `side-flyout` |
| 传统后台侧栏 | `normal` / `full` |
| 一级少、强调横向 | `top-menu` |
| 一级横向 + 二级侧栏 | `top-side-menu` |
| 最大化画布、菜单抽屉化 | `immersive` / `bento` |
| 现代浮岛商务感 | `nexus` |
| 极简侧栏内容优先 | `simple` |
| 登录/错误/设计态 | `empty`（路由） |
| 已发布低代码应用 | `app-portal`（路由） |

## 6. 外观编辑差异

见 [AppearanceThemeEditor](../01-theme/shell-appearance.md)：`hasHeader` / `hasTopMenu` 随布局变化；`empty` 只调控件主色。

## 7. 子文档

- [公共 Chrome](./shared-chrome.md)
- [business-workbench](./layouts/business-workbench.md)
- [side-flyout](./layouts/side-flyout.md)
- [normal](./layouts/normal.md)
- [top-menu](./layouts/top-menu.md)
- [top-side-menu](./layouts/top-side-menu.md)
- [full](./layouts/full.md)
- [simple](./layouts/simple.md)
- [immersive](./layouts/immersive.md)
- [bento](./layouts/bento.md)
- [nexus](./layouts/nexus.md)
- [empty](./layouts/empty.md)
- [app-portal](./layouts/app-portal.md)
