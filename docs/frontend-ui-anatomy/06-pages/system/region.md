# 行政区划

**ID**: `PAGE.system.region`
**源码**:
- `forge-admin-ui/src/views/system/region.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.system-region-page
└─ AiCrudPage api=/system/region
```

> 树表 AiCrud；工具栏展开/折叠已加载节点。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 200,
  },
  {
    prop: 'code',
    label: '编码',
    width: 160,
  },
  {
    prop: 'level',
    label: '级别',
    width: 110,
    render: (row) => {
      const levelMap = {
        1: { text: '省', type: 'success' },
        2: { text: '市', type: 'info' },
        3: { text: '区/县', type: 'warning' },
        4: { text: '乡镇/街道', type: 'default' },
        5: { text: '村/社区', type: 'success' },
      }
      const config = levelMap[row.level] || { text: '未知', type: 'default' }
      return h(NTag, { type: config.type, size: 'small' }, { default: () => config.text })
    },
  },
  {
    prop: 'fullName',
    label: '全名',
    minWidth: 200,
  },
  {
    prop: 'cityCode',
    label: '地市编码',
    width: 120,
  },
  {
    prop: 'action',
    label: '操作',
    width: 150,
    fixed: 'right',
    actions: [
      { label: '新增', key: 'add', type: 'primary', onClick: handleAdd },
      { label: '编辑', key: 'edit', type: 'primary', onClick: handleEdit },
      { label: '删除', key: 'delete', type: 'error', onClick: handleDelete },
    ],
  },
])

const editSchema = ref([
  {
    field: 'parentCode',
    label: '上级区域',
    type: 'treeSelect',
    defaultValue: '',
    props: {
      placeholder: '请选择上级区域',
      clearable: true,
      filterable: true,
      defaultExpandAll: true,
    },
    options: () => parentRegionOptions.value,
  },
  {
    field: 'code',
    label: '编码',
    type: 'input',
    rules: [
      { required: true, message: '请输入行政区划编码', trigger: 'blur' },
      { max: 20, message: '编码长度不能超过20位', trigger: 'blur' },
    ],
    props: {
      placeholder: '自编码或12位国标村社区码，最长20位',
      maxlength: 20,
    },
  },
  {
    field: 'name',
    label: '名称',
    type: 'input',
    rules: [{ required: true, message: '请输入行政区划名称', trigger: 'blur' }],
    props: {
      placeholder: '请输入行政区划名称',
    },
  },
  {
    field: 'level',
    label: '级别',
    type: 'select',
    defaultValue: 1,
    valueType: 'number',
    rules: [{ required: true, type: 'number', message: '请选择行政级别', trigger: 'change' }],
    props: {
      placeholder: '请选择行政级别',
      options: levelOptions,
    },
  },
  {
    field: 'fullName',
    label: '全名',
    type: 'input',
    span: 2,
    props: {
      placeholder: '请输入行政区划全名',
    },
  },
  {
    field: 'cityCode',
    label: '地市编码',
    type: 'input',
    props: {
      placeholder: '请输入地市编码',
    },
  },
])

async function loadParentRegionOptions() {
  try {
    // treeAll 返回完整树，便于选择乡镇后再挂村/社区；管理页不套数据权限
    const res = await request.get('/system/region/treeAll', {
      params: { dataRight: false },
    })
    if (res.code === 200) {
      const convertToTreeSelect = (list) => {
        return list.map(item => ({
          label: item.name,
          value: item.code,
          key: item.code,
          children: item.children && item.children.length > 0
            ? convertToTreeSelect(item.children)
            : undefined,
        }))
      }
      parentRegionOptions.value = [
        { label: '顶级区域', value: '', key: '' },
        ...convertToTreeSelect(res.data || []),
      ]
    }
  }
  catch (error) {
    console.error('加载上级区域选项失败:', error)
  }
}

function getAllKeys(list, keys = []) {
  list.forEach((item) => {
    keys.push(item.code)
    if (item.children && item.children.length > 0) {
      getAllKeys(item.children, keys)
    }
  })
  return keys
}

function beforeRenderList(list) {
  return (list || []).map(normalizeLazyTreeNode)
}

function normalizeLazyTreeNode(item) {
  const { children: _children, ...region } = item
  return {
    ...region,
    key: item.code,
    label: item.name,
    // 懒加载节点必须没有 children 字段；空数组会被 Naive UI 视为已加载。
    isLeaf: item.hasChildren !== true,
  }
}

async function handleLoad(node) {
  try {
    const res = await request.get(`/system/region/childrenVO/${node.code}`)
    if (res.code !== 200)
      return

    const children = (res.data || []).map(normalizeLazyTreeNode)
    node.children = children
    node.isLeaf = children.length === 0

    // AiTable 会缓存 TreeMate；替换顶层数组以重建树节点索引并显示新子级。
    const tableData = crudRef.value?.getTableData()
    if (Array.isArray(tableData))
      crudRef.value?.setTableData([...tableData])
  }
  catch (error) {
    console.error('加载行政区划子级失败:', error)
  }
}

function handleExpandedKeysUpdate(keys) {
  expandedKeys.value = keys
}

// 展开/折叠已加载的节点
function toggleExpandLoaded() {
  expandLoaded.value = !expandLoaded.value
  if (expandLoaded.value) {
    // 只展开当前已加载的节点
    const tableData = crudRef.value?.getTableData() || []
    expandedKeys.value = getAllKeys(tableData)
  }
  else {
    expandedKeys.value = []
  }
}

async function handleAdd(row) {
  await loadParentRegionOptions()
  const parentCodeField = editSchema.value.find(f => f.field === 'parentCode')
  const levelField = editSchema.value.find(f => f.field === 'level')
  const defaults = {}
  if (row) {
    defaults.parentCode = row.code
    const nextLevel = (Number(row.level) || 0) + 1
    if (nextLevel >= 1 && nextLevel <= 5) {
      defaults.level = nextLevel
    }
    if (parentCodeField) {
      parentCodeField.defaultValue = row.code
    }
    if (levelField && defaults.level != null) {
      levelField.defaultValue = defaults.level
    }
  }
  else {
    if (parentCodeField) {
      parentCodeField.defaultValue = ''
    }
    if (levelField) {
      levelField.defaultValue = 1
    }
  }
  crudRef.value?.showAdd(defaults)
}

async function handleEdit(row) {
  await loadParentRegionOptions()
  crudRef.value?.showEdit(row)
}

function handleDelete(row) {
  window.$dialog.warning({
    title: '确认删除',
    content: `确定要删除"${row.name}"吗？删除后将无法恢复！`,
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.delete(`/system/region/${row.code}`)
        if (res.code === 200) {
          window.$message.success('删除成功')
          crudRef.value?.refresh()
        }
      }
      catch {
        window.$message.error('删除失败')
      }
    },
  })
}

onMounted(() => {
  loadParentRegionOptions()
})
</script>

<style scoped>
.system-region-page {
  height: 100% | 页内 CSS |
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

1. 进入 `PAGE.system.region`，壳层 `SystemPageLayout` 包裹；组件名 `SystemRegion`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：树表 AiCrud；工具栏展开/折叠已加载节点。

## 5. 子组件与数据依赖

- 源码文件行数约：region.vue=344。
- AiCrud `api`：`/system/region`；具体 list/detail/add 见源码 `api-config`。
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
