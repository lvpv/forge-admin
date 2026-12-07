# 06 · 应用中心页面

目录页在业务壳；设计器/运行/发布等多用手工路由 `meta.layout=empty`。非路由面板见 `components/designer/`、`application-workspace/`、07-designers。

**深稿目录**：[app-center/](./app-center/README.md)（按 [deep-template](../09-catalogs/deep-template.md) 写透）。

## app-center（19）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.app_center.app_entry` | 访问入口 | `/app-center/app-entry` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/app-center/app-entry.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/app-entry.md) |
| `PAGE.app_center.application_portal` | 应用门户(旧入口) | `/app-center/application-portal` | PATTERN.custom | SHELL.app-portal | IconRenderer | 常规壳内页 | `views/app-center/application-portal.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/application-portal.md) |
| `PAGE.app_center.application_preview.applicationCode` | 应用预览 | `/app-center/application-preview/:applicationCode` | PATTERN.custom | SHELL.empty | LowcodePreviewPane | 常规壳内页 | `views/app-center/application-preview.[applicationCode].vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/application-preview.md) |
| `PAGE.app_center.application_publish.applicationCode` | 应用发布 | `/app-center/application-publish/:applicationCode` | PATTERN.custom | SHELL.empty | 页面内自研子组件 | 常规壳内页 | `views/app-center/application-publish.[applicationCode].vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/application-publish.md) |
| `PAGE.app_center.application_runtime.applicationCode` | 应用运行态 | `/app-center/application-runtime/:applicationCode` | PATTERN.designer-shell / runtime | SHELL.empty | 应用内构建与运行 | SHELL.empty | `views/app-center/application-runtime.[applicationCode].vue` | 门户渲染 AiCrud 块规则 | [深稿](./app-center/application-runtime.md) |
| `PAGE.app_center.application_settings.applicationCode` | 应用设置(弃用) | `/app-center/application-settings/:applicationCode` | PATTERN.custom | SHELL.empty | 页面内自研子组件 | 常规壳内页 | `views/app-center/application-settings.[applicationCode].vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/application-settings.md) |
| `PAGE.app_center.application.applicationCode` | 应用工作台(重定向) | `/app-center/application/:applicationCode` | PATTERN.designer-shell | SHELL.empty | BusinessProcessDesigner | 常规壳内页 | `views/app-center/application.[applicationCode].vue` | SHELL.empty 顶栏+画布+属性；脏离开检查。 | [深稿](./app-center/application.md) |
| `PAGE.app_center.business_process.processId` | 业务流程设计 | `/app-center/business-process/:processId` | PATTERN.designer-shell | SHELL.empty | BusinessProcessDesigner | SHELL.empty；自动保存 | `views/app-center/business-process.[processId].vue` | DESIGNER.business-process | [深稿](./app-center/business-process.md) |
| `PAGE.app_center.code_rules` | 编码规则 | `/app-center/code-rules` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/app-center/code-rules.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./app-center/code-rules.md) |
| `PAGE.app_center.data_change_audit` | 数据变更审计 | `/app-center/data-change-audit` | PATTERN.aicrud-workbench | 用户壳 | DataAuditEventDetail、DictTag、ai-form、data-audit-submit | 常规壳内页 | `views/app-center/data-change-audit.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./app-center/data-change-audit.md) |
| `PAGE.app_center.engines` | 引擎 | `/app-center/engines` | PATTERN.custom | 用户壳 | BusinessTopNav | 常规壳内页 | `views/app-center/engines.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/engines.md) |
| `PAGE.app_center` | 应用中心 | `/app-center` | PATTERN.card-asset-grid | 用户壳 | 套件树、应用卡、IllustratedEmpty、segment Tabs | 我的应用|市场；新开页签设计 | `views/app-center/index.vue` | RECIPE.app-center-catalog | [深稿](./app-center/index.md) |
| `PAGE.app_center.integration` | 集成 | `/app-center/integration` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/app-center/integration.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/integration.md) |
| `PAGE.app_center.mobile` | 移动端 | `/app-center/mobile` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/app-center/mobile.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/mobile.md) |
| `PAGE.app_center.object_designer.objectCode` | 对象设计器 | `/app-center/object-designer/:objectCode` | PATTERN.designer-shell | 用户壳 | BusinessObjectDesignerShell、多面板 | 字段/列表/表单/流程 | `views/app-center/object-designer.[objectCode].vue` | DESIGNER.lowcode / form | [深稿](./app-center/object-designer.md) |
| `PAGE.app_center.object.objectCode` | 业务对象 | `/app-center/object/:objectCode` | PATTERN.custom | 用户壳 | DictTag | 常规壳内页 | `views/app-center/object.[objectCode].vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/object.md) |
| `PAGE.app_center.stats_dashboard` | 统计看板 | `/app-center/stats-dashboard` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/app-center/stats-dashboard.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/stats-dashboard.md) |
| `PAGE.app_center.suite.suiteCode` | 业务套件 | `/app-center/suite/:suiteCode` | PATTERN.custom | 用户壳 | DictTag、IconRenderer | 常规壳内页 | `views/app-center/suite.[suiteCode].vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/suite.md) |
| `PAGE.app_center.trigger` | 触发器 | `/app-center/trigger` | PATTERN.custom | 用户壳 | DictTag | 常规壳内页 | `views/app-center/trigger.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./app-center/trigger.md) |
