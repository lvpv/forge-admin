# 设计器：表单

**ID**: `DESIGNER.form`  
**源码**:
- 通用：`components/form-designer/`（`FormDesigner.vue` / `FormPreview.vue` / `FormItemRender.vue`）
- 流程表单创建：`components/form-create/`
- **应用内主实现**：`views/app-center/components/designer/forge-form-designer/`
  - `ForgeFormDesigner.vue`、`ForgeFieldShelf.vue`、`ForgeFormCanvas.vue` / `ForgeFormCanvasNode.vue`
  - `ForgePropertyPanel.vue` + `panels/*`（SelectedBasic/Style/Crud/Interaction、FormPropertyTabs、Field*SlotsPanel、SubTable*）
  - `FieldEventRulesEditor.vue`、`FieldLinkageRulesEditor.vue`、`PageSectionEditor.vue`、`BottomBarEditor.vue`
**模式/壳**: `PATTERN.designer-shell`；应用中心对象表单设计

## 1. 信息架构与结构树

```text
ForgeFormDesigner
├─ aside.designer-left（可折叠）
│  └─ ForgeFieldShelf（shelfHydrated 后挂载；首屏骨架）
│     ├─ 业务字段（fields + usedFieldSet）
│     ├─ 关系 fields
│     └─ 组件物料分组（拖入 append-field / append-shelf-item）
├─ main.designer-center
│  ├─ toolbar：表单名✎ / 撤销重做 / 视图切换 / 预览 / 画布聚焦…
│  ├─ ForgeFormCanvas（layout | section 视图）
│  │  └─ ForgeFormCanvasNode*（选中、嵌套 maxDepth、栅格 span）
│  └─ PageSectionEditor / BottomBarEditor（视 canvasView）
└─ ForgePropertyPanel（rightOpen）
   ├─ 头：返回表单属性 / 标题 / 收起
   ├─ 属性搜索框（字典/默认值/校验/弹窗…）
   ├─ 选中字段：segment Tabs
   │  ├─ 属性 SelectedBasicTab
   │  ├─ 样式 SelectedStyleTab
   │  ├─ CRUD SelectedCrudTab（isCrudBlock）
   │  └─ 交互 SelectedInteractionTab
   ├─ SelectedPropertyDrawers（公式等）
   ├─ 子表：SubTableInlineEditor
   └─ 未选中：FormPropertyTabs（表单级布局/资产/初始化…）
```

滚动：左架、画布、右栏三区独立滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 三栏 | left-collapsed / right-open|collapsed / canvas-focused 类切换 |
| 属性 Tabs | segment；图标+文案「属性/样式/CRUD/交互」；对齐流程 Approver 胶囊风格 |
| 搜索框 | small；命中提示 `property-search-hit` |
| 画布节点 | 选中主题描边；拖拽手柄 hover 可见（偏好 §4） |
| 公式 Modal | `min(1120px, 100vw-40)` |

## 3. 字段属性共性（Basic 等）

| Label / 能力 | 控件倾向 | 默认 / 校验 | 显隐 / 范围 |
|--------------|----------|-------------|-------------|
| id / field | 只读或受限 | 绑定模型字段 | 业务字段 |
| label | Input | 非空建议 | 始终 |
| span / 24 栅格 | InputNumber | 24 内 | 布局 |
| 显隐 | Switch / 规则 | true | 基础/交互 |
| 必填/禁用 | Switch | — | 基础 |
| 默认值 | FieldDefaultValueEditor | 按类型 | 基础 |
| 字典 / 选项源 | Dict / option-source-picker | — | select 类 |
| 插槽/前后缀 | Field*SlotsPanel | — | input/select/date… |
| 数字约束 | FieldNumberConstraintPanel | min/max | number |
| 样式 | 宽、对齐、类名… | — | 样式 Tab |
| 联动 / 事件 | Linkage + EventRules 编辑器 | — | 交互 |
| CRUD 块 | 接口/钩子 | isCrudBlock | CRUD Tab |
| 打印 | hidden / breakAvoid 等 | — | 表单或字段扩展 |
| 数据源类型 | 七类（静态/字典/接口/…） | 物料清单 | 数据类字段 |

专属属性按组件 type 见[`统一组件物料清单`](../统一组件物料清单.md) 与各 `Field*SlotsPanel`。

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| shelf 未就绪 | 左栏骨架条 | !shelfHydrated |
| left-collapsed | 仅轨上展开钮 | 用户收起 |
| 选中字段 | 右栏字段 Tabs；头可返回表单 | selectComponent |
| 未选中 | FormPropertyTabs | — |
| 子表选中 | SubTableInlineEditor | isSubTable |
| 搜索命中 | 定位高亮文案 | propertySearchKeyword |
| 撤销/重做 | 工具栏 disabled | canUndo/canRedo |
| canvasFocusMode | 弱化侧栏 | 聚焦 |

## 5. 交互步骤

1. 进入设计器：先出画布，idle 后再挂 FieldShelf（性能）。
2. 从架拖字段/组件到画布；已用字段 `usedFieldSet` 防重复（策略视配置）。
3. 选中节点 → 右栏「属性」改 label/校验/默认值；「样式」改外观；「交互」配联动/事件。
4. 复杂项开 Drawer/Modal（公式、子表配置、记录选择器）。
5. 表单级：布局、资产、初始化、底栏、分区（PageSection）。
6. 撤销重做走 schema 历史；保存回应用对象表单资产。

## 6. 子组件与数据依赖

- Store：`designerStore`（选中、schema、undo）。
- 模型 `fields` / `relations` / `objectName`。
- 运行时消费：`AiForm` / `AiFormItem` 或低代码渲染器。
- 流程侧：表单资产可被 `BusinessFlowFormAssetSelect` / 节点 formKey 引用。

## 7. 空态 / Loading / 错误

- 空画布：引导从左侧拖入。
- 架加载中：骨架，不阻塞画布。
- 公式/联动校验失败：Modal 内错误，不静默丢规则。

## 8. 响应式与暗色

桌面三栏；小屏可强制塌左/右。暗色走应用 token；segment 胶囊仍用 `--primary-color`。

## 9. 与 AiForm / 低代码关系

| 产物 | 消费方 |
|------|--------|
| 表单 schema（组件树+props） | 运行态 AiForm；流程任务表单 Provider |
| 字段目录 | 流程 FormPermission / 条件字段 |
| 列表页 schema | 另见 DESIGNER.lowcode ListPage* |

物料注册表：**type → 设计态组件 + 运行态组件 + 属性编辑器**；面板按 scope 过滤 F（表单）/ L（列表）。

## 10. 跨库复刻清单

- [ ] 左架延迟挂载 + 已用字段态
- [ ] 右栏：未选中=表单级 / 选中=字段 Tabs / 子表内联
- [ ] 属性搜索可定位
- [ ] 拖拽 hover 手柄可见
- [ ] 公式/联动/子表用 Drawer/Modal 隔离复杂度
- [ ] schema 历史撤销重做

## 11. panels 目录速查

| 面板 | 用途 |
|------|------|
| SelectedBasicTab | 字段基础 |
| SelectedStyleTab | 样式 |
| SelectedCrudTab | CRUD 块 |
| SelectedInteractionTab | 交互 |
| FormLayoutPanel / FormAssetsPanel / FormInitPanel | 表单级 |
| FormSubTablePanel / SubTable* | 子表 |
| Field*SlotsPanel / FieldDefaultValueEditor / FieldNumberConstraintPanel | 类型专属 |
| RecordSelectorConfigDialog | 关联选择 |

## 12. 阅读顺序

`ForgeFormDesigner.vue` → `ForgeFieldShelf` → `ForgeFormCanvas` → `ForgePropertyPanel` → `panels/SelectedBasicTab` → 联动/事件编辑器。
