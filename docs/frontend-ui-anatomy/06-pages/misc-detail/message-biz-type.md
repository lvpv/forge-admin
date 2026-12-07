# 消息业务类型

**ID**: `PAGE.message.biz_type`
**源码**: forge-admin-ui/src/views/message/biz-type.vue
**模式/壳**: PATTERN.master-detail · 用户壳

## 1. 信息架构与结构树
MasterDetailWorkspace persist-key，aside≈260：类型树/列表 + 右表；IconSelector。

## 2. 尺寸与样式 Token
aside 260；连体拖拽宽。

## 3. 状态表
选中类型过滤右侧。

## 4. 交互步骤
选类型→维护。

## 5. 子组件与数据依赖
IconSelector、MasterDetailWorkspace。

## 6. 空态 / Loading / 错误
无类型。

## 7. 响应式与暗色
窄屏堆叠。

## 8. 跨库复刻清单
- [ ] PATTERN.master-detail
