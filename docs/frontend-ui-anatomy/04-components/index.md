# 组件目录

**ID 前缀**: `COMP.*`

按域查阅配方；页面模式见 [03-page-patterns](../03-page-patterns/pattern-index.md)。  
写透深稿（结构 / Token / 状态 / 交互 / 复刻清单）见下方 **深稿** 列与 [deep/](./deep/)。

| 域 | 覆盖 | 概览 | 深稿 |
|----|------|------|------|
| 公共壳与工作台 | SystemPageLayout、AppPage、CommonPage、AppCard、MasterDetailWorkspace、PremiumTree、SystemTableCell、空态/骨架、选人、字典指针 | [common/](./common/)（[shell-and-workspace](./common/shell-and-workspace.md)） | [page-shells](./deep/page-shells.md) · [master-detail-workspace](./deep/master-detail-workspace.md) · [premium-tree](./deep/premium-tree.md) · [system-table-cell](./deep/system-table-cell.md) · [empty-loading](./deep/empty-loading.md) · [user-select](./deep/user-select.md) |
| Ai 表单与 CRUD | AiCrudPage、AiForm、AiFormItem、AiTable、工具栏、字段类型 | [ai-form/](./ai-form/)（[crud-and-fields](./ai-form/crud-and-fields.md)） | [ai-crud-form](./deep/ai-crud-form.md) |
| 选择器与上传 | IconSelector、IconRenderer、ImageUpload、file-upload、RegionTreeSelect | [pickers-upload/](./pickers-upload/)（[icon-selector](./pickers-upload/icon-selector.md)、[uploads](./pickers-upload/uploads-and-pickers.md)） | [icon-selector](./deep/icon-selector.md) · [image-file-upload](./deep/image-file-upload.md) · [dict-region](./deep/dict-region.md) |
| 页面模板 | Simple / MasterDetail / Tree CRUD、ChildTableEditor | [page-templates/](./page-templates/)（[crud-templates](./page-templates/crud-templates.md)） | [page-templates](./deep/page-templates.md) |
| 壳层挂件 | LayoutSetting、Theme*、ToggleTheme、QuickActions、SmartMenu、BusinessTopNav、GlobalLoadingOverlay | [chrome-widgets/](./chrome-widgets/)（[theme-and-tools](./chrome-widgets/theme-and-tools.md)） | [layout-appearance](./deep/layout-appearance.md) · [global-loading-overlay](./deep/global-loading-overlay.md) · [quick-actions-panel](./deep/quick-actions-panel.md) · [empty-loading](./deep/empty-loading.md) |
| 流程任务 UI | FlowTaskCardList、FlowTaskDetailShell 等 | [domain-extras.md](./domain-extras.md) | [flow-task](./deep/flow-task.md) |
| 其它业务域补遗 | BPMN、job、notice、data-audit、ai-workspace、form-create | [domain-extras.md](./domain-extras.md) | — |

## 深稿索引（`deep/`）

| 文件 | 组件 |
|------|------|
| [master-detail-workspace.md](./deep/master-detail-workspace.md) | MasterDetailWorkspace |
| [page-shells.md](./deep/page-shells.md) | SystemPageLayout、AppPage、CommonPage、AppCard |
| [system-table-cell.md](./deep/system-table-cell.md) | SystemTableCell |
| [premium-tree.md](./deep/premium-tree.md) | PremiumTree、PremiumTreeNode、organization-tree-icons |
| [icon-selector.md](./deep/icon-selector.md) | IconSelector、IconRenderer |
| [image-file-upload.md](./deep/image-file-upload.md) | ImageUpload、file-upload |
| [user-select.md](./deep/user-select.md) | UserSelectModal / Picker / Panel |
| [ai-crud-form.md](./deep/ai-crud-form.md) | AiCrudPage、AiSearch、AiTable、AiForm、AiFormItem |
| [empty-loading.md](./deep/empty-loading.md) | IllustratedEmpty、SkeletonScreen、GlobalLoadingOverlay（摘要） |
| [global-loading-overlay.md](./deep/global-loading-overlay.md) | GlobalLoadingOverlay + useGlobalLoading |
| [quick-actions-panel.md](./deep/quick-actions-panel.md) | QuickActionsPanel |
| [layout-appearance.md](./deep/layout-appearance.md) | LayoutSetting、AppearanceThemeEditor、ToggleTheme |
| [page-templates.md](./deep/page-templates.md) | Simple / MasterDetail / Tree / ChildTableEditor |
| [dict-region.md](./deep/dict-region.md) | DictTag、DictSelect、RegionTreeSelect |
| [flow-task.md](./deep/flow-task.md) | FlowTaskCardList、FlowTaskDetailShell |

样式配方总表：[09-catalogs/style-taxonomy](../09-catalogs/style-taxonomy.md)。深稿模板：[deep-template](../09-catalogs/deep-template.md)。

入口详文：

- [common/index](./common/index.md)
- [ai-form/index](./ai-form/index.md)
- [pickers-upload/index](./pickers-upload/index.md)

## 写法

每条配方尽量含：组件 ID、结构、关键尺寸/状态、交互、Forge 路径、跨库复刻清单。描述保持组件库无关，Naive 仅作实现锚点。深稿按 [deep-template](../09-catalogs/deep-template.md) 八章写透。
