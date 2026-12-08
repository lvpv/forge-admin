# ElementOptionsPanel

**ID**: `DESIGNER.print.panel.ElementOptionsPanel`
**源码**: `panels/ElementOptionsPanel.vue`
**模式/壳**: DESIGNER.print · 右栏属性

## 1. 信息架构与结构树

```text
ElementOptionsPanel（高级 Tab）
├─ 锁定位置与操作 Switch
├─ 旋转角度 InputNumber -180..180 step15
├─ 镜像 水平/垂直 Button
├─ [IMAGE] 图片适配 contain/cover/fill/scale-down
├─ [BARCODE] 条码制式 + 显示下方编码
├─ [QRCODE] 显示下方内容
└─ [PAGE_NUMBER] 页码格式 CURRENT | CURRENT_TOTAL
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 按钮 tiny | 镜像切换 primary |
| muted 注 | 右键亦可 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 锁定 | Switch | toggleSelectionLock | 有元素 |
| 旋转角度 | InputNumber | 0；locked 禁用 | 有元素 |
| 镜像 | 双 Button | flipX/flipY | 有元素 |
| 图片适配 | Select | contain | IMAGE |
| 条码制式 | Select | CODE128 | BARCODE |
| 显示编码/内容 | Switch | 条码默认 true；码默认 false | BARCODE/QRCODE |
| 页码格式 | Select | CURRENT_TOTAL | PAGE_NUMBER |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| locked | 旋转镜像禁用 | — |
| 无元素 | 父 Tab tip | PropertyTabs |

## 5. 交互步骤

1. 改选项 patchSelected；锁定走 store.toggleSelectionLock。

## 6. 子组件与数据依赖

仅 activeElement。

## 7. 空态 / Loading / 错误

父级无元素不挂载。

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

