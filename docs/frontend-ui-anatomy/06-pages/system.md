# 06 · 系统页面

系统域由 `App.vue` 自动包 `SystemPageLayout`。左树定右表用 `MasterDetailWorkspace`；纯列表用 `AiCrudPage`。

深稿目录：[system/](./system/)（按页写透结构/样式/交互）。示例：[user.md](./system/user.md)。

## system（41）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 |
|---------|------|------|------|----|------|-----------|------|----------|
| `PAGE.system.apiConfig` | API 配置 | `/system/apiConfig` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/system/apiConfig.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.cache` | 缓存管理 | `/system/cache` | PATTERN.custom | 用户壳 | `ManagedCachePolicies.vue` 包装 | 常规壳内页 | `views/system/cache.vue` | 策略表在 `system/cache/ManagedCachePolicies.vue`。 |
| `PAGE.system.client` | 客户端 | `/system/client` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell | 常规壳内页 | `views/system/client.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.collaboration.callback_events` | 回调事件 | `/system/collaboration/callback-events` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/collaboration/callback-events.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.collaboration.connections` | 协作连接 | `/system/collaboration/connections` | PATTERN.aicrud-workbench | 用户壳 | AuthImage、DictTag、ai-form | 常规壳内页 | `views/system/collaboration/connections.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.collaboration.deliveries` | 投递记录 | `/system/collaboration/deliveries` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form、CollaborationDetailModal | 列表+详情弹层 | `views/system/collaboration/deliveries.vue` | 详情复用 `collaboration/CollaborationDetailModal.vue`。 |
| `PAGE.system.collaboration.issues` | 协作问题 | `/system/collaboration/issues` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/collaboration/issues.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.collaboration.mappings` | 协作映射 | `/system/collaboration/mappings` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/system/collaboration/mappings.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.collaboration.sync` | 协作同步 | `/system/collaboration/sync` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/collaboration/sync.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.config_center` | 配置中心 | `/system/config-center` | PATTERN.custom | 用户壳 | AuthImage、DictTag、index | 常规壳内页 | `views/system/config-center.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.config` | 参数配置 | `/system/config` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/system/config.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.dataScopeConfig` | 数据权限 | `/system/dataScopeConfig` | PATTERN.aicrud-workbench | 用户壳 | SystemTableCell、ai-form | 常规壳内页 | `views/system/dataScopeConfig.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.dictData` | 字典数据 | `/system/dictData` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/system/dictData.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.dictDemo` | 字典演示 | `/system/dictDemo` | PATTERN.custom | 用户壳 | DictSelect、DictTag | 常规壳内页 | `views/system/dictDemo.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.dictType` | 字典类型 | `/system/dictType` | PATTERN.aicrud-workbench | 用户壳 | SystemTableCell、ai-form | 常规壳内页 | `views/system/dictType.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.excel_column_config` | 导出列配置 | `/system/excel-column-config` | PATTERN.custom | 用户壳 | DictTypeSelect、SystemTableCell | 常规壳内页 | `views/system/excel-column-config.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.excel_export_config` | 导出配置 | `/system/excel-export-config` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/system/excel-export-config.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.field_permission` | 字段权限 | `/system/field-permission` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/system/field-permission/index.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.file_list` | 文件管理 | `/system/file-list` | PATTERN.master-detail | 用户壳 | FileSidebar、FileGrid、FileActions、AiTable | aside≈212；资源浏览器 | `views/system/file-list.vue` | 非 Schema CRUD；RECIPE.file-browser |
| `PAGE.system.job_api_token` | 任务 API Token | `/system/job-api-token` | PATTERN.aicrud-workbench | 用户壳 | DictTag、JobOpenApiUsageGuide、SystemTableCell、ai-form | 常规壳内页 | `views/system/job-api-token.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.job_config.editor.id` | 任务编辑器(ID) | `/system/job-config/editor/:id` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/system/job-config.editor.[id].vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.job_config.editor` | 任务编辑器 | `/system/job-config/editor` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/system/job-config.editor.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.job_config` | 定时任务 | `/system/job-config` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/system/job-config.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.job_log_list` | 任务日志 | `/system/job-log-list` | PATTERN.custom | 用户壳 | DictTag | 常规壳内页 | `views/system/job-log-list.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.login_log` | 登录日志 | `/system/login-log` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/login-log.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.menu` | 菜单管理 | `/system/menu` | PATTERN.master-detail + PATTERN.three-column | 用户壳 | MenuDirectoryPanel、MenuResourceTable/Detail/Editor、IconSelector | persist-key=system-menu-255；aside≈316；三区各自滚动 | `views/system/menu.vue` | RECIPE.menu-three-column |
| `PAGE.system.monitor` | 服务监控 | `/system/monitor` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/system/monitor.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.notice_list` | 公告列表 | `/system/notice-list` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/notice-list.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.notice` | 通知公告 | `/system/notice` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/notice.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.online` | 在线用户 | `/system/online` | PATTERN.aicrud-workbench | 用户壳 | ai-form | 常规壳内页 | `views/system/online/index.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.operation_log` | 操作日志 | `/system/operation-log` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/system/operation-log.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.org` | 组织管理 | `/system/org` | PATTERN.master-detail + PATTERN.aicrud-workbench | 用户壳 | MasterDetailWorkspace、PremiumTree、AiCrudPage、SystemTableCell | persist-key=system-org；aside=260 | `views/system/org.vue` | 同构用户页；organization-tree-icons |
| `PAGE.system.plugin` | 插件中心 | `/system/plugin` | PATTERN.master-detail | 用户壳 | PluginListNavigation、PluginWorkbench outlets | aside≈280；发现/安装/许可 | `views/system/plugin.vue` | 右区 outlet 切换 |
| `PAGE.system.post` | 岗位管理 | `/system/post` | PATTERN.master-detail + PATTERN.aicrud-workbench | 用户壳 | MasterDetailWorkspace、PremiumTree、AiCrudPage | persist-key=system-post；aside=260 | `views/system/post.vue` | 岗位可作流程 assigneeType=post |
| `PAGE.system.profile` | 个人中心 | `/system/profile` | PATTERN.custom | 用户壳 | AuthImage | 常规壳内页 | `views/system/profile.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 |
| `PAGE.system.region` | 行政区划 | `/system/region` | PATTERN.aicrud-workbench | 用户壳 | ai-form | 常规壳内页 | `views/system/region.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.role` | 角色管理 | `/system/role` | PATTERN.master-detail + PATTERN.aicrud-workbench | 用户壳 | MasterDetailWorkspace、PremiumTree、AiCrud、授权工作台 | persist-key=system-role；aside=260；PC/H5 页签 | `views/system/role.vue` | 授权预览对齐运行权限 |
| `PAGE.system.storage_config` | 存储配置 | `/system/storage-config` | PATTERN.aicrud-workbench | 用户壳 | DictTag、IconRenderer、SystemTableCell、ai-form | 常规壳内页 | `views/system/storage-config.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.tenant_package` | 租户套餐 | `/system/tenant-package` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/system/tenant-package.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.tenant` | 租户管理 | `/system/tenant` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/system/tenant.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 |
| `PAGE.system.user` | 用户管理 | `/system/user` | PATTERN.master-detail + PATTERN.aicrud-workbench | 用户壳 | MasterDetailWorkspace、UserOrganizationTree、UserListPanel/AiCrud、关系/密码/批量 Modal | persist-key=system-user；aside=260/72；store 离页 dispose | `views/system/user.vue` | 左树驱动 publicParams；弹层管关系；见 RECIPE.user-org-tree |
