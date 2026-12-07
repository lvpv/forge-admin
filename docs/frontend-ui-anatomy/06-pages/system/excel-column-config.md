# 导出列配置

**ID**: `PAGE.system.excel_column_config`
**源码**:
- `forge-admin-ui/src/views/system/excel-column-config.vue`
**模式/壳**: `PATTERN.custom`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.excel-column-config
└─ 弹层: editingIndex >= 0 ? '编辑文件列' : '添加文件列'
└─ 自定义布局（详见源码 template）
   · .column-toolbar
   · .column-toolbar__identity
   · .column-toolbar__icon
   · .column-toolbar__title
   · .column-toolbar__description
   · .column-toolbar__actions
   · .i-lucide:plus
```

> 顶工具栏 + 可编辑列桌面；脏状态指示；保存整表。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 'min(680px, 94vw)' }"
      :mask-closable="false"
      :close-on-esc="false"
    >
      <NForm ref="editFormRef" :model="editForm" label-placement="top">
        <div class="column-edit-grid">
          <NFormItem label="列类型" path="columnType">
            <NRadioGroup v-model:value="editForm.columnType">
              <NRadio value="TEXT">文本</NRadio>
              <NRadio value="IMAGE">图片</NRadio>
            </NRadioGroup>
            <template #feedback>
              选择"图片"后，导出时单元格内嵌入图片，导入时自动提取嵌入图片。
            </template>
          </NFormItem>
          <NFormItem
            label="Excel 表头"
            path="columnName"
            :rule="{ required: true, message: '请输入 Excel 表头', trigger: 'blur' }"
          >
            <NInput v-model:value="editForm.columnName" placeholder="用户在文件中看到的名称，如：用户姓名" />
          </NFormItem>
          <NFormItem
            label="对应数据字段"
            path="fieldName"
            :rule="{ required: true, message: '请输入对应数据字段', trigger: 'blur' }"
          >
            <NInput v-model:value="editForm.fieldName" placeholder="由技术人员提供，如：realName" />
            <template #feedback>
              用于从业务数据中取值，通常不需要日常修改。
            </template>
          </NFormItem>
          <NFormItem label="列宽" path="width">
            <NInputNumber v-model:value="editForm.width" :min="5" :max="100" style="width: 100%" />
            <template #feedback>
              姓名等短文本建议 15–20，备注等长文本建议 25–40。
            </template>
          </NFormItem>
        </div>

        <!-- 图片列配置 -->
        <div v-if="editForm.columnType === 'IMAGE'" class="column-edit-grid" style="margin-top: -4px">
          <NFormItem label="图片宽度(像素)" path="imageWidth">
            <NInputNumber v-model:value="editForm.imageWidth" :min="40" :max="600" style="width: 100%" />
          </NFormItem>
          <NFormItem label="图片高度(像素)" path="imageHeight">
            <NInputNumber v-model:value="editForm.imageHeight" :min="30" :max="450" style="width: 100%" />
          </NFormItem>
          <NFormItem label="最大图片数量" path="imageMaxCount">
            <NInputNumber v-model:value="editForm.imageMaxCount" :min="1" :max="20" style="width: 100%" />
            <template #feedback>
              同一单元格内最多嵌入的图片数量。
            </template>
          </NFormItem>
        </div>

        <div class="column-purpose">
          <div class="column-purpose__title">
            这列用于
          </div>
          <div class="column-purpose__options">
            <label v-if="exportEnabled" class="switch-option">
              <NSwitch v-model:value="editForm.export" aria-label="显示在导出文件中" />
              <span><strong>显示在导出文件中</strong><small>关闭后，下载文件中不包含这一列</small></span>
            </label>
            <label v-if="importEnabled" class="switch-option">
              <NSwitch v-model:value="editForm.importable" aria-label="允许从导入文件填写" />
              <span><strong>允许从导入文件填写</strong><small>关闭后，导入时忽略这一列</small></span>
            </label>
            <label v-if="importEnabled && editForm.importable" class="switch-option">
              <NSwitch v-model:value="editForm.required" aria-label="导入时必须填写" />
              <span><strong>导入时必须填写</strong><small>空值会提示用户补充后再导入</small></span>
            </label>
          </div>
        </div>

        <details v-if="editForm.columnType !== 'IMAGE'" class="column-advanced" :open="advancedOpen">
          <summary>格式与校验（高级）</summary>
          <p>只有日期、金额、状态翻译或导入校验有特殊要求时才需要填写。</p>
          <div class="column-edit-grid">
            <NFormItem label="日期显示格式" path="dateFormat">
              <NInput v-model:value="editForm.dateFormat" placeholder="例如：yyyy-MM-dd" />
            </NFormItem>
            <NFormItem label="数字显示格式" path="numberFormat">
              <NInput v-model:value="editForm.numberFormat" placeholder="例如：#,##0.00" />
            </NFormItem>
            <NFormItem label="状态/类型翻译" path="dictType">
              <DictTypeSelect v-model:value="editForm.dictType" />
            </NFormItem>
            <NFormItem v-if="importEnabled" label="模板示例值" path="exampleValue">
              <NInput v-model:value="editForm.exampleValue" placeholder="例如：张三" />
            </NFormItem>
            <NFormItem v-if="importEnabled" label="校验规则" path="validationRule">
              <NInput v-model:value="editForm.validationRule" placeholder="由技术人员填写正则表达式" />
            </NFormItem>
            <NFormItem v-if="importEnabled" label="校验失败提示" path="validationMessage">
              <NInput v-model:value="editForm.validationMessage" placeholder="例如：手机号格式不正确" />
            </NFormItem>
          </div>
        </details>
      </NForm>
      <template #footer>
        <div class="modal-footer">
          <NButton @click="showEditModal = false">
            取消
          </NButton>
          <NButton type="primary" @click="handleConfirmEdit">
            {{ editingIndex >= 0 ? '完成修改' : '添加到列表' }}
          </NButton>
        </div>
      </template>
    </NModal>
  </div>
</template>

<script setup>
import { NButton, NDataTable, NEmpty, NForm, NFormItem, NInput, NInputNumber, NModal, NRadio, NRadioGroup, NSwitch, NSelect } from 'naive-ui'
import { computed, h, onMounted, ref, watch } from 'vue'
import SystemTableCell from '@/components/common/SystemTableCell.vue'
import DictTypeSelect from '@/components/lowcode-builder/shared/DictTypeSelect.vue'
import { useDict } from '@/composables/useDict'
import { request } from '@/utils/request'

const props = defineProps({
  configKey: { type: String, required: true },
  configName: { type: String, default: '' },
  configType: { type: String, default: 'BOTH' },
})

const emit = defineEmits(['close'])
const CONFIG_TYPE_DICT = 'sys_excel_config_type'
const dataList = ref([])
const showEditModal = ref(false)
const editFormRef = ref(null)
const loading = ref(false)
const saving = ref(false)
const dirty = ref(false)
const advancedOpen = ref(false)
const { getLabel } = useDict(CONFIG_TYPE_DICT)
const exportEnabled = computed(() => props.configType !== 'IMPORT')
const importEnabled = computed(() => props.configType !== 'EXPORT')
const configTypeLabel = computed(() => getLabel(CONFIG_TYPE_DICT, props.configType || 'BOTH') || props.configType || '导入导出')
const editForm = ref(createEmptyColumn())
let editingIndex = -1

const columns = computed(() => {
  const columnList = [
    {
      title: '顺序',
      key: 'orderNum',
      width: 62,
      align: 'center',
      render: (_row, index) => h('span', { class: 'column-order' }, index + 1),
    },
    {
      title: '文件中的列',
      key: 'columnName',
      minWidth: 210,
      render: (row, index) => h(SystemTableCell, {
        title: row.columnName || '未命名列',
        subtitle: `对应字段：${row.fieldName || '未设置'}${row.columnType === 'IMAGE' ? ' · 图片列' : ''}`,
        interactive: true,
        tooltip: `编辑“${row.columnName || row.fieldName || '此列'}”`,
        onActivate: () => handleEdit(row, index),
      }),
    },
    {
      title: '使用方式',
      key: 'purpose',
      minWidth: 150,
      render: row => h('span', { class: 'purpose-text' }, formatPurpose(row)),
    },
    {
      title: '显示与校验',
      key: 'format',
      minWidth: 150,
      render: row => h('span', { class: 'format-text' }, formatRule(row)),
    },
  ]

  if (importEnabled.value) {
    columnList.push({
      title: '模板示例',
      key: 'exampleValue',
      width: 130,
      ellipsis: { tooltip: true },
      render: row => row.exampleValue || '-',
    })
  }

  columnList.push({
    title: '操作',
    key: 'action',
    width: 188,
    align: 'center',
    fixed: 'right',
    render: (row, index) => renderActions(row, index),
  })
  return columnList
})

function createEmptyColumn(orderNum = 1) {
  return {
    key: `new_${Date.now()}_${orderNum}`,
    id: null,
    fieldName: '',
    columnName: '',
    width: 20,
    orderNum,
    export: exportEnabled.value,
    importable: importEnabled.value,
    required: false,
    dateFormat: '',
    numberFormat: '',
    dictType: '',
    exampleValue: '',
    validationRule: '',
    validationMessage: '',
    columnType: 'TEXT',
    imageWidth: 120,
    imageHeight: 90,
    imageMaxCount: 5,
  }
}

function renderActions(row, index) {
  return h('div', { class: 'column-actions' }, [
    h('button', { type: 'button', class: 'column-action-link', onClick: () => handleEdit(row, index) }, '编辑'),
    h('span', { class: 'column-action-divider' }, '|'),
    h('button', {
      'type': 'button',
      'class': ['column-order-button', index === 0 ? 'is-disabled' : ''],
      'disabled': index === 0,
      'title': '向上移动',
      'aria-label': `向上移动${row.columnName || '此列'}`,
      'onClick': () => handleMoveUp(index),
    }, [h('span', { 'class': 'i-lucide:arrow-up', 'aria-hidden': 'true' })]),
    h('button', {
      'type': 'button',
      'class': ['column-order-button', index === dataList.value.length - 1 ? 'is-disabled' : ''],
      'disabled': index === dataList.value.length - 1,
      'title': '向下移动',
      'aria-label': `向下移动${row.columnName || '此列'}`,
      'onClick': () => handleMoveDown(index),
    }, [h('span', { 'class': 'i-lucide:arrow-down', 'aria-hidden': 'true' })]),
    h('span', { class: 'column-action-divider' }, '|'),
    h('button', { type: 'button', class: 'column-action-link is-danger', onClick: () => handleDelete(index) }, '删除'),
  ])
}

async function loadData() {
  loading.value = true
  try {
    const res = await request.get('/system/excel/column-config/list', { params: { configKey: props.configKey } })
    if (res?.code !== 200) {
      throw new Error(res?.respMsg || res?.message || '加载失败')
    }
    dataList.value = (res.data || []).map((item, index) => ({
      ...normalizeColumnForMode(item),
      key: `${item.id || 'new'}_${index}`,
      orderNum: index + 1,
    }))
    dirty.value = false
  }
  catch (error) {
    window.$message.error(error?.message || '加载文件列失败')
  }
  finally {
    loading.value = false
  }
}

function handleAdd() {
  editForm.value = createEmptyColumn(dataList.value.length + 1)
  editingIndex = -1
  advancedOpen.value = false
  showEditModal.value = true
}

function handleEdit(row, index) {
  editForm.value = normalizeColumnForMode({ ...row })
  editingIndex = index
  advancedOpen.value = hasAdvancedSettings(row)
  showEditModal.value = true
}

async function handleConfirmEdit() {
  try {
    await editFormRef.value?.validate()
    const isEditing = editingIndex >= 0
    const nextColumn = normalizeColumnForMode({ ...editForm.value })
    if (isEditing) {
      dataList.value[editingIndex] = nextColumn
    }
    else {
      dataList.value.push(nextColumn)
    }
    renumberColumns()
    dirty.value = true
    showEditModal.value = false
    window.$message.success(isEditing ? '列信息已更新，记得保存全部更改' : '已添加到列表，记得保存全部更改')
  }
  catch (error) {
    if (error?.message !== '验证失败') {
      window.$message.error('请检查文件列信息')
    }
  }
}

function handleDelete(index) {
  const column = dataList.value[index]
  window.$dialog.warning({
    title: `删除“${column?.columnName || '此列'}”？`,
    content: '保存全部更改后，这一列将从导出文件和导入模板中移除。',
    positiveText: '确认删除',
    negativeText: '取消',
    onPositiveClick: () => {
      dataList.value.splice(index, 1)
      renumberColumns()
      dirty.value = true
    },
  })
}

function handleMoveUp(index) {
  if (index <= 0) {
    return
  } | 页内 CSS |
| 样式字面量（摘录） | item.width,
      orderNum: item.orderNum,
      export: item.export,
      importable: item.importable,
      required: item.required,
      dateFormat: item.dateFormat || null,
      numberFormat: item.numberFormat || null,
      dictType: item.dictType || null,
      exampleValue: item.exampleValue || null,
      validationRule: item.validationRule || null,
      validationMessage: item.validationMessage || null,
      columnType: item.columnType || 'TEXT',
      imageWidth: item.columnType === 'IMAGE' ? item.imageWidth : null,
      imageHeight: item.columnType === 'IMAGE' ? item.imageHeight : null,
      imageMaxCount: item.columnType === 'IMAGE' ? item.imageMaxCount : null,
    }))
    const res = await request.post('/system/excel/column-config/batch', payload, {
      params: { configKey: props.configKey },
      needTip: false,
    })
    if (res?.code !== 200) {
      throw new Error(res?.respMsg || res?.message || '保存失败')
    }
    window.$message.success('文件列设置已保存，新下载立即生效')
    await loadData()
  }
  catch (error) {
    window.$message.error(`保存文件列失败：${error?.message || '请稍后重试'}`)
  }
  finally {
    saving.value = false
  }
}

function requestClose() {
  if (!dirty.value) {
    emit('close')
    return
  }
  window.$dialog.warning({
    title: '还有未保存的更改',
    content: '现在关闭将丢失本次对文件列的调整。',
    positiveText: '放弃更改并关闭',
    negativeText: '继续编辑',
    onPositiveClick: () => emit('close'),
  })
}

function formatPurpose(row) {
  const labels = []
  if (row.columnType === 'IMAGE') {
    labels.push('图片列')
  }
  if (exportEnabled.value && row.export !== false) {
    labels.push(row.columnType === 'IMAGE' ? '导出嵌入图片' : '导出显示')
  }
  if (importEnabled.value && row.importable !== false) {
    labels.push(row.columnType === 'IMAGE' ? '导入提取图片' : (row.required === true ? '导入必填' : '可导入'))
  }
  return labels.length ? labels.join(' · ') : '暂不使用'
}

function formatRule(row) {
  if (row.columnType === 'IMAGE') {
    const w = row.imageWidth || 120
    const h = row.imageHeight || 90
    return `图片 ${w}×${h}px`
  }
  if (row.dictType) {
    return '状态/类型翻译'
  }
  if (row.dateFormat) {
    return `日期：${row.dateFormat}`
  }
  if (row.numberFormat) {
    return `数字：${row.numberFormat}`
  }
  if (row.validationRule) {
    return '已设置导入校验'
  }
  return '按原值显示'
}

function hasAdvancedSettings(row) {
  return Boolean(row?.dateFormat || row?.numberFormat || row?.dictType || row?.exampleValue || row?.validationRule || row?.validationMessage)
}

function normalizeColumnForMode(column) {
  const importable = importEnabled.value && column.importable !== false
  return {
    ...column,
    export: exportEnabled.value && column.export !== false,
    importable,
    required: importable && column.required === true,
    exampleValue: importEnabled.value ? column.exampleValue || '' : '',
    validationRule: importEnabled.value ? column.validationRule || '' : '',
    validationMessage: importEnabled.value ? column.validationMessage || '' : '',
    columnType: column.columnType || 'TEXT',
    imageWidth: column.imageWidth ?? 120,
    imageHeight: column.imageHeight ?? 90,
    imageMaxCount: column.imageMaxCount ?? 5,
  }
}

onMounted(loadData)
watch(() => props.configKey, loadData)
</script>

<style scoped>
.excel-column-config {
  display: flex | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 16px | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 10px | 页内 CSS |
| 样式字面量（摘录） | 21px | 页内 CSS |
| 样式字面量（摘录） | 14px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 还没有设置文件列 | 无记录 |
| 弹层打开 | editingIndex >= 0 ? '编辑文件列' : '添加文件列' | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.excel_column_config`，壳层 `SystemPageLayout` 包裹；组件名 `导出列配置`。
2. 按页面顶栏/分段完成主操作（见源码按钮区）。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：editingIndex >= 0 ? '编辑文件列' : '添加文件列'；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：顶工具栏 + 可编辑列桌面；脏状态指示；保存整表。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTypeSelect`、`SystemTableCell`。
- 源码文件行数约：excel-column-config.vue=752。
- 仅列影响 UI 的字段：以表格 columns / 表单 schema / 详情描述列表为准（字典 Tag、状态开关、名称/编码主字段）。

## 6. 空态 / Loading / 错误

- 空态：还没有设置文件列。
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
