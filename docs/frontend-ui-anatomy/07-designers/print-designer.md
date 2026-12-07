# 设计器：打印

**ID**: `DESIGNER.print`  
**源码**: `components/print/`  
**页**: `views/print/designer.vue`、`preview.vue`、`index.vue`（PrintCenterWorkspace）  

**写透分册**：[print-designer/](./print-designer/README.md) — [壳](./print-designer/shell.md) · [画布](./print-designer/canvas.md) · [属性面板](./print-designer/panels.md)

## 模块

| 路径 | 职责 |
|------|------|
| `designer/` | PrintDesigner 画布、标尺、小地图、元素库、属性 Tabs、表格/静态表设计 |
| `renderers/` | Text/Image/Table/Qrcode/Barcode/Html/Shape/Descriptions… |
| `runtime/` | PrintPreview、BusinessPrintButton、TemplatePicker |
| `center/` | 打印中心工作台、数据源 |
| `management/` | 模板列表/版本/绑定 |
| `engine/` `protocol/` | 渲染与协议 |

## 设计器结构

```text
工具条 PrintDesignerToolbar
左：ElementPalette + FieldTree/FieldPicker
中：PrintCanvas + Ruler + SelectionOverlay + MiniMap
右：PropertyTabs（纸张/几何/文本/表/绑定…）
```

## 交互

- 元素拖入、选中、几何编辑；表格 bands
- 校准 PrintCalibration；预览骨架 PrintPreviewSkeleton
- 主题变量可局部注入预览（`--primary-color` 等）

## 中心页

模板 / 数据源 / 绑定分 Tab；非营销卡片风。

## 跨库复刻

先定页面分页与元素协议，再做可视化；业务模块通过 PrintBusinessDataProvider SPI 供数（后端侧约定，前端按钮 `BusinessPrintButton`）。

右侧 `PaperPanel` / `TextPanel` / `BindingPanel` / `Table*` 等逐文件说明见 [print-designer/panels.md](./print-designer/panels.md)。
