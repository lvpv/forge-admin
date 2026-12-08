# ApproverAssigneeForm

**ID**: `DESIGNER.flow.panel.ApproverAssigneeForm`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/ApproverAssigneeForm.vue`
**模式/壳**: DESIGNER.flow · ApproverConfig「审批办理」

## 1. 信息架构与结构树

```text
ApproverAssigneeForm
├─ 审批类型 NRadio/分段：人工审批 | 候选人员 | 候选角色
├─ [assignee] 审批人 Select（发起人自选/发起人/上级/部门主管/HR/指定人员/SPEL）
│  ├─ custom → UserSelectPicker
│  └─ spel → SPEL 模板 Select（lazy 加载）
├─ [candidateUsers] 候选人员多选 UserSelectPicker
└─ [candidateGroups] 候选角色/用户组多选（角色+流程组合并）
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 选项带图标 | lucide:user / users / shield 等 |
| 表单项 | top label |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 审批类型 | 分段/Radio | 默认 `assignee` | 始终 |
| 审批人 | NSelect | 默认空；选项含 `${initiator}` 等 | taskType=assignee |
| 指定人员 | UserSelectPicker | 写 assigneeUserId + name | assignee=custom |
| SPEL 模板 | NSelect lazy | 写 spelTemplate + assigneeExpr | assignee=spel |
| 候选人员 | UserSelectPicker 多选 | [] | taskType=candidateUsers |
| 候选角色或用户组 | NSelect 多选 | 合并 role+flowGroup | taskType=candidateGroups |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| initiatorSelect | 可出会签 | assignee 值 |
| 角色加载中 | roleLoading | 首次切到 candidateGroups |
| SPEL 加载中 | spelLoading | 切到 spel |

## 5. 交互步骤

1. 改 taskType/assignee → 清无关字段（用户 ID / expr / 模板）。
2. 选人组件回写 id+显示名列表。
3. 即时 patch 到 draft（抽屉级仍待保存）。

## 6. 子组件与数据依赖

API：角色列表、流程用户组、SPEL 模板页。组件：`UserSelectPicker`。

## 7. 空态 / Loading / 错误

候选未选：保存前由业务校验提示。

## 8. 响应式与暗色

选择器全宽。

## 9. 跨库复刻清单

- [ ] 业务选项优先，SPEL 兜底
- [ ] 切换类型清理脏字段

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

