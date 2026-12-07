# 拼装菜谱详解

## RECIPE.user-org-tree — 用户管理左侧组织树

1. **主题**: 页底灰、面板白、主色一。
2. **壳**: 任意 Admin `SHELL.*`（系统路由自动 SystemPageLayout）。
3. **模式**: `MasterDetailWorkspace` `aside-width=260` `persist-key="system-user"`。
4. **Aside**: 组织树（PremiumTree）；节点选中浅底；默认展开当前层。
5. **Main**: AiCrudPage 用户列表；列用实体单元格（头像/姓名/@账号）；组织岗位 `+N`。
6. **操作**: 用户新增在**用户工具栏**；组织操作在树上。
7. **对照**: `PAGE.system.user`、`views/system/user.vue`。

## RECIPE.app-center-list — 应用中心列表

1. 顶过滤/搜索/创建主按钮。
2. 响应网格，卡四段（图标32、名14、编码11、状态 Tag、footer 操作链）。
3. 创建走 Wizard/Drawer；卡片进运行或设计。
4. 对照：`PAGE.app-center.index`。

## RECIPE.icon-picker — 图标选择

1. 触发按钮显示当前图标或占位。
2. Drawer + segment：常用字体 / 本地 class / 内置图片 / 上传。
3. 统一 `IconRenderer` 消费 v-model。
4. 对照：`COMP.icon-selector`。

## RECIPE.menu-three-column

左资源树 | 中直属子资源表（工具栏固定）| 右详情（标题操作固定，正文滚）。客户端切换紧凑。图标字段接 IconSelector。

## RECIPE.flow-model-cards

严格 DESIGN §10；禁止色条与火箭图标。主操作「设计流程」，信息「编辑信息」，实例「运行记录」。

## RECIPE.role-auth

左角色列表（名/键/状态/标记）；右成员或权限页签。授权操作挂在角色对象区。

## RECIPE.message-template-tree

MasterDetail：左业务类型，右模板 AiCrud。

## RECIPE.flow-designer

`SHELL.empty` + 节点库/画布/属性；节点 200×56；线在节点下；详见 DESIGNER.flow。

## RECIPE.login

`SHELL.empty`；品牌区 + 表单卡；主色继承租户；可有验证码/滑块。

## RECIPE.theme-switchable-shells

LayoutPicker 切换 SHELL；AppearanceThemeEditor 三色预设；亮暗 ToggleTheme；CSS 变量驱动 Chrome。

## RECIPE.flow-todo-cards — 待办任务卡

1. 顶区 `WorkspaceSummaryMetrics`（可选）。
2. `FlowTaskCardList` 展示待办；点击打开 `FlowTaskDetailShell`。
3. 详情内只读表单 + 流程图查看器 + 审批动作。
4. 对照：`PAGE.flow.todo`、`PATTERN.task-card-list`。

## RECIPE.file-browser — 文件库侧栏网格

MasterDetail aside≈212：`FileSidebar` + `FileGrid`/`AiTable`。对照 `PAGE.system.file_list`。

## RECIPE.dataset-master — 数据集左树

MasterDetail + 分类树 + AiCrud/定义编辑器。对照 `PAGE.data.dataset`。

## RECIPE.workspace-shell — 我的工作台

侧导航 summary/todo/done/started/cc + `RouterView`；子页复用 flow 任务列表。对照 `PAGE.workspace`。

## RECIPE.designer-empty-shell — 全屏设计器

`SHELL.empty` + 顶栏保存发布 + 左物料/中画布/右属性；`skipTab`；脏离开。对照各 `DESIGNER.*`。

## RECIPE.simple-aicrud — 标准系统 CRUD

仅 `AiCrudPage` Schema；无页面级 padding；密度 medium；详情完整 editSchema。
