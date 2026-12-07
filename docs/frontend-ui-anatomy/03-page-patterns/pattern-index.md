# 页面模式目录

**ID 前缀**: `PATTERN.*`

按「页面怎么摆」检索：先选模式，再落到 [组件卷](../04-components/index.md) 与具体 [页面索引](../06-pages/index.md)。

| ID | 名称 | 适用场景 | 文档 |
|----|------|----------|------|
| `PATTERN.aicrud-workbench` | AiCrud 工作台 | 搜索 + 工具栏 + 表/卡 + 表单弹窗的标准 CRUD | [aicrud-workbench.md](./aicrud-workbench.md) |
| `PATTERN.master-detail` | 主从工作台 | 左树/对象区决定右侧列表或详情 | [master-detail.md](./master-detail.md) |
| `PATTERN.three-column` | 树 + 列表 + 详情 | 菜单/资源等多级导航与独立滚动边界 | [three-column.md](./three-column.md) |
| `PATTERN.card-asset-grid` | 资产卡片网格 | 流程模型、模板、应用入口等可浏览资产 | [card-asset-grid.md](./card-asset-grid.md) |
| `PATTERN.task-card-list` | 流程任务卡片列表 | 待办/已办/我发起/抄送等任务卡 | [task-card-list.md](./task-card-list.md) |
| `PATTERN.tabs-workbench` | 页签工作台 | 同一主对象下切换多个从属工作区 | [tabs-workbench.md](./tabs-workbench.md) |
| `PATTERN.dashboard-metrics` | 指标仪表盘 | 首页欢迎区、系统概览、统计入口 | [dashboard-metrics.md](./dashboard-metrics.md) |
| `PATTERN.designer-shell` | 全屏设计器壳 | 流程/表单/低代码/打印等 `layout: empty` | [designer-shell.md](./designer-shell.md) |
| `PATTERN.auth-empty-shell` | 鉴权与空壳页 | 登录、OAuth 回调、403/404 | [auth-empty-shell.md](./auth-empty-shell.md) |
| `PATTERN.task-card-list` | 流程任务卡片列表 | 待办/已办/抄送/发起 + workspace | [task-card-list.md](./task-card-list.md) |
| `PATTERN.portal-runtime` | 应用门户运行 | application-portal / runtime | 见 [06-pages/app-center](../06-pages/app-center.md) |

## 选用建议

```mermaid
flowchart TD
  A[需要管理什么?] --> B{是否全屏设计器或登录?}
  B -->|是| C[designer-shell / auth-empty-shell]
  B -->|否| D{左侧对象决定右侧?}
  D -->|是| E{右侧是否多工作区?}
  E -->|页签切换| F[master-detail + tabs-workbench]
  E -->|树列表详情| G[three-column]
  E -->|单表 CRUD| H[master-detail + aicrud-workbench]
  D -->|否| I{列表形态?}
  I -->|资产卡片| J[card-asset-grid]
  I -->|流程待办卡| M[task-card-list]
  I -->|指标概览| K[dashboard-metrics]
  I -->|标准表| L[aicrud-workbench]
```

## 跨模式共性

- 页面级边距由 Layout / `SystemPageLayout` 管；业务模式内部不再叠外层白卡或大 padding（见 `DESIGN.md` §3）。
- 可滚动 Flex/Grid 子区必须 `min-height: 0`，真正滚动的节点声明 `overflow: auto`。
- 操作贴近对象：树操作在树、行操作在行、页面级才进顶栏（见 [toolbar-and-ops](../05-interactions/toolbar-and-ops.md)）。
