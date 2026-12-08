# 会话分析

**ID**: `PAGE.ai.session`
**源码**: `forge-admin-ui/src/views/ai/session.vue`
**模式/壳**: `PATTERN.custom` · 用户壳（统计 + 表）

## 1. 信息架构与结构树

```text
.ai-session-page pad 24（外 6×8）
├─ .stats-grid 4 列 gap 20
│   .stat-card pad 24 · 图标盒 56 · 值 32 / 标题 14
├─ .trend-card 会话趋势 ECharts
├─ .trend-card 对话体验指标
│   .exp-metrics-grid + exp chart
└─ .session-table-card
   头：搜索 200 · 日期范围 · 刷新
   表：头像 24 · 列宽 110/70/90… · 操作
   详情弹 max 900 / 90vw
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 统计栅格 | `repeat(4,1fr)`；gap 20 | `.stats-grid` |
| 卡 pad | 24；图标 56；值 32 | `.stat-card` |
| 图 grid | left/right/bottom/top 50/50/60/60 | echarts |
| 搜 | width 200 | n-input |
| 头像 | 24 圆 | AuthImage |
| 详情 | maxWidth 900；width 90vw | modal |
| ≤ 断点 | 统计改 2/1 列（若 CSS 有） | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 统计刷新 | 数字 locale | API |
| 图空 | 空容器 | 无点 |
| 表加载 | table loading | 查询 |
| 详情 | 900 弹消息 | 行 |

## 4. 交互步骤

1. 进页拉 stats/趋势/体验/列表。
2. 搜用户或会话标题；日期过滤。
3. 打开会话详情只读。
4. 离页销毁 chart。

## 5. 子组件与数据依赖

ECharts；`AuthImage`；会话 API。影响 UI：`totalSessions/Messages/Token`、体验延迟指标。

## 6. 空态 / Loading / 错误

表空；图无数据；错误 toast。

## 7. 响应式与暗色

4→2→1 列；chart 主题色；暗色卡。

## 8. 跨库复刻清单

- [ ] 四统计 + 双趋势卡 + 表
- [ ] 头像 24 + 详情 900
- [ ] 销毁 ECharts


## 复刻备忘（AI 域）

1. 外框交给用户壳；勿自加整页白卡 padding。
2. 字典 DictTag；Logo/头像 AuthImage。
3. §2 宽度阶梯保持；暗色用页面 CSS 变量。
4. 空态给下一步 CTA；Loading 局部化。
5. 索引与路由名：[session](./session.md) ↔ `views/ai/session.vue`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

- 校对锚点：`session`。

