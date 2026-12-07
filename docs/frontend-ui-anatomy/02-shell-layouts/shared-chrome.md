# 公共壳层 Chrome（SHELL.chrome）

> 配方 ID：`SHELL.chrome.*`  
> 目录：`forge-admin-ui/src/layouts/components/`  
> 导出：`components/index.js`

各布局复用的顶栏工具、导航、页签与账户控件。实现可换组件库，但分区、尺寸与交互应对齐。

## 1. 组件地图

```mermaid
flowchart TB
  HT[HeaderTools] --> MS[MenuSearch]
  HT --> TT[ToggleTheme]
  HT --> MN[MessageNotification]
  HT --> TS[TenantSwitcher]
  HT --> LS[布局设置按钮]
  HT --> FS[Fullscreen]
  HT --> UA[UserAvatar]
  UA --> AI[AccountIdentity]
  UA --> OS[OrgSwitcher 二级]
  SM[SideMenu] --> SN[SideMenuNode]
  TMB[TopMenuBar] --> TMD[TopMenuDropdown]
  AT[AppTab] --> TabStore[tabStore]
  RD[RecentDownloads]
  MC[MenuCollapse]
  RMT[ResponsiveMenuToggle]
  CLT[CompactLayoutTools]
```

## 2. HeaderTools

路径：`HeaderTools.vue`

| 区段 | 内容 |
|------|------|
| 图标簇 | `MenuSearch`、`ToggleTheme`（非 compact）、`MessageNotification` |
| 上下文 | `TenantSwitcher` |
| 操作 | 布局与外观按钮（`appearanceOpen=true`）、`Fullscreen` |
| 账户 | `UserAvatar`（内嵌 `AccountIdentity`；组织切换在下拉里） |

- compact：`max-width: 480px` → `CompactLayoutTools` 合并低频项，避免重复挂载切换器。  
- 颜色：`var(--chrome-text, var(--text-primary))`；租户按钮主色 12% mix 底。  
- Props：`showAppearance` 兼容保留，默认始终展示入口。

## 3. SideMenu / SideMenuNode

路径：`SideMenu.vue`、`SideMenuNode.vue`

| Props | 说明 |
|-------|------|
| `options` | 可选菜单树；默认 `useMenu().processedMenus` |
| `activeKeyOverride` | 强制高亮 |
| `collapsedOverride` | 覆盖 `appStore.collapsed` |
| `expandAll` | 展开全部父级 |

- 自绘导航（非 Naive Menu），读 `--side-menu-*`。  
- 工作台角标：`workspaceBadgeStore.attachBadges`。  
- 折叠：仅图标；展开：图标 + 文案 + 子树。  
- Emit：`select`。

部分布局用本地 `sidebar/index.vue` 包一层 Logo + SideMenu + 折叠坞。

## 4. TopMenuBar / TopMenuDropdown

路径：`TopMenuBar.vue`、`TopMenuDropdown.vue`  
另：`top-menu/components/TopMenu.vue`、`top-side-menu/components/TopMenu.vue` 布局内封装。

- 横向轨道 + 左右溢出滚动按钮。  
- `dropdown` 模式：悬停/聚焦展开子菜单面板。  
- 图标 `IconRenderer` size 16；可选 badge。  
- 颜色绑定 `--top-menu-*`。

业务工作台不用此组件，而用 Mega 顶栏（`WorkbenchHeader`）。

## 5. AppTab（多页签）

路径：`tab/index.vue`（导出名 `AppTab`）

| 能力 | 细节 |
|------|------|
| 拖拽排序 | VueDraggable，`animation: 180` |
| 状态 | active / pinned / dirty |
| 关闭 | 单击关闭钮；中键；右键菜单 |
| 双击 | 钉住/相关操作 |
| 溢出 | 左右阴影 `has-tab-overflow-*`；滚轮横向 |
| 图标 | `IconRenderer` 14px |
| 高度 | 各布局页签条常见 **38px** |

脏点：未保存圆点；钉住用 keep 图标。

## 6. OrgSwitcher / TenantSwitcher

| 组件 | 路径 | 行为 |
|------|------|------|
| `TenantSwitcher` | `TenantSwitcher.vue` | 顶栏常驻；切换租户上下文 |
| `OrgSwitcher` | `OrgSwitcher.vue` | 多组织下拉；Props `quiet`；桌面顶栏改由 `UserAvatar` 二级菜单 `useOrgSwitch` |

## 7. MessageNotification

路径：`MessageNotification.vue`

- 触发：铃铛 + Badge（max 99）。  
- 面板：右侧 Drawer，分类 Tabs、已读筛选、时间范围、列表与已读操作。  
- 工具函数：`message-notification-utils.js`。

## 8. MenuSearch

路径：`MenuSearch.vue`

- 触发：搜索图标；快捷键 **Ctrl+K**。  
- Modal 命令面板：关键词滤菜单名/路径；上下键选择、Enter 跳转、Esc 关闭。  
- 分区：搜索结果 / 可扩展最近等。

## 9. RecentDownloads

路径：`RecentDownloads.vue` + `downloads/`

| Props | 语义 |
|-------|------|
| `docked` | 侧栏内联，Popover `right-end` |
| `compact` | 仅图标（bento 轨、App 左下兜底） |

`App.vue`：无侧栏停靠点时左下角 `compact` 兜底；`empty`/`app-portal`/登录页不显示。路由或折叠变化时关闭面板。

## 10. AccountIdentity / UserAvatar

| 组件 | 职责 |
|------|------|
| `AccountIdentity` | 头像 28 圆 + 姓名省略；失败回落首字；主色底 |
| `UserAvatar` | 下拉：个人资料、关于系统、组织切换、退出；Props `profileRoute` 供门户覆写 |

窄屏（≤900px）隐藏姓名文字。

## 11. 其它 Chrome

| 组件 | 用途 |
|------|------|
| `MenuCollapse` | 侧栏折叠按钮（line-md 图标） |
| `ResponsiveMenuToggle` | ≤768px 抽屉挂载全量菜单 |
| `CompactLayoutTools` | 窄屏合并主题/布局/账户等 |
| `PageRefresh` | 刷新当前视图 |
| `Fullscreen` | 浏览器全屏 |
| `BreadCrumb` | 沉浸式等中部路径 |
| `SideLogo` | 侧栏品牌 |
| `DemoBanner` | 演示环境顶条（多布局引入） |

## 12. 间距与状态约定

| 项 | 值 |
|----|-----|
| HeaderTools gap | `10px`；图标簇内 `2px` |
| 分隔线 | 宽 1×高 16，文字色 22% |
| 图标按钮 | 约 32–36 触控，悬停主色 |
| 页签条 | 高 38，水平 padding 8 |
| 动效 | 页签拖拽 180ms；侧栏宽 `transition` 约 0.2s；nexus 侧栏 160ms |

## 13. 相关文档

- [布局目录](./catalog.md)
- [壳层外观](../01-theme/shell-appearance.md)
- [主题运行时](../01-theme/theme-runtime.md)
