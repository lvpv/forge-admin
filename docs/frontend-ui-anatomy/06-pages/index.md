# 06 · 页面索引

扫描 `forge-admin-ui/src/views` 得 **142** 个可路由页（排除 `components/` 与非路由 SFC）。每行含：路由、模式、壳、组件、交互、源码、复刻提示。

## 检索提示

| 想找… | 文档 | ID |
|--------|------|----|
| 用户管理左侧组织树 | [system](./system.md) | `PAGE.system.user` · `RECIPE.user-org-tree` |
| 组织/岗位/角色左树 | system | `PAGE.system.org` / `post` / `role` |
| 菜单三栏 | system | `PAGE.system.menu` |
| 插件/文件库/协作 | system | `PAGE.system.plugin` / `file_list` / `collaboration.*` |
| 应用中心列表 | [app-center](./app-center.md) | `PAGE.app_center` |
| 对象/流程/发布设计 | app-center · [07](../07-designers/lowcode-builder.md) | `DESIGNER.*` + `SHELL.empty` |
| 流程模型卡片 | [flow](./flow.md) | `PAGE.flow.model` |
| 待办已办抄送 | flow / [workspace…](./workspace-message-data.md) | `PAGE.flow.todo` · `workspace.todo` |
| 站内信/模板/数据集 | workspace-message-data | `PAGE.message.*` · `data.dataset` |
| AI 智能体/模型 | [ai](./ai.md) | `PAGE.ai.agent` |
| 登录/首页/打印/生成器 | [misc](./misc.md) | `PAGE.login` · `print` |

## 分域

| 文件 | 约计 |
|------|------|
| [system.md](./system.md) | 41 |
| [app-center.md](./app-center.md) | 19 |
| [flow.md](./flow.md) | 16 |
| [workspace-message-data.md](./workspace-message-data.md) | 16 |
| [ai.md](./ai.md) | 26 |
| [misc.md](./misc.md) | 24 |

高频模式：`PATTERN.aicrud-workbench`、`PATTERN.master-detail`、`PATTERN.card-asset-grid`、`PATTERN.designer-shell`。
