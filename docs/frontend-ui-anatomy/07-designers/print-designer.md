# 设计器：打印

**ID**: `DESIGNER.print`  
**源码**: `components/print/`  
**页**: `views/print/designer.vue`、`preview.vue`、`index.vue`（PrintCenterWorkspace）  

**写透分册**：[print-designer/](./print-designer/README.md) — [壳](./print-designer/shell.md) · [画布](./print-designer/canvas.md) · [属性面板](./print-designer/panels.md)

## 1. 模块

| 路径 | 职责 |
|------|------|
| `designer/` | PrintDesigner 画布、标尺、小地图、元素库、属性 Tabs、表格/静态表设计 |
| `renderers/` | Text/Image/Table/Qrcode/Barcode/Html/Shape/Descriptions… |
| `runtime/` | PrintPreview、BusinessPrintButton、TemplatePicker |
| `center/` | 打印中心工作台、数据源 |
| `management/` | 模板列表/版本/绑定 |
| `engine/` `protocol/` | 渲染与协议 |

## 2. 设计器结构

```text
工具条 PrintDesignerToolbar
左：ElementPalette + FieldTree/FieldPicker + SectionList
中：PrintCanvas + Ruler + SelectionOverlay + MiniMap
右：PaperPanel / PropertyTabs（基础·样式·边框·高级）
```

## 3. 尺寸与交互要点

| 项 | 约定 |
|----|------|
| 坐标 | **mm** 为真源 |
| 属性写入 | `patchSelected` / `execute` **即时 history** |
| Tab 重置 | 仅 selection identity 变化回「基础」 |
| 表 | DATA_TABLE 绑集合；STATIC_TABLE 单元格编辑；Bands 表头页脚 |
| 套打 | designBackground + Calibration |
| 拼版 | paper.tiling 行列间隙 |

## 4. 元素 type → 面板

见各 `panel-*.md`；调度在 PropertyTabsPanel。无选中偏 Paper/表面几何。

## 5. 状态表

| 状态 | 行为 |
|------|------|
| canManage=false | 禁写 |
| locked 元素 | 禁几何与高级变换 |
| catalog 缺字段 | Binding 报错引导用明细表 |

## 6. 中心页

模板 / 数据源 / 绑定分 Tab；非营销卡片风。

## 7. 空态 / 错误

空白纸引导；`store.error` 展示目录问题。

## 8. 响应式与暗色

缩放+小地图可藏；token 色；ColorPicker 值文字常隐藏。

## 9. 跨库复刻

先定分页与元素协议，再可视化；业务模块经 PrintBusinessDataProvider SPI 供数；前端 `BusinessPrintButton`。

右侧逐文件：[panels.md](./print-designer/panels.md)。

## 10. 阅读顺序

shell → canvas → PropertyTabsPanel → Paper/Text/Binding → Table*。
