# 数据权限

**ID**: `PAGE.system.dataScopeConfig`
**源码**:
- `forge-admin-ui/src/views/system/dataScopeConfig.vue`
- `forge-admin-ui/src/views/system/components/DataScopeRuleEditor.vue`
- `forge-admin-ui/src/views/system/components/DataPermission.vue`
**模式/壳**: `PATTERN.aicrud-workbench + tabs`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.data-permission-workbench
└─ AiCrudPage api=/system/dataScopeConfig modal≈isNarrow ? '100vw' : '960px'
   与 NTabs 组合（见源码 pane）
└─ 弹层: 技术配置
```

> Tabs：数据范围 AiCrud + 规则编辑技术字段；窄屏弹宽 100vw。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑/表单弹宽 | isNarrow ? '100vw' : '960px' | modal-width |
| 样式字面量（摘录） | 640px)')
const pageTreeOptions = ref([])
const pageOptionMap = ref(new Map())
const refreshing = ref(false)
const expandedTechnical = ref([])
const refreshHint = ref('保存后自动更新权限')
const { dict } = useDict('sys_enable_disable')
const statusOptions = computed(() => toNumberDictOptions(dict.value.sys_enable_disable))

const apiConfig = {
  list: 'get@/system/dataScopeConfig/page',
  detail: 'post@/system/dataScopeConfig/getById',
  add: 'post@/system/dataScopeConfig/add',
  update: 'post@/system/dataScopeConfig/edit',
  delete: 'post@/system/dataScopeConfig/removeBatch',
}

const mapperExamples = [
  { label: '用户分页', value: 'com.mdframe.forge.plugin.system.mapper.SysUserMapper.selectUserPage' },
  { label: '组织列表', value: 'com.mdframe.forge.plugin.system.mapper.SysOrgMapper.selectOrgList' },
  { label: '流程监控', value: 'com.mdframe.forge.starter.flow.mapper.FlowBusinessMapper.selectMonitorBusinessPage' },
]

const searchSchema = computed(() => [
  { field: 'resourceName', label: '适用页面', type: 'input', props: { placeholder: '搜索页面名称' } },
  { field: 'enabled', label: '规则状态', type: 'select', props: { placeholder: '全部状态', options: statusOptions.value } },
])

const tableColumns = computed(() => [
  {
    prop: 'resourceName',
    label: '适用页面',
    minWidth: isNarrow.value ? 160 : 240,
    render: row => h(SystemTableCell, {
      title: row.resourceName || '-',
      subtitle: row.resourceCode || '未设置编码',
      interactive: true,
      tooltip: `编辑数据范围：${row.resourceName || row.resourceCode || '-'}`,
      onActivate: () => crudRef.value?.showEdit(row),
    }),
  },
  {
    prop: 'scopeFields',
    label: '支持的限制范围',
    minWidth: 200,
    render: renderScopeTags,
  },
  {
    prop: 'enabled',
    label: '规则状态',
    width: isNarrow.value ? 110 : 148,
    render: row => h(DataScopeStatusSwitch, {
      row,
      options: statusOptions.value,
      onUpdated: handleSaved,
      onRefresh: () => crudRef.value?.refresh(),
    }),
  },
  {
    prop: 'remark',
    label: '备注',
    minWidth: 180,
    ellipsis: { tooltip: true },
  },
  {
    prop: 'action',
    label: '操作',
    width: isNarrow.value ? 64 : 206,
    fixed: isNarrow.value ? undefined : 'right',
    render: isNarrow.value ? renderMobileActions : undefined,
    actions: isNarrow.value
      ? undefined
      : [
          { label: '编辑', key: 'edit', type: 'primary', onClick: row => crudRef.value?.showEdit(row) },
          { label: '配置角色', key: 'authorize', visible: canConfigureRole, onClick: openRoleScope },
          { label: '删除', key: 'delete', type: 'error', onClick: handleDelete },
        ],
  },
].filter(column => !isNarrow.value || !['scopeFields', 'remark'].includes(column.prop)))

function renderMobileActions(row) {
  const actions = {
    edit: () => crudRef.value?.showEdit(row),
    authorize: () => openRoleScope(row),
    delete: () => handleDelete(row),
  }
  return h(NDropdown, {
    trigger: 'click',
    options: [
      { label: '编辑', key: 'edit' },
      ...(canConfigureRole(row) ? [{ label: '配置角色', key: 'authorize' }] : []),
      { label: '删除', key: 'delete' },
    ],
    onSelect: key => actions[key]?.(),
  }, {
    default: () => h(NButton, {
      'text': true,
      'aria-label': `${row.resourceName || '此规则'}的更多操作`,
    }, { default: () => h('span', { 'class': 'i-lucide:ellipsis', 'aria-hidden': true }) }),
  })
}

function canConfigureRole(row) {
  return canOpenRoleManagement.value && Number(row.enabled) === 1 && !!row.resourceCode
}

function openRoleScope(row) {
  router.push({ path: ROLE_MANAGEMENT_PATH, query: { permissionModule: row.resourceCode, permissionPageName: row.resourceName } })
}

function openRoleFields(roleId, objectCode) {
  router.push({ path: ROLE_MANAGEMENT_PATH, query: { authorizeRole: roleId, permissionObject: objectCode } })
}

const editSchema = computed(() => [
  {
    type: 'card',
    nodeType: 'card',
    label: '适用页面',
    props: { icon: 'forge:monitor', bordered: true },
    children: [
      {
        field: 'resourceCode',
        label: '选择页面',
        type: 'slot',
        slotName: 'resourceCode',
        span: 24,
        rules: [{ required: true, message: '请选择适用页面', trigger: 'change' }],
      },
      {
        field: 'resourceName',
        label: '显示名称',
        type: 'input',
        span: 24,
        rules: [{ required: true, message: '请输入显示名称', trigger: 'blur' }],
        props: { placeholder: '如：用户管理' },
      },
    ],
  },
  {
    type: 'card',
    nodeType: 'card',
    label: '支持的限制范围',
    props: { icon: 'forge:actions', bordered: true },
    children: [
      {
        field: 'scopeRules',
        label: '过滤规则',
        type: 'slot',
        slotName: 'scopeRules',
        span: 24,
        showLabel: false,
      },
      {
        field: 'remark',
        label: '备注',
        type: 'textarea',
        span: 24,
        props: { rows: 2, maxlength: 500, placeholder: '说明规则的用途，方便其他管理员理解' },
      },
      {
        field: 'technicalConfig',
        type: 'slot',
        slotName: 'technicalConfig',
        span: 24,
        showLabel: false,
      },
    ],
  },
])

function renderScopeTags(row) {
  const values = []
  if (hasValue(row.userIdColumn))
    values.push('本人')
  if (hasValue(row.orgIdColumn))
    values.push('本组织')
  if (hasValue(row.regionCodeColumn))
    values.push('本区划')
  if (hasValue(row.tenantIdColumn))
    values.push('租户')
  if (Number(row.flowRelatedVisible) === 1)
    values.push('经手可见')

  if (!values.length)
    return h('span', { class: 'empty-text' }, '未配置过滤')

  return h(SystemTableCell, { values })
}

function hasValue(value) {
  return String(value || '').trim() !== ''
}

function shortMapper(mapperMethod) {
  if (!mapperMethod)
    return '未填写'
  const parts = String(mapperMethod).split('.')
  if (parts.length < 2)
    return mapperMethod
  return `${parts[parts.length - 2]}.${parts[parts.length - 1]}`
}

function patchForm(formData, field, value) {
  formData[field] = value
}

function handlePageChange(next, updateValue, formData) {
  updateValue(next)
  const matched = pageOptionMap.value.get(next)
  if (matched?.resourceName)
    formData.resourceName = matched.resourceName
}

function beforeRenderForm(row) {
  expandedTechnical.value = row?.mapperMethod ? [] : ['technical']
  if (!row) {
    return {
      enabled: 1,
      tableAlias: 't',
      userIdColumn: 'create_by',
      orgIdColumn: 'org_id',
      tenantIdColumn: 'tenant_id',
      flowRelatedVisible: 0,
      recordIdColumn: 'id',
    }
  }
  return {
    ...row,
    enabled: Number(row.enabled) === 0 ? 0 : 1,
    flowRelatedVisible: Number(row.flowRelatedVisible) === 1 ? 1 : 0,
    recordIdColumn: row.recordIdColumn || 'id',
  }
}

function beforeSubmit(formData) {
  if (!hasValue(formData.userIdColumn) && !hasValue(formData.orgIdColumn)) {
    window.$message?.error('至少配置「按本人限制」或「按组织限制」')
    return false
  }
  if (!hasValue(formData.mapperMethod)) {
    expandedTechnical.value = ['technical']
    window.$message?.error('请完善「技术配置」中的查询方法')
    return false
  }
  const payload = { ...formData }
  delete payload.scopeRules
  delete payload.technicalConfig
  delete payload.enabled
  if (Number(payload.flowRelatedVisible) !== 1) {
    payload.flowRelatedVisible = 0
    payload.flowBusinessType = undefined
    payload.recordIdColumn = undefined
  }
  Object.keys(payload).forEach((key) => {
    if (typeof payload[key] === 'string')
      payload[key] = payload[key].trim()
  })
  return payload
}

async function refreshPermissions() {
  if (refreshing.value) {
    return
  }
  refreshing.value = true
  try {
    const response = await request.post('/system/dataScopeConfig/refreshCache', undefined, { needTip: false })
    if (response?.code !== 200) {
      throw new Error(response?.message || '刷新数据权限失败，请重试')
    }
    refreshHint.value = '数据权限已刷新，请重新查询业务页面'
    window.$message.success('数据权限已刷新，请在相关页面重新查询')
  }
  catch (error) {
    refreshHint.value = '权限刷新未完成，请重试'
    window.$message.error(error?.message || '刷新数据权限失败，请重试')
  }
  finally {
    refreshing.value = false
  }
}

function handleSaved() {
  refreshHint.value = '配置已保存，请重新查询业务页面'
}

function handleDelete(row) {
  window.$dialog.warning({
    title: '确认删除',
    content: `删除「${row.resourceName || row.resourceCode || row.id}」后将移除此规则，查询按系统的未配置策略处理。如需暂时停用，请使用列表中的开关。`,
    positiveText: '确认删除',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post('/system/dataScopeConfig/remove', null, {
          params: { id: row.id },
        })
        if (res.code === 200) {
          window.$message.success('已删除')
          crudRef.value?.refresh()
        }
      }
      catch {
        window.$message.error('删除失败')
      }
    },
  })
}

function isSelectablePage(node) {
  const type = Number(node?.resourceType)
  return (type === 2 || type === 3 || type === 4) && !!node?.perms
}

function buildPageTree(nodes = [], seen = new Set()) {
  return (Array.isArray(nodes) ? nodes : []).map((node) => {
    const children = buildPageTree(node.children || [], seen)
    const selectable = isSelectablePage(node)
    const perms = selectable ? String(node.perms) : ''
    if (selectable && seen.has(perms))
      return children.length
        ? {
            label: node.resourceName || node.perms || node.path || perms,
            value: `dir:${node.id}`,
            key: `dir:${node.id}`,
            disabled: true,
            children,
          }
        : null
    if (!selectable && !children.length)
      return null
    const value = selectable ? perms : `dir:${node.id}`
    const label = node.resourceName || node.perms || node.path || value
    const option = {
      label,
      value,
      key: value,
      disabled: !selectable,
      resourceName: node.resourceName || label,
      children: children.length ? children : undefined,
    }
    if (selectable) {
      seen.add(perms)
      pageOptionMap.value.set(perms, option)
    }
    return option
  }).filter(Boolean)
}

async function loadPageOptions() {
  try {
    const res = await request.get('/system/resource/tree')
    const list = Array.isArray(res) ? res : (Array.isArray(res?.data) ? res.data : [])
    pageOptionMap.value = new Map()
    pageTreeOptions.value = buildPageTree(list)
  }
  catch (error) {
    console.error('加载页面树失败', error)
  }
}

watch(activeTab, (tab) => {
  if (tab === 'scope' && !pageTreeOptions.value.length)
    loadPageOptions()
}, { immediate: true })
</script>

<style scoped>
.data-permission-workbench {
  display: flex | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 0 12px 12px | 页内 CSS |
| 样式字面量（摘录） | 6px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 技术配置 | 行操作或工具栏 |
| Tab 切换 | NTabs 激活 pane | 用户点击 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.dataScopeConfig`，壳层 `SystemPageLayout` 包裹；组件名 `DataScopeConfig`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：技术配置；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：Tabs：数据范围 AiCrud + 规则编辑技术字段；窄屏弹宽 100vw。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`SystemTableCell`。
- 源码文件行数约：dataScopeConfig.vue=770，components/DataScopeRuleEditor.vue=410，components/DataPermission.vue=214。
- AiCrud `api`：`/system/dataScopeConfig`；具体 list/detail/add 见源码 `api-config`。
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
