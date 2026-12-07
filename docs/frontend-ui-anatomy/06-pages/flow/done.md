# 已办

**ID**: `PAGE.flow.done`
**源码**: forge-admin-ui/src/views/flow/done.vue + FlowTaskDetailShell / DingFlowViewer / FlowPrintAction / SignatureImage
**模式/壳**: PATTERN.task-card-list · 用户壳

## 1. 信息架构与结构树
同待办骨架；详情侧重只读表单、流程图 DingFlowViewer、打印、签名图。

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| 统计条 | WorkspaceSummaryMetrics compact |
| 任务卡列表 | FlowTaskCardList |
| 状态 pill | task-status-pill |
| 详情 | 抽屉 FlowTaskDetailShell |

## 3. 状态表
已办终态 Tag；打印可用。

## 4. 交互步骤
筛选→打开详情→看流程/打印。

## 5. 子组件与数据依赖
FlowReadonlyFormPanel、FlowPrintAction、UserAvatar。

## 6. 空态 / Loading / 错误
列表 empty-text；顶部 loadError alert + 重试；loading 列表内。

## 7. 响应式与暗色
统计条换行；抽屉占满小屏。

## 8. 跨库复刻清单
- [ ] 只读详情与待办操作区差异明确
