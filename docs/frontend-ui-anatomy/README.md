# Forge Admin 前端 UI 解剖

面向「用另一套组件库复刻 Forge Admin 管理端观感与交互」的完整解剖文档。描述以**可迁移的结构 / Token / 交互**为主，并附 Forge 源码锚点。

## 你能用它做什么

1. 在自己的项目里定义同等主题规范（色板、间距、圆角、动效、亮暗色）。
2. 实现可切换的多种壳层布局（侧栏、顶栏、工作台、浮岛等）。
3. 按页面名或组件名检索配方，例如「用户管理左侧组织树」「应用中心应用列表」「图标选择器」。
4. 把若干模式 + 组件拼成完整业务页。

## 阅读路径

```text
主题 Token → 壳层布局 → 页面模式 → 组件配方 → 具体页面/深稿 → 设计器面板 → 拼装菜谱
```

| 顺序 | 分卷 | 说明 |
|------|------|------|
| 0 | [总览](./00-overview/project-map.md) / [拼装指南](./00-overview/assembly-guide.md) | 地图与用法 |
| 1 | [主题](./01-theme/design-tokens.md) | Token、运行时、外观、Uno/图标 |
| 2 | [壳层布局](./02-shell-layouts/catalog.md) | 12 种可切换壳 + 公共 Chrome |
| 3 | [页面模式](./03-page-patterns/pattern-index.md) | MasterDetail、AiCrud、卡片网格… |
| 4 | [组件](./04-components/index.md) · [深稿 deep/](./04-components/deep/master-detail-workspace.md) | 工作台、表单表、选择器、模板；公共/表单写透 |
| 5 | [交互](./05-interactions/toolbar-and-ops.md) | 工具栏、加载空态、动效、响应式 |
| 6 | [页面索引](./06-pages/index.md) | 按域检索约 143 个可路由页；写透见下表 |
| 7 | [低代码](./07-designers/lowcode-builder.md) · [表单](./07-designers/form-designer.md) · [审批流](./07-designers/flow-designer.md) · [打印](./07-designers/print-designer.md) · [业务过程](./07-designers/business-process-designer.md) | 设计器解剖（含 DESIGN §11）；面板级深稿在子目录 |
| 8 | [菜谱索引](./08-recipes/index.md) · [cookbook](./08-recipes/cookbook.md) | 高频拼装场景 |
| 9 | [布局总表](./09-catalogs/layout-taxonomy.md) · [交互](./09-catalogs/interaction-taxonomy.md) · [样式](./09-catalogs/style-taxonomy.md) · [深稿模板](./09-catalogs/deep-template.md) | 布局/交互/样式量化 + 写透章节约定 |

组件深稿入口见 [04-components/index](./04-components/index.md)「深稿」列（MasterDetail、PremiumTree、AiCrud、IconSelector、Flow 任务等）。

### 页面与设计器写透深稿

按 [deep-template](./09-catalogs/deep-template.md) 展开（信息架构 / Token / 状态 / 交互 / 复刻清单）：

| 域 | 目录 |
|----|------|
| 应用中心各路由页 | [06-pages/app-center/](./06-pages/app-center/README.md) |
| 流程各路由页 | [06-pages/flow/](./06-pages/flow/README.md) |
| 登录·首页·打印·工作台·消息·数据 | [06-pages/misc-detail/](./06-pages/misc-detail/README.md) |
| 流程设计器画布/节点/面板 | [07-designers/flow-designer/](./07-designers/flow-designer/README.md) |
| 打印设计器壳/画布/面板 | [07-designers/print-designer/](./07-designers/print-designer/README.md) |
| 低代码构建器与挂件属性 | [07-designers/lowcode-builder/](./07-designers/lowcode-builder/README.md) |
## 配方 ID 约定

| 前缀 | 含义 | 示例 |
|------|------|------|
| `THEME.*` | 主题/Token | `THEME.token.primary` |
| `SHELL.*` | 壳层布局 | `SHELL.business-workbench` |
| `PATTERN.*` | 页面模式 | `PATTERN.master-detail` |
| `COMP.*` | 组件 | `COMP.icon-selector` |
| `PAGE.*` | 具体页面 | `PAGE.system.user` |
| `DESIGNER.*` | 设计器 | `DESIGNER.flow` |
| `RECIPE.*` | 拼装菜谱 | `RECIPE.user-org-tree` |

## 写法约定

- **结构 / 间距 / 状态 / 交互 / 动效**用尺寸与 Token 描述，不绑死 Naive UI API。
- 每条配方附 **Forge 源码路径**与关键 props/插槽，便于对照。
- 页面条目含：模式 ID、组件清单、交互要点、换库时的可替换边界。
- `settings.js` 中的 `dropdown-menu` **有配置无名落地目录**，选择器会过滤；文档不伪造成可切换布局。

## 相关材料

- [`forge-admin-ui/DESIGN.md`](../../forge-admin-ui/DESIGN.md) — 设计与公共组件约束
- [`forge-admin-ui/docs/THEME_CONFIG.md`](../../forge-admin-ui/docs/THEME_CONFIG.md) — 主题配置说明
- [`docs/统一组件物料清单.md`](../统一组件物料清单.md) — 低代码物料全集
- [官方文档 · 快速开始](http://www.dlforgelab.com/forge-docs/start/)
