# 前端项目地图

**ID**: `THEME.map`（总览）

## 技术栈

| 层 | 选型 |
|----|------|
| 框架 | Vue 3 + `<script setup>` |
| UI | Naive UI（`n-config-provider` + theme-overrides） |
| 样式 | CSS Design Tokens + `theme.css` + UnoCSS |
| 图标 | Uno `presetIcons`（lucide / material-symbols / mdi / fa…）+ 本地 SVG/图片 |
| 路由 | `unplugin-vue-router` 扫描 `src/views` + 少量手工路由 |
| 状态 | Pinia（`store/modules/app.js` 管布局/主题） |
| 构建 | Vite + pnpm |

入口：`forge-admin-ui/src/main.js`（样式导入顺序见 [theme-runtime](../01-theme/theme-runtime.md)）。

## 目录职责

| 路径 | 职责 |
|------|------|
| `src/layouts/` | 可切换壳层（每种一个 `*/index.vue`） |
| `src/layouts/components/` | 顶栏/侧栏/Tab/消息等公共 Chrome |
| `src/styles/` | reset、tokens、theme、animations、layout-chrome |
| `src/config/theme.config.js` | 默认主题对象 + `applyThemeConfig` |
| `src/settings.js` | 布局目录、默认布局、Naive overrides 种子 |
| `src/components/common/` | SystemPageLayout、MasterDetail、树、主题抽屉 |
| `src/components/ai-form/` | AiCrudPage / AiForm / AiTable |
| `src/components/page-templates/` | Simple / MasterDetail / Tree CRUD 模板 |
| `src/components/lowcode-builder/` | 低代码设计器 |
| `src/components/flow-designer/` | 审批流设计器 |
| `src/components/print/` | 打印中心与设计器 |
| `src/views/` | 业务页面（约 143 可路由页 / 466 SFC） |
| `src/router/` | 手工路由、shell-layout、守卫 |

## 视图域（`src/views`）

| 域 | 典型内容 |
|----|----------|
| `system/` | 用户/组织/角色/菜单/租户/日志/协作… |
| `app-center/` | 应用目录、门户、运行态、对象/流程设计入口 |
| `flow/` | 流程模型、设计器、待办已办、监控 |
| `workspace/` | 我的工作台（手工嵌套路由） |
| `message/` | 站内信、模板、通道配置 |
| `data/` | 数据集、连接、维度 |
| `ai/` | Agent、模型、知识库、低代码遗留入口 |
| `print/` | 打印中心 / 设计 / 预览 |
| `login/` `home/` `error-page/` … | 登录、首页、错误页等 |

## 壳层与页面的关系

```mermaid
flowchart TB
  AppVue[App.vue] --> ShellPick[按 layout 名加载壳]
  ShellPick --> Chrome[Header/Side/Tab]
  Chrome --> PageSlot[页面槽]
  PageSlot --> SysWrap[SystemPageLayout 可选]
  SysWrap --> Pattern[MasterDetail / AiCrud / Designer...]
```

- 用户可切换的壳：`business-workbench`（默认）、`side-flyout`、`normal`、`top-menu`、`top-side-menu`、`full`、`simple`、`immersive`、`bento`、`nexus`。
- 路由驱动的壳：`empty`（登录/设计器）、`app-portal`（已发布应用运行）。
- `/system/**` 由 `App.vue` 自动包一层 `SystemPageLayout`。

## 规模速览

- 壳层落地：**12**（配置里另有未落地的 `dropdown-menu`）
- 可路由页面：约 **143**
- 视图下 Vue 文件：约 **466**（含组件）
