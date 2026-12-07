# 公共组件

页面壳、主从工作台、树、表格单元格、空态与选人等可复用件。

| ID | 组件 | 摘要 |
|----|------|------|
| `COMP.system-page-layout` | SystemPageLayout | `/system/**` 满高边界 |
| `COMP.app-page` | AppPage | 简易可滚内容 + 可选页脚 |
| `COMP.common-page` | CommonPage | 头/内容/底标准页 |
| `COMP.app-card` | AppCard | 轻表面容器 |
| `COMP.master-detail-workspace` | MasterDetailWorkspace | 左对象右工作区 |
| `COMP.premium-tree` | PremiumTree | 增强树节点展示 |
| `COMP.system-table-cell` | SystemTableCell | 实体/关联单元格 |
| `COMP.illustrated-empty` | IllustratedEmpty | 插画空态 |
| `COMP.skeleton-screen` | SkeletonScreen | 多类型骨架 |
| `COMP.user-select-picker` | UserSelectPicker / Modal | 选人 |
| `COMP.dict-tag` | DictTag / DictSelect | 字典展示与选择 |

---

## SystemPageLayout

**ID**: `COMP.system-page-layout`

- 仅满高与 `min-height:0`；**不**做业务 padding。
- `App.vue` 对 `/system/**` 自动包裹；页面内勿重复套用。
- 源码：`forge-admin-ui/src/components/common/SystemPageLayout.vue`

## AppPage

**ID**: `COMP.app-page`

- Props：`full`、`showFooter`。
- 结构：可滚 `main` + 默认 `m-12` 内容槽 + 可选 `TheFooter` + `n-back-top`。
- 源码：`forge-admin-ui/src/components/common/AppPage.vue`

## CommonPage

**ID**: `COMP.common-page`

- Props：`back`、`showFooter`、`showHeader`、`title`（优先于 `route.meta.title`）。
- 插槽：`header`、`title-prefix`、`title-suffix`、`action`、默认内容、`footer`。
- 头部：粘性 AppCard；标题前 3px 主色竖条；内容区 `cus-scroll flex-1`。
- 源码：`forge-admin-ui/src/components/common/CommonPage.vue`

## AppCard

**ID**: `COMP.app-card`

- 轻量表面，供 CommonPage 头/底等组合；避免当成营销大卡。
- 源码：`forge-admin-ui/src/components/common/AppCard.vue`

## MasterDetailWorkspace

**ID**: `COMP.master-detail-workspace`

完整模式见 [PATTERN.master-detail](../../03-page-patterns/master-detail.md)。

要点：`asideWidth`/`persistKey`/`resizable`/`attached`；窄屏 `960px` 堆叠；分隔握柄 + 方向键 ±8px。  
源码：`forge-admin-ui/src/components/common/MasterDetailWorkspace.vue`

## PremiumTree

**ID**: `COMP.premium-tree`

增强树：自定义节点图标/副标题/元信息，支持勾选与级联。

| Prop | 默认 | 说明 |
|------|------|------|
| `data` / `cascadeData` | `[]` / `null` | 树数据 |
| `selectedKeys` / `expandedKeys` / `checkedKeys` | `[]` | 受控键 |
| `checkable` / `cascade` | `false` / `true` | 勾选 |
| `keyField` / `labelField` / `childrenField` | `key`/`label`/`children` | 字段映射 |
| `getNodeIcon` / `getNodeMeta` / `getNodeSubtitle` | `null` | 展示定制 |

选中态：轻主题底 + 细边框；禁止粗左边条（`DESIGN.md` §7）。  
源码：`forge-admin-ui/src/components/common/PremiumTree.vue`、`PremiumTreeNode.vue`

## SystemTableCell

**ID**: `COMP.system-table-cell`

系统 CRUD 统一单元格，非装饰容器。

| 模式 | Props | 行为 |
|------|-------|------|
| 实体 | `title`、`subtitle`、`interactive`、`avatar*` | 主标题 + 换行辅助；可点须真实 `activate` |
| 关联 | `values[]` | 主值 + `+N` 浮层 |

用户：姓名/昵称主显，登录名 `@username`；相同时不重复。  
源码：`forge-admin-ui/src/components/common/SystemTableCell.vue`；规范 `DESIGN.md` §4.3、§5。

## IllustratedEmpty

**ID**: `COMP.illustrated-empty`

- Props：`artwork`（默认 `application`）、`description`、`compact`；插槽 `extra`。
- 基于 `WorkspaceIllustration` + `NEmpty`；描述色 `--text-tertiary`、13px。
- 源码：`forge-admin-ui/src/components/common/IllustratedEmpty.vue`

## SkeletonScreen

**ID**: `COMP.skeleton-screen`

- `type`: `simple` \| `list` \| `card` \| `table` \| `form` \| `chart` \| `dashboard`
- `rows` / `columns` / `fields`、`showAvatar`、`showDescription`
- 与 `animations.css` 中 `.skeleton` shimmer 一致；系统 CRUD 普通请求仍优先表格局部 loading。
- 源码：`forge-admin-ui/src/components/common/SkeletonScreen.vue`

## UserSelectPicker / UserSelectModal

**ID**: `COMP.user-select-picker`

- Picker：只读输入 + 清空 + 打开按钮 → Modal 确认。
- 常见 Props：`multiple`、`orgId`、`includeChildren`、`clearable`、`disabled`、`size`。
- 另有 `UserSelectPanel.vue`（面板形态）、表单字段类型 `userSelect`（见 ai-form）。
- 源码：`forge-admin-ui/src/components/common/UserSelectPicker.vue`、`UserSelectModal.vue`；`src/components/UserSelectPanel.vue`

## DictTag / DictSelect（指针）

**ID**: `COMP.dict-tag`

- `DictTag`：列表/详情字典值 → 语义 Tag（浅底 + 细边 + 4px 圆角）。
- `DictSelect`：表单/搜索字典下拉；AiForm 内对应 `dictSelect`。
- Tag 色板在 `settings.js` → `naiveThemeOverrides.Tag`；勿用 `.n-tag--success` 类名硬改。
- 源码：`forge-admin-ui/src/components/DictTag.vue`、`DictSelect.vue`；`DICT_USAGE_GUIDE.md`

---

## 跨库复刻清单（本域）

- [ ] 系统页满高由壳层组件统一，业务页不叠页面 padding
- [ ] 主从工作台连体 + 可记忆宽度
- [ ] 表格实体列两行信息；关联列 `+N`
- [ ] 空态带克制插画；骨架类型与布局匹配
- [ ] 选人只读输入 + 弹窗，不清空失效
- [ ] 字典 Tag 低饱和，不实心色块
