# 投递记录

**ID**: `PAGE.system.collaboration.deliveries`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/deliveries.vue`
- `forge-admin-ui/src/views/system/collaboration/CollaborationDetailModal.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.collaboration-deliveries-page
└─ AiCrudPage api=/system/collaboration/deliveries
└─ 弹层: 投递记录详情
```



滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 90 },
  { prop: 'messageId', label: '消息ID', width: 110 },
  { prop: 'userId', label: '用户ID', width: 90 },
  { prop: 'userAccount', label: '账号', width: 120, showOverflowTooltip: true, render: row => row.userAccount || '-' },
  { prop: 'userName', label: '姓名', width: 100, showOverflowTooltip: true, render: row => row.userName || '-' },
  {
    prop: 'connectionId',
    label: '连接',
    width: 180,
    showOverflowTooltip: true,
    render: row => connectionLabel(row.connectionId),
  },
  {
    prop: 'platform',
    label: '平台',
    width: 110,
    render: row => (row.platform ? h(DictTag, { dictType: 'sys_collab_platform', value: row.platform, size: 'small' }) : '-'),
  },
  { prop: 'title', label: '消息标题', minWidth: 180, showOverflowTooltip: true },
  {
    prop: 'deliveryStatus',
    label: '投递状态',
    width: 100,
    render: row => h(DictTag, { dictType: 'sys_collab_delivery_status', value: row.deliveryStatus, size: 'small' }),
  },
  { prop: 'deliveryAttempts', label: '投递次数', width: 90 },
  { prop: 'externalId', label: '外部消息ID', width: 150, showOverflowTooltip: true },
  { prop: 'lastErrorCode', label: '最近错误码', width: 120, showOverflowTooltip: true },
  { prop: 'lastAttemptTime', label: '最近投递时间', width: 160 },
  { prop: 'nextRetryTime', label: '下次重试时间', width: 160 },
  { prop: 'createTime', label: '创建时间', width: 160 },
  {
    prop: 'action',
    label: '操作',
    width: 140,
    fixed: 'right',
    actions: [
      {
        label: '查看详情',
        key: 'detail',
        type: 'primary',
        onClick: handleViewDetail,
      },
      {
        label: '重试',
        key: 'retry',
        type: 'primary',
        visible: row => row.deliveryStatus === 'FAILED',
        onClick: handleRetry,
      },
    ],
  },
])

const detailFields = computed(() => [
  { key: 'id', label: '接收人记录ID' },
  { key: 'messageId', label: '消息ID' },
  { key: 'userId', label: '用户ID' },
  { key: 'userAccount', label: '登录账号' },
  { key: 'userName', label: '姓名' },
  { key: 'connectionId', label: '连接', render: row => connectionLabel(row.connectionId) },
  { key: 'platform', label: '平台', dictType: 'sys_collab_platform' },
  { key: 'title', label: '消息标题' },
  { key: 'deliveryStatus', label: '投递状态', dictType: 'sys_collab_delivery_status' },
  { key: 'deliveryAttempts', label: '投递次数' },
  { key: 'externalId', label: '外部消息ID' },
  { key: 'lastErrorCode', label: '最近错误码' },
  { key: 'lastAttemptTime', label: '最近投递时间' },
  { key: 'nextRetryTime', label: '下次重试时间' },
  { key: 'createTime', label: '创建时间' },
  { key: 'messageContent', label: '推送消息内容', pre: true },
])

function handleViewDetail(row) {
  detailRow.value = row
  detailVisible.value = true
}

function connectionLabel(connectionId) {
  const option = connectionOptions.value.find(item => item.value === connectionId)
  return option ? option.label : String(connectionId ?? '-')
}

async function handleRetry(row) {
  try {
    const res = await retryDelivery(row.id)
    if (res.code === 200) {
      window.$message.success(res.data || '已重新投递')
      crudRef.value?.refresh()
    }
  }
  catch {
    window.$message.error('重试失败')
  }
}
</script>

<style scoped>
.collaboration-deliveries-page {
  height: 100% | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 投递记录详情 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.collaboration.deliveries`，壳层 `SystemPageLayout` 包裹；组件名 `CollaborationDeliveries`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：投递记录详情；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：collaboration/deliveries.vue=179，collaboration/CollaborationDetailModal.vue=86。
- AiCrud `api`：`/system/collaboration/deliveries`；具体 list/detail/add 见源码 `api-config`。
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
