# 我发起的

**ID**: `PAGE.flow.started`
**源码**: forge-admin-ui/src/views/flow/started.vue
**模式/壳**: PATTERN.task-card-list · 用户壳

## 1. 信息架构与结构树
统计条 + 卡列表；详情含流程图、打印、转交 UserSelectPicker 等。

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| 统计条 | WorkspaceSummaryMetrics compact |
| 任务卡列表 | FlowTaskCardList |
| 状态 pill | task-status-pill |
| 详情 | 抽屉 FlowTaskDetailShell |

## 3. 状态表
流程进行中/结束。

## 4. 交互步骤
查看我发起→详情→必要时催办/撤销（以页内操作为准）。

## 5. 子组件与数据依赖
DingFlowViewer、FlowPrintAction、UserSelectPicker。

## 6. 空态 / Loading / 错误
列表 empty-text；顶部 loadError alert + 重试；loading 列表内。

## 7. 响应式与暗色
统计条换行；抽屉占满小屏。

## 8. 跨库复刻清单
- [ ] 发起人视角操作与待办区分
