# 角色管理

**ID**: `PAGE.system.role`
**源码**:
- `forge-admin-ui/src/views/system/role.vue`
- `forge-admin-ui/src/views/system/rolePage.css`
- `forge-admin-ui/src/views/system/composables/useRolePage.js`（逻辑）
- `forge-admin-ui/src/views/system/rolePageLocalComponents.js`
- `forge-admin-ui/src/views/system/components/RolePermissionModal.vue`、`RoleAuthorizationEmpty.vue` 等
- `UserSelectPanel`（添加成员）
**模式/壳**: `PATTERN.master-detail` + 授权工作台；菜谱 `RECIPE.role-auth`；用户壳

## 1. 信息架构与结构树

```text
.system-role-page
├─ MasterDetailWorkspace (persist-key=system-role, aside=260)
│  ├─ #aside .role-list-panel（背景 #fbfcff）
│  │   ├─ header：盾牌图标 +「角色管理」+ N 个角色；[+ 圆形 primary]
│  │   ├─ tools：搜索 + 角色类型 segment tabs
│  │   └─ .role-list（滚动）：role-list-item + 更多下拉；empty
│  └─ .role-user-panel
│      ├─ header：角色名/key + 数据范围/适用范围/成员数 Tags + 权限配置/添加用户/刷新
│      ├─ 可选 scopeFocus alert
│      ├─ 搜索行：账号 / 授权组织 tree-select / 状态 / 查询重置
│      └─ member-body：成员 AiCrud（无搜索工具栏）或 RoleAuthorizationEmpty
├─ .crud-driver（aria-hidden）：隐藏 AiCrud 承载角色增删改弹窗 960
├─ RolePermissionModal（PC/H5 资源 + 数据权限）
├─ UserSelectPanel 添加成员
└─ 适用组织 Modal 720：global/custom + PremiumTree checkable
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 工作台阴影 | `0 8px 28px rgba(15,23,42,.05)` | `.role-workspace` |
| 左头 | min-height 50；padding 12 | |
| 图标 | 18×18；色 `#2563eb`；字 17 | `.role-selector-icon` |
| 标题/摘要 | 14/650 · 11 | |
| 类型 tabs 轨 | min-h 30；padding 2；圆角 6；`--bg-tertiary` | 按钮高 26 圆角 5 字 12/600 |
| 列表项 | 选中态（CSS `.is-selected`）；禁用徽章 | `role-disabled-badge` |
| 更多按钮 | `.role-card-menu` more-vert | NDropdown bottom-end |
| 右头 badges | NTag small bordered=false | info / scope type |
| 成员表 | page-size 10；scroll-x 760；无 toolbar/密度/列过滤 | table-props |
| 角色编辑弹 | 960；system-edit-form | 隐藏驱动 |
| 适用组织弹 | 720；radio-button global/custom | |

详见 `rolePage.css` 全文（含暗色与窄屏）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无选中角色 | 右标题「请选择角色」；Empty 场景 roles | 初始/列表空 |
| 选中角色 | item is-selected；右区成员表 | click / Enter / Space |
| 类型 Tab | button is-active | `handleRoleTypeChange` |
| 搜索无结果 | Empty「没有匹配的角色」 | keyword |
| 角色禁用 | disabled badge | status |
| scopeFocus | info alert +「清除定位」 | 路由/外部定位数据范围 |
| 权限配置 | RolePermissionModal；文案随 scopeFocus 变「配置数据范围」 | 按钮 |
| 添加用户 | UserSelectPanel；无角色或不可加时 disabled | |
| 适用组织 | global 全选不可改 / custom 勾选 | radio + tree |

## 4. 交互步骤

1. 加载角色列表；类型 Tab + 关键词过滤（Enter/clear 触发搜索）。
2. 「+」打开隐藏 AiCrud 新增；卡片「⋯」：编辑/删除/权限/适用组织等。
3. 选中角色 → 拉成员；搜索账号+组织+状态 → 查询/重置。
4. 「权限配置」→ Modal（资源树 PC/H5 页签 + 数据权限）；保存刷新。
5. 「添加用户」→ 选人确认（可锁组织 `direct-org-only`）。
6. 「适用组织」→ 租户全局 vs 指定组织树 → 确定。
7. 刷新按钮重载成员。

## 5. 子组件与数据依赖

- `useRolePage` 暴露列表/成员/授权/组织范围全部状态。
- 成员 API 经 `roleUserApiConfig`；列 `roleUserTableColumns`。
- `RolePermissionModal`：`role`、`initial-focus`、`@saved`。
- `UserSelectPanel`：`assigned-user-ids`、`tenant-id`、`locked-org-id`。
- UI 字段：`roleName`/`roleKey`/数据范围标签/成员 total。

## 6. 空态 / Loading / 错误

- 左列表 spin + empty；右 `RoleAuthorizationEmpty`。
- Modal/提交 loading；树 spin。
- 错误全局提示。

## 7. 响应式与暗色

- MasterDetail 窄屏堆叠；左列表底色亮色 `#fbfcff`，暗色走 css 变量覆盖（见 `rolePage.css` `.dark`）。
- 授权预览需对齐运行时权限（产品约束）。

## 8. 跨库复刻清单

- [ ] 左角色对象列表（搜+类型）+ 右成员工作台
- [ ] 隐藏驱动 CRUD 弹层；权限 Modal；适用组织树
- [ ] persist `system-role` aside 260
- [ ] 操作下拉每项语义图标（DESIGN §6）
- [ ] 可换 Naive；不可丢授权与组织范围双路径
