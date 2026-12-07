# AI 会话统计

**ID**: `PAGE.ai.session`  
**源码**: `forge-admin-ui/src/views/ai/session.vue`  
**模式/壳**: `PATTERN.custom` / dashboard-metrics · 用户壳  
**注意**：本页使用大圆角指标卡（r20）与页 pad 24，属于数据看板例外，**不要**套用系统 CRUD「禁白卡」到指标区；表格区同卡容器。

## 1. 信息架构与结构树

```text
.ai-session-page (padding:24)
├─ .stats-grid (4 列)
│  └─ .stat-card × N：56 图标梯度盒 + 数值 + 标题
├─ .trend-card：会话/消息趋势 ECharts
├─ （体验指标卡：首字延迟/总耗时等）
└─ .session-table-card
   ├─ .card-header + .search-bar（筛选宽约 200）
   ├─ 表格（头像 24 圆 / AuthImage）
   └─ 详情 modal maxWidth 900 / 90vw
```

滚动：页面级滚动（非整页定高控制台）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 24 | — |
| stats-grid | `repeat(4,1fr)` | 窄屏应折列（源码 media 若有） |
| stat-card | pad 24；圆角 **20** | hover 抬升 |
| 图标盒 | 56；圆角 16；`stat.gradient` | — |
| trend/table 卡 | 圆角 20；header pad `18 24`；body 24 | — |
| 图表容器 | 宽 100%；固定高（源码 `.chart-container`） | 线宽 2；area 0.1 |
| 头像列 | 24 圆；无图则字首梯度底 | AuthImage |
| 详情弹 | max 900；宽 90vw | — |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 统计加载 | 数值占位/刷新 | 进入页 |
| 筛会话 | 表格重载 | search-bar |
| 开详情 | modal | 行点击 |
| 主题色 | ECharts 跟主题 | theme.color[] |

## 4. 交互步骤

1. 拉汇总指标 + 趋势序列 + 会话分页。
2. 筛选/分页表格；点行看消息明细。
3. 图表随主题切换重绘。

## 5. 子组件与数据依赖

AuthImage；ECharts；会话/消息 API。列宽约 70–130 不等。

## 6. 空态 / Loading / 错误

表空；图空轴；错误 Message。

## 7. 响应式与暗色

4 列指标在中窄屏需降列；卡面随暗色变量（若未跟 token，复刻时改为 CSS 变量）。

## 8. 跨库复刻清单

- [ ] 必须：指标条 + 趋势图 + 会话表 + 详情弹
- [ ] 必须：头像列 Auth 图/字首
- [ ] 可换：图表库
- [ ] 标明：圆角 20 看板皮肤 ≠ 系统 CRUD 规范
