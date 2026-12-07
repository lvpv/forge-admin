# 流程表单

**ID**: `PAGE.flow.form`
**源码**: forge-admin-ui/src/views/flow/form.vue + FlowFormCreateDesigner/Renderer
**模式/壳**: PATTERN.custom · 用户壳

## 1. 信息架构与结构树
流程表单资产列表 + 设计/渲染（FormCreate）。

## 2. 尺寸与样式 Token
列表+设计器嵌入。

## 3. 状态表
DictTag；设计脏。

## 4. 交互步骤
选表单→设计→保存→流程节点绑定 formKey。

## 5. 子组件与数据依赖
FlowFormCreateDesigner、FlowFormCreateRenderer、DictTag。

## 6. 空态 / Loading / 错误
无表单。

## 7. 响应式与暗色
设计器满高。

## 8. 跨库复刻清单
- [ ] 与节点表单权限字段目录对齐
