# 设计器核心面板

**ID**: `DESIGNER.lowcode.core-panel`
**源码**: SpecPropertyPanel.vue；UnifiedComponentPalette.vue；PropertyGroupCollapse.vue；DesignerGridRenderer.vue；DesignerNodeOverlay.vue
**模式/壳**: DESIGNER.lowcode · designer-core/

## 1. 信息架构与结构树
统一物料板 + 规范属性面板（分组折叠）+ 栅格渲染与节点覆盖层（选中/拖拽反馈）。

## 2. 尺寸与样式 Token
分组折叠；拖拽镜像/幽灵/落点（偏好 §4）。

## 3. 状态表
拖中/选中 overlay。

## 4. 交互步骤
从 Palette 拖到画布→属性编辑。

## 5. 子组件与数据依赖
dnd/；spec/。

## 6. 空态 / Loading / 错误
属性无选中占位。

## 7. 响应式与暗色
面板可关。

## 8. 跨库复刻清单
- [ ] hover 可拖反馈明显
