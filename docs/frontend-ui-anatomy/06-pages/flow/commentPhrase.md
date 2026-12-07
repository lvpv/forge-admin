# 常用语

**ID**: `PAGE.flow.commentPhrase`
**源码**:
- `forge-admin-ui/src/views/flow/commentPhrase.vue`
- `forge-admin-ui/src/components/ai-form` → `AiCrudPage`
- 下游消费：`FlowCommentPhraseInput`（待办快批/审批意见，scene=`APPROVE`/`REJECT`/`ALL`）
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳；根容器仅 `height:100%; min-height:0`，**禁止**页面自加 padding / 白卡

## 1. 信息架构与结构树

```text
.flow-comment-phrase-page
└─ AiCrudPage ref=crudRef
   api 基路径 /api/flow/comment-phrases
   api-config：
     list   get@.../page
     detail get@.../:id
     add    post@...
     update put@...
     delete delete@.../:id
   行为开关：
     hide-selection · hide-batch-delete
     load-detail-on-edit · add-button-text=新增常用意见
     search-grid-cols=4 · search-max-visible-fields=4
     search-y-gap=8 · search-label-width=72px
     edit-grid-cols=2 · edit-label-placement=left
     edit-label-align=left · edit-label-width=92px
     modal-width=640px · row-key=id
   ├─ 搜索 schema
   │   keyword(意见) · ownerType(范围, default 0) · scene · status
   ├─ 表格列
   │   content min280 ellipsis
   │   scene DictTag forceTag w100
   │   ownerType DictTag forceTag w110
   │   sortOrder w72 · status DictTag w88 · updateTime w168
   └─ 编辑 schema
       content textarea span2 rows3 maxlength200 showCount *
       scene select default ALL * (+quickCreate dictData)
       ownerType radio default 0 (+quickCreate)
       sortOrder inputNumber 0–999 · status radio default 1
```

约定：搜索不选范围时后端按企业常用查询；无企业权限则回落「我的常用」，**不会**混合两类数据。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页面根 | 高 100%；min-height 0 | 无边框/无 pad |
| 搜索区 | 4 列栅格；label 72；纵缝 8 | AiCrud props |
| 意见列 | minWidth 280；ellipsis + tooltip | |
| 场景/范围/状态列 | 100 / 110 / 88 | `forceTag: true` |
| 排序/更新列 | 72 / 168 | |
| 编辑弹宽 | 640px | `modal-width` |
| 编辑栅格 | 2 列；label 92 left | |
| 意见输入 | rows 3；maxlength 200；字数统计 | span 2 |
| 排序 | min 0 · max 999；占位「越小越靠前」 | |
| 新增按钮文案 | 「新增常用意见」 | 非默认「新增」 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认企业常用 | 搜索 ownerType=0；占位「企业常用（默认）」 | searchSchema default |
| 权限回落我的 | 列表数据源变化（UI 仍同一表） | 后端 |
| 场景 Tag | DictTag `flow_comment_phrase_scene` | 含 ALL 等 |
| 范围 Tag | 数字字典 options | ownerType |
| 启停 | DictTag / 编辑 radio | `sys_enable_disable` |
| 新增提交 | payload 无 id；带 ownerType | `beforeSubmit` |
| 更新提交 | 删除 ownerType 字段（范围不可改） | `beforeSubmit` |
| 无多选 | 无勾选列、无批删 | hide-* props |

## 4. 交互步骤

1. 进入页：`useDict` 拉场景/范围/启停；AiCrud 自动 page 查询。
2. 筛意见关键字、范围、场景、状态 → 查询；四字段始终可见（maxVisible=4）。
3. 点「新增常用意见」→ 640 弹；填意见（≤200）、场景、范围、排序、状态。
4. 场景/范围旁「新增场景/范围」→ 字典 quickCreate → 选项刷新回填。
5. 编辑行：先 detail 再弹；保存时 `content.trim()`，数值 Number 化；更新不传 ownerType。
6. 删除：AiCrud 内置确认流。
7. 关闭：取消按钮；无页面级脏离开钩子。
8. 审批侧：他页 `FlowCommentPhraseInput` 按 scene 点选本页维护的短语（不在本页操作）。

## 5. 子组件与数据依赖

| 组件 | 职责 / UI 相关 |
|------|----------------|
| `AiCrudPage` | 全套 CRUD 壳；见上 props |
| `DictTag` | 列渲染；`forceTag` |
| `useDict` | `flow_comment_phrase_scene` / `flow_comment_phrase_owner_type` / `sys_enable_disable` |
| `toNumberDictOptions` | 范围与状态 value 数字化 |
| `beforeSubmit` | trim、默认值、编辑 strip ownerType |

影响 UI 字段：`id`、`content`、`scene`、`ownerType`、`sortOrder`、`status`、`updateTime`。

## 6. 空态 / Loading / 错误

- 列表空表/骨架/loading：AiCrud 内置，页面不叠第二层 spin。
- 必填：意见、适用场景；失败时字段级提示。
- 接口错误：AiCrud / `$message`；无顶部 `n-alert` 错误条。
- 禁止为刷新整页盖全局遮罩。

## 7. 响应式与暗色

- 窄屏：搜索栅格由 AiCrud 内部折行；本页无额外 `@media`。
- 弹宽 640 在小视口受壳层 `min(…, 100vw-δ)` 一类约束（AiCrud 默认）。
- 暗色：无页面自定义色，跟随 AiCrud 与主题变量。
- Tag 强制色块在暗色下仍靠 DictTag 主题。

## 8. 跨库复刻清单

- [ ] AiCrud Schema 驱动；页面零 padding/白卡
- [ ] 默认企业常用；编辑不可改范围（strip ownerType）
- [ ] 意见 200 字计数；场景/范围可字典 quickCreate
- [ ] 与审批 `FlowCommentPhraseInput` 的 scene 码对齐
- [ ] hide-selection / hide-batch-delete / modal 640 / label 92
- [ ] 可替换：Naive/AiForm 实现；不可丢：上述数据约定

### 实现备注（复刻锚点）

- `add-button-text` 必须是「新增常用意见」，避免与通用「新增」混淆。
- 搜索 `ownerType` 占位文案写明「企业常用（默认）」，与后端无权限回落行为一致。
- 审批侧点选短语时按 `scene` 过滤；本页维护 ALL 场景可供多入口复用。
