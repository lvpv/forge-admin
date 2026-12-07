# 待办

**ID**: `PAGE.flow.todo`
**源码**: forge-admin-ui/src/views/flow/todo.vue；FlowTaskCardList；WorkspaceSummaryMetrics
**模式/壳**: PATTERN.task-card-list · 用户壳

## 1. 信息架构与结构树
```text
flow-page
├─ [error] n-alert
├─ WorkspaceSummaryMetrics compact emphasis=todo
└─ FlowTaskCardList
   ├─ 搜索 + 分类树选 + 状态 + 重置
   ├─ 批量：驳回/同意 + 紧急数提示
   └─ 行：状态/标题/节点/处理人/摘要/操作 → 抽屉详情
```

## 2. 尺寸与样式 Token
| 元素 | 值 |
|------|----|
| 统计条 | WorkspaceSummaryMetrics compact |
| 任务卡列表 | FlowTaskCardList |
| 状态 pill | task-status-pill |
| 详情 | 抽屉 FlowTaskDetailShell |

## 3. 状态表
| pending/active | 状态 pill |
| 多选 | batch-actions |
| urgentCount | 警告 hint |

## 4. 交互步骤
1. 看统计。2. 筛选搜索。3. 行点击开抽屉审批。4. 批量同意/驳回。

## 5. 子组件与数据依赖
FlowTaskBusinessSummary；快批 Modal；分类树。

## 6. 空态 / Loading / 错误
列表 empty-text；顶部 loadError alert + 重试；loading 列表内。

## 7. 响应式与暗色
统计条换行；抽屉占满小屏。

## 8. 跨库复刻清单
- [ ] 统计条+卡+抽屉三件套
- [ ] RECIPE.flow-todo-cards
