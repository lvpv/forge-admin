# 流程分类

**ID**: `PAGE.flow.category`
**源码**:
- `forge-admin-ui/src/views/flow/category.vue`
- 依赖：`SystemTableCell`、`DictTag`、`NTreeSelect`、`NDropdown`
- API：`flowApi.getCategoryTree` / `getCategoryTreeSelect` / `createCategory` / `updateCategory` / `enableCategory` / `disableCategory` / `deleteCategory`
**模式/壳**: `PATTERN.custom`（工具栏 + flex-height 树表面板）· 用户壳；外框交给壳与 `SystemPageLayout`，页面自建单层细边框面板，勿再套营销大卡

## 1. 信息架构与结构树

```text
.flow-category-page
  display:grid; grid-template-rows: auto minmax(0,1fr)
  height:100%; min-height:0; overflow:hidden
  border:1px; border-radius:6px; background:--bg-primary
├─ .panel-toolbar（固定不滚；底边分隔）
│   ├─ .toolbar-filters（wrap；gap 8）
│   │   n-input.filter-name「分类名称」prefix=search · Enter→handleSearch
│   │   n-input.filter-code「分类编码」· Enter
│   │   n-select.filter-status 启停字典 · update:value 即查
│   │   NButton secondary「查询」· quaternary「重置」
│   └─ .toolbar-actions（margin-left:auto）
│       .result-summary「N 个分类」|「暂无分类」
│       NButton primary「新增分类」icon=add
└─ .table-region（padding 8 12 12；滚动落在 table body）
    n-data-table.category-table
      size=medium · flex-height · default-expand-all · row-key=id
      列：
        分类 SystemTableCell(title=name, subtitle=code, interactive→编辑)
        层级「L{level}」w72 · 排序 w72 · 状态 DictTag w96
        创建时间 w168 · 操作 w168 fixed
          「编辑」·「添加子级」· NDropdown 更多(ellipsis 22×22)
同级挂载（不占 grid）：
└─ n-modal preset=card width=480 mask-closable=false
    title：新增分类 | 新增子分类 | 编辑分类
    form label-left width=80
      父分类 TreeSelect（可空=顶级；default-expand-all）
      分类名称* · 分类编码*（编辑 disabled；新增 autoCode）
      排序 input-number min0 满宽 · 状态 Switch 启/禁
      描述 textarea rows=3
    footer：取消 · 确定(loading)
```

`displayTree` 对 `rawTree` 做本地递归过滤：名称/编码子串 + 状态精确；子命中时保留祖先。`resultSummary` = `countTreeNodes(displayTree)`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页面面板 | 高 100%；圆角 6；边 1px；overflow hidden | `--bg-primary` / `--border-light` |
| 工具栏 | pad `10px 12px`；flex wrap；gap `10px 12px`；底边 1px | |
| 筛名称/编码/状态 | 宽 180 / 140 / 110 | `.filter-name/code/status` |
| 结果摘要 | 字 12 | `--text-tertiary` (#6b7280) |
| 表区 | pad `8px 12px 12px`；列 flex 1；min-height 0 | |
| 首列 | minWidth 220；td flex 垂直居中；展开触发器不伸缩 | `:deep` 首列规则 |
| SystemTableCell | flex 1 1 auto；min-width 0 | interactive |
| 层级/排序 | width 72 | `L{n}` 纯文本 |
| 状态列 | width 96；DictTag bordered=false | `sys_enable_disable` |
| 时间/操作 | 168 / 168 | 操作 fixed right |
| 行操作链 | gap 12；字 13；行高 22；nowrap | `.flow-category-row-actions` |
| 更多按钮 | 22×22；色 tertiary；hover primary | `.flow-category-more-btn` |
| 编辑弹 | 480px；label 80 left | mask 不可点关 |
| ≤760px | 筛 `width:100%; flex:1 1 140`；actions 整行 space-between | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 初次/刷新 loading | `n-data-table :loading` | `fetchData` |
| 过滤空 | 摘要「暂无分类」；表无行 | 本地 filter 后 count=0 |
| 树展开 | 默认全部展开 | `default-expand-all` |
| 启用/禁用 | 列 Tag；更多文案「停用/启用」 | enable/disable API |
| 新增顶级 | 标题「新增分类」；parentId null；编码可自动 | 工具栏 |
| 新增子级 | 标题「新增子分类」；parentId=行 id | 行「添加子级」 |
| 编辑 | 编码 disabled；点单元格或「编辑」 | `isEdit` |
| 删除确认 | `$dialog.warning` 文案含分类名 | 更多→删除 |
| 提交中 | 确定按钮 `:loading` | `submitLoading` |
| 校验失败 | 名称/编码红字；无 toast | form rules |

## 4. 交互步骤

1. `onMounted`：并行拉分类树与树选择（`getCategoryTreeSelect(false)`）映射为 TreeSelect options。
2. 输入名称/编码后 Enter，或改状态、点「查询」：只触发 computed 过滤（`handleSearch` 空实现占位）。
3. 「重置」清空三筛；摘要与树即时反映。
4. 「新增分类」：`categoryCodeAuto.reset()`；弹 480；名称 watch → autoCode；可选手动改编码。
5. 「添加子级」：同弹，预填父级。
6. 编辑：回填行字段；编码锁定；确定走 update。
7. 更多 ellipsis：切换启停立即请求；删除二次确认后 delete。
8. 操作区 `stopPropagation`，避免触发行选/展开。
9. 成功：toast + 关弹 + `fetchData`；无全局快捷键。

## 5. 子组件与数据依赖

| 组件/API | 职责 / UI 相关 props·事件 |
|----------|---------------------------|
| `SystemTableCell` | `title`/`subtitle`/`interactive`/`tooltip`/`onActivate`→编辑 |
| `DictTag` | `dictType=sys_enable_disable`；`bordered=false` |
| `NTreeSelect` | 弹层父分类；`clearable`；`default-expand-all` |
| `NDropdown` | options：toggle / delete（删除项 error 色） |
| `createAutoCodeSync` | scene=`categoryCode`；仅新建 |
| `flowApi.*` | 树查询与分类 CRUD/启停 |

影响 UI 字段：`id`、`parentId`、`categoryName`、`categoryCode`、`level`、`sortOrder`、`status`、`description`、`children`、`createTime`。

## 6. 空态 / Loading / 错误

- Loading：仅表格区域 spin，禁止整页遮罩刷新。
- 空：过滤后空树；摘要「暂无分类」；无 `IllustratedEmpty` / `n-result`。
- 拉取失败：`$message.error('获取分类列表失败')`。
- 启停/删除/提交业务失败：toast `res.message` 或固定文案；校验失败静默。

## 7. 响应式与暗色

- `max-width:760px`：筛控满宽伸缩；工具栏 actions 换行并 `justify-content:space-between`。
- 暗色：面板底/边/摘要色全部 CSS 变量；无独立 `.dark` 块。
- 树表首列 flex 对齐规则亮暗共用；展开占位与标题垂直居中在窄屏仍成立。

## 8. 跨库复刻清单

- [ ] 保留「工具栏 + flex-height 树表」单层圆角 6 细边框面板，勿加第二层白卡 padding
- [ ] 本地递归过滤 + 「N 个分类」摘要
- [ ] 首列双行交互单元格；行内「添加子级」+ 更多启停/删除
- [ ] 新增编码自动同步；编辑锁编码；弹宽约 480；mask 不可关
- [ ] 分类树与模型/模板/任务筛同源 `getCategoryTreeSelect`
- [ ] 可替换：Naive 控件、图标集；不可丢：default-expand-all、父可空、删除确认
