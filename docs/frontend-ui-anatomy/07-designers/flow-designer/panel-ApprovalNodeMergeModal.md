# ApprovalNodeMergeModal

**ID**: `DESIGNER.flow.panel.ApprovalNodeMergeModal`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/ApprovalNodeMergeModal.vue`；`utils/approval-node-merge.js`
**模式/壳**: DESIGNER.flow · 画布操作 Modal（非抽屉内）

## 1. 信息架构与结构树

```text
NModal.approval-node-merge-modal
├─ 说明 intro
├─ 候选 RadioGroup（或 NEmpty）
│  └─ 标题 · 前置节点 · eligible/reason · differenceKeys
├─ 可合并时 NAlert 摘要
├─ 注意 merge-note
└─ footer 取消 / 确认合并
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 候选行 | 选中高亮 is-selected |
| meta/reason | secondary 小字 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 目标审批节点 | NRadio | state.targetId | 有候选 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无可合并 | NEmpty | candidates 空或全 ineligible |
| 有差异 | 展示 differenceKeys；可能不可选 | eligible=false |
| canConfirm | 主按钮可点 | 选中且 eligible |

## 5. 交互步骤

1. 画布发起合并 → 计算 getApprovalMergeCandidates。
2. 选目标 → 确认 emit confirm → 宿主执行图变换。

## 6. 子组件与数据依赖

Props：visible、owner 节点、图数据。Emits：`confirm`、关。

## 7. 空态 / Loading / 错误

NEmpty + 关闭。

## 8. 响应式与暗色

Modal 中宽。

## 9. 跨库复刻清单

- [ ] 仅配置一致可合并
- [ ] 展示差异字段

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

