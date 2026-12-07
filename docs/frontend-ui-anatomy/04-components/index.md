# 组件目录

**ID 前缀**: `COMP.*`

按域查阅配方；页面模式见 [03-page-patterns](../03-page-patterns/pattern-index.md)。

| 域 | 覆盖 | 文档 |
|----|------|------|
| 公共壳与工作台 | SystemPageLayout、AppPage、CommonPage、AppCard、MasterDetailWorkspace、PremiumTree、SystemTableCell、空态/骨架、选人、字典指针 | [common/](./common/)（[shell-and-workspace](./common/shell-and-workspace.md)） |
| Ai 表单与 CRUD | AiCrudPage、AiForm、AiFormItem、AiTable、工具栏、字段类型摘要 | [ai-form/](./ai-form/)（[crud-and-fields](./ai-form/crud-and-fields.md)） |
| 选择器与上传 | IconSelector、IconRenderer、ImageUpload、file-upload、RegionTreeSelect | [pickers-upload/](./pickers-upload/)（[icon-selector](./pickers-upload/icon-selector.md)、[uploads](./pickers-upload/uploads-and-pickers.md)） |
| 页面模板 | Simple / MasterDetail / Tree CRUD、ChildTableEditor | [page-templates/](./page-templates/)（[crud-templates](./page-templates/crud-templates.md)） |
| 壳层挂件 | LayoutSetting、Theme*、ToggleTheme、QuickActions、SmartMenu、BusinessTopNav、GlobalLoadingOverlay | [chrome-widgets/](./chrome-widgets/)（[theme-and-tools](./chrome-widgets/theme-and-tools.md)） |
| 其它业务域补遗 | 流程运行时等计划外组件包 | [domain-extras.md](./domain-extras.md) |
| 其它业务域 | flow 任务 UI、BPMN、job、notice、data-audit、ai-workspace、form-create | [domain-extras.md](./domain-extras.md) |

入口详文：

- [common/index](./common/index.md)
- [ai-form/index](./ai-form/index.md)
- [pickers-upload/index](./pickers-upload/index.md)

## 写法

每条配方尽量含：组件 ID、结构、关键尺寸/状态、交互、Forge 路径、跨库复刻清单。描述保持组件库无关，Naive 仅作实现锚点。
