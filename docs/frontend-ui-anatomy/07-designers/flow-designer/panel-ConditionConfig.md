# ConditionConfig

**ID**: `DESIGNER.flow.panel.ConditionConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/ConditionConfig.vue`；`condition-expression.js`
**模式/壳**: DESIGNER.flow · `condition` / `parallel` / `inclusive`

## 1. 信息架构与结构树

```text
ConditionConfig
├─ 分支列表（或 focusEdgeId 单分支）
│  └─ 每边：标题「分支 n」→ 下游节点名
│     ├─ [condition|inclusive] 条件模式
│     │  ├─ 审批结果卡片：同意/驳回修改/退回/终止
│     │  ├─ 业务字段：逻辑 all/any + 规则行(字段/关系/取值)
│     │  └─ 开发者高级：手写表达式
│     └─ 默认分支勾选
└─ parallel：仅分支列表（无表达式）
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 审批结果卡 | 图标+标题+desc |
| 规则行 | 三列 字段|关系|值 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 审批结果 | 可选卡片 | 生成 `${approvalResult == ...}` | supportsBranchConditions |
| 逻辑 | Select all|any | all | 字段条件模式 |
| 字段 | Select catalog | 必填 | 规则行 |
| 关系 | Select eq/ne/gt/…/empty | eq | 规则行 |
| 取值 | Input/区间 | 按运算符 | needsValue |
| 开发者高级条件 | Textarea | 原始 edge.condition | 高级 |
| 作为默认分支 | Checkbox | false | 每边 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| parallel | 不展示条件编辑 | nodeType |
| focusEdgeId | 只显示一边 | 从标签进入 |
| 无 catalog | 字段条件下拉空+提示 | formFieldCatalog=[] |

## 5. 交互步骤

1. 改规则 → buildConditionExpression → emit update:edge。
2. BPMN 只消费 edge.condition 字符串，规则器必须同步生成。
3. 抽屉保存时一并提交 draftEdgeUpdates。

## 6. 子组件与数据依赖

`formFieldCatalog`；`outgoingEdges`/`nodes`；共享 condition-expression 工具。

## 7. 空态 / Loading / 错误

无出边：空列表提示先连线。

## 8. 响应式与暗色

规则行可纵向堆叠。

## 9. 跨库复刻清单

- [ ] 业务审批结果优先于裸 SpEL
- [ ] parallel 无条件
- [ ] 表达式与规则双向同步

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

