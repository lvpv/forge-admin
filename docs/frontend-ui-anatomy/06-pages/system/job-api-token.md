# 任务 API Token

**ID**: `PAGE.system.job_api_token`
**源码**:
- `forge-admin-ui/src/views/system/job-api-token.vue`
**模式/壳**: `PATTERN.aicrud-workbench + 引导`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.job-api-token-page
└─ AiCrudPage api=（见源码）
└─ 弹层: issuedToken?.title || 'Token 已生成'
```

> 工具条返回/新建/OpenAPI 指南 + Token AiCrud。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 220,
    render: row => h('code', { class: 'token-prefix' }, row.tokenPrefix || '-'),
  },
  {
    prop: 'scopes',
    label: 'Scope',
    minWidth: 210,
    render: row => h('div', { class: 'scope-list' }, (row.scopes || []).map(scope => h(DictTag, {
      key: scope,
      options: scopeOptions.value,
      value: scope,
      size: 'small',
      forceTag: true,
    }))),
  },
  {
    prop: 'resources',
    label: '任务资源',
    minWidth: 170,
    render: row => h('div', { class: 'resource-cell' }, [
      h('strong', summarizeJobApiResources(row)),
      h('span', formatResourceDetail(row)),
    ]),
  },
  {
    prop: 'status',
    label: '状态',
    width: 110,
    render: row => h(DictTag, {
      options: statusOptions.value,
      value: row.status,
      size: 'small',
      forceTag: true,
    }),
  },
  {
    prop: 'expiresAt',
    label: '有效期',
    width: 170,
    render: row => h('div', { class: 'time-cell' }, [
      h('strong', formatDateTime(row.expiresAt)),
      h('span', row.lastUsedAt ? `最近调用 ${formatDateTime(row.lastUsedAt)}` : '尚未调用'),
    ]),
  },
  {
    prop: 'action',
    label: '操作',
    width: 150,
    fixed: 'right',
    maxActionButtons: 2,
    actions: [
      {
        label: '轮换',
        key: 'rotate',
        type: 'warning',
        onClick: handleRotate,
        visible: row => canRotate.value && row.status === 'ACTIVE',
      },
      {
        label: '吊销',
        key: 'revoke',
        type: 'error',
        onClick: handleRevoke,
        visible: row => canRevoke.value && row.status === 'ACTIVE',
      },
    ],
  },
])

function handleBack() {
  router.push('/system/job-config')
}

function handleRefresh() {
  crudRef.value?.refresh()
  loadResourceOptions()
}

async function handleOpenCreate() {
  if (!canCreate.value)
    return
  if (!jobOptions.value.length)
    await loadResourceOptions()
  createVisible.value = true
}

async function handleCreate() {
  try {
    await formRef.value?.validate()
  }
  catch {
    return
  }
  if (!form.jobIds.length && !form.jobGroups.length) {
    window.$message.warning('至少选择一个指定任务或任务组')
    return
  }
  if (!form.expiresAt || form.expiresAt <= Date.now()) {
    window.$message.warning('Token 过期时间必须晚于当前时间')
    return
  }
  saving.value = true
  try {
    const payload = buildJobApiTokenPayload(form)
    const response = await createJobApiToken(payload)
    createVisible.value = false
    showIssuedToken(response.data, '服务账号已创建', payload.scopes)
    crudRef.value?.refresh()
  }
  finally {
    saving.value = false
  }
}

function handleRevoke(row) {
  if (!canRevoke.value)
    return
  window.$dialog.warning({
    title: '吊销服务账号',
    content: `吊销“${row.callerName}”后，当前 Token 将立即失效。`,
    positiveText: '吊销',
    negativeText: '取消',
    onPositiveClick: async () => {
      await revokeJobApiToken(row.id)
      window.$message.success('服务账号已吊销')
      crudRef.value?.refresh()
    },
  })
}

function handleRotate(row) {
  if (!canRotate.value)
    return
  window.$dialog.warning({
    title: '轮换 Token',
    content: `轮换“${row.callerName}”后，旧 Token 将立即失效。`,
    positiveText: '确认轮换',
    negativeText: '取消',
    onPositiveClick: async () => {
      const response = await rotateJobApiToken(row.id)
      showIssuedToken(response.data, 'Token 已轮换', row.scopes)
      crudRef.value?.refresh()
    },
  })
}

async function loadResourceOptions() {
  resourceLoading.value = true
  try {
    const response = await getJobApiTokenResources()
    const normalized = normalizeJobApiResources(response.data)
    jobOptions.value = normalized.jobOptions
    groupOptions.value = normalized.groupOptions
  }
  catch {
    jobOptions.value = []
    groupOptions.value = []
  }
  finally {
    resourceLoading.value = false
  }
}

function showIssuedToken(token, title, scopes) {
  issuedToken.value = token ? { ...token, title, scopes: [...(scopes || [])] } : null
  issuedVisible.value = Boolean(token?.token)
}

function clearIssuedToken() {
  issuedToken.value = null
}

function resetCreateForm() {
  Object.assign(form, createJobApiTokenForm())
  formRef.value?.restoreValidation?.()
}

function handleCopyToken() {
  if (issuedToken.value?.token)
    copy(issuedToken.value.token, 'Token 已复制')
}

function formatResourceDetail(row) {
  const groups = Array.isArray(row.jobGroups) ? row.jobGroups : []
  if (groups.length)
    return groups.join('、')
  const ids = Array.isArray(row.jobIds) ? row.jobIds : []
  return ids.length ? `任务 ID：${ids.join('、')}` : '-'
}

function formatDateTime(value) {
  return value ? dayjs(value).format('YYYY-MM-DD HH:mm') : '-'
}

function isPastDate(timestamp) {
  return timestamp < dayjs().startOf('day').valueOf()
}

onMounted(loadResourceOptions)
</script>

<style scoped>
.job-api-token-page {
  --token-table-max-height: calc(100vh - 150px) | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 14px | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 10px 12px | 页内 CSS |
| 样式字面量（摘录） | 8px | 页内 CSS |
| 样式字面量（摘录） | 42px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | issuedToken?.title || 'Token 已生成' | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.job_api_token`，壳层 `SystemPageLayout` 包裹；组件名 `JobApiToken`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：issuedToken?.title || 'Token 已生成'；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：工具条返回/新建/OpenAPI 指南 + Token AiCrud。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`、`JobOpenApiUsageGuide`、`SystemTableCell`。
- 源码文件行数约：job-api-token.vue=778。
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
