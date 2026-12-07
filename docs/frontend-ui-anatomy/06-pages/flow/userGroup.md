# 用户组

**ID**: `PAGE.flow.userGroup`
**源码**:
- `forge-admin-ui/src/views/flow/userGroup.vue`
- `UserSelectModal`（`@/components/common/UserSelectModal.vue`）
- API：`/api/flow/org/groups` + `flowApi.getUserGroupMembers` / `addUserGroupMembers` / `removeUserGroupMembers`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳；根 `min-height:0; height:100%`

## 1. 信息架构与结构树

```text
.flow-user-group-page
├─ AiCrudPage
│   api=/api/flow/org/groups
│   hide-selection · hide-batch-delete · load-detail-on-edit
│   add-button-text=新增用户组
│   search-grid-cols=3 · max-visible=3 · y-gap=8 · label=72
│   edit-grid-cols=2 · label left 92 · modal-width=720
│   搜索：keyword（编码或名称）· status
│   列：
│     SystemTableCell(avatar+名称+编码) → showEdit
│     memberCount w88 · status Tag w88
│     remark min220 ellipsis · updateTime w168
│     action w180：成员 / 编辑 / 删除
│   编辑 schema：
│     divider「基础信息」
│     groupName* (+autoCode) · groupCode*(仅新建；pattern \w[\w.:-]*)
│     status radio · remark textarea span2 rows3
└─ UserSelectModal
    title=`维护成员：{groupName}`
    multiple · user-status=1 · allow-empty
    :selected-users 映射自 members
    @confirm → diff 增删成员
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页面根 | height 100%；min-height 0 | 无额外边框 |
| 搜索 | 3 列；label 72；yGap 8 | |
| 用户组列 | minWidth 220；avatar 双行 | SystemTableCell |
| 成员数/状态 | 88 / 88 | DictTag forceTag |
| 备注/时间/操作 | min220 / 168 / 180 | |
| 编辑弹 | 720px；2 列；label 92 | |
| 编码规则 | `^\w[\w.:-]*$` | 保存后不可改（编辑 vIf 隐藏） |
| 成员弹 | UserSelectModal 默认尺寸 | multiple；允许空选 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 启停 | 列 Tag；编辑 radio | `sys_enable_disable` |
| 新建编码 | 名称 autoCode；可手改 | `createAutoCodeSync(groupCode)` |
| 编辑隐藏编码 | `vIf: !formData.id`；submit strip groupCode | |
| 成员加载中 | `memberLoading` 防重入 | openMembers |
| 成员无变更 | confirm 后直接 return | added/removed 皆空 |
| 成员更新成功 | toast；关弹；refresh 列表成员数 | |
| 无批选 | hide-selection | |

## 4. 交互步骤

1. 进入：AiCrud page；字典启停。
2. 关键字/状态筛选；「新增用户组」→ 720 弹填名称/编码/状态/备注。
3. 点单元格或「编辑」→ detail → 改名称/状态/备注（无编码）。
4. 「成员」：`getUserGroupMembers` → 打开 UserSelectModal，预选当前成员。
5. 确认选择：计算 added/removed → `addUserGroupMembers` / `removeUserGroupMembers`（userIds 字符串集）。
6. 成功后重新拉成员并 `crudRef.refresh()` 更新成员数。
7. 「删除」走 AiCrud handleDelete。
8. 成员加载失败 toast「加载用户组成员失败…」。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `AiCrudPage` | 组主数据 CRUD |
| `SystemTableCell` | avatar + 交互编辑 |
| `UserSelectModal` | `v-model:show`、`multiple`、`allow-empty`、`selected-users`、`@confirm` |
| `DictTag` | 状态 |
| `flowApi` | 成员读写 |

成员映射 UI：`userId→id`，`realName||username` 作展示名。提交前 trim `groupCode/groupName/remark`。

## 6. 空态 / Loading / 错误

- 列表：AiCrud 空/loading。
- 成员弹：打开前请求；失败不打开（catch toast）。
- 更新成员失败：toast，保持弹层（除非成功路径关闭）。
- 编码校验失败：pattern 提示「仅支持字母、数字及 _ . : -」。

## 7. 响应式与暗色

- 无页面 media；AiCrud + Modal 自适应。
- 暗色：无自定义；SystemTableCell/UserSelect 跟随主题。
- 操作列 180 在窄表依赖 AiCrud 横滚（若有）。

## 8. 跨库复刻清单

- [ ] 组 CRUD（720）与成员选择（UserSelectModal）分离
- [ ] 成员 diff 增量 add/remove，而非整表覆盖
- [ ] 编码仅新建；pattern 与 labelTip「保存后不可改」
- [ ] 单元格 avatar + 「成员」主操作
- [ ] allow-empty 允许清空成员；user-status=1 仅启用用户
- [ ] 可替换：选人组件；不可丢：diff API 与 refresh 成员数

### 实现备注（复刻锚点）

- 成员 `userId` 一律 `String` 再进 Set，避免数字/字符串 id 对不上导致假 diff。
- `allow-empty` 允许清空组；确认时若 added/removed 都空则不打 API。
- 列表「成员数」依赖 refresh，成员弹成功路径必须 `crudRef.refresh()`。
- 搜索只有 keyword + status 两字段，但 `search-grid-cols=3`，第三列留白属 AiCrud 栅格行为。
- 「新增用户组」文案与系统组织用户页区分，避免运营混淆。
- 成员弹 title 动态拼接 groupName，空名时仍有前缀「维护成员：」。
- 删除走 AiCrud，不在本页自定义 dialog。
- 编码 `labelTip` 同时说明自动生成与保存后不可改，编辑态直接隐藏字段。
- 状态默认 1；`beforeSubmit` 空值回落 1。
- 行操作「成员」排在编辑/删除前，强调组的核心动作是维护人。
- `UserSelectModal` `user-status=1` 过滤停用账号。
- AiCrud `api` 与 `api-config` 同时声明，详情/删路径走 config。
