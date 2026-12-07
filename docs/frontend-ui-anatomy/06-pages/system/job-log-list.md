# 任务日志

**ID**: `PAGE.system.job_log_list`
**源码**:
- `forge-admin-ui/src/views/system/job-log-list.vue`
**模式/壳**: `PATTERN.custom`；可独立路由，也可嵌入 `job-config`「运行日志」Modal

## 1. 信息架构与结构树

```text
.job-log-list
├─ section.overview-strip（仅 props.jobConfigId 时）
│   └─ Spin：任务名/分组 · 最近状态 DictTag · 下次执行 · 连续失败(is-risk)
│       · 最近 5 次状态 Tags
└─ section.records-panel
    ├─ header.log-toolbar
    │   ├─ filters：任务名/分组（无 jobConfigId 时）· 状态 · 来源 · 时间范围
    │   └─ 重置 · 查询 · 导出(canExport)
    └─ 日志表 + 分页/详情（见源码后续）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| overview 指标 | `.overview-metric`；风险 `is-risk` | |
| 过滤控件 | `.filter-control` 多类名 | task/group/select/time |
| DictTag | size small | 状态/最近执行 |
| 嵌入 Modal | 由 job-config `.job-log-modal` 承载 | mask-closable=false |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 有/无任务上下文 | 显隐 overview；过滤字段集不同 | `jobConfigId` prop |
| overviewLoading | 小 Spin | 拉概览 |
| 连续失败>0 | metric is-risk | overview |
| 尚未执行 | strong 文案 | last status null |
| exportLoading | 导出钮 loading | 导出 |
| 表 loading | 记录区 | 查询 |

## 4. 交互步骤

1. 独立页：按名称/分组/状态/来源/时间查；可导出。
2. 嵌入：固定任务 overview + 过滤（无名称分组）→ 查日志。
3. 重置清空条件；Enter 在名称/分组触发搜索。
4. 行详情/重跑等以源码行操作为准。

## 5. 子组件与数据依赖

- `DictTag` + Naive 过滤控件。
- props：`jobConfigId`/`jobName`；overview 与 page list API。
- UI：`status`/`triggerType`/`nextFireTime`/`consecutiveFailures`/`recentExecutions`。

## 6. 空态 / Loading / 错误

表空；overview 缺省「尚未执行」；导出/查询错误 message。

## 7. 响应式与暗色

工具条换行；嵌入窄 Modal 时过滤折行；token 色。

## 8. 跨库复刻清单

- [ ] 可选 overview 条 + 过滤工具栏
- [ ] 独立/嵌入双模式（jobConfigId）
- [ ] 连续失败风险态与最近 5 次 Tags
