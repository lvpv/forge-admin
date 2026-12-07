# 模型设计

**ID**: `DESIGNER.lowcode.model`
**源码**: LowcodeModelDesigner.vue；ModelFieldTable.vue；ModelFieldPropertyPanel.vue；LowcodeErDiagram.vue；LowcodeModelImportModal.vue
**模式/壳**: DESIGNER.lowcode · model/

## 1. 信息架构与结构树
字段表 + 属性面板 + ER 图 + 导入。

## 2. 尺寸与样式 Token
表密度中高；属性侧栏。

## 3. 状态表
字段选中；导入中。

## 4. 交互步骤
加字段→配类型→看 ER→导入。

## 5. 子组件与数据依赖
FieldTypeSelect 等 shared。

## 6. 空态 / Loading / 错误
无字段。

## 7. 响应式与暗色
ER 可滚动画布。

## 8. 跨库复刻清单
- [ ] 类型选择清晰
