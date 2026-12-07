# 流程监控

**ID**: `PAGE.flow.monitor`
**源码**:
- `forge-admin-ui/src/views/flow/monitor.vue`
- 样式：`forge-admin-ui/src/views/flow/flowMonitor.css`
- 逻辑：`composables/useFlowMonitor.js`（及 part1/part2）
- 详情壳：`FlowTaskDetailShell`；图：`DingFlowViewer`；只读表单：`FlowReadonlyFormPanel`；选人：`UserSelectModal`
**模式/壳**: `PATTERN.custom`（监控 KPI + 工作台表 + 图表视图）· 用户壳

## 1. 信息架构与结构树

```text
.flow-monitor-page
  padding 12 10 14；gap 14；radius 16；height 100%
├─ [可选] n-alert.monitor-alert warning（statistics.degraded）
├─ header.monitor-page-header
│   .header-copy：h2 + 说明 p
│   nav.header-tabs pill：监控 | 分析 | 统计（is-active）
│   .header-range：周期 select(110) + 日期范围 min(260,100%)
├─ section.monitor-kpi（4 卡）
│   运行中 / 待办 / 已完成 / 超时(可点筛选 overdue，is-action)
├─ v-show activeView==='monitor' .flow-workbench
│   .panel-toolbar：名称200 · 发起人130 · 状态130 · 范围240 · 查询/重置/错误日志…
│   .table-region：dataError alert · monitor-table flex
│   行操作：详情 / 流程图 / …
├─ .monitor-charts（analysis|stats 时拉高）
│   .chart-panel 趋势 · .chart-panel 分布（is-primary 随视图）
挂载层：
├─ drawer 900「流程错误日志」+ 筛选 + 表
├─ modal 800 错误详情（含 stack NCode max-h 300）
├─ modal 450 确认重试
├─ modal 90%/max1200 流程图 DingFlowViewer
└─ FlowTaskDetailShell 实例详情（基本信息网格 + 只读表单等）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页背景氛围 | pad `12px 10px 14px`；圆角 16；gap 14 | `--fm-card-border` mix |
| 标题 | 22px / 1.25；说明 12px | `.header-copy` |
| Tab 胶囊 | pad 4；圆 999；项 min-h 34；pad 0 16；字 13 | `.header-tabs/tab` |
| 周期/日期 | 110 / min(260,100%) | |
| KPI 卡 | min-h 88；pad `16 18`；圆 16；gap 12 | 四 theme-* |
| KPI 图标 | 44 圆；字 18 | 各 theme 色底 |
| KPI 数字 | 28px strong；label 12 | |
| 超时卡交互 | hover/active 红混边；可作筛选 | `theme-timeout is-action` |
| 工作台 | min-h 360；圆 18；边 fm-card | |
| 工具栏 | pad `14 16 12` | 筛宽见上 |
| 图表面板 | 高 300（主视图）/ 拉高 360+；圆 18 | `.chart-panel` |
| 图容器 | min-h 240 / 320 | |
| 行链按钮 | h 28；字 13；icon 16；radius 4 | `.monitor-row-link-action` |
| 错误抽屉 | width 900 | |
| 详情/图/重试弹 | 800 / 90% max1200 / 450 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 统计降级 | 顶 warning alert | `statistics.degraded` |
| 视图 monitor/analysis/stats | tabs is-active；charts 布局变 | `activeView` |
| 超时筛选 | KPI 卡 `is-active`；列表 overdue | 点超时卡 |
| 列表错误 | table 区 error alert | `dataError` |
| 实例状态 | DictTag / status class | 行渲染 |
| 错误日志抽屉 | 900 开 | 工具栏入口 |
| 重试确认 | 450 弹 | 日志行操作 |
| 流程图 | 大弹 Viewer | 行「流程图」 |
| 详情壳 | FlowTaskDetailShell | 行详情 |

## 4. 交互步骤

1. 进入：拉统计 KPI + 默认监控列表；可选周期/日期。
2. 切 Tab「分析/统计」：突出对应 chart-panel，升高 charts 区。
3. 点「超时」KPI：写入 overdue 筛选并刷表；再点可按实现取消（见 composable）。
4. 工具栏筛名称/发起人(UserSelect)/状态/时间 → 查询；重置清空。
5. 行开详情壳看实例字段与只读表单；或开流程图。
6. 「错误日志」抽屉筛选/翻页 → 详情看堆栈 → 确认重试。
7. 关闭：抽屉/弹/壳各自 v-model；无整页脏检查。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| `useFlowMonitor*` | 统计、列表、图表 option、错误日志、重试 |
| `FlowTaskDetailShell` | 实例详情；`status-class` |
| `DingFlowViewer` | 实例图 |
| `FlowReadonlyFormPanel` | 详情内表单 |
| `UserAvatar` / `UserSelectModal` | 发起人展示与筛选 |
| `DictTag` | 状态等 |

影响 UI：`running/pending/done/timeout` 计数；实例 `processName/status/startUser/startTime`；错误 `stackTrace`。

## 6. 空态 / Loading / 错误

- 统计降级与列表 `dataError` 分行提示，可重试。
- 表 loading 走 composable；图表无数据时 ECharts 空（以实现为准）。
- 错误详情缺堆栈显示「无」。
- 禁止用整页遮罩挡 KPI。

## 7. 响应式与暗色

- `flowMonitor.css` 含多段 `@media` 收紧 header/KPI/图表列（复刻时对照源码断点）。
- 卡片边 `--fm-card-border` 为浅色混色；暗色需覆写为深底混边（源码若已有 `.dark` 跟随）。
- Tab 胶囊与 KPI 圆角 16/18 偏「监控仪表」密度，与 AiCrud 细边框工作台有意区分。

## 8. 跨库复刻清单

- [ ] 三视图 Tab + 四 KPI（超时可筛）+ 监控表 + 双图
- [ ] 错误日志抽屉与堆栈详情、重试确认链
- [ ] 详情壳与流程图大弹复用任务域组件
- [ ] 降级 alert 与列表 error 文案分离
- [ ] 可替换：图表库；不可丢：超时 KPI 与列表联动
- KPI 超时卡用 `button.kpi-card`，其余为 `article`，复刻时保留可点击语义。
- 分析/统计视图通过 `monitor-charts.is-analysis|is-stats` 拉高，不只是隐藏表。
- 行操作 class 前缀 `monitor-row-`，避免与待办 `task-row-` 样式串扰。
- 错误堆栈 `NCode` `max-height:300px; overflow:auto`，防长栈撑破弹层。
- 确认重试弹宽 450，低于详情 800，降低误触面积。
- 流程图弹 `width:90%; max-width:1200px`，与版本详情图 460 高策略不同。
- header 文案与 KPI 数字来自同一 statistics 载荷，降级时数字可能为占位。
