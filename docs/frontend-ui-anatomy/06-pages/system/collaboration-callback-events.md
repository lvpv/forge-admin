# 回调事件

**ID**: `PAGE.system.collaboration.callback_events`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/callback-events.vue`
- `forge-admin-ui/src/views/system/collaboration/CollaborationDetailModal.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.collaboration-callback-events-page
└─ AiCrudPage api=/system/collaboration/callback-events
└─ 弹层: 回调事件详情
```



滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 90 },
  {
    prop: 'connectionId',
    label: '连接',
    width: 180,
    showOverflowTooltip: true,
    render: row => connectionLabel(row.connectionId),
  },
  { prop: 'appConfigId', label: '应用ID', width: 100 },
  { prop: 'eventId', label: '事件ID', width: 160, showOverflowTooltip: true },
  { prop: 'eventType', label: '事件类型', width: 160, showOverflowTooltip: true },
  { prop: 'eventTime', label: '事件时间', width: 160 },
  { prop: 'signatureStatus', label: '验签状态', width: 100 },
  {
    prop: 'processStatus',
    label: '处理状态',
    width: 100,
    render: row => h(DictTag, { dictType: 'sys_collab_callback_status', value: row.processStatus, size: 'small' }),
  },
  { prop: 'retryCount', label: '重试次数', width: 90 },
  { prop: 'nextRetryTime', label: '下次重试时间', width: 160 },
  { prop: 'errorCode', label: '错误码', width: 120, showOverflowTooltip: true },
  { prop: 'errorSummary', label: '错误摘要', minWidth: 180, showOverflowTooltip: true },
  {
    prop: 'action',
    label: '操作',
    width: 100,
    fixed: 'right',
    actions: [
      { label: '查看详情', key: 'detail', type: 'primary', onClick: handleViewDetail },
    ],
  },
])

const detailFields = computed(() => [
  { key: 'id', label: '事件ID' },
  { key: 'connectionId', label: '连接', render: row => connectionLabel(row.connectionId) },
  { key: 'appConfigId', label: '应用ID' },
  { key: 'eventId', label: '外部事件ID' },
  { key: 'eventType', label: '事件类型' },
  { key: 'eventTime', label: '事件时间' },
  { key: 'signatureStatus', label: '验签状态' },
  { key: 'processStatus', label: '处理状态', dictType: 'sys_collab_callback_status' },
  { key: 'retryCount', label: '重试次数' },
  { key: 'nextRetryTime', label: '下次重试时间' },
  { key: 'claimedBy', label: '处理Worker' },
  { key: 'claimTime', label: '领取时间' },
  { key: 'createTime', label: '创建时间' },
  { key: 'updateTime', label: '更新时间' },
  { key: 'errorCode', label: '错误码', span: 2 },
  { key: 'errorSummary', label: '错误摘要', span: 2, pre: true },
])

function handleViewDetail(row) {
  detailRow.value = row
  detailVisible.value = true
}

function connectionLabel(connectionId) {
  const option = connectionOptions.value.find(item => item.value === connectionId)
  return option ? option.label : String(connectionId ?? '-')
}
</script>

<style scoped>
.collaboration-callback-events-page {
  height: 100% | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 回调事件详情 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.collaboration.callback_events`，壳层 `SystemPageLayout` 包裹；组件名 `CollaborationCallbackEvents`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：回调事件详情；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：collaboration/callback-events.vue=140，collaboration/CollaborationDetailModal.vue=86。
- AiCrud `api`：`/system/collaboration/callback-events`；具体 list/detail/add 见源码 `api-config`。
- 仅列影响 UI 的字段：以表格 columns / 表单 schema / 详情描述列表为准（字典 Tag、状态开关、名称/编码主字段）。

## 6. 空态 / Loading / 错误

- 空态：AiCrud/NEmpty 默认或页内 content-state。
- Loading：按钮 `:loading`、表格 loading、局部 `n-spin`；避免整页无意义遮罩。
- 错误：`$message` / Alert / Empty 重试；只读日志类无编辑提交。

## 7. 响应式与暗色

- 含 MasterDetail 时 `≤960px` 上下堆叠；含 `isNarrow`/`100vw` 弹层的页面在窄屏改为近全屏。
- 颜色使用 `--bg-primary` / `--bg-secondary` / `--text-*` / `--border-light` / `--primary-color`；`.dark` 下由主题变量切换。
- 横向工具条在窄屏允许换行（多数页 `flex-wrap`）。

## 8. 跨库复刻清单

- [ ] AiCrud Schema 驱动：search/columns/editSchema 分离
- [ ] 保留信息架构（主从/Tabs/顶栏上下文）与无额外页面白卡 padding
- [ ] 保留空态/加载/错误可恢复路径
- [ ] 系统色走 CSS 变量，暗色可切换
- [ ] 可替换 Naive 控件为他库，但操作图标与确认链路对齐 DESIGN
- [ ] 复刻前再读一遍上列源码，核对文案与权限点（`v-hasPermi` / 按钮显隐）
