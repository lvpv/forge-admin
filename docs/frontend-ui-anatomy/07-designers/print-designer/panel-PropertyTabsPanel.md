# PropertyTabsPanel

**ID**: `DESIGNER.print.panel.PropertyTabsPanel`
**源码**: `panels/PropertyTabsPanel.vue`
**模式/壳**: DESIGNER.print · 右栏属性

## 1. 信息架构与结构树

```text
PropertyTabsPanel
└─ NTabs line small（基础 | 样式 | 边框 | 高级）
   ├─ basic：StaticTable | Descriptions | Table | Binding* | ElementGeometry
   ├─ style：TextPanel mode=style
   ├─ border：TextPanel mode=border
   └─ advanced：ElementOptions 或 tip
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| Tab 字 | 12px/600；pad 4px 0 |
| pane pad-top | 4px |
| tab 重置 | 仅 selection identity 变时回 basic |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 基础 | Tab | 默认选中 | 始终 |
| 样式/边框 | Tab | — | 始终 |
| 高级 | Tab | 无元素且非表时可 disabled | !hasElement && !isTable → disabled |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 选中变化 | tab 重置为 basic | surfaceId|elementId|type watch |
| style patch | 不重置 tab | 避免改色丢页签 |
| isStaticTable | 基础页渲染 StaticTablePanel | type |
| isDescriptions | DescriptionsPanel | type |
| isTable | TablePanel；Binding 对静态表关闭 | TABLE/DATA_TABLE |

## 5. 交互步骤

1. 选中元素 → 默认基础 Tab。
2. 按 type 组合子面板。
3. 切样式/边框共用 TextPanel 不同 mode。
4. 高级：锁定/旋转等；表提示回基础页。

## 6. 子组件与数据依赖

依赖 store.activeElement / activeSurface；子面板见各 panel-*.md。

## 7. 空态 / Loading / 错误

无选中：几何可显示区块；高级 tip「选中画布元素后…」。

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

