# 用户管理

**ID**: `PAGE.system.user`
**源码**:
- `forge-admin-ui/src/views/system/user.vue`
- `forge-admin-ui/src/views/system/user/components/UserOrganizationTree.vue`
- `forge-admin-ui/src/views/system/user/components/UserListPanel.vue`
- `forge-admin-ui/src/views/system/user/components/UserAvatarField.vue`
- `forge-admin-ui/src/views/system/user/components/UserPasswordModal.vue`
- `forge-admin-ui/src/views/system/user/components/UserRelationModal.vue`
- `forge-admin-ui/src/views/system/user/components/UserRelationOverview.vue`
- `forge-admin-ui/src/views/system/user/components/UserRelationRoles.vue`
- `forge-admin-ui/src/views/system/user/components/UserRelationOrganizations.vue`
- `forge-admin-ui/src/views/system/user/components/UserRelationPosts.vue`
- `forge-admin-ui/src/views/system/user/components/UserRelationTenants.vue`
- `forge-admin-ui/src/views/system/user/components/UserBatchAuthModal.vue`
- `forge-admin-ui/src/views/system/user/components/UserBatchTenantModal.vue`
- `forge-admin-ui/src/views/system/user/components/UserRoleSelector.vue`
- `forge-admin-ui/src/views/system/components/RolePermissionModal.vue`（由页面挂载）
- `forge-admin-ui/src/views/system/user/styles/{layout,organization,workbench,overview,membership,roles}.css`
- `forge-admin-ui/src/stores/system/userManagementStore.js`
**模式/壳**: `PATTERN.master-detail` + `PATTERN.aicrud-workbench`；`SHELL.*` 用户壳 + `SystemPageLayout`；菜谱 `RECIPE.user-org-tree`

## 1. 信息架构与结构树

```text
.system-user-page (height:100%, flex column)          ← 页面滚动容器外层，不自加 padding
└─ MasterDetailWorkspace.user-layout
   │  persist-key=system-user
   │  aside=260 / collapsed=72
   ├─ #aside → UserOrganizationTree
   │   ├─ .org-tree-header（固定）
   │   │   图标 building-2 + 「组织架构」+ 摘要 small
   │   │   展开/折叠树 · 收起左栏
   │   ├─ .org-tree-content（overflow-y:auto，滚动容器）
   │   │   ├─ 「全部用户」快捷节点
   │   │   ├─ PremiumTree（组织）
   │   │   └─ n-empty「暂无组织数据」
   │   └─ 折叠态 .org-tree-collapsed-hint（竖排「组织筛选」）
   └─ UserListPanel
       └─ AiCrudPage（height:100%）
           ├─ toolbar-start：组织筛选 NTag（可关）
           ├─ toolbar-end：批量操作 NDropdown
           ├─ 搜索区 / 表格 / 分页
           └─ #form-avatar → UserAvatarField
└─ 同级挂载弹层（不占主布局）
   ├─ UserPasswordModal（400px）
   ├─ UserRelationModal（min(960px, 100vw-32px)）
   ├─ UserBatchAuthModal（860px）
   ├─ UserBatchTenantModal
   └─ RolePermissionModal
```

离页：`onBeforeUnmount` 先 `$dispose` + `resetWorkspace` + 删除 pinia state，避免旧请求写回。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 工作台 aside | 260px；折叠 72px | `aside-width` / `collapsed-aside-width` |
| 分隔轨 | 8px；握柄约 14×36 | `MasterDetailWorkspace` 默认 |
| 树头 | padding `8px 10px`；底边 1px | `--border-light` / `--bg-primary` |
| 树头图标盒 | 24×24，圆角 5；icon 16px | `--text-secondary` |
| 标题 / 摘要 | 13px/600 · 11px | `--text-primary` / `--text-tertiary` |
| 树内容区 | padding 6px；滚动条 6px | thumb `#d1d5db` |
| 「全部用户」节点 | padding `6px 8px`；圆角 4；字 12/500 | 选中底 `#f3f7ff` + primary 混边 |
| PremiumTree 行 | min-height 30；圆角 5 | 选中 `#f3f7ff` |
| 树图标 | 16×16；icon 13px | `--text-tertiary`；选中 primary |
| 折叠 hint | icon 22；竖排字 12/600 letter-spacing 2 | 有筛选时 `--primary-color` |
| 组织筛选 Tag | 字 13；`margin-right:12` | NTag info small |
| 编辑弹宽 | 1080px；grid 24 列；xGap16 yGap8 | `modal-width` / edit-* |
| 编辑卡头/体 | padding `12px 14px` / `10–12px` | `.user-edit-form` |
| 头像预览 | 56×56；圆角 10；字首 20 | `.user-avatar-field__face` |
| 表单项 label | 高 22；mb 6；字 13 | top placement |
| 暗色树头/内容 | `#0f172a`；hover `#162033` | `.dark` 覆盖 |

页面**禁止**自加白卡/外层 padding（交给壳与 SystemPageLayout）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 左栏展开/折叠 | aside 260↔72；折叠显示竖排 hint | 头按钮 / hint 点击；store `leftOrgPanelCollapsed` |
| 全部用户 | 「全部用户」is-selected；列表无 org 过滤 | `handleSelectAllUsers` |
| 组织筛选 | 节点选中 + toolbar Tag「当前筛选：{orgName}」 | 树选中；Tag close → 清筛选 |
| 树加载 | 局部 `n-spin` | `leftOrgTreeLoading` |
| 树空 | `n-empty` small | `leftOrgTreeData.length===0` |
| 批量可点 | 批量按钮 disabled 当无选中行 | `selectedUserIds` |
| 编辑/详情 | AiCrud 弹层；头像槽自定义 | 新增/编辑/详情 |
| 重置密码 | 400px card；loading 确定 | 行操作 → store |
| 关系维护 | 960 卡 + tabs；overview 仅关闭 | 高级关系 |
| 批量授权/租户 | 860 等；info alert 显示已选数 | 批量下拉 |
| 角色权限 | RolePermissionModal | 关系/快捷入口 |
| 离页销毁 | store 清空 | `onBeforeUnmount` |

## 4. 交互步骤

1. 进入页：`loadLeftOrgTree` / `loadTenantOptions` / `loadPostList`；字典写入 store。
2. 默认「全部用户」；点组织节点 → `beforeLoadList`/`beforeSearch` 注入 org 过滤 → 列表刷新。
3. 树头「展开/折叠全部」切换 `leftOrgExpandAll`；「收起左栏」只藏树，宽度记入 `forge.master-detail.aside-width.system-user`。
4. 「新增用户」在 **AiCrud 工具栏**（非树上）；编辑弹 1080；头像用 `UserAvatarField`（禁用时只读）。
5. 勾选行 → 「批量操作」下拉（授权、换租户等，见 store options）→ 对应 Modal；`mask-closable=false`。
6. 行内重置密码 → 输入新密码 → 校验 → 提交 loading。
7. 高级关系：顶栏用户摘要（字首圆标 + @账号）；多租户时先选「操作租户」；tabs 切换 overview/角色/组织/岗位/租户；非 overview 点「保存更改」。
8. 关闭弹层：取消/关闭按钮；密码可点遮罩（默认）；批量/关系禁点遮罩。
9. 快捷键：树/列表无全局快捷键；MasterDetail 分隔线可用 ←/→ 微调 8px（工作台默认）。

## 5. 子组件与数据依赖

| 组件 | 职责 / UI 相关 props·事件 |
|------|---------------------------|
| `MasterDetailWorkspace` | `persist-key`、`collapsed`、`aside-width`、`collapsed-aside-width`；`#aside` + 默认槽 |
| `UserOrganizationTree` | 读 store：树数据、选中、折叠、摘要；无 props |
| `UserListPanel` | AiCrud：`api=/system/user`；list/detail/add/update/delete/export；import 开；`add-button-text=新增用户`；`export-file-name=用户列表.xlsx` |
| `UserAvatarField` | `modelValue`、`nameHint`、`disabled`；`update:modelValue` |
| `UserPasswordModal` | store：`resetPwdForm` / rules / loading |
| `UserRelationModal` | tabs + 五块关系子页；`relationOperationTenantId` |
| `UserBatchAuthModal` | 租户 select + 组织 tree-select + `UserRoleSelector` |
| `UserBatchTenantModal` | 批量租户绑定 |
| `RolePermissionModal` | `v-model:show`、`role`、`@saved` → `loadRoleList` |

影响 UI 的字段：`orgName`、`id`（组织）；用户 `id/username/realName/avatar/status`；字典 `USER_*` / `ROLE_*` / `NORMAL_DISABLE`。

## 6. 空态 / Loading / 错误

- 树：局部 spin；空 `暂无组织数据`。
- 列表：AiCrud 内置空表/加载；组织筛选 Tag 可一键清。
- 上传/提交：各 Modal `loading` 锁按钮。
- 错误：走全局 `$message` / AiCrud 错误提示；页面无整页 error boundary。
- 禁止整张 MasterDetail 全局遮罩做普通刷新。

## 7. 响应式与暗色

- `≤960px`：MasterDetail 上下堆叠（上树约 `minmax(220px,36dvh)`），分隔拖拽禁用。
- 暗色：树头/内容 `#0f172a`；选中行/全部节点改深色底与 primary 混边；筛选 Tag 底 `#1e293b`；empty-state `#0f172a`。
- 编辑表单 label/头像尺寸亮暗共用。

## 8. 跨库复刻清单

- [ ] 保留左组织树 + 右用户 CRUD 连体工作台（`persist-key`、260/72）
- [ ] 「全部用户」与组织筛选 Tag 联动
- [ ] 新增用户在用户工具栏，不在树上放主 CTA
- [ ] 头像字段独立；编辑弹宽约 1080；表单 top label
- [ ] 关系/密码/批量/角色权限用独立弹层，离页 dispose store
- [ ] 可替换：Naive 控件 → 其他库；PremiumTree → 等价树；图标集
- [ ] 不可丢：组织驱动 `publicParams`/beforeLoadList；暗色选中态；无页面级白卡 padding
