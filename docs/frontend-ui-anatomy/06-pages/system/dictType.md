# 字典类型

**ID**: `PAGE.system.dictType`
**源码**:
- `forge-admin-ui/src/views/system/dictType.vue`
- `forge-admin-ui/src/views/system/components/DictDataPanel.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.dict-type-page
└─ AiCrudPage api=/system/dict/type modal≈960px
```

> AiCrud + 抽屉内嵌 DictDataPanel 维护字典项。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑/表单弹宽 | 960px | modal-width |
| 样式字面量（摘录） | 100,
    render: (row) => {
      return h(NTag, { type: row.dictStatus === 1 ? 'success' : 'error', size: 'small' }, { default: () => row.dictStatus === 1 ? '正常' : '禁用' },
      )
    },
  },
  {
    prop: 'remark',
    label: '备注',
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
    width: 160,
    fixed: 'right',
    actions: [
      { label: '字典数据', key: 'dictData', onClick: handleManageData },
      { label: '编辑', key: 'edit', onClick: handleEdit },
      {
        label: '删除',
        key: 'delete',
        type: 'error',
        onClick: handleDelete,
        // 系统前缀字典与后端 SysDictTypeAccessPolicy 一致，前端隐藏删除
        visible: row => !String(row.dictType || '').toLowerCase().startsWith('sys_'),
      },
    ],
  },
])

// 编辑表单配置（与用户管理同款：卡片 + 24 栅格 span8）
const editSchema = buildSystemEditCards([
  {
    label: '基础信息',
    icon: 'forge:module',
    fields: [
      {
        field: 'dictName',
        label: '字典名称',
        type: 'input',
        rules: [{ required: true, message: '请输入字典名称', trigger: 'blur' }],
        props: { placeholder: '请输入字典名称' },
        onChange: dictTypeAutoCode.onSourceChange,
      },
      {
        field: 'dictType',
        label: '字典类型',
        type: 'input',
        rules: [{ required: true, message: '请输入字典类型', trigger: 'blur' }],
        disabled: ({ formData, context }) => Boolean(context?.isEdit || formData?.dictId),
        labelTip: '根据字典名称自动生成，可手动修改；保存后不可改',
        props: { placeholder: '自动生成，如：sys_user_sex' },
        onChange: dictTypeAutoCode.onTargetChange,
      },
      {
        field: 'dictStatus',
        label: '状态',
        type: 'radio',
        defaultValue: 1,
        rules: [{ required: true, type: 'number', message: '请选择状态', trigger: 'change' }],
        props: { options: statusOptions },
      },
      {
        field: 'remark',
        label: '备注',
        type: 'textarea',
        props: { placeholder: '请输入备注', rows: 3 },
      },
    ],
  },
])
</script>

<style scoped>
.dict-type-page {
  height: 100% | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 12px 16px 16px | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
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

1. 进入 `PAGE.system.dictType`，壳层 `SystemPageLayout` 包裹；组件名 `DictType`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：AiCrud + 抽屉内嵌 DictDataPanel 维护字典项。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`SystemTableCell`。
- 源码文件行数约：dictType.vue=270，components/DictDataPanel.vue=1042。
- AiCrud `api`：`/system/dict/type`；具体 list/detail/add 见源码 `api-config`。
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
