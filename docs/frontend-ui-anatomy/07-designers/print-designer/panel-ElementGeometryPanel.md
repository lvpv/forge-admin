# ElementGeometryPanel

**ID**: `DESIGNER.print.panel.ElementGeometryPanel`
**源码**: `panels/ElementGeometryPanel.vue`
**模式/壳**: DESIGNER.print · 右栏属性

## 1. 信息架构与结构树

```text
ElementGeometryPanel
├─ 标题：选中 N 个元素 | 当前区块
├─ 单选元素：xMm yMm widthMm heightMm（NSelect mm 预设）
├─ 多选：对齐工具条 + 水平/垂直分布
├─ PAGE_BREAK：说明文案
└─ 无选中+表面：区块高度 / 后间距 / 与下一区块同页
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 对齐钮 | 24×24；r3；hover 主色边 |
| commandbar | 边框 light；r6；gap 3 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 横坐标/纵坐标 mm | NSelect | 元素当前值；locked 禁用 | 单选 activeElement |
| 宽度/高度 mm | NSelect size 预设 | 同上 | 单选 |
| 对齐 6 向 | icon button | — | selectedIds>1 |
| 等距分布 | icon button | 需 ≥3 | 多选 |
| 区块高度 mm | NSelect | surface.heightMm | FIXED 表面且无选中 |
| 后间距 mm | NSelect | gapAfterMm||0 | 表面 |
| 与下一区块同页 | Switch | keepWithNext | 表面 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| locked | 几何禁用 | element.locked |
| hasLockedSelection | 对齐禁用 | 多选含锁 |
| PAGE_BREAK | 仅帮助文案 | kind |

## 5. 交互步骤

1. 拖画布改几何或面板改 mm → patchSelected。
2. 多选点对齐 → alignSelection / distributeSelection。

## 6. 子组件与数据依赖

PRINT_MM_PRESETS；Ionicons 分布图标。

## 7. 空态 / Loading / 错误

无选中无表面：标题「当前区块」可空内容。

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

