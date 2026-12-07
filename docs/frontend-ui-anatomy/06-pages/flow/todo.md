# 待办

**ID**: `PAGE.flow.todo`
**源码**:
- `forge-admin-ui/src/views/flow/todo.vue`
- 样式：`todo.css`（页）+ `FlowTaskDetailShell.css`（详情）
- 组合：`composables/useFlowTodo.js`（part1/part2）
- 列表：`FlowTaskCardList`；摘要：`WorkspaceSummaryMetrics`；短语：`FlowCommentPhraseInput`
**模式/壳**: `PATTERN.task-card-list` · 用户壳；菜谱 `RECIPE.flow-todo-cards`

## 1. 信息架构与结构树

```text
.flow-page (pad 8; gap 8; height 100%)
├─ n-alert error（loadError）+「重试」
├─ WorkspaceSummaryMetrics.compact emphasis-key=todo
└─ FlowTaskCardList
   title=我的待办任务 · icon-preset=todo · selectable
   search 任务名称或编号 · empty=暂无待办任务 · user-title=当前处理人
   #filters：分类 TreeSelect(132) · 状态 select(132) · 重置
   #batch-actions：驳回 · 同意 ·「N 紧急」hint
   #status：task-status-pill pending|active
   #title/#node/#user（处理人+申请人+创建时间）/#summary BusinessSummary
   #actions：同意 · 驳回 · 审批 · [签收?] · more
挂载：
├─ 快批 Modal → .quick-action-panel min(420,100vw-32)
│   头(同意/驳回色) · FlowCommentPhraseInput · 批量跳过提示 · 失败 alert · 取消/提交
├─ 驳回节点 Modal 480：选择已审批节点 → 确认驳回
├─ FlowTaskDetailShell fullscreen
│   基本信息网格 · 流程图 collapse · 审批表单(业务/动态) · 意见 · 操作条
│   转办 Modal 480 + UserSelect
└─ （签名/加签等以实现内嵌为准）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页容器 | pad 8；gap 8；满高 | `.flow-page` |
| 统计条 | WorkspaceSummaryMetrics compact | emphasis=todo |
| 分类/状态筛 | 宽 132 | `.category-select` |
| 状态 pill | pad `2 8`；圆 6；字 11 | pending/active 色类 |
| 快批面板 | `min(420px, 100vw-32)`；pad 12；圆 6；边 1 | `.quick-action-panel` |
| 快批标题/说明 | 14/22 · 12/18 | reject 标题变红 |
| 关闭钮 | 22×22；圆 4 | |
| 意见域 | textarea min-h 72；字 13/20 | deep n-input padding |
| 详情壳宽 | `min(1420px, 100vw-40)`；圆 12；头高 64 | FlowTaskDetailShell |
| 全屏态 | `100vw-24` × `100vh-24`；圆 0 | `fullscreen` |
| 详情主区 | pad `24 28 32`；记录列 pad `24 22 28` | |
| 字段网格/标签 | 见 shell CSS；头像 24 | approval-* |
| ≤760px | 页内控件折行（todo.css media） | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loadError | 顶 error alert + 重试 | 列表失败 |
| 未签收 | 行「签收」；status=0 且无 assignee | |
| pending/active | pill 类名切换 | `flow_todo_status` |
| 多选批处理 | 批驳回/同意按钮出现 | selectedTaskKeys |
| 紧急 | hint「N 紧急」 | urgentCount |
| 快批 loading | 禁遮罩关/禁 Esc；按钮 loading | quickActionLoading |
| 快批部分失败 | warning alert；按钮变「重试未处理」 | failedTargets |
| 需填表/签名 | 快批跳过并提示 | tip 文案 |
| 驳回选节点 | 480 弹；无选禁用确认 | return targets |
| 详情表单 loading | `.form-loading` | taskFormLoading |
| 转办 | 480；展示已选人 | showDelegateModal |

## 4. 交互步骤

1. 进入：统计条 + `loadData`；拉分类树与状态字典。
2. 搜索/分类/状态筛选；重置清空。
3. 行点开详情壳；或行内同意/驳回进快批面板（可带多选）。
4. 快批：选/填常用语 → 提交；失败条可改意见重试；需表单任务跳过。
5. 详情内完整审批：动态/业务表单、意见、同意/驳回/转办等操作条。
6. 驳回若需目标节点 → 选已审批节点确认。
7. 未签收任务可「签收」；更多进详情。
8. 关闭：快批关钮/取消；详情壳关；loading 中限制关闭。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `WorkspaceSummaryMetrics` | compact；emphasis-key=todo |
| `FlowTaskCardList` | 卡表、分页、多选、插槽 |
| `FlowTaskBusinessSummary` | 行摘要 |
| `FlowCommentPhraseInput` | 快批意见；scene APPROVE/REJECT |
| `FlowTaskDetailShell` | 全屏详情；records 审批记录 |
| `useFlowTodo*` | 列表、审批、签收、转办、表单装载 |
| `UserAvatar` / 选人 | 发起人与转办 |

关键字段：`status/assignee/priority/createTime/startUserName/processInstanceId` 等。

## 6. 空态 / Loading / 错误

- 列表 `empty-text=暂无待办任务`；loading 在 CardList。
- 顶栏 loadError + 重试；快批失败 warning。
- 详情表单空：`form-empty`；业务警告列表 `business-form-warnings`。
- 无整页全局遮罩刷列表。

## 7. 响应式与暗色

- 统计条与筛在窄屏换行；详情 fullscreen 近满屏。
- 快批宽 `min(420,100vw-32)`。
- 暗色：pill/panel 边走变量；shell 头底随主题（对照 CSS）。
- `prefers-reduced-motion` 若 shell/页有过渡则跟随（todo 快批无强动画）。

## 8. 跨库复刻清单

- [ ] 统计条 + 可多选卡表 + 快批面板 + 全屏详情壳四件套
- [ ] 快批跳过需填表/签名任务；部分失败可重试
- [ ] 签收入口仅未指派；紧急计数 hint
- [ ] 驳回目标节点选择与意见短语 scene 对齐
- [ ] 可替换：控件库；不可丢：RECIPE.flow-todo-cards 信息架构
### 实现备注
- 快批 `mask-closable`/`close-on-esc` 在 loading 时关闭，防误关丢意见。
- `FlowCommentPhraseInput` 支持 @submit 快捷提交，与按钮提交同路径。
- 详情业务表单与动态表单互斥分支由 `useBusinessManagedForm`/`useDynamicForm` 控制。
- 行内同意/驳回与批操作共用 `openQuickAction`，保证文案与跳过规则一致。

## 权限与跳过

- 快批对需填表/签名任务跳过，并在 tip 中明示，避免「点了同意却没动」。
- 详情内完整审批仍可处理被跳过的任务（表单区可写）。
