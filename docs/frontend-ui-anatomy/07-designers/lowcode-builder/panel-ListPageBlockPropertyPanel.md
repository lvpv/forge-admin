# ListPageBlockPropertyPanel

**ID**: `DESIGNER.lowcode.panel.ListPageBlockPropertyPanel`
**源码**: forge-admin-ui/src/components/lowcode-builder/page/ListPageBlockPropertyPanel.vue
**模式/壳**: DESIGNER.lowcode · 右栏/抽屉

## 1. 信息架构与结构树
列表块总属性（含 Props 多 Part / Style / Interaction / TreeModel）

## 2. 尺寸与样式 Token
属性表单项限宽；分组折叠；字段行含拖拽手柄。

## 3. 状态表
绑定字段变更；校验。

## 4. 交互步骤
选中画布块→改属性→写回 schema。

## 5. 子组件与数据依赖
对应 Block 组件；page-schema 字段。

## 6. 空态 / Loading / 错误
未选中不显示或禁用。

## 7. 响应式与暗色
抽屉全屏小屏。

## 8. 跨库复刻清单
- [ ] 与 Block 运行时 props 对齐
