# 统计看板

**ID**: `PAGE.app_center.stats_dashboard`
**源码**: forge-admin-ui/src/views/app-center/stats-dashboard.vue
**模式/壳**: PATTERN.custom / dashboard-metrics · 用户壳

## 1. 信息架构与结构树
应用中心统计：指标卡 + 图表区（引擎中心「报表」可链入）。

## 2. 尺寸与样式 Token
指标卡中性边框，忌营销彩条；见 PATTERN.dashboard-metrics。

## 3. 状态表
loading 骨架；无数据 empty。

## 4. 交互步骤
筛选时间/对象→读图。

## 5. 子组件与数据依赖
页内图表。

## 6. 空态 / Loading / 错误
无数据 IllustratedEmpty 类。

## 7. 响应式与暗色
栅格减列。

## 8. 跨库复刻清单
- [ ] 真实指标非虚假装饰
