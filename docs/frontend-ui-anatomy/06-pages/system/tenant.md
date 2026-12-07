# 租户管理

**ID**: `PAGE.system.tenant`
**源码**:
- `forge-admin-ui/src/views/system/tenant.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.system-tenant-page
└─ AiCrudPage api=/system/tenant modal≈960px
```



滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑/表单弹宽 | 960px | modal-width |
| 样式字面量（摘录） | 130,
  },
  {
    prop: 'packageId',
    label: '套餐',
    width: 120,
    render: (row) => {
      const pkg = tenantPackages.value.find(item => String(item.id) === String(row.packageId))
      return pkg?.packageName || (row.packageId ? String(row.packageId) : '-')
    },
  },
  {
    prop: 'userLimit',
    label: '人员上限',
    width: 100,
    render: (row) => {
      return row.userLimit === 0 ? '无限制' : row.userLimit
    },
  },
  {
    prop: 'expireTime',
    label: '过期时间',
    width: 180,
  },
  {
    prop: 'tenantStatus',
    label: '状态',
    width: 100,
    render: (row) => {
      return h(DictTag, { dictType: NORMAL_DISABLE_DICT, value: row.tenantStatus, size: 'small' })
    },
  },
  {
    prop: 'defaultBusinessDatasourceCode',
    label: '业务数据源',
    minWidth: 140,
    render: (row) => {
      const datasource = findBusinessDatasource(row.defaultBusinessDatasourceId)
      return h(NTag, {
        size: 'small',
        type: datasource ? 'info' : 'default',
      }, {
        default: () => datasource?.datasourceName || row.defaultBusinessDatasourceCode || '主库回退',
      })
    },
  },
  {
    prop: 'tenantDesc',
    label: '描述',
    minWidth: 180,
  },
  {
    prop: 'action',
    label: '操作',
    width: 160,
    fixed: 'right',
    actions: [
      { label: '用户', key: 'users', onClick: handleViewUsers },
      { label: '编辑', key: 'edit', onClick: handleEdit },
      {
        label: '删除',
        key: 'delete',
        type: 'error',
        onClick: handleDelete,
        visible: () => userStore.isAdmin,
        disabled: isDefaultTenant,
        disabledReason: '默认租户不能删除',
      },
    ],
  },
])

// —— 租户编辑 Schema ——
const editSchema = computed(() => createTenantEditSchema({
  tenantStatusOptions: tenantStatusOptions.value,
  businessDatasourceOptions: businessDatasourceOptions.value,
  packageOptions: packageOptions.value,
  onPackageChange: handlePackageChange,
}))

function toNumberOptions(options = []) {
  return options.map(item => ({
    ...item,
    value: Number(item.value),
  }))
}

function findBusinessDatasource(datasourceId) {
  if (datasourceId === null || datasourceId === undefined)
    return null
  return businessDatasources.value.find(item => String(item.datasourceId) === String(datasourceId)) || null
}

async function loadBusinessDatasources() {
  try {
    const res = await listTenantBusinessDatasources()
    businessDatasources.value = res.data || []
  }
  catch (error) {
    console.error('加载租户业务数据源失败:', error)
    window.$message?.warning?.('租户业务数据源加载失败')
  }
}

async function loadTenantPackages() {
  try {
    const res = await listTenantPackageOptions()
    tenantPackages.value = res.data || []
  }
  catch (error) {
    console.error('加载租户套餐失败:', error)
    window.$message?.warning?.('租户套餐加载失败')
  }
}

async function applyPackageDefaults(packageId, formData) {
  if (!packageId || !formData)
    return
  try {
    const res = await getTenantPackageDetail(packageId)
    const detail = res.data || {}
    const fields = itemsToFormFields(detail.items || [])
    formData.bootstrapPackages = fields.bootstrapPackages
    formData.userLimit = fields.userLimit
  }
  catch (error) {
    console.error('加载套餐详情失败:', error)
    window.$message?.warning?.('套餐详情加载失败，可手动勾选初始化包')
  }
}

async function handlePackageChange({ value, formData }) {
  await applyPackageDefaults(value, formData)
}

// 编辑
function handleEdit(row) {
  crudRef.value?.showEdit(row)
}

function isDefaultTenant(row) {
  return Number(row?.id) === DEFAULT_TENANT_ID
}

function handleBeforeDelete(rows = []) {
  if (rows.some(isDefaultTenant)) {
    window.$message.warning('默认租户不能删除')
    return false
  }
  return true
}

// 删除
function handleDelete(row) {
  if (isDefaultTenant(row)) {
    window.$message.warning('默认租户不能删除')
    return
  }
  window.$dialog.warning({
    title: '确认删除',
    content: `确定要删除租户「${row.tenantName}」吗？将自动清理该租户下的用户绑定；仅属于该租户的账号也会删除。系统管理员账号不会被删除。删除后无法恢复。`,
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await removeTenant(row.id)
        if (res.code === 200) {
          window.$message.success('删除成功')
          crudRef.value?.refresh()
        }
      }
      catch (error) {
        window.$message.error(error?.message || '删除失败')
      }
    },
  })
}

function handleViewUsers(row) {
  usersDialog.value?.open(row)
}

// —— 租户外观保存：与登录时共用同一应用入口，保留主题扩展字段 ——
async function handleSubmitSuccess() {
  const tenantStore = useTenantStore()
  const config = await tenantStore.loadTenantConfig(userStore.userInfo?.tenantId)
  if (config) {
    await applyTenantConfig(config, useAppStore())
    window.$message.success('主题配置已更新')
  }
}

function handleBeforeSubmit(formData) {
  formData.systemLayout = formData.systemLayout || defaultLayout
  const datasource = findBusinessDatasource(formData.defaultBusinessDatasourceId)
  formData.defaultBusinessDatasourceId = datasource?.datasourceId || null
  formData.defaultBusinessDatasourceCode = datasource?.datasourceCode || null
  // 编辑时不提交引导包；新建勾选结果原样提交（空数组=不引导，缺省由后端用推荐默认）
  if (formData?.id) {
    delete formData.bootstrapPackages
  }
  else if (!formData.packageId && defaultPackageId.value) {
    formData.packageId = defaultPackageId.value
  }
  return prepareTenantAppearance(formData)
}

async function handleBeforeRenderDetail(data = {}) {
  if (!data?.id && !data.packageId && defaultPackageId.value) {
    data.packageId = defaultPackageId.value
    await applyPackageDefaults(data.packageId, data)
  }
  return data
}

onMounted(() => {
  loadBusinessDatasources()
  loadTenantPackages()
})
</script>

<style scoped>
.system-tenant-page {
  height: 100% | 页内 CSS |
| 样式字面量（摘录） | 2px 2px 0 | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.tenant`，壳层 `SystemPageLayout` 包裹；组件名 `SystemTenant`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`、`SystemTableCell`。
- 源码文件行数约：tenant.vue=375。
- AiCrud `api`：`/system/tenant`；具体 list/detail/add 见源码 `api-config`。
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
