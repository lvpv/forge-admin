# 操作日志

**ID**: `PAGE.system.operation_log`
**源码**:
- `forge-admin-ui/src/views/system/operation-log.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.operation-log-page
└─ AiCrudPage api=（见源码）
└─ 弹层: 页面操作审计详情
```

> 审计列表 + 结构化 audit-detail Modal。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 'min(1080px, 94vw)' }"
    >
      <div v-if="currentLog" class="audit-detail">
        <div class="audit-detail__header">
          <div class="audit-detail__identity">
            <span class="audit-detail__page">{{ currentLog.operationPageTitle || currentLog.operationModule || '-' }}</span>
            <span class="audit-detail__desc">{{ currentLog.operationContent || currentLog.operationDesc || '-' }}</span>
          </div>
          <div class="audit-detail__badges">
            <DictTag :options="operationTypeTagOptions" :value="currentLog.operationType" size="small" />
            <DictTag :options="operationStatusOptions" :value="String(currentLog.operationStatus)" size="small" />
          </div>
        </div>

        <div class="audit-summary">
          <div class="audit-summary__item">
            <span class="audit-summary__label">操作账号</span>
            <strong>{{ currentLog.username || '-' }}</strong>
          </div>
          <div class="audit-summary__item">
            <span class="audit-summary__label">操作人</span>
            <strong>{{ currentLog.operatorName || currentLog.username || '-' }}</strong>
          </div>
          <div class="audit-summary__item">
            <span class="audit-summary__label">操作时间</span>
            <strong>{{ currentLog.operationTime || '-' }}</strong>
          </div>
          <div class="audit-summary__item">
            <span class="audit-summary__label">IP 地址</span>
            <strong>{{ currentLog.operationIp || '-' }}</strong>
          </div>
        </div>

        <div class="audit-section-grid">
          <section class="audit-section">
            <h4>页面与接口</h4>
            <dl>
              <div>
                <dt>操作页面</dt>
                <dd>{{ currentLog.operationPageTitle || '-' }}</dd>
              </div>
              <div>
                <dt>页面路径</dt>
                <dd>{{ currentLog.operationPage || '-' }}</dd>
              </div>
              <div>
                <dt>操作模块</dt>
                <dd>{{ currentLog.operationModule || '-' }}</dd>
              </div>
              <div>
                <dt>请求方法</dt>
                <dd><DictTag :options="dict.sys_req_method" :value="currentLog.requestMethod" size="small" /></dd>
              </div>
              <div class="audit-section__full">
                <dt>请求 URL</dt>
                <dd>{{ currentLog.requestUrl || '-' }}</dd>
              </div>
            </dl>
          </section>

          <section class="audit-section">
            <h4>执行环境</h4>
            <dl>
              <div>
                <dt>用户 ID</dt>
                <dd>{{ currentLog.userId || '-' }}</dd>
              </div>
              <div>
                <dt>执行耗时</dt>
                <dd>{{ currentLog.executeTime || 0 }}ms</dd>
              </div>
              <div>
                <dt>操作地点</dt>
                <dd>{{ currentLog.operationLocation || '-' }}</dd>
              </div>
              <div class="audit-section__full">
                <dt>User-Agent</dt>
                <dd class="audit-section__muted">
                  {{ currentLog.userAgent || '-' }}
                </dd>
              </div>
            </dl>
          </section>
        </div>

        <section class="audit-section audit-section--wide">
          <div class="audit-section__title-row">
            <h4>数据快照</h4>
            <n-tag :type="hasDiffData ? 'warning' : 'default'" size="small" :bordered="false">
              {{ hasDiffData ? '存在差异记录' : '无显式差异' }}
            </n-tag>
          </div>
          <div class="snapshot-grid">
            <div class="snapshot-block">
              <span>操作前</span>
              <pre>{{ formatJson(currentLog.beforeData) }}</pre>
            </div>
            <div class="snapshot-block">
              <span>操作后</span>
              <pre>{{ formatJson(currentLog.afterData) }}</pre>
            </div>
            <div class="snapshot-block snapshot-block--wide">
              <span>差异内容</span>
              <pre>{{ formatJson(currentLog.diffData) }}</pre>
            </div>
          </div>
        </section>

        <section class="audit-section audit-section--wide">
          <h4>请求与响应</h4>
          <div class="snapshot-grid snapshot-grid--two">
            <div class="snapshot-block">
              <span>请求参数</span>
              <pre>{{ formatJson(currentLog.requestParams) }}</pre>
            </div>
            <div class="snapshot-block">
              <span>响应结果</span>
              <pre>{{ formatJson(currentLog.responseResult) }}</pre>
            </div>
          </div>
        </section>

        <section v-if="currentLog.errorMsg" class="audit-section audit-section--wide audit-section--error">
          <h4>错误信息</h4>
          <pre>{{ currentLog.errorMsg }}</pre>
        </section>
      </div>
      <template #footer>
        <n-space justify="end">
          <n-button @click="detailVisible = false">
            关闭
          </n-button>
        </n-space>
      </template>
    </n-modal>
  </div>
</template>

<script setup>
import { computed, h, ref } from 'vue'
import { AiCrudPage } from '@/components/ai-form'
import DictTag from '@/components/DictTag.vue'
import { useDict } from '@/composables'
import { formatDateTime, request } from '@/utils'

defineOptions({ name: 'OperationLog' })

const { dict } = useDict('sys_operation_type', 'sys_common_status', 'sys_req_method')

const operationTypeOptions = computed(() => normalizeOperationTypeOptions(dict.value.sys_operation_type || []))
const operationTypeTagOptions = computed(() => buildOperationTypeTagOptions(operationTypeOptions.value))
const operationStatusOptions = computed(() => dict.value.sys_common_status || [])

const crudRef = ref(null)
const detailVisible = ref(false)
const currentLog = ref(null)

const hasDiffData = computed(() => Boolean(currentLog.value?.diffData))

function normalizeOperationTypeValue(value) {
  return String(value) === 'INSERT' ? 'ADD' : value
}

function normalizeOperationTypeOptions(options) {
  const optionMap = new Map()
  for (const option of options) {
    const normalizedValue = normalizeOperationTypeValue(option.value)
    const normalizedOption = {
      ...option,
      value: normalizedValue,
      rawValues: [option.value],
    }
    const existing = optionMap.get(normalizedValue)
    if (!existing) {
      optionMap.set(normalizedValue, normalizedOption)
      continue
    }
    existing.rawValues.push(option.value)
    if (String(option.value) === String(normalizedValue)) {
      optionMap.set(normalizedValue, {
        ...existing,
        ...option,
        value: normalizedValue,
        rawValues: existing.rawValues,
      })
    }
  }
  return Array.from(optionMap.values())
}

function buildOperationTypeTagOptions(options) {
  const addOption = options.find(option => String(option.value) === 'ADD')
  if (!addOption)
    return options
  return [
    ...options,
    {
      ...addOption,
      value: 'INSERT',
    },
  ]
}

function handleBeforeSearch(params) {
  const result = { ...params }
  if (params.timeRange && params.timeRange.length === 2) {
    result.startTime = formatDateTime(params.timeRange[0])
    result.endTime = formatDateTime(params.timeRange[1])
    delete result.timeRange
  }
  return result
}

const searchSchema = computed(() => [
  {
    field: 'username',
    label: '操作账号',
    type: 'input',
    props: { clearable: true, placeholder: '请输入操作账号' },
  },
  {
    field: 'operatorName',
    label: '操作人',
    type: 'input',
    props: { clearable: true, placeholder: '请输入操作人' },
  },
  {
    field: 'operationPageTitle',
    label: '操作页面',
    type: 'input',
    props: { clearable: true, placeholder: '请输入页面名称' },
  },
  {
    field: 'operationType',
    label: '操作类型',
    type: 'select',
    props: { clearable: true, placeholder: '请选择操作类型', options: operationTypeOptions.value },
  },
  {
    field: 'operationStatus',
    label: '操作状态',
    type: 'select',
    props: { clearable: true, placeholder: '请选择状态', options: operationStatusOptions.value },
  },
  {
    field: 'operationIp',
    label: 'IP地址',
    type: 'input',
    props: { clearable: true, placeholder: '请输入IP地址' },
  },
  {
    field: 'operationContent',
    label: '操作内容',
    type: 'input',
    props: { clearable: true, placeholder: '请输入操作内容' },
  },
  {
    field: 'requestUrl',
    label: '请求URL',
    type: 'input',
    props: { clearable: true, placeholder: '请输入请求URL' },
  },
  {
    field: 'timeRange',
    label: '操作时间',
    type: 'daterange',
    startPlaceholder: '开始时间',
    endPlaceholder: '结束时间',
    clearable: true,
    format: 'yyyy-MM-dd HH:mm:ss',
    valueFormat: 'yyyy-MM-dd HH:mm:ss',
    props: { type: 'datetimerange' },
  },
])

const tableColumns = computed(() => [
  { prop: 'username', label: '操作账号', width: 110, ellipsis: { tooltip: true } },
  { prop: 'operatorName', label: '操作人', width: 110, ellipsis: { tooltip: true }, render: row => row.operatorName || row.username || '-' },
  { prop: 'operationPageTitle', label: '操作页面', minWidth: 150, ellipsis: { tooltip: true }, render: row => row.operationPageTitle || '-' },
  { prop: 'operationModule', label: '模块', width: 130, ellipsis: { tooltip: true }, render: row => row.operationModule || '-' },
  {
    prop: 'operationType',
    label: '类型',
    width: 90,
    render: row => h(DictTag, { options: operationTypeTagOptions.value, value: row.operationType, size: 'small' }),
  },
  { prop: 'operationContent', label: '操作内容', minWidth: 220, ellipsis: { tooltip: true }, render: row => row.operationContent || row.operationDesc || '-' },
  {
    prop: 'requestMethod',
    label: '方法',
    width: 90,
    render: row => h(DictTag, { options: dict.value.sys_req_method || [], value: row.requestMethod, size: 'small' }),
  },
  { prop: 'requestUrl', label: '请求URL', minWidth: 220, ellipsis: { tooltip: true } },
  {
    prop: 'operationStatus',
    label: '状态',
    width: 80,
    render: row => h(DictTag, { options: operationStatusOptions.value, value: String(row.operationStatus), size: 'small' }),
  },
  { prop: 'operationIp', label: 'IP地址', width: 130 },
  { prop: 'executeTime', label: '耗时', width: 90, render: row => `${row.executeTime || 0}ms` },
  { prop: 'operationTime', label: '操作时间', width: 170 },
  {
    prop: 'action',
    label: '操作',
    width: 86,
    fixed: 'right',
    actions: [
      { label: '详情', key: 'detail', type: 'primary', onClick: handleViewDetail },
    ],
  },
])

function formatJson(jsonStr) {
  if (!jsonStr)
    return '-'
  try {
    const obj = typeof jsonStr === 'string' ? JSON.parse(jsonStr) : jsonStr
    return JSON.stringify(obj, null, 2)
  }
  catch {
    return String(jsonStr)
  }
}

async function handleViewDetail(row) {
  try {
    const res = await request.get(`/system/operationLog/${row.id}`)
    if (res.code === 200) {
      currentLog.value = res.data
      detailVisible.value = true
    }
  }
  catch (error) {
    window.$message?.error(error?.message || '获取审计详情失败')
  }
}
</script>

<style scoped>
.operation-log-page {
  height: 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 16px | 页内 CSS |
| 样式字面量（摘录） | 16px | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 6px | 页内 CSS |
| 样式字面量（摘录） | 16px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 页面操作审计详情 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.operation_log`，壳层 `SystemPageLayout` 包裹；组件名 `OperationLog`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：页面操作审计详情；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：审计列表 + 结构化 audit-detail Modal。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：operation-log.vue=588。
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
