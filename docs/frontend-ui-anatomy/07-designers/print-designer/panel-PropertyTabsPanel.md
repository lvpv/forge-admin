# PropertyTabsPanel

**ID**: `DESIGNER.print.panel.PropertyTabsPanel`
**源码**: forge-admin-ui/src/components/print/designer/panels/PropertyTabsPanel.vue
**模式/壳**: DESIGNER.print · 右栏

## 1. 信息架构与结构树
属性 Tab 容器：basic / text / table / binding… 随选中类型显隐

## 2. 尺寸与样式 Token
表单项密度跟随设计器；Tab 切换不因 style patch 重置（仅选中 identity 变时重置）。

## 3. 状态表
无选中时部分 Tab 隐藏；只读 canManage=false。

## 4. 交互步骤
选元素→改属性即时入 store history。

## 5. 子组件与数据依赖
usePrintDesignerStore.activeElement / activeSurface。

## 6. 空态 / Loading / 错误
无选中显示纸张或占位。

## 7. 响应式与暗色
右栏可关。

## 8. 跨库复刻清单
- [ ] 与元素 type 显隐正确
