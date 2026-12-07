# 流程属性面板索引

**ID**: `DESIGNER.flow.panels`  
**源码**: `forge-admin-ui/src/components/flow-designer/panel/`  
**调度**: `config-renderer-map.js` → `NodeConfigDrawer`

## 结构

```text
NodeConfigDrawer / FlowPropertyPanelShell
├─ 顶：节点类型图标色 + 名称 + 关闭
├─ 中：按 nodeType 渲染 Config*
│     审批：内嵌 Assignee / MultiInstance / Permission / FormPermission / Overdue / Print…
└─ 底：取消 / 保存（emit patch）
```

## 面板文件

| 文件 | 用途 / UI | 适用 |
|------|-----------|------|
| [NodeConfigDrawer](./panel-NodeConfigDrawer.md) | 抽屉壳：宽默认 400（min 320, ≤vw-16）；draft 深拷贝；底取消/保存；调度 CONFIG_RENDERER_MAP。 | `所有可配节点` |
| [BasicConfig](./panel-BasicConfig.md) | 节点名称等基础字段；审批人场景可内嵌到审批设置。 | `通用` |
| [StartConfig](./panel-StartConfig.md) | 发起人节点：表单资产、权限入口等。 | `start` |
| [EndConfig](./panel-EndConfig.md) | 结束节点说明/收尾配置。 | `end` |
| [ApproverConfig](./panel-ApproverConfig.md) | 审批人主面板：汇总审批人/多人/权限等子块。 | `approver` |
| [ApproverAssigneeForm](./panel-ApproverAssigneeForm.md) | 审批人指派表单（人/角色/岗位/表达式高级）。 | `approver` |
| [ApprovalDutyConfig](./panel-ApprovalDutyConfig.md) | 审批职责/岗位相关。 | `approver` |
| [MultiInstanceConfig](./panel-MultiInstanceConfig.md) | 会签/或签多人配置，业务文案优先。 | `approver` |
| [PermissionConfig](./panel-PermissionConfig.md) | 节点操作权限。 | `approver 等` |
| [FormPermissionConfig](./panel-FormPermissionConfig.md) | 字段可见/可编辑权限矩阵。 | `approver/start` |
| [CarbonCopyConfig](./panel-CarbonCopyConfig.md) | 抄送人配置。 | `carbonCopy` |
| [ConditionConfig](./panel-ConditionConfig.md) | 分支列表与条件；parallel/inclusive 仅列表；业务选择优先于裸 SpEL。 | `condition/parallel/inclusive` |
| [OverdueReminderConfig](./panel-OverdueReminderConfig.md) | 逾期提醒。 | `审批类` |
| [ListenerConfig](./panel-ListenerConfig.md) | 执行监听（偏开发）。 | `高级` |
| [ScriptConfig](./panel-ScriptConfig.md) | 脚本任务。 | `script` |
| [ServiceConfig](./panel-ServiceConfig.md) | 服务任务。 | `service` |
| [SubProcessConfig](./panel-SubProcessConfig.md) | 子流程。 | `subProcess` |
| [CallActivityConfig](./panel-CallActivityConfig.md) | 调用活动。 | `callActivity` |
| [AdvancedConfig](./panel-AdvancedConfig.md) | 高级节点兜底配置。 | `advanced` |
| [PrintTemplatePolicyConfig](./panel-PrintTemplatePolicyConfig.md) | 节点打印模板策略。 | `审批等` |
| [ApprovalNodeMergeModal](./panel-ApprovalNodeMergeModal.md) | 合并审批节点 Modal。 | `画布操作` |

## 交互要点

- 修改在 draft，保存才写回 `useFlowDesigner.updateNode`。
- 条件/审批默认业务控件；表达式进「高级」。
- 从分支标签进入可 `focusEdgeId`。

## 跨库复刻

先做 Drawer 壳 + Start/Approver/Condition 三块，再补服务/脚本。
