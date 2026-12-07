# 流程设计

**ID**: `PAGE.flow.design`
**源码**:
- `forge-admin-ui/src/views/flow/design.vue`
- 样式：`design.css`（约 1.5k 行）
- 工具栏：`components/FlowDesignToolbar.vue`
- 组合：`composables/useFlowDesign.js`（part1–3）
- 设计器：`DingFlowDesigner` / `FlowModeler`；属性：`FlowPropertyPanelShell` + `NodePropertiesPanel`
- 版本：挂载 `version.vue` 历史弹
**模式/壳**: `PATTERN.designer-shell` · 用户壳（设计区满高）；面板深稿见 `07-designers/flow-designer/`

## 1. 信息架构与结构树

```text
.model-design-page (满高列布局)
├─ FlowDesignToolbar
│   返回 · 名称 · 状态 Tag · 段控「设计|设置」
│   历史 · AI(可 active) · 保存(loading) · 发布(loading)
│   embedded 时隐藏返回等（嵌入业务应用）
├─ [可选] .business-context-banner
│   domain 图标 +「已绑定业务对象」+ strong 名 ·「返回业务应用」
└─ .main-content (:is-settings)
   ├─ design 模式 .center-area
   │   .designer-container
   │     DingFlowDesigner（审批向）或 FlowModeler（BPMN）
   │     loading mask（加载数据/渲染图）
   │     AI generating mask（阶段列表）
   │   FlowPropertyPanelShell（业务设计器选中元素时）
   │     NodePropertiesPanel
   └─ settings 模式 .settings-workspace
       aside.settings-tree-nav（分组·项·badge）
       .settings-detail-pane（流程属性/权限/… 多面板）
同级：Version 历史弹、AI 面板等（composable 挂载）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 工具栏 | min-h≈60；pad `0 20`；gap 16；名 15；状态 11 | FlowDesignToolbar |
| 段控 | 字 14；底指示条 h 2 | 设计\|设置 |
| ≤1100/680 | 工具栏 gap/pad 收敛；段控换行 | toolbar media |
| 业务横幅 | pad `0 20`；主色链 | `.business-context-banner` |
| 加载遮罩 | 居中 spin；fade transition | `.designer-loading-mask` |
| AI 遮罩 | pad 24；面板 pad 20；阶段 dot | `.ai-generating-*` |
| 设置左树 | pad `12 10`；项 pad 8；图标+标题+描述 | `.settings-tree-*` |
| 树 badge | pad `0 6`；success/warning/default/info | |
| 设置详情 | pad `20 24 28`；字段块间距 | |
| ≤1280/1024/768 | 树变窄/顶置；详情 pad 收缩 | design.css media |
| ≤760 高 | 工具/树更紧凑 | max-height media |
| 属性壳 | 设计器惯例宽（约 min(400,vw-16)，见设计师卷） | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| workspaceMode | 设计画布 / 设置主从 | 工具栏段控 |
| saving/deploying | 按钮 loading | 保存草稿/发布 |
| designerLoading | 遮罩 + 文案 | pageLoading / 渲染 |
| AI 面板 | toolbar ai-active；画布 AI mask+阶段 | toggleAiPanel / 生成中 |
| 业务绑定 | banner；自动绑表单 | businessContextActive |
| 只读 | 设置字段 disabled | isReadonly |
| 审批 vs BPMN | DingFlowDesigner / FlowModeler | designerType |
| 元素选中 | 右侧属性壳显示 | dockedElement |
| 脏离开 | 返回/路由守卫（composable） | 未保存变更 |

## 4. 交互步骤

1. 从模型卡「设计流程」或模板创建跳入：`?id=` 加载模型 XML/配置。
2. 默认设计模式：拖拽编排；BPMN 选中开属性壳；审批设计器内置节点配置。
3. 切「设置」：左树选面板（流程属性、权限等）编辑；badge 提示完整度。
4. 「保存」草稿；「发布」部署；过程按钮 loading。
5. 「历史」打开版本弹（`PAGE.flow.version`）。
6. 「AI」开面板生成；画布显示阶段 mask。
7. 业务横幅「返回业务应用」；embedded 藏返回。
8. 返回：脏检查确认；关闭属性壳点壳头关闭。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| `FlowDesignToolbar` | name/status/mode/embedded/ai/saving/deploying 事件 |
| `DingFlowDesigner` | xml、formFieldCatalog、processConfig、auto-bind… |
| `FlowModeler` | xml；selection-change |
| `FlowPropertyPanelShell` / `NodePropertiesPanel` | 业务 BPMN 属性 |
| `useFlowDesign*` | 加载、保存、发布、AI、设置树、脏检查 |
| `version.vue` | 历史 |

影响 UI：`modelName/modelKey/status/designerType/bpmnXml/processConfig/formFieldCatalog`；业务对象名。

## 6. 空态 / Loading / 错误

- 加载/渲染：designer-loading-mask，非整浏览器阻塞。
- XML 空：设计器默认发起+结束（偏好与实现）。
- AI 生成中：独立 mask，可看阶段。
- 保存/发布失败：message；设置校验红字。
- 版本/AI 子系统错误局部处理。

## 7. 响应式与暗色

- 多断点收工具栏与设置树；768 下树横向/顶置。
- `prefers-reduced-motion` 减弱 loading/AI fade。
- 暗色：横幅/树/画布容器走变量；AI 面板对比度在 design.css。
- 属性抽屉窄屏 min(400,vw-16) 可收。

## 8. 跨库复刻清单

- [ ] 顶栏设计|设置双模 + 保存/发布/历史/AI
- [ ] 审批设计器与 BPMN Modelер 可切换类型
- [ ] 业务绑定横幅与 embedded 差异
- [ ] 脏离开；加载/AI 双遮罩
- [ ] 设置左树+详情主从（非单长表）
- [ ] 可替换：设计器引擎；不可丢：DESIGN §11 节点视觉与业务人员向配置
- `designerRenderKey` 用于强制重挂载设计器（导入/切换模型后）。
- settings 左树 `getSettingsBadge` 驱动完整度色点，空则不占位。
- 业务属性壳 `v-show` 而非 v-if，减少选中切换时面板闪烁（以实现为准）。

## 模式切换记忆

- 工具栏 `mode` 与 `workspaceMode` 同步；切设置不销毁设计器实例（v-if 在 center-area 级）。
- 设置树当前项 `rightActiveTab`；从设计回设置应恢复上次面板（composable 状态）。
