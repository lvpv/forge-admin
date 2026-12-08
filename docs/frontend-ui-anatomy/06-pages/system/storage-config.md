# 存储配置

**ID**: `PAGE.system.storage_config`
**源码**:
- `forge-admin-ui/src/views/system/storage-config.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.storage-config-page
└─ AiCrudPage api=（见源码） modal≈960px
```

> 页头说明 + AiCrud；文件类型标签输入。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑/表单弹宽 | 960px | modal-width |
| 样式字面量（摘录） | 120,
    render: (row) => {
      return h(DictTag, {
        options: storageTypeOptions.value,
        value: row.storageType,
        size: 'small',
      })
    },
  },
  {
    prop: 'endpoint',
    label: '访问端点',
    minWidth: 200,
    showOverflowTooltip: true,
  },
  {
    prop: 'bucketName',
    label: '存储桶',
    width: 150,
  },
  {
    prop: 'enabled',
    label: '状态',
    width: 80,
    render: (row) => {
      return h(NTag, {
        type: row.enabled ? 'success' : 'default',
        size: 'small',
      }, {
        default: () => row.enabled ? '启用' : '禁用',
      })
    },
  },
  {
    prop: 'maxFileSize',
    label: '最大文件(MB)',
    width: 120,
  },
  {
    prop: 'orderNum',
    label: '排序',
    width: 80,
  },
  {
    prop: 'createTime',
    label: '创建时间',
    width: 180,
  },
  {
    prop: 'action',
    label: '操作',
    width: 160,
    fixed: 'right',
    actions: [
      { label: '编辑', key: 'edit', onClick: handleEdit },
      { label: '设为默认', key: 'setDefault', onClick: handleSetDefault, visible: row => !row.isDefault && row.enabled },
      { label: '测试连接', key: 'testConnection', onClick: handleTestConnection },
      { label: '创建桶', key: 'createBucket', onClick: handleCreateBucket, visible: row => row.storageType !== 'local' },
      { label: '禁用', key: 'disable', onClick: handleToggleEnabled, visible: row => row.enabled && !row.isDefault },
      { label: '启用', key: 'enable', onClick: handleToggleEnabled, visible: row => !row.enabled },
      { label: '删除', key: 'delete', type: 'error', onClick: handleDelete, visible: row => !row.isDefault },
    ],
  },
])

// 编辑表单配置
const editSchema = computed(() => [
  // ==================== 基础信息 ====================
  {
    type: 'divider',
    label: '基础信息',
    props: {
      titlePlacement: 'left',
    },
    span: 24,
  },
  {
    field: 'configName',
    label: '配置名称',
    type: 'input',
    span: 8,
    rules: [{ required: true, message: '请输入配置名称', trigger: 'blur' }],
    props: {
      placeholder: '请输入配置名称，如：阿里云OSS生产环境',
    },
  },
  {
    field: 'storageType',
    label: '存储类型',
    type: 'select',
    span: 8,
    defaultValue: 'local',
    rules: [{ required: true, message: '请选择存储类型', trigger: 'change' }],
    quickCreate: {
      preset: 'dictData',
      dictType: STORAGE_TYPE_DICT,
      linkLabel: '新增存储类型',
    },
    props: {
      placeholder: '请选择存储类型',
      options: storageTypeOptions.value,
    },
  },
  {
    field: 'enabled',
    label: '启用状态',
    type: 'radio',
    span: 8,
    defaultValue: true,
    props: {
      options: [
        { label: '启用', value: true },
        { label: '禁用', value: false },
      ],
    },
  },
  {
    field: 'orderNum',
    label: '排序',
    type: 'number',
    span: 8,
    defaultValue: 0,
    props: {
      placeholder: '数字越小越靠前',
      min: 0,
    },
  },

  // ==================== 连接配置 ====================
  {
    type: 'divider',
    label: '连接配置',
    props: {
      titlePlacement: 'left',
    },
    span: 24,
    vIf: formData => formData.storageType !== 'local',
  },
  {
    field: 'endpoint',
    label: '访问端点',
    type: 'input',
    span: 24,
    rules: [
      {
        required: true,
        message: '请输入访问端点',
        trigger: 'blur',
        validator: (rule, value, formData) => {
          if (isEndpointRequired(formData.storageType) && !value) {
            return new Error('请输入访问端点')
          }
          return true
        },
      },
    ],
    props: {
      placeholder: '如：http://127.0.0.1:9000，腾讯云COS无需填写',
    },
    vIf: formData => isEndpointRequired(formData.storageType),
  },
  {
    field: 'bucketName',
    label: '存储桶',
    type: 'input',
    span: 8,
    rules: [
      {
        required: true,
        message: '请输入存储桶名称',
        trigger: 'blur',
        validator: (rule, value, formData) => {
          if (formData.storageType !== 'local' && !value) {
            return new Error('请输入存储桶名称')
          }
          return true
        },
      },
    ],
    props: {
      placeholder: '腾讯云COS请输入完整桶名，如：forge-files-1250000000',
    },
    vIf: formData => formData.storageType !== 'local',
  },
  {
    field: 'region',
    label: '区域',
    type: 'input',
    span: 8,
    props: {
      placeholder: '如：ap-guangzhou',
    },
    vIf: formData => ['aliyun', 'tencent', 's3'].includes(formData.storageType),
  },
  {
    field: 'accessKey',
    label: 'AccessKey',
    type: 'input',
    span: 8,
    rules: [
      {
        required: true,
        message: '请输入AccessKey',
        trigger: 'blur',
        validator: (rule, value, formData) => {
          if (formData.storageType !== 'local' && !value) {
            return new Error('请输入AccessKey')
          }
          return true
        },
      },
    ],
    props: {
      placeholder: '请输入访问密钥ID',
    },
    vIf: formData => formData.storageType !== 'local',
  },
  {
    field: 'secretKey',
    label: 'SecretKey',
    type: 'input',
    span: 8,
    rules: [
      {
        required: true,
        message: '请输入SecretKey',
        trigger: 'blur',
        validator: (rule, value, formData) => {
          if (formData.storageType !== 'local' && !value) {
            return new Error('请输入SecretKey')
          }
          return true
        },
      },
    ],
    props: {
      placeholder: '请输入访问密钥Secret',
      type: 'password',
      showPasswordOn: 'click',
    },
    vIf: formData => formData.storageType !== 'local',
  },
  {
    field: 'useHttps',
    label: '使用HTTPS',
    type: 'switch',
    defaultValue: true,
    span: 24,
    vIf: formData => formData.storageType !== 'local',
  },

  // ==================== 路径配置 ====================
  {
    type: 'divider',
    label: '路径配置',
    props: {
      titlePlacement: 'left',
    },
    span: 24,
  },
  {
    field: 'basePath',
    label: '基础路径',
    type: 'input',
    span: 8,
    props: {
      placeholder: '文件存储的基础路径，如：/upload 或 /files',
    },
  },
  {
    field: 'domain',
    label: '访问域名',
    type: 'input',
    span: 8,
    props: {
      placeholder: '文件访问域名，如：https://cdn.example.com',
    },
  },

  // ==================== 限制配置 ====================
  {
    type: 'divider',
    label: '限制配置',
    props: {
      titlePlacement: 'left',
    },
    span: 24,
  },
  {
    field: 'maxFileSize',
    label: '最大文件(MB)',
    type: 'number',
    span: 8,
    defaultValue: 100,
    props: {
      placeholder: '单位：MB',
      min: 1,
      max: 10240,
    },
  },
  {
    field: 'allowedTypes',
    label: '允许类型',
    type: 'slot',
    slotName: 'allowedTypes',
    defaultValue: DEFAULT_ALLOWED_TYPES,
    rules: [
      {
        required: true,
        message: '请配置支持的文件类型',
        trigger: 'change',
        validator: (_rule, value) => {
          if (!parseAllowedTypes(value).length) {
            return new Error('请配置支持的文件类型')
          }
          return true
        },
      },
    ],
    span: 24,
  },
  {
    field: 'extraConfig',
    label: '扩展配置',
    type: 'textarea',
    span: 24,
    props: {
      placeholder: 'JSON格式的扩展配置（可选）',
      rows: 3,
    },
  },
])

// 编辑
function handleEdit(row) {
  crudRef.value?.showEdit(row)
}

// 解析允许的文件类型（字符串 -> 数组）
function parseAllowedTypes(value) {
  if (!value)
    return []
  return [...new Set(value.split(',')
    .map(normalizeFileType)
    .filter(Boolean))]
}

// 处理文件类型标签变化（数组 -> 字符串）
function handleFileTypesChange(tags, updateValue) {
  const typesString = normalizeAllowedTypes(tags)
  updateValue(typesString)
}

// 处理文件类型提交
function handleSubmitFileType(submit) {
  if (fileTypeInput.value && fileTypeInput.value.trim()) {
    const normalizedType = normalizeFileType(fileTypeInput.value)
    if (normalizedType) {
      submit(normalizedType)
    }
    fileTypeInput.value = ''
  }
}

function normalizeSubmitData(data) {
  const allowedTypes = normalizeAllowedTypes(parseAllowedTypes(data.allowedTypes))
  if (!allowedTypes) {
    window.$message.error('请配置支持的文件类型')
    return false
  }
  return {
    ...data,
    allowedTypes,
  }
}

function normalizeAllowedTypes(types) {
  return [...new Set(types.map(normalizeFileType).filter(Boolean))].join(',')
}

function normalizeFileType(type) {
  if (!type)
    return ''
  const value = String(type).trim().toLowerCase()
  return value.startsWith('.') ? value.slice(1) : value
}

function isEndpointRequired(storageType) {
  return storageType && !['local', 'tencent'].includes(storageType)
}

// 删除
function handleDelete(row) {
  window.$dialog.warning({
    title: '确认删除',
    content: '确定要删除该存储配置吗？',
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.delete(`/system/storage/config/${row.id}`)
        if (res.code === 200) {
          window.$message.success('删除成功')
          crudRef.value?.refresh()
          invalidateCache()
        }
      }
      catch {
        window.$message.error('删除失败')
      }
    },
  })
}

// 设为默认
function handleSetDefault(row) {
  window.$dialog.info({
    title: '确认操作',
    content: `确定要将"${row.configName}"设置为默认存储配置吗？`,
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.put(`/system/storage/config/default/${row.id}`)
        if (res.code === 200) {
          window.$message.success('设置成功')
          crudRef.value?.refresh()
          invalidateCache()
        }
      }
      catch {
        window.$message.error('设置失败')
      }
    },
  })
}

// 启用/禁用
function handleToggleEnabled(row) {
  const action = row.enabled ? '禁用' : '启用'
  window.$dialog.info({
    title: '确认操作',
    content: `确定要${action}"${row.configName}"吗？`,
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.put(`/system/storage/config/enabled/${row.id}/${!row.enabled}`)
        if (res.code === 200) {
          window.$message.success(`${action}成功`)
          crudRef.value?.refresh()
          invalidateCache()
        }
      }
      catch {
        window.$message.error(`${action}失败`)
      }
    },
  })
}

// 测试连接
async function handleTestConnection(row) {
  try {
    const res = await request.post(`/system/storage/config/test/${row.id}`)
    if (res.code === 200 && res.data) {
      window.$message.success('连接测试成功')
    }
    else {
      window.$message.error('连接测试失败')
    }
  }
  catch (error) {
    window.$message.error(`连接测试失败：${error.message || '未知错误'}`)
  }
}

// 创建存储桶
function handleCreateBucket(row) {
  if (!row.bucketName) {
    window.$message.warning('请先填写存储桶名称')
    return
  }

  window.$dialog.info({
    title: '确认创建',
    content: `确定要创建存储桶"${row.bucketName}"吗？`,
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post(`/system/storage/config/bucket/${row.id}`)
        if (res.code === 200 && res.data) {
          window.$message.success('创建桶成功')
        }
        else {
          window.$message.error('创建桶失败')
        }
      }
      catch (error) {
        window.$message.error(`创建桶失败：${error.message || '未知错误'}`)
      }
    },
  })
}
</script>

<style scoped>
.storage-config-page {
  --storage-table-max-height: calc(100vh - 244px) | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 14px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 样式字面量（摘录） | 12px 16px | 页内 CSS |
| 样式字面量（摘录） | 4px | 页内 CSS |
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

1. 进入 `PAGE.system.storage_config`，壳层 `SystemPageLayout` 包裹；组件名 `StorageConfig`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：页头说明 + AiCrud；文件类型标签输入。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`、`IconRenderer`、`SystemTableCell`。
- 源码文件行数约：storage-config.vue=856。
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
