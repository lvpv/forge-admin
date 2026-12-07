# 菜单/资源管理（深稿）

**ID**: `PAGE.system.menu`  
**源码**:  
- `views/system/menu.vue`  
- `components/MenuDirectoryPanel.vue`  
- `MenuResourceTable.vue` / `MenuResourceDetail.vue` / `MenuResourceEditor.vue` / `MenuResourceToolbar.vue`  
- `composables/useMenuPage*`  
- `IconSelector`  
**模式**: `PATTERN.three-column`（目录树 + 资源列表 + 详情/编辑）叠在 `MasterDetailWorkspace` 变体上  
**persist**: 源码侧 aside 约 255–316 记忆（见页面索引）

## 1. 结构

```text
MasterDetail / 三栏工作台
├─ 左：MenuDirectoryPanel
│  ├─ 客户端 Tabs（pc/h5 等 clientFilterTabs）— 紧凑，无大指标卡
│  ├─ 树搜索 treeKeyword
│  ├─ 导航树 navigationTreeData；展开/收起全部
│  └─ 目录节点操作 handleDirectoryAction
├─ 中：列表区
│  ├─ MenuResourceToolbar（筛选类型/可见性/关键字；批量；新增）
│  ├─ 面包屑 contextBreadcrumbs / 当前节点摘要
│  └─ MenuResourceTable（直属子资源为主；勾选批量）
└─ 右或 Drawer：MenuResourceDetail / MenuResourceEditor
   ├─ 图标：IconSelector（表内改图标 handleTableIconSelected）
   ├─ 路由/组件路径联动
   └─ 提交 handleDrawerSubmit
```

批量迁移父级：`NModal` + `NTreeSelect`（`batchMigrateVisible`）。

## 2. 样式与性能（DESIGN §7/§9）

- 客户端切换紧凑  
- 三区各自 `overflow:auto` + `min-height:0` + `scrollbar-gutter: stable`  
- 首屏顶级+当前层；避免全树展开同时全量扁平列表  
- Loading 局部到树/表/详情  

## 3. 交互步骤

1. 切客户端 Tab → 重载资源树  
2. 选目录 → 中间刷新直属子项；详情清空或跟选  
3. 搜/筛 → `hasSearch` 时可递归；重置 `resetResourceFilters`  
4. 行进入 `enterResource` / 打开详情 `openResourceDetail`  
5. 编辑 → Drawer；图标选择器；排序 `handleSortCommit`  
6. 批量删除/迁移父级；更多菜单 `getMoreActionOptions`（带图标）  
7. 新增根/子 `handleAddRoot` / `handleAdd`  

## 4. 图标

表内与表单均走 `COMP.icon-selector`（字体/本地/图片/上传）。渲染 `getRenderableIcon`。

## 5. 跨库复刻

- [ ] 三栏独立滚动  
- [ ] 客户端维度切换  
- [ ] 列表默认直属子 + 筛选递归  
- [ ] 图标三源  
- [ ] 批量迁移树选父  
