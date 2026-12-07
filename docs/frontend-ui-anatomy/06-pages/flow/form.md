# 流程表单

**ID**: `PAGE.flow.form`
**源码**:
- `forge-admin-ui/src/views/flow/form.vue`
- 样式：`forge-admin-ui/src/views/flow/flow-workbench.css`
- 设计器：`FlowFormCreateDesigner`；预览：`FlowFormCreateRenderer`
**模式/壳**: `PATTERN.custom`（`flow-workbench-page` 工具栏+提示+表）· 用户壳

## 1. 信息架构与结构树

```text
.flow-workbench-page
  grid-template-rows: auto auto minmax(0,1fr)   ← 有 .panel-hint 时三行
  height:100%; border 1px; radius 6; overflow:hidden
├─ .panel-toolbar
│   filters：名称 input(180)+search · 状态 select(110) · 查询 · 重置
│   actions：新增表单 primary
├─ .panel-hint
│   n-alert info bordered=false
│   「仅用于未绑定业务应用的独立流程；业务应用请到应用中心…」
└─ .table-region
    n-data-table.workbench-table flex-height
    分页：10/20/50；pageSize 变更回第 1 页
Teleport→body 弹层：
├─ 元数据弹 600px mask-closable=false
│   名称* · Key*(编辑锁；字母开头\w*) · 类型* · 分类 · 数据模式 · 描述×3
├─ 设计器弹 95vw × 90vh mask-closable=false
│   .h-full.-m-4 → FlowFormCreateDesigner v-model schema @save
└─ 预览弹 800px
    FlowFormCreateRenderer :schema read-only
```

行操作：「设计」主链 + 更多 ellipsis（预览 / 发布 / 编辑 / 复制 / 删除）；状态列行内 `NSwitch`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 工作台面板 | 圆角 6；边 1px；高 100% | `--bg-primary` / `--border-light` |
| 工具栏 | pad `10px 12px`；gap `10×12`；底边 | `flow-workbench.css` |
| 名称/状态筛 | 180 / 110 | 行内 style |
| 提示条区 | pad `0 12`；alert margin `8px 0` | `.panel-hint` |
| 表区 | pad `8 12 12`；gap 8 | |
| 名称/Key/类型列 | 180 / 150 / 100 | DictTag 类型 |
| 数据模式/发布/状态 | 140 / 90 / 100 | 发布 NTag success\|default |
| 版本/描述/时间 | 80 / 200 / 160 | 描述 ellipsis |
| 操作列 | 168 fixed；链 gap 12；更多 22×22 | `.flow-row-actions` |
| 元数据弹 | 600；label 100 left | |
| 设计器弹 | 95vw × 90vh；内容负 margin 吃掉 card pad | |
| 预览弹 | 800 | read-only renderer |
| ≤760px | toolbar-actions 整行两端对齐 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 草稿/已发布 | NTag default「草稿」/ success「已发布」 | `publishStatus===1` |
| 启停 | 行内 Switch；mutation 锁时 disabled | enable/disable API |
| 发布禁用 | 更多「发布」disabled 当无 `formSchema` 或锁 | |
| 设计中 | 大弹加载 schema JSON.parse | 「设计」 |
| 未设计预览 | toast「表单尚未设计」 | 预览 |
| mutation 锁 | `mutationLocks` Set：`action:id` | 防重复点 |
| Key 冲突 | 新建前 `checkFormKeyExists` | toast 已存在 |
| 删除确认 | `$dialog.warning` 点名 | 更多→删除 |

## 4. 交互步骤

1. 挂载 `loadData`：`getFormPage` 填 records/total。
2. 查询/重置改 `queryParams` 并 page=1。
3. 新增/编辑元数据 → 600 弹校验 → create/update；新建先查 Key 唯一。
4. 「设计」拉详情 schema → 95vw 设计器；`@save` → `updateForm({formSchema: JSON.stringify})` 后关弹刷新。
5. 「预览」无 schema 则警告；有则 800 只读渲染。
6. 「发布」`publishForm`；失败提示确认已设计。
7. 「复制」`copyForm(id, name_副本)`；「删除」确认后 delete。
8. Switch 切换启停；所有写操作走 `tryLockMutation`/`unlockMutation`。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| `flow-workbench.css` | 统一非 AiCrud 工作台外壳 |
| `FlowFormCreateDesigner` | 可视化拖拽；v-model schema；@save |
| `FlowFormCreateRenderer` | 只读预览 |
| `DictTag` | `flow_form_type`、`sys_flow_data_mode` |
| `useDict` | 另含 `sys_enable_disable` |
| `NDropdown` + 更多 | 预览/发布/编辑/复制/删除 |

字段：`formName/formKey/formType/formCategory/defaultDataMode/description/formSchema/publishStatus/status/version/createTime`。默认 `formType=dynamic`，`defaultDataMode=PROCESS_ONLY`。

## 6. 空态 / Loading / 错误

- 表 loading：`loading` 绑 table；分页仍可见。
- 空表：Naive 空态；无 IllustratedEmpty。
- 加载失败 toast「加载数据失败」。
- 设计器保存失败 toast；Key 冲突单独提示。

## 7. 响应式与暗色

- `≤760px`：工具栏 actions 换行两端对齐（workbench CSS）。
- 设计器弹近全屏；小屏仍 95vw/90vh。
- 暗色：面板变量；行操作 hover `--primary-color`。
- 提示 alert 无边框，暗色跟 NAlert。

## 8. 跨库复刻清单

- [ ] 使用 `flow-workbench-page` 三区结构（工具栏/提示/表），圆角 6 细边框
- [ ] 独立流程 vs 应用中心职责提示文案保留
- [ ] 元数据弹与近全屏设计器弹分离；设计器负 margin 吃 pad
- [ ] 发布态 Tag + 行内启停 Switch + mutation 锁
- [ ] Key 规则：字母开头，仅字母数字下划线；编辑锁 Key
- [ ] 可替换：FormCreate 实现；不可丢：未设计不可发布

### 实现备注（复刻锚点）

- `flow-workbench.css` 用 `:has(> .panel-hint)` 切换两行/三行 grid，去掉 hint 时勿漏改。
- 设计器弹 `Teleport` + 负 margin 是为贴齐 card 内容区；换 UI 库时需等价「吃掉内边距」。
- `mutationLocks` 按 `action:id` 粒度锁，发布/复制/删除/状态/schema 互不误伤。
- 分页 pageSizes `[10,20,50]`，与模型卡墙 `[12,24,48]` 不同，复刻勿混用。
- 行内 Switch 的 disabled 绑 `isMutationLocked('status', row)`，避免连点翻转。
