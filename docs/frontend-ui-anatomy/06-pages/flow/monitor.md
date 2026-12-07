# 流程监控

**ID**: `PAGE.flow.monitor`
**源码**: forge-admin-ui/src/views/flow/monitor.vue
**模式/壳**: PATTERN.custom · 用户壳

## 1. 信息架构与结构树
实例表/错误分页 + 任务管理；详情 FlowTaskDetailShell、DingFlowViewer、只读表单；转交 UserSelectModal。

## 2. 尺寸与样式 Token
表+抽屉；管理员操作区。

## 3. 状态表
实例运行/挂起/结束；错误列表。

## 4. 交互步骤
查实例→看详情/图→干预（跳转/转交等以权限为准）。

## 5. 子组件与数据依赖
DictTag、UserAvatar、UserSelectModal。

## 6. 空态 / Loading / 错误
无实例；错误分页空。

## 7. 响应式与暗色
多表 Tab 堆叠。

## 8. 跨库复刻清单
- [ ] 监控操作需权限校验展示
