# 06 · 杂项与样例

登录、首页、打印、代码生成、请假样例、错误页、iframe、Nexus、业务/外部/报表/员工/Uno 演示。

**写透深稿（login/home/print）**：[misc-detail/](./misc-detail/README.md)。其余样例页仍以本表为准。

## base（2）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.base.unocss_icon` | Uno 图标演示 | `/base/unocss-icon` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/base/unocss-icon.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.base.unocss` | UnoCSS 演示 | `/base/unocss` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/base/unocss.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |

## business（2）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.business.datasource_debug` | 数据源调试 | `/business/datasource-debug` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/business/datasource-debug.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.business.purchase_order_test` | 采购单测试 | `/business/purchase-order-test` | PATTERN.custom | 用户壳 | DictTag、FlowCommentPhraseInput、UserSelectPicker、index | 常规壳内页 | `views/business/purchase-order-test.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |

## employee（1）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.employee` | 员工 CRUD 样例 | `/employee` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/employee/index.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |

## error-page（2）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.error_page.403` | 403 | `/error-page/403` | PATTERN.custom | SHELL.empty | 页面内自研子组件 | 常规壳内页 | `views/error-page/403.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.error_page.404` | 404 | `/error-page/404` | PATTERN.custom | SHELL.empty | 页面内自研子组件 | 常规壳内页 | `views/error-page/404.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |

## external（3）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.external.api` | 外部 API | `/external/api` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/external/api.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.external.manage` | 外部管理 | `/external/manage` | PATTERN.aicrud-workbench | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/external/manage.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.external.system` | 外部系统 | `/external/system` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/external/system.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |

## generator（3）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.generator.datasource` | 生成器数据源 | `/generator/datasource` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/generator/datasource.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.generator.table` | 生成器表 | `/generator/table` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/generator/table.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.generator.template` | 生成器模板 | `/generator/template` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/generator/template.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |

## home（1）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.home` | 首页 | `/home` | PATTERN.custom | 用户壳 | WorkspaceIllustration | 常规壳内页 | `views/home/index.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/home.md) |

## iframe（1）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.iframe` | 内嵌页 | `/iframe` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/iframe/index.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |

## leave（3）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.leave.apply` | 请假申请 | `/leave/apply` | PATTERN.custom | 用户壳 | 表单卡 | 常规壳内页 | `views/leave/apply.vue` | 样例申请单。 | — |
| `PAGE.leave.list` | 请假列表 | `/leave/list` | PATTERN.custom | 用户壳 | 卡片+表 | 常规壳内页 | `views/leave/list.vue` | 样例列表。 | — |
| `PAGE.leave.approve-form` | 请假审批表单 | （任务表单组件） | PATTERN.custom | 随流程任务 | `LeaveApproveForm.vue` | 嵌入任务详情 | `views/leave/LeaveApproveForm.vue` | BusinessCode 任务表单样例，非独立路由。 | — |

## login（2）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.login.callback` | 社交登录回调 | `/login/callback` | PATTERN.custom | SHELL.empty | 页面内自研子组件 | 常规壳内页 | `views/login/callback.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/login-callback.md) |
| `PAGE.login` | 登录 | `/login` | PATTERN.auth-empty | SHELL.empty | 登录主题视觉+表单 | SHELL.empty | `views/login/index.vue` | 低端设备少动效 | [深稿](./misc-detail/login.md) |

## nexus（1）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.nexus.role_management` | Nexus 角色演示 | `/nexus/role-management` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/nexus/role-management.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |

## print（3）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.print.designer` | 打印设计器 | `/print/designer` | PATTERN.designer-shell | SHELL.empty | PrintDesigner、版本/绑定面板 | SHELL.empty；templateId | `views/print/designer.vue` | DESIGNER.print | [深稿](./misc-detail/print-designer.md) |
| `PAGE.print` | 打印中心 | `/print` | PATTERN.master-detail | 用户壳 | PrintCenterWorkspace | sources/templates/bindings 同页 | `views/print/index.vue` | 勿与设计器壳混淆 | [深稿](./misc-detail/print-center.md) |
| `PAGE.print.preview` | 打印预览 | `/print/preview` | PATTERN.custom | SHELL.empty | PrintTemplatePicker、printRouteContext | 常规壳内页 | `views/print/preview.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./misc-detail/print-preview.md) |

## report（1）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.report.design` | 报表设计 | `/report/design` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/report/design.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
