# 06 · AI 页面

含智能体工作台、模型 CRUD、能力中心与遗留 lowcode-*（deprecated）。MCP 授权为 empty 壳。

独立设计深稿按 [deep-template](../09-catalogs/deep-template.md) 写于 [`ai/`](./ai/)。控制台型（agent / lowcode-apps）遵循 DESIGN §10：页根自带边框圆角，勿再外包白卡。

## ai（26）

| PAGE ID | 标题 | 路由 | 模式 | 壳 | 组件 | 交互/布局 | 源码 | 复刻提示 | 深稿 |
|---------|------|------|------|----|------|-----------|------|----------|------|
| `PAGE.ai.agent_chat` | 智能体对话 | `/ai/agent-chat` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/agent-chat.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./ai/agent-chat.md) |
| `PAGE.ai.agent_tool` | Agent 工具 | `/ai/agent-tool` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/agent-tool/index.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.ai.agent` | 智能体 | `/ai/agent` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/agent.vue` | 市场卡片 + 双栏工作台；DESIGN §10 | [深稿](./ai/agent.md) |
| `PAGE.ai.capability.catalog` | 能力目录 | `/ai/capability/catalog` | PATTERN.aicrud-workbench | 用户壳 | DictTag、SystemTableCell、ai-form | 常规壳内页 | `views/ai/capability/catalog.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.ai.capability.client` | 能力客户端 | `/ai/capability/client` | PATTERN.aicrud-workbench | 用户壳 | UserSelectPicker、ai-form | 常规壳内页 | `views/ai/capability/client.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.ai.capability.grant` | 能力授权 | `/ai/capability/grant` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/ai/capability/grant.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.ai.capability.invocation` | 调用记录 | `/ai/capability/invocation` | PATTERN.aicrud-workbench | 用户壳 | ai-form | 常规壳内页 | `views/ai/capability/invocation.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | — |
| `PAGE.ai.context_config` | 上下文配置 | `/ai/context-config` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/ai/context-config.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./ai/context-config.md) |
| `PAGE.ai.crud_config` | CRUD 配置 | `/ai/crud-config` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/crud-config.vue` | 遗留跳转壳；CTA 指向生成器 | [深稿](./ai/crud-config.md) |
| `PAGE.ai.crud_generator` | CRUD 生成器 | `/ai/crud-generator` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/crud-generator.vue` | 左会话+阶段条+推理折叠 | [深稿](./ai/crud-generator.md) |
| `PAGE.ai.crud_page` | CRUD 页面 | `/ai/crud-page` | PATTERN.aicrud-workbench | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/crud-page.vue` | 运行时 Schema 三分态 | [深稿](./ai/crud-page.md) |
| `PAGE.ai.dashboard_generate_record` | 看板生成记录 | `/ai/dashboard-generate-record` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/ai/dashboard-generate-record.vue` | 1080 多 Tab 只读详情 | [深稿](./ai/dashboard-generate-record.md) |
| `PAGE.ai.knowledge.list` | 知识库 | `/ai/knowledge/list` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/knowledge/list.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.ai.lowcode_apps` | 低代码应用(遗留) | `/ai/lowcode-apps` | PATTERN.card-asset-grid | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/lowcode-apps.vue` | 工具条+卡片网格+分页/空态；禁色条与按钮堆叠。 | [深稿](./ai/lowcode-apps.md) |
| `PAGE.ai.lowcode_builder` | 低代码构建器(遗留) | `/ai/lowcode-builder` | PATTERN.designer-shell | 用户壳 | lowcode-builder 组件 | 遗留 deprecated | `views/ai/lowcode-builder.vue` | 优先应用中心对象设计 | [深稿](./ai/lowcode-builder.md) |
| `PAGE.ai.lowcode_models` | 低代码模型(遗留) | `/ai/lowcode-models` | PATTERN.custom | 用户壳 | DomainEditorDrawer、LowcodeModelDesigner、LowcodeModelImportModal、model-schema | 常规壳内页 | `views/ai/lowcode-models.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./ai/lowcode-models.md) |
| `PAGE.ai.mcp_authorize` | MCP 授权 | `/ai/mcp-authorize` | PATTERN.custom | SHELL.empty | 页面内自研子组件 | 常规壳内页 | `views/ai/mcp-authorize.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./ai/mcp-authorize.md) |
| `PAGE.ai.model_routing` | 模型路由 | `/ai/model-routing` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/model-routing.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./ai/model-routing.md) |
| `PAGE.ai.model` | 模型 | `/ai/model` | PATTERN.aicrud-workbench | 用户壳 | AuthImage、DictTag、ai-form | 常规壳内页 | `views/ai/model.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./ai/model.md) |
| `PAGE.ai.page_template` | 页面模板 | `/ai/page-template` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/page-template.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./ai/page-template.md) |
| `PAGE.ai.prompt_template` | 提示词模板 | `/ai/prompt-template` | PATTERN.aicrud-workbench | 用户壳 | DictTag、ai-form | 常规壳内页 | `views/ai/prompt-template.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./ai/prompt-template.md) |
| `PAGE.ai.provider_model` | 供应商模型 | `/ai/provider-model` | PATTERN.master-detail | 用户壳 | ResourceConfigurationWorkspace | aside 264 资源控制台 | `views/ai/provider-model.vue` | 壳挂 Workspace；分区 nav | [深稿](./ai/provider-model.md) |
| `PAGE.ai.provider` | 模型供应商 | `/ai/provider` | PATTERN.aicrud-workbench | 用户壳 | AuthImage、DictTag、ai-form | 常规壳内页 | `views/ai/provider.vue` | AiCrud Schema 驱动；勿自加页面 padding/白卡。 | [深稿](./ai/provider.md) |
| `PAGE.ai.session` | 会话 | `/ai/session` | PATTERN.custom | 用户壳 | AuthImage | 常规壳内页 | `views/ai/session.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | [深稿](./ai/session.md) |
| `PAGE.ai.skill` | 技能 | `/ai/skill` | PATTERN.custom | 用户壳 | 页面内自研子组件 | 常规壳内页 | `views/ai/skill/index.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
| `PAGE.ai.store_instance.store` | 存储实例 | `/ai/store-instance/store` | PATTERN.custom | 用户壳 | DictTag | 常规壳内页 | `views/ai/store-instance/store.vue` | 对照源码信息架构；外框交给壳/SystemPageLayout；换库只换控件。 | — |
