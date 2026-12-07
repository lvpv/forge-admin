# 工作台首页

**ID**: `PAGE.workspace.summary`
**源码**: forge-admin-ui/src/views/workspace/summary.vue
**模式/壳**: PATTERN.custom · 用户壳（嵌于 workspace）

## 1. 信息架构与结构树
WorkspaceSummaryMetrics 聚合今日事项。
结构：在工作台 main 内渲染，无重复大顶栏。

## 2. 尺寸与样式 Token
与 flow 任务列表同密度时复用组件。

## 3. 状态表
loading/error 同任务页。

## 4. 交互步骤
从壳进入→处理任务。

## 5. 子组件与数据依赖
可能复用 FlowTaskCardList / 自研列表。

## 6. 空态 / Loading / 错误
各列表 empty。

## 7. 响应式与暗色
随壳。

## 8. 跨库复刻清单
- [ ] 不与 /flow/* 信息架构冲突
