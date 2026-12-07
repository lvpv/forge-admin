# 岗位管理

**ID**: `PAGE.system.post`
**源码**:
- `forge-admin-ui/src/views/system/post.vue`
- `forge-admin-ui/src/views/system/schemas/systemPostEditSchema.js`（及 `createPostCodeAutoCode`）
- `forge-admin-ui/src/components/common/MasterDetailWorkspace.vue`、`PremiumTree.vue`、`organization-tree-icons`
- `forge-admin-ui/src/components/common/SystemTableCell.vue`、`DictTag.vue`
**模式/壳**: `PATTERN.master-detail` + `PATTERN.aicrud-workbench`；用户壳；岗位可作流程 `assigneeType=post`

## 1. 信息架构与结构树

```text
.system-post-page
└─ MasterDetailWorkspace (persist-key=system-post, aside=260, collapsed=72)
   ├─ #aside .org-tree-panel
   │   ├─ header：account-tree 图标 +「组织架构」+ 摘要；展开全部 / 收起左栏
   │   ├─ content（滚动）
   │   │   ├─ 「全部岗位」快捷节点（work-outline）
   │   │   ├─ PremiumTree
   │   │   └─ empty
   │   └─ 折叠 hint「组织筛选」
   └─ .post-list-panel
       └─ AiCrudPage /system/post
           ├─ toolbar-start：组织筛选 Tag
           ├─ 搜索：名称/编码/类型/状态
           └─ 编辑弹 960 · system-edit-form · top label
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | 260 / 72 | 与 user 同构 |
| 树头图标 | material account-tree | header-icon 区 |
| 全部岗位节点 | 同 user「全部用户」交互样式 | `.org-tree-all-node` |
| 编辑弹 | 960px；grid24；xGap16 yGap8；edit-size small | props |
| 筛选 Tag | info small closable | toolbar-start |
| 页面样式 | 页内 scoped：layout 100% 高；树样式对齐 user 组织 CSS | CSS 变量 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 全部岗位 | all-node selected；无 org 过滤 | `handleSelectAllPosts` |
| 组织筛选 | Tag + beforeLoadList 注入 | 树选中 / Tag close |
| 左栏折叠 | 72 + hint | toggle |
| 树 loading/空 | spin / empty | load |
| CRUD | AiCrud 标准增删改查勾选 | 工具栏与行操作 |
| 编码自动 | 表单 postCode 自动码逻辑 | `createPostCodeAutoCode` |

## 4. 交互步骤

1. `onMounted` 拉组织树；默认全部岗位。
2. 选组织 → 列表过滤；工具栏显示可关闭 Tag。
3. 「新增岗位」在右表工具栏；提交走 `beforeSubmit` / `beforeRenderForm`（选项来自字典 `sys_post_type`、`sys_normal_disable`）。
4. 树展开全部、收起左栏、拖拽宽度记忆 `system-post`。
5. 批量删除走 AiCrud 勾选。

## 5. 子组件与数据依赖

- AiCrud API：`page` / `getById` / `add` / `edit` / `removeBatch`。
- Schema：`buildSystemPostEditSchema` + `resolvePostEditSchemaOptions`。
- 列渲染：`SystemTableCell`、`DictTag`。
- 树：`getOrganizationNodeIcon` 等。

## 6. 空态 / Loading / 错误

树 empty；列表 AiCrud 空/加载；表单校验错误；全局 message。

## 7. 响应式与暗色

MasterDetail ≤960 堆叠；暗色用 `--bg-*` / 选中态同用户组织树范式。

## 8. 跨库复刻清单

- [ ] 左组织 +「全部岗位」+ 右 AiCrud
- [ ] persist `system-post`；aside 260/72
- [ ] 岗位编码自动生成与字典类型/状态
- [ ] 可换控件；保留组织驱动列表与流程 assignee 语义说明
