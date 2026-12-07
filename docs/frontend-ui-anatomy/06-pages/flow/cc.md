# 抄送

**ID**: `PAGE.flow.cc`
**源码**: forge-admin-ui/src/views/flow/cc.vue
**模式/壳**: PATTERN.task-card-list · 用户壳

## 1. 信息架构与结构树
统计条 + FlowTaskCardList；详情 FlowBusinessForm / 摘要。

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| 统计条 | WorkspaceSummaryMetrics compact |
| 任务卡列表 | FlowTaskCardList |
| 状态 pill | task-status-pill |
| 详情 | 抽屉 FlowTaskDetailShell |

## 3. 状态表
已读/未读（若有）。

## 4. 交互步骤
浏览抄送→打开详情。

## 5. 子组件与数据依赖
FlowBusinessForm、FlowTaskBusinessSummary、UserAvatar。

## 6. 空态 / Loading / 错误
列表 empty-text；顶部 loadError alert + 重试；loading 列表内。

## 7. 响应式与暗色
统计条换行；抽屉占满小屏。

## 8. 跨库复刻清单
- [ ] 与待办列表密度一致
