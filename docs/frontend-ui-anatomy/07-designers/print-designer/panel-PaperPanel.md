# PaperPanel

**ID**: `DESIGNER.print.panel.PaperPanel`
**源码**: `panels/PaperPanel.vue`；`paperPanelModel.js`
**模式/壳**: DESIGNER.print · 右栏属性

## 1. 信息架构与结构树

```text
PaperPanel（常挂左/右纸张区或无选中）
├─ 纸张与页边距：尺寸预设 / 宽高 / 方向 / 连续纸 / marginMm
├─ 每页重复（页眉页脚类开关，视实现）
├─ 水印：启用 · 内容 · 密度 · 字体字号色 · 透明度
├─ 套打底图：FileUpload + 透明度/旋转/是否打印
└─ 标签拼版 tiling：行列/间隙/大纸尺寸/填满
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 分组 h3 | 11–12px secondary |
| mm 选择 | printMmOptions 预设 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 纸张宽高 mm | Select/预设钮 | A4 等；setPaperSize | 始终 |
| 方向 | Select PORTRAIT|LANDSCAPE | PORTRAIT；切换 clamp | 始终 |
| 连续纸 | Switch→kind CONTINUOUS/SHEET | SHEET | 始终 |
| 页边距 top/right/bottom/left | Select mm | 纸张默认 | 始终 |
| 水印启用 | Switch | enabled!==false | 水印区 |
| 水印内容/密度/样式 | Input/Select/Color | DEFAULT_WATERMARK_STYLE | 启用时 |
| 套打底图 fileId | FileUpload | 无则 delete designBackground | 套打区 |
| 拼版 enabled/columns/rows/gap… | Switch+Number | 默认 2×5 gap2 | tiling |
| 导出文件名模式 | 组合字段 | parseExportFileNameParts | 导出区 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 改方向/边距 | clampDocumentToPaper | execute |
| 关拼版 | delete tiling | enabled=false |
| 关底图 | delete designBackground | 清空 file |

## 5. 交互步骤

1. 改纸张 → store.execute 写 doc.paper。
2. 水印/底图/拼版分 patch。
3. 导出文件名可插字段。

## 6. 子组件与数据依赖

catalog 供导出名字段；FileUpload；WATERMARK_DENSITY_OPTIONS。

## 7. 空态 / Loading / 错误

无 catalog：导出名 hint 标明默认。

## 8. 响应式与暗色

右栏可关；表单项 `size=small`；暗色用 `--text-*` / `--border-light`；ColorPicker 值文字常隐藏（CSS）。

## 9. 跨库复刻清单

- [ ] 按元素 type / surface.kind 显隐
- [ ] 改属性即时入 print store history
- [ ] 无选中不误展示元素专属项

## 与 store / history

- 使用 `usePrintDesignerStore`（Pinia）。
- 属性修改多走 `store.patchSelected` / `patchSurface` / `execute(doc=>…)`，**即时写入并进 history**（与流程抽屉 draft 不同）。
- `canManage=false` 时控件禁用或隐藏写入口。
- 无选中：部分 Tab 退回纸张/区块几何或占位 tip。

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

