# 任务日志

**ID**: `PAGE.system.job_log_list`
**源码**:
- `forge-admin-ui/src/views/system/job-log-list.vue`
**模式/壳**: `PATTERN.custom`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.job-log-list
└─ 自定义布局（详见源码 template）
   · .overview-strip
   · .overview-content
   · .overview-identity
   · .overview-name
   · .overview-group
   · .overview-metrics
   · .overview-metric
```

> 可选任务 overview 条 + 过滤工具栏 + 日志表/详情。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 220,
      render: row => h('div', { class: 'task-cell' }, [
        h('strong', row.jobName || '-'),
        h('span', row.jobGroup || '未分组'),
      ]),
    })
  }

  tableColumns.push(
    {
      title: '状态 / 来源',
      key: 'status',
      width: 170,
      render: row => h('div', { class: 'status-source-cell' }, [
        h(DictTag, {
          options: jobStatusOptions.value,
          value: String(row.status),
          size: 'small',
        }),
        h('span', { class: 'trigger-source' }, [
          h('i', { class: 'i-material-symbols:bolt-outline-rounded' }),
          getDictLabel(triggerTypeOptions.value, row.triggerType),
        ]),
      ]),
    },
    {
      title: '开始时间',
      key: 'startTime',
      width: 174,
      render: row => renderDateTimeCell(resolveJobLogStartedAt(row)),
    },
    {
      title: '执行时长',
      key: 'duration',
      width: 112,
      render: row => h('span', { class: 'duration-value' }, formatDuration(row.duration)),
    },
    {
      title: '重试',
      key: 'retryCount',
      width: 86,
      render: (row) => {
        const retryCount = Number(row.retryCount || 0)
        return h('span', {
          class: ['retry-value', { 'has-retry': retryCount > 0 }],
        }, retryCount > 0 ? `${retryCount} 次` : '—')
      },
    },
  )

  if (canViewDetail.value) {
    tableColumns.push({
      title: '操作',
      key: 'action',
      width: 92,
      fixed: 'right',
      render: row => h(NButton, {
        text: true,
        type: 'primary',
        size: 'small',
        onClick: (event) => {
          event.stopPropagation()
          handleViewDetail(row)
        },
      }, { default: () => '查看详情' }),
    })
  }
  return tableColumns
})

function getDictLabel(options, value) {
  return options.find(option => String(option.value) === String(value))?.label || (value ?? '-')
}

function renderDateTimeCell(value) {
  if (!value)
    return h('span', { class: 'empty-value' }, '—')
  const parsed = dayjs(value)
  if (!parsed.isValid())
    return h('span', { class: 'empty-value' }, '-')
  return h('time', { class: 'date-time-cell', datetime: parsed.toISOString() }, [
    h('strong', parsed.format('YYYY-MM-DD')),
    h('span', parsed.format('HH:mm:ss')),
  ])
}

function rowProps(row) {
  if (!canViewDetail.value)
    return {}
  return {
    class: 'is-detail-row',
    tabindex: 0,
    onClick: () => handleViewDetail(row),
    onKeydown: (event) => {
      if (event.target !== event.currentTarget || !['Enter', ' '].includes(event.key))
        return
      event.preventDefault()
      handleViewDetail(row)
    },
  }
}

function currentQuery() {
  return buildJobLogQuery(filters, {
    jobConfigId: props.jobConfigId,
    jobName: props.jobName,
  })
}

async function loadLogList() {
  loading.value = true
  try {
    const response = await request.get('/job/log/page', {
      params: {
        pageNum: pagination.page,
        pageSize: pagination.pageSize,
        ...currentQuery(),
      },
    })
    logList.value = response.data?.records || response.data?.list || []
    pagination.itemCount = Number(response.data?.total || 0)
  }
  catch (error) {
    console.error('加载任务日志失败:', error)
    window.$message.error('加载任务日志失败')
  }
  finally {
    loading.value = false
  }
}

async function loadOverview() {
  if (!props.jobConfigId) {
    overview.value = { recentExecutions: [], consecutiveFailures: 0 }
    return
  }
  overviewLoading.value = true
  try {
    const response = await getJobOverview(props.jobConfigId)
    overview.value = response.data || { recentExecutions: [], consecutiveFailures: 0 }
  }
  catch (error) {
    console.error('加载任务概览失败:', error)
    window.$message.error('加载任务概览失败')
  }
  finally {
    overviewLoading.value = false
  }
}

function handleSearch() {
  pagination.page = 1
  loadLogList()
}

function resetFilters() {
  filters.jobName = ''
  filters.jobGroup = ''
  filters.status = null
  filters.triggerType = null
  filters.dateRange = null
  handleSearch()
}

async function handleViewDetail(row) {
  if (!canViewDetail.value)
    return
  detail.value = null
  detailVisible.value = true
  detailLoading.value = true
  try {
    const response = await getJobLogDetail(row.id)
    detail.value = response.data || null
  }
  catch (error) {
    console.error('加载日志详情失败:', error)
    window.$message.error('加载日志详情失败')
  }
  finally {
    detailLoading.value = false
  }
}

function openFlowHistory() {
  if (!canViewFlowHistory.value || !detail.value?.processInstanceId)
    return
  detailVisible.value = false
  router.push({
    path: '/flow/monitor',
    query: { processInstanceId: String(detail.value.processInstanceId) },
  })
}

async function handleExport() {
  if (!canExport.value)
    return
  exportLoading.value = true
  try {
    const response = await exportJobLogs(currentQuery())
    downloadBlobResponse(response, '定时任务执行日志.xlsx')
    window.$message.success('日志导出成功')
  }
  catch (error) {
    console.error('导出任务日志失败:', error)
    window.$message.error(error?.message || '导出任务日志失败')
  }
  finally {
    exportLoading.value = false
  }
}

function downloadBlobResponse(response, fallbackName) {
  const blob = response?.data instanceof Blob ? response.data : response
  if (!(blob instanceof Blob))
    throw new TypeError('下载响应不是文件流')

  const disposition = response?.headers?.['content-disposition']
    || response?.headers?.get?.('content-disposition')
    || ''
  const utf8Match = disposition.match(/filename\*=utf-8''([^ | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 样式字面量（摘录） | 7px | 页内 CSS |
| 样式字面量（摘录） | 12px 14px | 页内 CSS |
| 样式字面量（摘录） | 44px | 页内 CSS |
| 样式字面量（摘录） | 18px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 本次执行没有结果或异常摘要； 未获取到执行详情 | 无记录 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.job_log_list`，壳层 `SystemPageLayout` 包裹；组件名 `任务日志`。
2. 按页面顶栏/分段完成主操作（见源码按钮区）。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：可选任务 overview 条 + 过滤工具栏 + 日志表/详情。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：job-log-list.vue=1314。
- 仅列影响 UI 的字段：以表格 columns / 表单 schema / 详情描述列表为准（字典 Tag、状态开关、名称/编码主字段）。

## 6. 空态 / Loading / 错误

- 空态：本次执行没有结果或异常摘要；未获取到执行详情。
- Loading：按钮 `:loading`、表格 loading、局部 `n-spin`；避免整页无意义遮罩。
- 错误：`$message` / Alert / Empty 重试；只读日志类无编辑提交。

## 7. 响应式与暗色

- 含 MasterDetail 时 `≤960px` 上下堆叠；含 `isNarrow`/`100vw` 弹层的页面在窄屏改为近全屏。
- 颜色使用 `--bg-primary` / `--bg-secondary` / `--text-*` / `--border-light` / `--primary-color`；`.dark` 下由主题变量切换。
- 横向工具条在窄屏允许换行（多数页 `flex-wrap`）。

## 8. 跨库复刻清单

- [ ] 保留信息架构（主从/Tabs/顶栏上下文）与无额外页面白卡 padding
- [ ] 保留空态/加载/错误可恢复路径
- [ ] 系统色走 CSS 变量，暗色可切换
- [ ] 可替换 Naive 控件为他库，但操作图标与确认链路对齐 DESIGN
- [ ] 复刻前再读一遍上列源码，核对文案与权限点（`v-hasPermi` / 按钮显隐）
