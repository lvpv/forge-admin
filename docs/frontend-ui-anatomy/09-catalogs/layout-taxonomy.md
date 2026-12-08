# 布局形态量化总表

**ID**: `CATALOG.layouts`  
本文回答「一共有多少种页面设计/布局实现方式」。换库复刻时先选形态 ID，再下钻页面/组件细稿。

## 1. 壳层布局（应用外框）— 12 种落地

| # | ID | 导航形态 | 文档 |
|---|-----|----------|------|
| 1 | `SHELL.business-workbench` | 顶栏 Mega + Tab | [business-workbench](../02-shell-layouts/layouts/business-workbench.md) |
| 2 | `SHELL.side-flyout` | L1 轨 + 飞出面板 | [side-flyout](../02-shell-layouts/layouts/side-flyout.md) |
| 3 | `SHELL.normal` | 经典侧栏 + Header | [normal](../02-shell-layouts/layouts/normal.md) |
| 4 | `SHELL.top-menu` | 纯顶栏 | [top-menu](../02-shell-layouts/layouts/top-menu.md) |
| 5 | `SHELL.top-side-menu` | 顶 L1 + 侧 L2+ | [top-side-menu](../02-shell-layouts/layouts/top-side-menu.md) |
| 6 | `SHELL.full` | 满幅侧栏壳 | [full](../02-shell-layouts/layouts/full.md) |
| 7 | `SHELL.simple` | 极简侧栏 | [simple](../02-shell-layouts/layouts/simple.md) |
| 8 | `SHELL.immersive` | 无侧栏 + 抽屉 | [immersive](../02-shell-layouts/layouts/immersive.md) |
| 9 | `SHELL.bento` | 超窄图标轨 | [bento](../02-shell-layouts/layouts/bento.md) |
| 10 | `SHELL.nexus` | 浮岛卡片 | [nexus](../02-shell-layouts/layouts/nexus.md) |
| 11 | `SHELL.empty` | 无框架 | [empty](../02-shell-layouts/layouts/empty.md) |
| 12 | `SHELL.app-portal` | 应用门户 | [app-portal](../02-shell-layouts/layouts/app-portal.md) |

另：`dropdown-menu` 仅配置名，**无落地**。

## 2. 页面内容区布局（模式）— 10 种

| # | ID | 结构一句话 |
|---|-----|------------|
| 1 | `PATTERN.aicrud-workbench` | 搜索 + 工具栏 + 表/卡 + 表单弹层 |
| 2 | `PATTERN.master-detail` | 左主对象 \| 可拖分隔 \| 右工作区 |
| 3 | `PATTERN.three-column` | 树 \| 列表 \| 详情，三区独立滚动 |
| 4 | `PATTERN.card-asset-grid` | 工具条 + 资产卡片响应网格 |
| 5 | `PATTERN.task-card-list` | 统计条 + 任务卡 + 详情抽屉 |
| 6 | `PATTERN.tabs-workbench` | 页头 + Tabs + 子工作区 |
| 7 | `PATTERN.dashboard-metrics` | 指标条/卡 + 图表/列表 |
| 8 | `PATTERN.designer-shell` | 顶栏 + 左物料 + 中画布 + 右属性 |
| 9 | `PATTERN.auth-empty-shell` | 品牌区 + 表单卡 / 居中状态 |
| 10 | `PATTERN.portal-runtime` | 应用内导航 + 页面渲染器 |

可组合：最常见 `master-detail + aicrud`；`master-detail + tabs`；`designer-shell` 不与 Admin 侧栏组合。

## 3. 页面内局部布局零件

| 零件 | 用途 | 典型尺寸 |
|------|------|----------|
| 连体工作台外框 | MasterDetail / 三栏 | 圆角 ~6px，1px `--border-light` |
| 可拖分隔线 | 调 aside 宽 | 握柄 3 点；键盘 ±8px |
| 工具栏行 | 主按钮左/右簇 | 间距 6–8px |
| 搜索条 | 可折叠高级查询 | 随 AiSearch |
| 表/卡切换 | `showRenderModeSwitch` | — |
| Modal / Drawer 表单 | 增删改详情 | Modal 常见中宽；Drawer 常 720px 级 |
| 空态区 | IllustratedEmpty | 贴区域非整页 |
| 统计条 | 任务/监控 | 紧凑数字+标签 |
| 浮岛卡片 | nexus / 部分门户 | 页底与卡片间隙 |

## 4. 深稿目录约定

每个独立设计深稿路径：

- 页面：`06-pages/<domain>/<page-id>.md`
- 组件：`04-components/deep/<comp-id>.md`
- 设计器面板：`07-designers/<designer>/panels/*.md`

深稿必备章节见 [deep-template](./deep-template.md)。
