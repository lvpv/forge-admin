# 我发起的

**ID**: `PAGE.flow.started`
**源码**:
- `forge-admin-ui/src/views/flow/started.vue`
- 样式：`started.css`
- `FlowTaskCardList`、`FlowTaskDetailShell`、`DingFlowViewer`、`FlowPrintAction`、`UserSelectPicker`、`WorkspaceSummaryMetrics`
**模式/壳**: `PATTERN.task-card-list` · 用户壳

## 1. 信息架构与结构树

```text
.flow-page
├─ loadError alert + 重试
├─ WorkspaceSummaryMetrics compact emphasis-key=started
└─ FlowTaskCardList selectable=false
   title=我发起的 · icon-preset=started
   empty=暂无发起的流程
   status-title=当前节点状态 · node-title=当前任务 · user-title=处理人
   #filters：分类 · 节点状态 · 重置
   #batch-actions：hint「N 审批中」（非批按钮）
   #status pill · #node 默认「已结束」文案兜底
   #actions：进度 · more
└─ FlowTaskDetailShell fullscreen :busy=withdrawLoading
   toolbar：FlowPrintAction scene=FLOW_STARTED（withdraw/sign 时 disabled）
   基本信息（当前任务/状态/分类/处理人头像/发起时间）
   [canReassign] 更换审批人区：改派 · 动态加签 · 动态减签
   [signRelations] 加签记录 list + tag
   collapse 流程图 Viewer
   （撤办等操作条以实现为准）
   弹层：选人改派 / 加签减签表单（UserSelectPicker）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页/卡表 | 同任务域 `.flow-page` | started.css 补丁 |
| 审批中 hint | `.task-list-hint.pending` + schedule 图标 | |
| 详情壳 | 标准 shell / fullscreen token | |
| 警告操作区 | `.approval-warning-section` | 改派提示文案 |
| 改派/加签钮 | primary secondary / warning secondary / tertiary | |
| 加签列表 | n-list bordered；右 tag small | |
| 打印 | scene=`FLOW_STARTED` | busy 时 disabled |
| ≤760 | started.css media 折行 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loadError | 顶 alert | |
| 审批中计数 | batch 区 hint | pendingCount |
| 节点状态 pill | getStatusTagClass/Text/Icon | |
| 流程结束 | 副标题「流程已结束」；节点「已结束」 | 无当前任务名 |
| 可改派 | 显示更换审批人区 | canReassign |
| 加签记录 | list；有效/已撤回 tag | signRelations |
| 撤办/加签 loading | shell busy；打印 disabled | withdrawLoading/signLoading |
| 无图 | empty | |

## 4. 交互步骤

1. 进入：统计 started + 我发起列表。
2. 筛分类/状态；看「N 审批中」hint。
3. 「进度」开壳；查看基本信息与图。
4. 若可改派：选新审批人；或动态加/减签（填模式/原因）。
5. 查看加签记录状态；必要时撤办（以实现按钮为准）。
6. 打印 FLOW_STARTED；busy 时禁用。
7. 关闭壳；无多选批处理。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `WorkspaceSummaryMetrics` | emphasis-key=started |
| `FlowTaskCardList` | 不可选；进度入口 |
| `FlowTaskDetailShell` | busy；subtitle 当前任务 |
| `FlowPrintAction` | FLOW_STARTED |
| `DingFlowViewer` | processInstanceId |
| `UserSelectPicker` / Modal | 改派与加签选人 |
| `UserAvatar` | 处理人 |
| 字典 | 节点状态、`flow_task_sign_mode`、`flow_task_sign_relation_status` |

字段：`status/assigneeName/createTime/processInstanceId`；加签 `signMode/reason/status/targetUserId`。

## 6. 空态 / Loading / 错误

- empty「暂无发起的流程」。
- loadError + 重试；详情内请求错误 toast。
- 无加签记录则整区不渲染。
- 图 empty。

## 7. 响应式与暗色

- started.css `max-width:760` 折行。
- 暗色：warning 区与 list 边变量。
- 壳全屏策略同待办/已办。

## 8. 跨库复刻清单

- [ ] 发起人视角：进度只读主路径 + 条件化改派/加签
- [ ] 批区只放「审批中」hint，不放批同意
- [ ] Print scene 与 done/todo 区分；busy 禁用打印
- [ ] 加签记录与字典状态展示
- [ ] 可替换：选人；不可丢：canReassign 条件区
### 实现备注
- `pendingCount` 只做提示，不进入多选批处理。
- 改派区文案明确「发起人可改派」，与待办转办权限不同。
- Print 在 withdraw/sign loading 时 disabled，防并发。
- 节点展示 `getTaskDisplayName(row, '已结束')` 兜底。
- subtitle 无任务名时用「流程已结束」，避免空副标题。
- 加签/减签按钮与改派并置，权限均受 `canReassign` 区控制。
- started.css 与 todo.css 分离，避免抄送/已办误引入快批样式。

## 与待办/已办对照

| 点 | 我发起的 |
|----|----------|
| 列表主 CTA | 「进度」 |
| 批区 | 仅「N 审批中」hint |
| 特有能力 | 改派 / 动态加签减签 / 加签记录 |
| Print scene | FLOW_STARTED（busy 禁用） |
