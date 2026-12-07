# TableBandsPanel

**ID**: `DESIGNER.print.panel.TableBandsPanel`
**源码**: `panels/TableBandsPanel.vue`
**模式/壳**: DESIGNER.print · 右栏属性

## 1. 信息架构与结构树

```text
TableBandsPanel
├─ 列标题 / 表头行编辑
├─ 选中 band cell：kind header|footer|subtotal
│  row 号（footer=-1）· cell 索引
└─ 合并/合计文案与绑定
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| band 选中 | 结构对象描述 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 列标题 | Input | — | 列 |
| header/footer/subtotal 单元格 | 编辑器 | kind+row+cell | 选中 band |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无表 | 不显示 | — |
| 选中 band | 右侧编辑 | store |

## 5. 交互步骤

1. 选 band 格 → 改内容即时 patch。

## 6. 子组件与数据依赖

文档注释：Selected band cell shape。

## 7. 空态 / Loading / 错误

未选 band：列标题列表。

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

