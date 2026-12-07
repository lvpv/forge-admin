# 业务报表看板

**ID**: `PAGE.app_center.stats_dashboard`
**源码**:
- `forge-admin-ui/src/views/app-center/stats-dashboard.vue`
- `forge-admin-ui/src/views/app-center/components/BusinessMetricPanel.vue`
- `forge-admin-ui/src/views/app-center/shared-center.css`
**模式/壳**: `PATTERN.custom` · 用户壳

## 1. 信息架构与结构树

```text
.center-shell
├─ header
│  ├─ 返回（有 suiteCode → /suite/:code，否则 /app-center）· 刷新（无选中禁用）
│  ├─ h1「业务报表看板」
│  └─ 说明：数量/阶段/金额/流程结果/新增趋势
├─ section.stats-toolbar (pad 12, r8, mb 16)
│  └─ n-space
│     ├─ 业务应用 select 宽 280（filterable）
│     ├─ 趋势周期 select 宽 120（day/week/month）
│     └─ n-tag 当前对象名（有 selectedObject 时）
└─ n-spin
   ├─ BusinessMetricPanel（已选 configKey）
   │  ├─ metric-cards：COUNT/SUM
   │  ├─ metric-section：GROUP 表
   │  └─ metric-section：TREND 条形
   └─ n-empty「请选择一个业务应用查看统计」
```

滚动：整页壳滚动；指标区无独立定高。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| toolbar | pad 12；边 1px；圆角 8；mb 16 | `--bg-primary` / `--border-light` |
| 应用 select | 280px | |
| 周期 select | 120px | |
| metric-cards | `auto-fit minmax(180px,1fr)`；gap 12 | |
| metric-card | pad 14；r8；标签 12；值 24/700 | |
| section 头 h3 | 15px | |
| 字段 chip | pad `2px 8px`；r4 | `--bg-tertiary` |
| trend-row | `96px 1fr 64px`；轨高 18；r4 | 轨底 `--bg-tertiary`；条 `#2563eb` |
| 空条最小宽 | max(2%, 比例) | `barWidth` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 未选应用 | empty 引导 | `selectedConfig` 空 |
| loading | spin | `businessStatsMetrics` |
| 对象 Tag | 显示 objectName/code | 选中应用映射对象 |
| 刷新禁用 | secondary disabled | 无 selectedConfig |
| 金额单位「分」 | 格式化为 CNY | `unit==='分'` |
| 无指标 | panel 内「暂无可统计字段」 | metrics=[] |
| query 同步 | watch `configKey` | 路由变化重载 |

## 4. 交互步骤

1. 挂载：`businessAppList(status=1, suiteCode?)` + `businessObjectList`；解析 `configKey`/`objectCode` 或默认第一项。
2. 切换应用 → 更新 objectCode → `loadData`。
3. `loadSelectedFields` 后按字段名启发式选 status/stage/amount；请求 `metricTypes: OVERVIEW,TREND,FLOW_RESULT,(SUM)`，`period`，`days:30`。
4. 切 day/week/month 重载；刷新按钮同。
5. 返回：带 `suiteCode` 回套件详情，否则应用中心。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `BusinessMetricPanel` | props `metrics`；拆 COUNT/SUM、GROUP、TREND |
| 路由 query | `configKey` `objectCode` `suiteCode` |

API：`businessAppList` / `businessObjectList` / `businessObjectFields` / `businessStatsMetrics`。

## 6. 空态 / Loading / 错误

- 未选：页级 empty；已选无数据：分组/趋势各自 empty；metrics 空：暂无可统计字段。
- 指标请求 catch → metrics=[]（静默空）。
- 字段加载失败 console.warn，用默认指标。

## 7. 响应式与暗色

- 工具栏 space wrap；metric-cards auto-fit。
- 暗色表面变量；趋势条字面蓝在暗底仍对比足够。

## 8. 跨库复刻清单

- [ ] 应用+周期工具条驱动指标面板
- [ ] COUNT/SUM 卡 + GROUP 表 + TREND 条，同一 metric 契约
- [ ] suiteCode 回退路径
- [ ] 可换图表库；不可丢字段启发式与 period 语义
- [ ] 非营销 KPI 墙：边框表面即可
## 附录 · 指标查询启发式

`pickField` 先按 fieldCode 归一化（去下划线、小写）匹配候选，再按中文 label 包含匹配：

| 角色 | code 候选 | label 候选 |
|------|-----------|------------|
| status | documentStatus/approvalStatus/status/state | 状态 |
| stage | stage/opportunityStage/salesStage | 阶段 |
| amount | expectedAmount/amount/totalAmount/contractAmount | 金额/费用/价格 |

`BusinessMetricPanel` 金额 `unit==='分'` 时按分转元显示 CNY。趋势条最小宽度 2%，避免 0 值不可见。
## 验收检查点

- [ ] 无选中 empty；有选中出 MetricPanel
- [ ] 周期切换重载
- [ ] suiteCode 返回套件详情
- [ ] 金额分转元格式
- [ ] 趋势条非空最小 2% 宽
- [ ] 刷新在未选中时 disabled
## 相关深稿

- [suite](./suite.md)
- [engines](./engines.md)

复刻顺序建议：先对齐信息架构与滚动容器，再落 Token 表，最后替换控件库。
## BusinessMetricPanel 契约

| metricType | UI |
|------------|-----|
| COUNT / SUM | metric-cards 大数字 |
| GROUP | n-data-table 分组/数量 |
| TREND | trend-row 条形 |

父页负责选应用与 period；子面板纯展示。字段加载失败时仍请求默认指标，不打断工具栏。
