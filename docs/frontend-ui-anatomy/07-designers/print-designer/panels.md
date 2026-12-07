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
