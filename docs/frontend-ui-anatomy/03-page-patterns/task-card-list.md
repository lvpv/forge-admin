# 模式：流程任务卡片列表

**ID**: `PATTERN.task-card-list`  
**源码**: `components/flow/FlowTaskCardList.vue`、`FlowTaskDetailShell.vue`、`FlowTaskBusinessSummary.vue`、`FlowPrintAction.vue` 等  
**页面**: `PAGE.flow.todo|done|started|cc`；`workspace/*` 包装同一套

## 结构

```text
可选 WorkspaceSummaryMetrics 统计条
过滤/搜索工具条
FlowTaskCardList（卡片流或紧凑列表）
└─ 点击 → Drawer/Shell：FlowTaskDetailShell
   ├─ 业务摘要 / 只读表单 FlowReadonlyFormPanel
   ├─ 流程图 DingFlowViewer / 节点状态
   └─ 操作：同意/驳回/转交/打印…
```

## 视觉与交互

- 控制台密度；卡或行展示标题、发起人、时间、状态 Tag
- 操作文字链或按钮贴任务对象；批量谨慎
- 详情抽屉内滚动，列表区独立滚动
- 打印走 `FlowPrintAction` / 业务打印按钮

## 跨库复刻

统计条 + 卡片列表 + 详情抽屉三件套；审批动作与只读表单 Provider 对接业务编码。
