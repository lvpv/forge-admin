# 流程模板

**ID**: `PAGE.flow.template`
**源码**: forge-admin-ui/src/views/flow/template.vue
**模式/壳**: PATTERN.aicrud-workbench + PATTERN.designer-shell · 用户壳

## 1. 信息架构与结构树
模板列表 AiCrud；打开后嵌 DingFlowDesigner 设计（脏离开）。

## 2. 尺寸与样式 Token
列表标准；设计壳顶栏+画布。

## 3. 状态表
设计中 dirty。

## 4. 交互步骤
选模板→设计→保存。

## 5. 子组件与数据依赖
DictTag、SystemTableCell、ai-form、flow-designer。

## 6. 空态 / Loading / 错误
无模板。

## 7. 响应式与暗色
设计满屏优先。

## 8. 跨库复刻清单
- [ ] 与模型设计器视觉一致
