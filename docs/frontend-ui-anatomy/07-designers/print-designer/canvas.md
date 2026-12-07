# 打印画布

**ID**: `DESIGNER.print.canvas`
**源码**: PrintCanvas.vue；PrintCanvasElement.vue；PrintRuler.vue；PrintSelectionOverlay.vue；PrintMiniMap.vue；PrintCanvasActionBar.vue；PrintDataTableDesigner / PrintStaticTableDesigner
**模式/壳**: DESIGNER.print · 中栏

## 1. 信息架构与结构树
纸面分页 + 元素层 + 选区手柄；表格进入 band/单元格编辑子设计器。

## 2. 尺寸与样式 Token
纸张尺寸来自 PaperPanel；缩放 fit（paperFit.js）。

## 3. 状态表
多选/单选；拖放 placement；resize。

## 4. 交互步骤
拖入→移动缩放→表编辑→键盘快捷键（usePrintKeyboard）。

## 5. 子组件与数据依赖
usePrintDrag/Resize；elementCatalog。

## 6. 空态 / Loading / 错误
空白页。

## 7. 响应式与暗色
缩放适配。

## 8. 跨库复刻清单
- [ ] 选区与属性联动
