# 审批流程设计器深稿目录

总述：[../flow-designer.md](../flow-designer.md)（`DESIGNER.flow`）。入口页深稿：[../../06-pages/flow/design.md](../../06-pages/flow/design.md)。

| 文件 | 范围 |
|------|------|
| [canvas](./canvas.md) | FlowCanvas、边层、工具条、添加按钮 |
| [nodes](./nodes.md) | NodeCard 与各类型节点视觉 |
| [panels](./panels.md) | NodeConfigDrawer + 各 Config 面板索引 |
| [shelf](./shelf.md) | NodeShelf 节点库 |
| `panel-*.md` | 单面板深稿（结构树 / 字段表 / 显隐 / draft 交互） |

## 源码锚点

- 根：`components/flow-designer/DingFlowDesigner.vue`
- 面板：`components/flow-designer/panel/`
- 调度：`panel/config-renderer-map.js`
- 入口：`views/flow/design.vue`

## 阅读顺序

1. 总述与 canvas → 理解自由画布与连线。
2. shelf + nodes → 物料与卡片密度。
3. panels 索引 → 按需下钻 `panel-*`。
4. Approver / Condition 为业务配置核心，优先对齐 preferences §6。
