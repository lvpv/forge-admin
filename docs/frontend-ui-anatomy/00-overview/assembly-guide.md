# 如何用本文档拼装页面

**ID**: `RECIPE.how-to-assemble`

## 五步法

### 1. 定主题

打开 [design-tokens](../01-theme/design-tokens.md)，在目标项目建立同等 CSS 变量：

- 语义色：`--primary-*` / `--success-*` / `--error-*` …
- 表面：`--bg-primary|secondary|page`、`--text-*`、`--border-*`
- 间距 4/8 网格、圆角（管理台偏小：2–6px）、阴影（默认轻、hover 才明显）
- 动效：120–180ms；只动画 `color/background/border/opacity/transform`

再对照 [theme-runtime](../01-theme/theme-runtime.md) 决定：主色如何注入组件库主题、亮暗如何切换。

### 2. 选壳层

看 [壳层目录](../02-shell-layouts/catalog.md)：

| 场景 | 建议壳 |
|------|--------|
| 多模块业务后台 | `SHELL.business-workbench` |
| 模块多、入口深 | `SHELL.side-flyout` |
| 经典中后台 | `SHELL.normal` / `SHELL.top-side-menu` |
| 登录 / 全屏设计器 | `SHELL.empty` |
| 已发布低代码应用 | `SHELL.app-portal` |

实现时复刻：**品牌区 + 导航区 + 工具区 + 多页签 + 内容槽**，不必照搬 Vue 文件拆分。

### 3. 选页面模式

查 [pattern-index](../03-page-patterns/pattern-index.md)：

| 需求 | 模式 |
|------|------|
| 左树决定右表 | `PATTERN.master-detail` |
| 标准 CRUD 列表 | `PATTERN.aicrud-workbench` |
| 资产卡片浏览 | `PATTERN.card-asset-grid` |
| 树 + 列表 + 详情 | `PATTERN.three-column` |
| 全屏设计 | `PATTERN.designer-shell` |

### 4. 按名称取组件与页面配方

- 组件：[04-components/index](../04-components/index.md) → 如 `COMP.icon-selector`、`COMP.premium-tree`
- 页面：[06-pages/index](../06-pages/index.md) → 如 `PAGE.system.user`、`PAGE.app-center.index`

每个 `PAGE.*` 会写明：模式 ID、组件清单、交互、源码路径、换库边界。

### 5. 对照菜谱落地

打开 [08-recipes](../08-recipes/index.md)，复制结构示意与状态表，用自己的 Table/Tree/Drawer 实现同等信息架构。

## 示例：做一个「部门树 + 用户表」

1. Token：页面底 `--bg-secondary`，面板 `--bg-primary`，主色一个。
2. 壳：任意带侧栏/工作台的壳。
3. 模式：`PATTERN.master-detail`，`aside-width=260`，`persist-key` 记忆宽度。
4. 组件：左侧 `COMP.premium-tree`（或自研树），右侧 `PATTERN.aicrud-workbench`。
5. 对照：`PAGE.system.user` + `RECIPE.user-org-tree`。

## 换组件库时改什么 / 不改什么

| 保留 | 替换 |
|------|------|
| 信息架构、密度、滚动边界 | Button/Table/Modal/Tree 具体组件 |
| Token 名与语义 | 组件库 theme token 映射方式 |
| 操作归属（谁的按钮放谁旁边） | 事件 API |
| 动效属性白名单与时长 | transition 实现细节 |
