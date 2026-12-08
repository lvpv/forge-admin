# 流程属性面板索引

**ID**: `DESIGNER.flow.panels`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/`
**调度**: `config-renderer-map.js` → `NodeConfigDrawer`

## 1. 信息架构与结构树

```text
NodeConfigDrawer / FlowPropertyPanelShell
├─ 顶：节点类型图标色 + 「{类型}节点」+ 节点名 + 关
├─ 中：按 nodeType 渲染 Config*
│     approver：四 segment Tab 聚合子面板
└─ 底：取消 / 保存（emit patch）
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 抽屉宽 | 默认 400；`min(400, max(320, vw-16))` |
| 段间距 | 8–12px；section-title 分隔 |
| Approver Tabs | segment 胶囊主题色 |

## 3. 面板文件

| 文件 | 用途 / UI | 适用 |
|------|-----------|------|
| [NodeConfigDrawer](./panel-NodeConfigDrawer.md) | 抽屉壳 + draft + 保存 | 所有可配节点 |
| [BasicConfig](./panel-BasicConfig.md) | 名称/描述 | 通用（approver 内嵌） |
| [StartConfig](./panel-StartConfig.md) | 发起人只读说明 | `start` |
| [EndConfig](./panel-EndConfig.md) | normal/terminate | `end` |
| [ApproverConfig](./panel-ApproverConfig.md) | 审批四 Tab 聚合 | `approver` |
| [ApproverAssigneeForm](./panel-ApproverAssigneeForm.md) | 审批人/候选 | `approver` |
| [ApprovalDutyConfig](./panel-ApprovalDutyConfig.md) | 职责与要点 | `approver` |
| [MultiInstanceConfig](./panel-MultiInstanceConfig.md) | 会签 | `approver`（条件显隐） |
| [PermissionConfig](./panel-PermissionConfig.md) | 7 操作开关 | `approver` |
| [FormPermissionConfig](./panel-FormPermissionConfig.md) | 字段权限矩阵 | `approver` |
| [CarbonCopyConfig](./panel-CarbonCopyConfig.md) | 抄送 | `carbonCopy` |
| [ConditionConfig](./panel-ConditionConfig.md) | 分支条件 | `condition/parallel/inclusive` |
| [OverdueReminderConfig](./panel-OverdueReminderConfig.md) | 逾期提醒 | 审批扩展 |
| [ListenerConfig](./panel-ListenerConfig.md) | 监听器 | 扩展 |
| [ScriptConfig](./panel-ScriptConfig.md) | 脚本任务 | `script` |
| [ServiceConfig](./panel-ServiceConfig.md) | 服务任务 | `service` |
| [SubProcessConfig](./panel-SubProcessConfig.md) | 子流程开关 | `subProcess` |
| [CallActivityConfig](./panel-CallActivityConfig.md) | 调用活动 | `callActivity` |
| [AdvancedConfig](./panel-AdvancedConfig.md) | rawXml | `advanced` |
| [PrintTemplatePolicyConfig](./panel-PrintTemplatePolicyConfig.md) | 打印策略 | 审批表单 Tab |
| [ApprovalNodeMergeModal](./panel-ApprovalNodeMergeModal.md) | 合并审批 Modal | 画布 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| draft 编辑 | 抽屉内已改、画布未变 | 子面板 patch |
| 已保存 | 抽屉关；卡片摘要刷新 | 保存 |
| readonly | 无底栏 | 查看器 |

## 5. 交互步骤

1. 打开抽屉深拷贝 node。
2. 改配置只动 draft / edge Map。
3. 保存提交；取消丢弃。
4. 条件/审批：业务控件优先，表达式进高级。

## 6. 子组件与数据依赖

`CONFIG_RENDERER_MAP`；`formAssetOptions` / `formFieldCatalog`；`focusEdgeId`。

## 7. 空态 / Loading / 错误

无节点：壳 empty「请先选择一个节点。」

## 8. 响应式与暗色

宽随视口收缩；token 色。

## 9. 跨库复刻清单

- [ ] 先 Drawer + Start/Approver/Condition
- [ ] draft 保存语义
- [ ] 业务文案 > 表达式

## 10. 调度速查

```text
start→StartConfig  end→EndConfig  approver→ApproverConfig
carbonCopy→CarbonCopyConfig
condition|parallel|inclusive→ConditionConfig
service→ServiceConfig  script→ScriptConfig
subProcess→SubProcessConfig  callActivity→CallActivityConfig
advanced→AdvancedConfig
```
