# 打印属性面板索引

**ID**: `DESIGNER.print.panels`
**源码**: `components/print/designer/panels/`

## 结构

```text
右栏
├─ （无选中偏纸张）PaperPanel
└─ PropertyTabsPanel
   ├─ 基础：按 type 组合 Table/Static/Descriptions/Binding + Geometry
   ├─ 样式 / 边框：TextPanel
   └─ 高级：ElementOptions
```

## 面板深稿

| 文件 | 用途 |
|------|------|
| [PropertyTabsPanel](./panel-PropertyTabsPanel.md) | Tab 调度与重置策略 |
| [PaperPanel](./panel-PaperPanel.md) | 纸张/水印/底图/拼版 |
| [ElementGeometryPanel](./panel-ElementGeometryPanel.md) | 几何与多选对齐 |
| [TextPanel](./panel-TextPanel.md) | 字体样式与边框 |
| [BindingPanel](./panel-BindingPanel.md) | 内容绑定 |
| [ElementOptionsPanel](./panel-ElementOptionsPanel.md) | 锁定旋转镜像类型项 |
| [DescriptionsPanel](./panel-DescriptionsPanel.md) | 描述列表 |
| [TablePanel](./panel-TablePanel.md) | 明细表 |
| [StaticTablePanel](./panel-StaticTablePanel.md) | 静态表 |
| [TableBandsPanel](./panel-TableBandsPanel.md) | 表头页脚 bands |

## 交互要点

- **即时入 store history**（无「面板保存」按钮）。
- 显隐看 `activeElement.type` / `activeSurface.kind` / `canManage`。

## 跨库复刻

先 Paper + Geometry + Text + Binding，再表与描述列表。

## 显隐矩阵（补）

| 选中 | 基础 Tab |
|------|----------|
| 无 | Paper / 表面几何 |
| TEXT 等 | Binding + Geometry |
| DESCRIPTIONS | Descriptions + Geometry |
| DATA_TABLE | Table + Geometry |
| STATIC_TABLE | StaticTable + Geometry |
| 任意元素 | 样式/边框 Text；高级 Options |

## 与流程面板差异

打印属性 **无「保存」按钮**，每次 patch 进 history；流程节点配置则 draft 后保存。
