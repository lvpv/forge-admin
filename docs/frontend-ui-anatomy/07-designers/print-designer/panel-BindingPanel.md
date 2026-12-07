# BindingPanel

**ID**: `DESIGNER.print.panel.BindingPanel`
**源码**: `panels/BindingPanel.vue`；`PrintFieldPicker.vue`
**模式/壳**: DESIGNER.print · 右栏属性

## 1. 信息架构与结构树

```text
BindingPanel（target.binding 存在）
├─ 头：绑定字段 + tip（子表勿绑单文本）
├─ 内容来源：CONSTANT | FIELD | EXPRESSION | SYSTEM
├─ FIELD → PrintFieldPicker + 摘要
├─ CONSTANT → 文本/HTML 或图片 FileUpload
├─ EXPRESSION → 表达式 Input
└─ SYSTEM → path 如 system.generatedAt
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| binding-card | 分组卡片 |
| tip | 11–12px muted |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 内容来源 | NSelect | 切源时重置 value/path/expression | 有 binding |
| 绑定字段 | PrintFieldPicker | 主表/流程字段 | source=FIELD |
| 固定内容 | Input/Upload | HTML 默认 div；图为 fileId | CONSTANT |
| 表达式 | Input | 示例 MONEY(main.amount) | EXPRESSION |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无 FIELD 目录 | store.error 提示用明细表 | catalog 空 |
| IMAGE CONSTANT | FileUpload | type |
| 静态表 | PropertyTabs 不挂 Binding | !isStaticTable |

## 5. 交互步骤

1. 切换来源调用 source() 写默认。
2. 字段点选即时 patch binding。

## 6. 子组件与数据依赖

store.catalog；describeFieldPath。

## 7. 空态 / Loading / 错误

无 binding：整面板 v-if 隐藏。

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

