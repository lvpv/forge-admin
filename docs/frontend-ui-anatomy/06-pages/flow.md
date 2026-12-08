# 06 · 流程页面

资产卡片见 `PAGE.flow.model`；任务列表见 todo/done/cc/started；设计页见 `DESIGNER.flow`。

**深稿目录**：[flow/](./flow/README.md)（均按 [deep-template](../09-catalogs/deep-template.md) 八节写透）· 设计器面板 [../07-designers/flow-designer/](../07-designers/flow-designer/README.md)。

## flow（16）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.flow.category` | 流程分类 | `/flow/category` | PATTERN.custom | 用户壳 | DictTag、SystemTableCell | 常规壳内页 | `views/flow/category.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./flow/category.md) |
| `PAGE.flow.cc` | 抄送 | `/flow/cc` | PATTERN.task-card-list | 用户壳 | FlowBusinessForm、FlowTaskBusinessSummary、FlowTaskCardList、UserAvatar、WorkspaceSummaryMetrics | 常规壳内页 | `views/flow/cc.vue` | 统计条+任务卡+抽屉详情。 | [深稿](./flow/cc.md) |
| `PAGE.flow.commentPhrase` | 常用语 | `/flow/commentPhrase` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/flow/commentPhrase.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./flow/commentPhrase.md) |
| `PAGE.flow.conditionRule` | 条件规则 | `/flow/conditionRule` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/flow/conditionRule.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./flow/conditionRule.md) |
| `PAGE.flow.design` | 流程设计 | `/flow/design` | PATTERN.designer-shell | 用户壳 | DingFlowDesigner / FlowModeler、FlowDesignToolbar | 设计|设置；业务横幅 | `views/flow/design.vue` | DESIGNER.flow；DESIGN §11 | [深稿](./flow/design.md) |
| `PAGE.flow.done` | 已办 | `/flow/done` | PATTERN.task-card-list | 用户壳 | DingFlowViewer、FlowPrintAction、FlowReadonlyFormPanel、FlowTaskBusinessSummary、FlowTaskCardList、FlowTaskDetailShell、SignatureImage、UserAvatar | 常规壳内页 | `views/flow/done.vue` | 统计条+任务卡+抽屉详情。 | [深稿](./flow/done.md) |
| `PAGE.flow.form` | 流程表单 | `/flow/form` | PATTERN.custom | 用户壳 | DictTag、FlowFormCreateDesigner、FlowFormCreateRenderer | 常规壳内页 | `views/flow/form.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./flow/form.md) |
| `PAGE.flow.model` | 流程模型 | `/flow/model` | PATTERN.card-asset-grid | 用户壳 | FlowModelToolbar、FlowModelCard、IllustratedEmpty | 卡片墙+排序拖拽+分页 | `views/flow/model.vue` | RECIPE.flow-model-cards | [深稿](./flow/model.md) |
| `PAGE.flow.monitor` | 流程监控 | `/flow/monitor` | PATTERN.custom | 用户壳 | DictTag、DingFlowViewer、FlowReadonlyFormPanel、FlowTaskDetailShell、UserAvatar、UserSelectModal | 常规壳内页 | `views/flow/monitor.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./flow/monitor.md) |
| `PAGE.flow.spelTemplate` | SpEL 模板 | `/flow/spelTemplate` | PATTERN.aicrud-workbench | 用户壳 | DictTag | 常规壳内页 | `views/flow/spelTemplate.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./flow/spelTemplate.md) |
| `PAGE.flow.started` | 我发起的 | `/flow/started` | PATTERN.task-card-list | 用户壳 | DingFlowViewer、FlowPrintAction、FlowTaskBusinessSummary、FlowTaskCardList、FlowTaskDetailShell、UserAvatar、UserSelectPicker、WorkspaceSummaryMetrics | 常规壳内页 | `views/flow/started.vue` | 统计条+任务卡+抽屉详情。 | [深稿](./flow/started.md) |
| `PAGE.flow.template` | 流程模板 | `/flow/template` | PATTERN.aicrud-workbench + PATTERN.designer-shell | 用户壳 | DictTag、DingFlowDesigner、SystemTableCell、ai-form、flow-designer | 常规壳内页 | `views/flow/template.vue` | SHELL.empty 顶栏+画布+属性；脏离开检查。 | [深稿](./flow/template.md) |
| `PAGE.flow.todo` | 待办 | `/flow/todo` | PATTERN.task-card-list | 用户壳 | WorkspaceSummaryMetrics、FlowTaskCardList | 统计条+任务卡+抽屉 | `views/flow/todo.vue` | RECIPE.flow-todo-cards | [深稿](./flow/todo.md) |
| `PAGE.flow.userGroup` | 用户组 | `/flow/userGroup` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、UserSelectModal、ai-form | 常规壳内页 | `views/flow/userGroup.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./flow/userGroup.md) |
| `PAGE.flow.version` | 流程版本 | `/flow/version` | PATTERN.custom | 用户壳 | DictTag、flow-designer | 常规壳内页 | `views/flow/version.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./flow/version.md) |
| `PAGE.flow.versionCompare` | 版本对比 | `/flow/versionCompare` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/flow/versionCompare.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./flow/versionCompare.md) |
