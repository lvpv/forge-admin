# AiForm / AiCrud 组件族

**ID**: `COMP.ai-crud-page` 等  
**源码**: `forge-admin-ui/src/components/ai-form/`

## AiCrudPage

编排：Search → Toolbar → Table/Card → Form Modal/Drawer → Import。  
Props 集中在 `AiCrudPageProps.js`；本地子组件 `aiCrudPageLocalComponents.js`。

要点：

- 不负责页面外框
- `showRenderModeSwitch`、密度、`editSchema`、childrenConfig（主从）
- 行展开：`AiCrudRowExpand` + `expand-renderers/`
- 高度：`crud/composables/useCrudPageHeight.js`

## AiSearch / AiTable / AiToolbarAction

- 查询 schema 驱动；折叠高级条件
- 表格列：实体/关联/状态 Tag/纯文本分层（DESIGN §5）
- 工具栏动作组件化，批量显示选中数

## AiForm / AiFormItem

- 字段类型由 schema `type` 分发（`field-type-utils.js`、`control-type-utils.js`）
- 布局节点：`AiFormLayoutNodes`、分组/分节标题
- 数组字段、日期、自定义查询/选择、记录选择器弹窗
- 样式：`aiFormItem.css`；区块滚动 `form-section-scroll.js`

### 字段类型（摘要）

完整物料见 [`统一组件物料清单`](../../../统一组件物料清单.md)。管理端高频：

`input`、`textarea`、`number`、`select`、`dictSelect`、`radio`、`checkbox`、`switch`、`date/datetime/range`、`userSelect`、`orgTreeSelect`、`regionTreeSelect`、`fileUpload`、`imageUpload`、`recordSelector`、`objectReference`、`treeSelect`、`cascader`、`customSelect`…

低代码列表/页面还有区块与挂件（L/P scope），复刻设计器时再展开。

## 业务动作运行时

`business-action-runtime.js`、`data-source-binding-runtime.js`、`field-event-runtime.js` — 联动、显隐、数据源七类（static/dict/managed/remote/context/relation/builtin）。

## 跨库复刻

1. Schema → 控件注册表（类型 → 组件）。
2. CRUD 页只组合，不画外框。
3. 字典/用户/组织/区划走 builtin 选择器协议。
