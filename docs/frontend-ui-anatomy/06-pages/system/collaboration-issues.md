# 协作问题

**ID**: `PAGE.system.collaboration.issues`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/issues.vue`
- `forge-admin-ui/src/views/system/collaboration/CollaborationDetailModal.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.collaboration-issues-page
└─ AiCrudPage api=/system/collaboration/sync-issues
└─ 弹层: 处理问题单 · 问题单详情
```



滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 520px"
      :mask-closable="false"
    >
      <n-descriptions v-if="currentIssue" bordered :column="1" size="small" class="mb-4">
        <n-descriptions-item label="对象类型">
          {{ currentIssue.objectType }}
        </n-descriptions-item>
        <n-descriptions-item label="外部ID">
          {{ currentIssue.externalId }}
        </n-descriptions-item>
        <n-descriptions-item label="问题摘要">
          {{ currentIssue.issueSummary || currentIssue.issueCode }}
        </n-descriptions-item>
      </n-descriptions>
      <n-form label-placement="left" label-width="110px">
        <n-form-item label="处理动作">
          <n-radio-group v-model:value="resolveForm.action">
            <n-space>
              <n-radio value="BIND">
                绑定已有用户
              </n-radio>
              <n-radio value="IGNORE">
                忽略
              </n-radio>
              <n-radio value="RETRY">
                下轮重试
              </n-radio>
            </n-space>
          </n-radio-group>
        </n-form-item>
        <n-form-item v-if="resolveForm.action === 'BIND'" label="目标用户ID">
          <n-input-number
            v-model:value="resolveForm.targetUserId"
            placeholder="请输入要绑定的系统用户ID"
            :show-button="false"
            style="width: 100%"
          />
        </n-form-item>
      </n-form>
      <template #footer>
        <n-space justify="end">
          <n-button @click="resolveVisible = false">
            取消
          </n-button>
          <n-button type="primary" :loading="resolveLoading" @click="handleSubmitResolve">
            确认处理
          </n-button>
        </n-space>
      </template>
    </n-modal>

    <CollaborationDetailModal
      v-model:show="detailVisible"
      title="问题单详情"
      :width="720"
      :fields="detailFields"
      :data="detailRow"
    />
  </div>
</template>

<script setup>
import { computed, h, onMounted, ref } from 'vue'
import { fetchConnectionOptions, resolveSyncIssue } from '@/api/collaboration'
import { AiCrudPage } from '@/components/ai-form'
import DictTag from '@/components/DictTag.vue'
import { useDict } from '@/composables/useDict'
import CollaborationDetailModal from './CollaborationDetailModal.vue'

defineOptions({ name: 'CollaborationIssues' })

const crudRef = ref(null)
const connectionOptions = ref([])
const detailVisible = ref(false)
const detailRow = ref(null)

const { dict } = useDict('sys_collab_issue_status')

const issueStatusOptions = computed(() => dict.value.sys_collab_issue_status || [])

onMounted(async () => {
  connectionOptions.value = await fetchConnectionOptions()
})

const searchSchema = computed(() => [
  {
    field: 'connectionId',
    label: '连接',
    type: 'select',
    props: { placeholder: '请选择连接', options: connectionOptions.value, clearable: true },
  },
  {
    field: 'processStatus',
    label: '处理状态',
    type: 'select',
    props: { placeholder: '请选择', options: issueStatusOptions.value, clearable: true },
  },
  {
    field: 'issueCode',
    label: '问题编码',
    type: 'input',
    props: { placeholder: '请输入问题编码' },
  },
])

const tableColumns = computed(() => [
  { prop: 'id', label: 'ID', width: 90 },
  { prop: 'syncLogId', label: '批次ID', width: 90 },
  { prop: 'objectType', label: '对象类型', width: 100 },
  { prop: 'externalId', label: '外部ID', width: 140, showOverflowTooltip: true },
  { prop: 'issueCode', label: '问题编码', width: 160, showOverflowTooltip: true },
  { prop: 'issueSummary', label: '问题摘要', minWidth: 200, showOverflowTooltip: true },
  {
    prop: 'processStatus',
    label: '处理状态',
    width: 100,
    render: row => h(DictTag, { dictType: 'sys_collab_issue_status', value: row.processStatus, size: 'small' }),
  },
  { prop: 'processAction', label: '处理动作', width: 100 },
  { prop: 'retryCount', label: '重试次数', width: 90 },
  { prop: 'createTime', label: '创建时间', width: 160 },
  {
    prop: 'action',
    label: '操作',
    width: 140,
    fixed: 'right',
    actions: [
      {
        label: '查看详情',
        key: 'detail',
        type: 'primary',
        onClick: handleViewDetail,
      },
      {
        label: '处理',
        key: 'resolve',
        type: 'primary',
        visible: row => row.processStatus === 'PENDING',
        onClick: handleOpenResolve,
      },
    ],
  },
])

const detailFields = computed(() => [
  { key: 'id', label: '问题单ID' },
  { key: 'syncLogId', label: '同步批次ID' },
  { key: 'connectionId', label: '连接', render: row => connectionLabel(row.connectionId) },
  { key: 'objectType', label: '对象类型' },
  { key: 'externalId', label: '外部ID' },
  { key: 'issueCode', label: '问题编码' },
  { key: 'processStatus', label: '处理状态', dictType: 'sys_collab_issue_status' },
  { key: 'processAction', label: '处理动作' },
  { key: 'processBy', label: '处理人ID' },
  { key: 'processTime', label: '处理时间' },
  { key: 'retryCount', label: '重试次数' },
  { key: 'createTime', label: '创建时间' },
  { key: 'issueSummary', label: '问题摘要', pre: true },
])

function connectionLabel(connectionId) {
  const option = connectionOptions.value.find(item => item.value === connectionId)
  return option ? option.label : String(connectionId ?? '-')
}

function handleViewDetail(row) {
  detailRow.value = row
  detailVisible.value = true
}

// ==================== 处理弹窗 ====================

const resolveVisible = ref(false)
const resolveLoading = ref(false)
const currentIssue = ref(null)
const resolveForm = ref({ action: 'BIND', targetUserId: null })

function handleOpenResolve(row) {
  currentIssue.value = row
  resolveForm.value = { action: 'BIND', targetUserId: null }
  resolveVisible.value = true
}

async function handleSubmitResolve() {
  if (resolveForm.value.action === 'BIND' && !resolveForm.value.targetUserId) {
    window.$message.warning('绑定时必须填写目标用户ID')
    return
  }
  resolveLoading.value = true
  try {
    const res = await resolveSyncIssue(currentIssue.value.id, resolveForm.value)
    if (res.code === 200) {
      window.$message.success('处理成功')
      resolveVisible.value = false
      crudRef.value?.refresh()
    }
  }
  catch {
    window.$message.error('处理失败')
  }
  finally {
    resolveLoading.value = false
  }
}
</script>

<style scoped>
.collaboration-issues-page {
  height: 100% | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 处理问题单 / 问题单详情 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.collaboration.issues`，壳层 `SystemPageLayout` 包裹；组件名 `CollaborationIssues`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：处理问题单、问题单详情；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：collaboration/issues.vue=231，collaboration/CollaborationDetailModal.vue=86。
- AiCrud `api`：`/system/collaboration/sync-issues`；具体 list/detail/add 见源码 `api-config`。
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
