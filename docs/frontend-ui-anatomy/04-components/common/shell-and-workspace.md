# 公共壳与工作台组件

**源码根**: `forge-admin-ui/src/components/common/`

## COMP.system-page-layout

- **文件**: `SystemPageLayout.vue`
- **职责**: `/system/**` 满高与页面滚动边界；**无**业务 padding。
- **Props**: 无；默认插槽。
- **用法**: `App.vue` 按路由自动包裹，页面内勿重复套。

## COMP.app-page / COMP.common-page

| 组件 | 要点 |
|------|------|
| `AppPage.vue` | `full`、`showFooter`；应用感内容框 |
| `CommonPage.vue` | `back`、`showHeader`、`showFooter`、`title`；错误页/简单页 |
| `AppCard.vue` | 轻量卡片容器；资产网格优先跟 DESIGN §10，勿当营销卡 |

## COMP.master-detail-workspace

见 [PATTERN.master-detail](../../03-page-patterns/master-detail.md)。插槽 `#aside`、`#main`/默认。

## COMP.system-table-cell

**文件**: `SystemTableCell.vue` — 系统 CRUD 统一单元格，非装饰容器。

| 模式 | 用法 |
|------|------|
| 实体 | `title` + `subtitle`（换行）+ 可选 `avatar` 首字/头像；`interactive` 必须绑定真实 activate |
| 关联 | `values`：主值 + `+N` 浮层 |

用户列：真实姓名/昵称主标题，`@username` 辅助；相同时不重复。

## COMP.premium-tree

- `PremiumTree.vue` / `PremiumTreeNode.vue` + `organization-tree-icons.js`
- 选中：轻主题底 + 细边框；禁止粗左边条/重阴影
- 默认展开当前层，勿无条件深全开
- 大数据改 `parentId` 懒加载

## 空态与骨架

| 组件 | 用途 |
|------|------|
| `IllustratedEmpty.vue` | 区分「暂无数据」与「无匹配」 |
| `WorkspaceIllustration.vue` | 工作区插画 |
| `SkeletonScreen.vue` | 骨架 |
| `GlobalLoadingOverlay.vue` | 仅阻塞型全局操作 |

## 其它

`SmartMenu`、`QuickActionsPanel`、`ParticleBackground`、`CommunitySupportDialog`、`SystemAboutModal`、`NotificationEnhancer`、`OfficialMarketEntry`、`InstalledContentAssetPicker`、`ContentPackageImportDialog`、`FlowBusinessForm`、`AuthImage`、`TheLogo`/`TheTitle`/`TheFooter`、`UserAvatar`。

## 跨库复刻

优先复刻 **SystemTableCell 信息层级** 与 **PremiumTree 选中密度**；空态贴区域而非整页遮罩。
