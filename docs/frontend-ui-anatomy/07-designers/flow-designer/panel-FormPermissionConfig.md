# FormPermissionConfig

**ID**: `DESIGNER.flow.panel.FormPermissionConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/FormPermissionConfig.vue`
**模式/壳**: DESIGNER.flow · Approver「表单权限」

## 1. 信息架构与结构树

```text
FormPermissionConfig
├─ 主表字段表：字段 | 可见 | 可编辑 | 必填
├─ 子表分区：行操作 新增/修改/删除 + 子字段矩阵
└─ 数组明细分区：同上结构
（目录驱动，不手输字段名）
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 表头 | 字段/可见/可编辑/必填 |
| 分区 | child / array 标题条 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| readable | Checkbox/Switch | 默认 true | 每字段行 |
| writable | Checkbox/Switch | 主表默认 true；子表字段默认 false | 每字段 |
| required | Checkbox/Switch | 受 sourceRequired 约束 | 每字段 |
| 子表 canAdd/canEdit/canDelete | 开关 | 目录仍存在的 childKey | 子表头 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无目录 | 空提示：先绑定表单资产 | catalog=[] |
| 目录外旧权限 | 主表可残留；失效子表丢弃 | normalize |
| readonly | 全禁 | prop |

## 5. 交互步骤

1. 改勾选 → serializeFlowFormPermissions → patch formFieldPermissions + child/array。
2. 切换表单资产时 ApproverConfig 重建权限矩阵。

## 6. 子组件与数据依赖

`@/utils/flow-field-permissions`；catalog 来自资产或外置 flowFieldCatalog。

## 7. 空态 / Loading / 错误

无字段：说明文案引导绑定表单。

## 8. 响应式与暗色

表格横向可缩；小屏堆叠。

## 9. 跨库复刻清单

- [ ] 目录驱动禁止手输 field
- [ ] 子表行操作随目录裁剪

## 10. 与外层 store / history

- 本面板所有变更先进入 `NodeConfigDrawer` 的 `draftNode`（或 `draftEdgeUpdates`）。
- 只有抽屉「保存」才 `emit('save')` → `useFlowDesigner.updateNode` / `updateEdge`，并进入设计器撤销栈（历史上限约 50）。
- 「取消」或关闭抽屉丢弃 draft，画布节点保持打开前快照。
- 只读查看器：`readonly=true` 时不渲染底栏，开关/输入 disabled。

## 11. 视觉与文案约束

- 业务人员视角：优先选择/开关/向导文案；`${...}` / SpEL / Java 类放「高级」或独立开发者区块（见 preferences §6）。
- 类型色只用于小图标（`node-presentation.js`），面板强调色跟 `--primary-color`。
- 表单 label 默认 top；控件间距 6–10px；hint 12px `--text-secondary`。

## 12. 校验与发布联动

- 抽屉内多数字段无即时硬校验；发布/保存流程模型时由后端或前端校验器检查必填（审批人、条件表达式、服务实现值等）。
- 条件面板必须把规则同步成 `edge.condition` 字符串，否则 BPMN 导出丢条件。

