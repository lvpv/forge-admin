# 低代码页面挂件属性面板

**ID**: `DESIGNER.lowcode.block-panels`
**源码**: `components/lowcode-builder/page/*PropertyPanel*.vue` 等

## 索引

| 面板 | 用途 | 深稿 |
|------|------|------|
| ListPageBlockPropertyPanel | 列表块总属性分发 | [panel](./panel-ListPageBlockPropertyPanel.md) |
| ListPagePropertyPropsTabPart1 | Props 段 1 栅格 | [panel](./panel-ListPagePropertyPropsTabPart1.md) |
| ListPagePropertyPropsTabPart2 | Props 段 2 表/表格/工具栏 | [panel](./panel-ListPagePropertyPropsTabPart2.md) |
| ListPagePropertyPropsTabPart3 | Props 段 3 长尾块 | [panel](./panel-ListPagePropertyPropsTabPart3.md) |
| ListPagePropertyStyleTab | 样式 | [panel](./panel-ListPagePropertyStyleTab.md) |
| ListPagePropertyInteractionTab | 交互联动 | [panel](./panel-ListPagePropertyInteractionTab.md) |
| ListPagePropertyTreeModel | 树模型 | [panel](./panel-ListPagePropertyTreeModel.md) |
| CardPropertyPanel | 卡片容器 | [panel](./panel-CardPropertyPanel.md) |
| PanelBoxPropertyPanel | 面板容器 | [panel](./panel-PanelBoxPropertyPanel.md) |
| InfoPanelPropertyPanel | 信息面板 | [panel](./panel-InfoPanelPropertyPanel.md) |
| StatsStripPropertyPanel | 统计条 | [panel](./panel-StatsStripPropertyPanel.md) |
| QuickEntryPropertyPanel | 快捷入口 | [panel](./panel-QuickEntryPropertyPanel.md) |
| WelcomeBannerPropertyPanel | 欢迎横幅 | [panel](./panel-WelcomeBannerPropertyPanel.md) |
| NoticeBoardPropertyPanel | 公告板 | [panel](./panel-NoticeBoardPropertyPanel.md) |
| TopRankingPropertyPanel | 排行 | [panel](./panel-TopRankingPropertyPanel.md) |
| PageChartPropertyPanel | 图表 | [panel](./panel-PageChartPropertyPanel.md) |
| WorkflowTaskListPropertyPanel | 流程任务列表 | [panel](./panel-WorkflowTaskListPropertyPanel.md) |
| ComponentPropertyPanel | 通用组件 | [panel](./panel-ComponentPropertyPanel.md) |
| FieldConfigDrawer | 字段配置抽屉 | [panel](./panel-FieldConfigDrawer.md) |

## 共性交互

- 字段配置：**摘要行 + 设置浮层**（拖拽手柄、类型图标、显隐），见 preferences §4。
- 改属性即时入宿主 schema / history。
- 无选中统一空态文案。

## 跨库复刻

先 Card/PanelBox/Stats/QuickEntry，再 List Props 三段与 FieldConfigDrawer。

## 写入与空态（补）

| 项 | 约定 |
|----|------|
| 即时性 | 改 props 立即反映画布 |
| 单一写入 | emit patch，禁止面板私自改 layout 根 |
| 无选中 | 统一占位文案 |
| FieldConfigDrawer | 摘要行 + 浮层字段行（手柄/类型图标/显隐） |

## 复杂 Props 阅读顺序

Part1 栅格 → Part2 表/表格/工具栏 → Part3 长尾 → Style → Interaction → TreeModel。
