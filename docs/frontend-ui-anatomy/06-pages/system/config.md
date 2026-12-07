# 参数配置

**ID**: `PAGE.system.config`
**源码**:
- `forge-admin-ui/src/views/system/config.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.system-config-page
└─ AiCrudPage api=/system/config
```



滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 100,
    render: (row) => {
      return h(DictTag, {
        options: configTypeOptions.value,
        value: row.configType,
        size: 'small',
      })
    },
  },
  {
    prop: 'sort',
    label: '排序',
    width: 100,
  },
  {
    prop: 'configDesc',
    label: '参数描述',
    minWidth: 200,
  },
  {
    prop: 'createTime',
    label: '创建时间',
    width: 172,
  },
  {
    prop: 'action',
    label: '操作',
    width: 140,
    fixed: 'right',
    actions: [
      { label: '编辑', key: 'edit', onClick: handleEdit },
      {
        label: '删除',
        key: 'delete',
        type: 'error',
        onClick: handleDelete,
        visible: row => String(row.configType || '').toUpperCase() !== 'Y',
      },
    ],
  },
])

// 编辑表单配置
const editSchema = computed(() => [
  {
    type: 'divider',
    label: '基础信息',
    props: {
      titlePlacement: 'left',
    },
    span: 2,
  },
  {
    field: 'configName',
    label: '参数名称',
    type: 'input',
    rules: [{ required: true, message: '请输入参数名称', trigger: 'blur' }],
    props: {
      placeholder: '请输入参数名称',
    },
    onChange: configKeyAutoCode.onSourceChange,
  },
  {
    field: 'configKey',
    label: '参数键名',
    type: 'input',
    rules: [{ required: true, message: '请输入参数键名', trigger: 'blur' }],
    disabled: ({ formData, context }) => Boolean(context?.isEdit || formData?.configId)
      && String(formData?.configType || '').toUpperCase() === 'Y',
    labelTip: '根据参数名称自动生成，可手动修改',
    props: {
      placeholder: '自动生成，如：sys.login.timeout',
    },
    onChange: configKeyAutoCode.onTargetChange,
  },
  {
    field: 'configValue',
    label: '参数键值',
    type: 'textarea',
    span: 2,
    rules: [{ required: true, message: '请输入参数键值', trigger: 'blur' }],
    props: {
      placeholder: '请输入参数键值',
      rows: 3,
    },
  },
  {
    field: 'configType',
    label: '系统内置',
    type: 'radio',
    defaultValue: 'N',
    rules: [{ required: true, message: '请选择是否系统内置', trigger: 'change' }],
    disabled: ({ formData, context }) => Boolean(context?.isEdit || formData?.configId)
      && String(formData?.configType || '').toUpperCase() === 'Y',
    props: {
      options: configTypeOptions.value,
    },
  },
  {
    field: 'sort',
    label: '排序',
    type: 'number',
    defaultValue: 0,
    props: {
      placeholder: '排序值',
      min: 0,
    },
  },
  {
    field: 'configDesc',
    label: '参数描述',
    type: 'textarea',
    span: 2,
    props: {
      placeholder: '请输入参数描述',
      rows: 3,
    },
  },
])

// 编辑
function handleEdit(row) {
  crudRef.value?.showEdit(row)
}

// 删除
function handleDelete(row) {
  window.$dialog.warning({
    title: '确认删除',
    content: '确定要删除该配置吗？删除后将无法恢复！',
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post('/system/config/remove', null, {
          params: { configId: row.configId },
        })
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
</script>

<style scoped>
.system-config-page {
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

1. 进入 `PAGE.system.config`，壳层 `SystemPageLayout` 包裹；组件名 `SystemConfig`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`、`SystemTableCell`。
- 源码文件行数约：config.vue=249。
- AiCrud `api`：`/system/config`；具体 list/detail/add 见源码 `api-config`。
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
