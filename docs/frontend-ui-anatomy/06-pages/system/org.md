# 组织管理

**ID**: `PAGE.system.org`
**源码**:
- `forge-admin-ui/src/views/system/org.vue`（页面内含树、成员 AiCrud、岗位列表、组织/用户/岗位编辑驱动）
- `forge-admin-ui/src/components/common/MasterDetailWorkspace.vue`
- `forge-admin-ui/src/components/common/PremiumTree.vue`
- `forge-admin-ui/src/components/common/organization-tree-icons`（节点图标/色调）
- `forge-admin-ui/src/components/DictTag.vue`、`SystemTableCell.vue`
**模式/壳**: `PATTERN.master-detail` + `PATTERN.aicrud-workbench` + 右区 Tabs；用户壳 + SystemPageLayout

## 1. 信息架构与结构树

```text
.system-org-page
└─ MasterDetailWorkspace (persist-key=system-org, aside=260, collapsed=64)
   ├─ #aside .org-tree-panel
   │   ├─ header：标题「组织架构」+ 摘要；[+ 顶级组织] [收起]
   │   ├─ content（滚动）：PremiumTree + 节点 actions；空态 n-empty
   │   └─ 折叠 hint「组织架构」
   └─ .org-detail-panel
       └─ n-tabs (line, animated)
           ├─ 用户：只读 AiCrud（hide-add/batch/selection）+ toolbar「添加用户」
           └─ 岗位：panel-header + 搜索/刷新 + 自研 post-item 列表
└─ 隐藏/驱动 AiCrud（组织编辑、用户快捷编辑等，modal≈960）
└─ 各类确认与选人弹层（见源码后半）
```

滚动：左侧树 content；右侧 tabs 内 member-body / post-list 各自滚动。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside / 折叠 | 260 / 64 | props（折叠宽比 user 的 72 更窄） |
| 树头操作 | quaternary circle small；+ 新增顶级 | `data-assistant-guide=add-org` |
| 右 Tabs | Naive line + animated | `.org-workspace-tabs` |
| 岗位头 | h2 + primary small「新增岗位」 | 无选中组织时 disabled |
| 岗位搜索行 | n-input small + 刷新 circle | placeholder「搜索岗位名称 / 编码」 |
| 岗位行 | `.post-item`；选中 `is-selected`；右侧 DictTag + 编辑/删除 icon 按钮 | `type-error` 删除 |
| 成员表 | page-size 10；scroll-x 700；search 3 列可见 | `dragScroll:false` |
| 组织/岗位编辑弹 | modal-width 960；edit-grid 24；system-edit-form | 驱动 AiCrud |

页面 scoped 样式与 user 组织树同构（header/选中浅蓝底）；完整规则见 `org.vue` `<style>` 段。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 全部组织 vs 选中节点 | `isShowAllOrganizations`；成员/岗位 CTA disabled | 树选中 / 清空 |
| 左栏折叠 | aside 64；hint | toggle |
| 树加载/空 | spin / empty | load |
| Tab 用户/岗位 | `orgWorkspaceTab` | 切换 |
| 岗位选中 | post-item is-selected | click / Enter / Space |
| 岗位过滤 | keyword 本地过滤 | 输入 |
| 添加用户 | 选人面板；需已选组织 | toolbar 按钮 |
| 增删改组织/岗位 | 树 actions / 弹层 / confirm | 节点菜单与行按钮 |

## 4. 交互步骤

1. 挂载加载左树；可选中节点驱动右侧成员 `beforeLoadUserList` 与岗位 `loadPostList`。
2. 树头「新增顶级组织」→ 组织 AiCrud 新增；节点 actions：增子级/编辑/删除等（`handleOrgTreeAction`）。
3. 「用户」Tab：搜索账号等；「添加用户」打开选人（未选组织禁用）。
4. 「岗位」Tab：搜索 → 点行选中 → 编辑/删除；「新增岗位」绑当前组织。
5. 收起左栏仍可点 hint 展开；宽度持久化 `system-org`。
6. 删除岗位/组织走确认；成功后刷新树或列表。

## 5. 子组件与数据依赖

- `PremiumTree`：`key-field=id` `label-field=orgName`；`get-node-icon/tone`；`actions` + `@action`。
- 成员 `AiCrudPage`：仅 list/detail；无新增删除勾选。
- 岗位列表自研 DOM，状态用 `DictTag` + `NORMAL_DISABLE_DICT`。
- 隐藏 AiCrud 承载组织/岗位表单 schema（`buildSystem*` 或页内 schema）。
- UI 字段：`orgName`、`postName`/`postCode`/`postType`/`postStatus`、用户展示列。

## 6. 空态 / Loading / 错误

- 树空「暂无组织数据」；岗位空「暂无岗位」。
- 岗位 `n-spin`；成员表 AiCrud loading。
- 接口错误全局 message；无整页错误卡。

## 7. 响应式与暗色

- ≤960px MasterDetail 堆叠。
- 暗色跟随 `--bg-*` / `--text-*`；选中态与用户页同系浅蓝/深底（见页内 `.dark` 若有，否则依赖 token）。

## 8. 跨库复刻清单

- [ ] 左树定右 Tabs（用户只读表 + 岗位自研列表）
- [ ] aside 260、折叠 64、persist `system-org`
- [ ] 组织操作在树；添加用户/岗位在右区且依赖选中组织
- [ ] 岗位行键盘可选（Enter/Space）
- [ ] 可换控件库；不可丢 MasterDetail + 组织驱动过滤
