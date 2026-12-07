# 打印设计器壳

**ID**: `DESIGNER.print.shell`
**源码**: PrintDesigner.vue；PrintDesignerToolbar.vue；PrintElementPalette.vue；PrintFieldTree / FieldPicker；PrintSectionList.vue
**模式/壳**: DESIGNER.print

## 1. 信息架构与结构树
```text
PrintDesignerToolbar
左：ElementPalette + FieldTree + SectionList（可折叠）
中：PrintCanvas + Ruler + SelectionOverlay + MiniMap + ActionBar
右：PaperPanel + PropertyTabsPanel（可折叠）
校准 PrintCalibration；预览 Modal
```

## 2. 尺寸与样式 Token
三栏设计器；≤900px 默认收左右。

## 3. 状态表
leftPanelOpen/rightPanelOpen；dirty；banner error/notice。

## 4. 交互步骤
拖元素→选中改属性→预览→保存/发布（页级）。

## 5. 子组件与数据依赖
printDesignerStore；draftStorage；history。

## 6. 空态 / Loading / 错误
无元素示意；无真实数据用 sample context。

## 7. 响应式与暗色
紧凑模式折叠侧栏。

## 8. 跨库复刻清单
- [ ] 协议/分页先定再可视化
