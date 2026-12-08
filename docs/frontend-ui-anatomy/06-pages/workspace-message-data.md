# 06 · 工作台 / 消息 / 数据

工作台为手工嵌套路由；消息/数据多为 AiCrud 或 MasterDetail。

**深稿**：[misc-detail/](./misc-detail/README.md)（workspace / message / data）。

## workspace（6）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.workspace.cc` | 工作台抄送 | `/workspace/cc` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/workspace/cc.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/workspace-cc.md) |
| `PAGE.workspace.done` | 工作台已办 | `/workspace/done` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/workspace/done.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/workspace-done.md) |
| `PAGE.workspace` | 工作台壳 | `/workspace` | PATTERN.custom | 用户壳 | BusinessTopNav、侧导航、RouterView | 嵌套子路由 | `views/workspace/index.vue` | RECIPE.workspace-shell | [深稿](./misc-detail/workspace.md) |
| `PAGE.workspace.started` | 工作台已发起 | `/workspace/started` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/workspace/started.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/workspace-started.md) |
| `PAGE.workspace.summary` | 工作台首页 | `/workspace/summary` | PATTERN.custom | 用户壳 | WorkspaceSummaryMetrics | 常规壳内页 | `views/workspace/summary.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/workspace-summary.md) |
| `PAGE.workspace.todo` | 工作台待办 | `/workspace/todo` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/workspace/todo.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/workspace-todo.md) |

## message（5）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.message.biz_type` | 业务类型 | `/message/biz-type` | PATTERN.master-detail | 用户壳 | IconSelector、MasterDetailWorkspace | aside≈260 | `views/message/biz-type.vue` | 连体 MasterDetail+persist-key；窄屏堆叠；见 PATTERN.master-detail。 | [深稿](./misc-detail/message-biz-type.md) |
| `PAGE.message.manage` | 消息管理 | `/message/manage` | PATTERN.aicrud-workbench | 用户壳 | DictTag、UserSelectPicker、ai-form | 常规壳内页 | `views/message/manage.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./misc-detail/message-manage.md) |
| `PAGE.message.message_list` | 站内信 | `/message/message-list` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/message/message-list.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./misc-detail/message-list.md) |
| `PAGE.message.messageConfig` | 消息通道配置 | `/message/messageConfig` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/message/messageConfig/index.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/message-config.md) |
| `PAGE.message.template_list` | 消息模板 | `/message/template-list` | PATTERN.master-detail | 用户壳 | MasterDetailWorkspace、模板表 | 左分类 | `views/message/template-list.vue` | RECIPE.message-template | [深稿](./misc-detail/message-template.md) |

## data（5）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.data.business` | 业务数据 | `/data/business` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/data/business.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./misc-detail/data-business.md) |
| `PAGE.data.connection` | 数据连接 | `/data/connection` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/data/connection.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./misc-detail/data-connection.md) |
| `PAGE.data.dataset_category` | 数据集分类 | `/data/dataset-category` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/data/dataset-category.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./misc-detail/data-dataset-category.md) |
| `PAGE.data.dataset` | 数据集 | `/data/dataset` | PATTERN.master-detail + PATTERN.aicrud-workbench | 用户壳 | MasterDetailWorkspace、AiCrud、定义编辑器 | 分类左树 | `views/data/dataset.vue` | RECIPE.dataset-master | [深稿](./misc-detail/data-dataset.md) |
| `PAGE.data.dimension` | 维度 | `/data/dimension` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SqlEditor、SystemTableCell、ai-form | 常规壳内页 | `views/data/dimension.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./misc-detail/data-dimension.md) |
