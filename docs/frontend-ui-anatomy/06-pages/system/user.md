# 用户管理（深稿）

**ID**: `PAGE.system.user`  
**源码**:  
- `views/system/user.vue`  
- `views/system/user/components/UserOrganizationTree.vue`  
- `views/system/user/components/UserListPanel.vue`  
- `views/system/user/components/UserAvatarField.vue`  
- `views/system/user/components/UserPasswordModal.vue`  
- `views/system/user/components/UserRelationModal.vue`  
- `views/system/user/components/UserBatchAuthModal.vue`  
- `views/system/user/components/UserBatchTenantModal.vue`  
- `views/system/components/RolePermissionModal.vue`  
- `views/system/user/styles/{layout,organization,workbench,overview,membership,roles}.css`  
- Store: `stores/system/userManagementStore`  
**壳**: Admin `SHELL.*` + 自动 `SystemPageLayout`  
**模式**: `PATTERN.master-detail` + `PATTERN.aicrud-workbench`  
**交互引用**: `IX.split.*` `IX.tree.select` `IX.crud.*` `IX.cell.*`

## 1. 信息架构与结构树

```text
.system-user-page (height:100%; flex column)
└─ MasterDetailWorkspace.user-layout
   │  persist-key=system-user
   │  aside-width=260 / collapsed=72
   ├─ #aside UserOrganizationTree.org-tree-panel
   │  ├─ .org-tree-header（图标 building-2 +「组织架构」+ 摘要）
   │  │  └─ 操作：展开/折叠全部节点；收起左侧面板
   │  ├─ .org-tree-content（未折叠）
   │  │  ├─ Spin(leftOrgTreeLoading)
   │  │  ├─ .org-tree-all-node「全部用户」（users 图标）
   │  │  ├─ PremiumTree（orgName / id / children；节点图标+tone）
   │  │  └─ Empty「暂无组织数据」
   │  └─ .org-tree-collapsed-hint（折叠态点击展开）
   └─ main UserListPanel
      └─ AiCrudPage api=/system/user
         ├─ searchSchema
         ├─ toolbar-start：组织筛选 Tag（可关闭清除）
         ├─ toolbar-end：批量操作 Dropdown（checklist 图标；无选中禁用）
         ├─ 表：columns + 行选择
         └─ 编辑 Modal 1080px / label top / grid 24 / xGap16 yGap8
            └─ #form-avatar → UserAvatarField
└─ 页面级 Modal：密码 / 关系 / 批量授权 / 批量租户 / 角色权限
```

滚动：工作台 `height:100%; min-height:0`；列表面板 `overflow:hidden`，内部 AiCrud 吃满高。

## 2. 尺寸与样式 Token

| 元素 | 规格 |
|------|------|
| MasterDetail 外框 | 见 COMP 深稿：边框 `--border-light`，圆角 6px，分隔列 8px |
| 默认 aside | 260px；折叠 72px；记忆键 `forge.master-detail.aside-width.system-user` |
| 窄屏断点 | 960px 上下堆叠（组件内） |
| 组织筛选 Tag | 字号 13px；`margin-right: 12px` |
| 表内 Tag `.user-table-tag .n-tag` | `border-radius: 4px; font-weight: 500` |
| 编辑卡头 | padding `12px 14px` |
| 编辑卡内容 | padding `10px 12px 12px` |
| 编辑 Modal | `modal-width=1080px`，`edit-size=small` |
| 头像字段 | 上 label；圆角方预览（见 `UserAvatarField` / layout.css 续） |
| 暗色空态/筛选 Tag | 背景 `#0f172a` / `#1e293b` |

样式文件职责：`layout.css` 页面与表单密度；`organization.css` 左树；`workbench/overview/membership/roles.css` 关系/角色等弹层与分区。

## 3. 状态表

| 状态 | 视觉/行为 |
|------|-----------|
| 左树 loading | `n-spin` 罩树区 |
| 选中「全部用户」 | `.org-tree-all-node.is-selected`；列表不带组织过滤 |
| 选中某组织 | 树选中；工具栏 info Tag「当前筛选：{orgName}」；列表 `beforeLoadList/beforeSearch` 注入组织条件 |
| 左栏折叠 | aside 72；显示竖向「组织筛选」hint；可有 `has-active-filter` |
| 无组织数据 | `n-empty` small |
| 批量按钮 | `selectedUserIds.length===0` 时 disabled |
| 离页 | `store.$dispose()` + `resetWorkspace` + 删 pinia 状态 |

## 4. 交互步骤

1. 进入 → `loadLeftOrgTree` / `loadTenantOptions` / `loadPostList`；字典注入 store。  
2. 点「全部用户」或组织节点 → 刷新用户分页。  
3. 查询/重置/分页 → AiCrud 标准路径；区域 loading。  
4. 新增用户 → Modal；头像走 `UserAvatarField`；`beforeSubmit` 规范化。  
5. 编辑 → `loadDetailOnEdit`；详情/表单 `beforeRender*`。  
6. 行操作 → 编辑/更多（密码、关系、权限等，进对应 Modal）。  
7. 批量 → Dropdown `userBatchActionOptions`（项带图标）→ 批量授权/租户等。  
8. 导入/导出 → 模板与 excel API；阻塞可用全局 loading。  
9. 关闭筛选 Tag → `handleClearOrgFilter`。  
10. 拖分隔线 → 宽度写入 localStorage。

## 5. 子组件与数据依赖

| 部件 | 职责 |
|------|------|
| PremiumTree | 组织树展示；`getLeftOrgNodeIcon/Tone` |
| AiCrudPage | CRUD；apiConfig list/detail/add/update/delete/export |
| UserAvatarField | 头像上传/预览 |
| 各 Modal | 密码、组织岗位关系、批量角色/租户、角色权限预览 |

字典：`USER_TYPE/STATUS/SEX`、`ROLE_DATA_SCOPE/TYPE`、`NORMAL_DISABLE`。

## 6. 空态 / Loading / 错误

- 树：spin + empty「暂无组织数据」  
- 表：AiCrud 区域空态（无数据 vs 无匹配）  
- 错误：接口失败按动作文案（store/请求层）

## 7. 响应式与暗色

- ≤960px：MasterDetail 改行布局，分隔隐藏。  
- `.dark`：筛选 Tag、empty-state、工作台表面跟 token / 局部 `#0f172a`。

## 8. 跨库复刻清单

- [ ] 左树决定右表过滤（含「全部」哨兵节点）  
- [ ] aside 260/72 + 宽度记忆  
- [ ] 筛选 Tag 可关闭  
- [ ] 批量菜单图标项 + 无选中禁用  
- [ ] 编辑 1080 顶标签表单 + 自定义头像控件  
- [ ] 离页释放领域 store  
- [ ] 可替换：Naive Tree/Table/Modal → 自有组件，保留信息架构  
