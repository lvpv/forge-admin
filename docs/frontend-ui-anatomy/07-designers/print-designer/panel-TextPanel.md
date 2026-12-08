# TextPanel（打印设计器 · 外观/边框）

**ID**: `DESIGNER.print.panel.TextPanel`  
**源码**: `forge-admin-ui/src/components/print/designer/panels/TextPanel.vue`  
**模式/壳**: `DESIGNER.print` 右栏属性区；可被 PropertyTabs 以 `mode=all|style|border` 嵌入

## 1. 信息架构与结构树

```text
section.designer-group? (v-if target || tableTarget)
├─ h3 标题（随 mode / 是否表格）
├─ [mode style + 表格]
│  ├─ tip 说明
│  ├─ h4 表头 → panel-grid：文字色/背景/字号/对齐/字重
│  ├─ h4 表体 → 文字色/背景/字号/对齐
│  ├─ h4 斑马纹?（仅 DATA_TABLE）：奇/偶行背景
│  └─ 透明度 Slider
├─ [mode style + 排版元素]
│  ├─ 字体 / 字号 / 行高
│  ├─ 水平·垂直对齐 / 字重 / 字形 / 装饰
│  ├─ 文字色 / 背景色
│  ├─ 数据格式?（有 binding 且非 HTML）
│  ├─ 文字溢出?（TEXT / surface TEXT）→ SHRINK 时最小字号
│  ├─ 透明度；NUMBER 时小数位
├─ [mode style + 非排版：矩形/椭圆等] 背景或线条色 + 透明度
└─ [mode border]
   └─ 边框色 / 粗细 mm / 样式；非表非线：圆角 mm、内边距 mm

p.muted.empty? 「选中元素后可编辑样式」
```

滚动：随右栏 PropertyTabs；本面板不自建滚动容器。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 空态/tip | margin `8px 4px`；字 11 | `.muted` |
| h4 | margin `10 0 6`；字 11/600 | `--text-secondary` |
| ColorPicker 值文案 | 隐藏 | `:deep(.n-color-picker__value){display:none}` |
| 透明度行 | flex；gap 10；pct 宽 40；字 12 | `--text-secondary` |
| 表单项 | `size=small` | 设计器密度 |
| 默认字号 | `10pt` | `printFontSizeOptions` |
| 默认行高 | `1.4`（1–4 step 0.1） | — |
| 表头默认底（数据表） | `#f1f5f9` | — |
| 偶数行默认底 | `#f8fafc` | — |
| 边框默认宽 | `0.15mm`（线元素取 min(w,h)） | `PRINT_MM_PRESETS.border` |
| 颜色写入 | `toPrintColor` | 协议层 |

`panel-grid`：右栏双列表单项网格（全局 designer 样式）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无 target | empty 文案 | 未选或类型不在 STYLE_TYPES |
| mode=style/border/all | 显隐排版 vs 边框块 | prop `mode` |
| DATA_TABLE / STATIC_TABLE / surface TABLE | 表头/表体(/斑马) UI | `isAnyTable` |
| 静态表选中格 | 边框 patch → `patchSelectedTableCellStyle` | `tableCellIds.length` |
| LINE | 标签变「线条色/粗细」；圆角/内边距隐藏 | `isLine` |
| textFit=SHRINK | 显示最小字号 | style |
| readonly | 由父禁操作（本面板无 canManage prop；外层禁用） | 设计器 canManage |

支持类型：`TEXT, PAGE_NUMBER, BARCODE, QRCODE, IMAGE, HTML, STATIC_TABLE, DATA_TABLE, RECTANGLE, ELLIPSE, LINE`。

## 4. 交互步骤

1. 选中元素/文本 surface/表 surface → `target`/`tableTarget` 计算。
2. 改字段 → `patch` / `patchTableBand` / `patchBorder` → `store.patchSelected` | `patchSurface` | `patchStaticTableBand` | `patchSelectedTableCellStyle`（入 history）。
3. 颜色经 `toPrintColor`；透明度 Slider 0–100 → 0–1 两位小数。
4. Tab 仅在选中 identity 变化时重置；style patch 不重置 Tab（父 PropertyTabs 约定）。

对齐枚举：左/中/右/两端；垂直 top/middle/bottom；装饰 none/underline/line-through/overline。  
格式：TEXT / MONEY / MONEY_UPPER / NUMBER / DATE / BOOLEAN。  
溢出：''报错 / CLIP / SHRINK / AUTO_HEIGHT。

## 5. 子组件与数据依赖

| 依赖 | 用途 |
|------|------|
| `usePrintDesignerStore` | activeElement / activeSurface / tableCellIds / activeTableCell |
| `PRINT_FONT_OPTIONS` / `printFontSizeOptions` / `printMmOptions` | 选项 |
| Naive | NColorPicker hex 无 alpha、NSelect、NSlider、NInputNumber、NFormItem |

Props：`mode` = `all|style|border`。

## 6. 空态 / Loading / 错误

无选中：`选中元素后可编辑样式`。无独立 loading。

## 7. 响应式与暗色

右栏可关；色走 picker；h4/empty 用 CSS 变量。窄抽屉下 `panel-grid` 可折单列（全局）。

## 8. 跨库复刻清单

- [ ] 必须：元素 vs 表头/表体/斑马 vs 单元格边框 三套 patch 路径
- [ ] 必须：mm 预设与 pt 字号选项同源
- [ ] 必须：mode 拆分供 Tab 复用同一面板
- [ ] 可换：ColorPicker / Slider 控件
- [ ] Never：把 style patch 做成「整页替换」导致 Tab 重置

## 11. canManage 与只读

- 宿主传入或 store 标记 `canManage=false` 时：所有写控件 disabled，拖拽落点关闭。
- 预览态可只读打开同一文档快照，不进 history。

## 12. 元素 type 显隐速查

| type / surface | 基础 Tab 主要面板 |
|----------------|-------------------|
| TEXT / 文本表面 | Binding + Geometry |
| IMAGE/HTML/条码/码/页码/形状 | Binding(视 binding) + Geometry；高级 Options |
| DESCRIPTIONS | DescriptionsPanel + Geometry |
| DATA_TABLE / TABLE 表面 | TablePanel（无 Binding）+ Geometry |
| STATIC_TABLE | StaticTablePanel + Geometry |
| PAGE_BREAK | Geometry 帮助文案 |
| 无选中 | Paper 或表面高度/间距 |

