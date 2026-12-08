# 打印画布

**ID**: `DESIGNER.print.canvas`
**源码**: `PrintCanvas.vue`、`PrintCanvasElement.vue`、`PrintSelectionOverlay.vue`、`PrintRuler.vue`、`PrintMiniMap.vue`、`PrintCanvasActionBar.vue`、`PrintDataTableDesigner.vue`、`PrintStaticTableDesigner.vue`
**模式/壳**: DESIGNER.print · 中栏

## 1. 信息架构与结构树

```text
PrintCanvas
├─ 标尺 PrintRuler（上/左）
├─ 纸面（按 paper mm → px）
│  └─ 元素层 PrintCanvasElement*
├─ SelectionOverlay（手柄/多选框）
├─ ActionBar（对齐/层级/锁）
└─ MiniMap（缩略）
```

## 2. 尺寸与样式 Token

| 元素 | 值 |
|------|----|
| 坐标 | mm 逻辑；渲染按 DPI/缩放 |
| 选中手柄 | 小方点；主题色 |
| 标尺 | 次级字；刻度随 zoom |
| 对齐线 | 吸附辅助 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 拖入 | 幽灵/落点 | palette drop |
| 选中/多选 | overlay | click/框选 |
| locked | 禁拖 | element.locked |
| 表格编辑 | 内嵌 designer | DATA/STATIC_TABLE |

## 4. 交互步骤

1. 左侧拖元素到纸面。
2. 拖移/缩放；面板改 mm。
3. 表格进入 bands/单元格编辑。
4. 撤销重做走 store history。

## 5. 子组件与数据依赖

`usePrintDesignerStore` document.surfaces/elements；校准 `PrintCalibration`。

## 6. 空态 / Loading / 错误

空白纸 + 引导；catalog 错误写 store.error。

## 7. 响应式与暗色

缩放；小屏可藏小地图。

## 8. 跨库复刻清单

- [ ] mm 为真源
- [ ] 选中 overlay 与面板联动
- [ ] 表设计器内嵌而非另开无关联页

## 9. 与属性面板

选中 identity 变化重置 PropertyTabs 到「基础」；样式 patch 不重置。

## 10. 快捷操作

右键：复制、旋转、镜像、层级、锁定（与 ElementOptions 一致）。

## 11. 标尺与缩放

- 标尺单位 mm；zoom 变化时刻度重算。
- MiniMap 拖视口；ActionBar 提供对齐/层级快捷，与几何面板多选工具互补。

## 12. 表格内编辑

- DATA_TABLE：列与数据区可进 PrintDataTableDesigner。
- STATIC_TABLE：单元格选中态与 StaticTablePanel / 样式边框联动（选中格写 cell style）。
