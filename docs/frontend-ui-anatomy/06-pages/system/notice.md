# 通知公告

**ID**: `PAGE.system.notice`
**源码**:
- `forge-admin-ui/src/views/system/notice.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.system-notice-page
└─ AiCrudPage api=/system/notice modal≈960px
└─ 弹层: 已读/未读统计
```

> AiCrud + 统计 Modal。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑/表单弹宽 | 960px | modal-width |
| 样式字面量（摘录） | 900px"
      :segmented="{ content: 'soft' }"
    >
      <div v-if="currentStatistics" class="statistics-content">
        <n-space vertical size="large">
          <!-- 统计数据 -->
          <n-card title="阅读情况" size="small">
            <n-space>
              <NStatistic label="应读人数" :value="currentStatistics.totalUserCount" />
              <NStatistic label="已读人数" :value="currentStatistics.readCount">
                <template #suffix>
                  <NTag type="success" size="small">
                    {{ currentStatistics.readRate }}%
                  </NTag>
                </template>
              </NStatistic>
              <NStatistic label="未读人数" :value="currentStatistics.unreadCount">
                <template #suffix>
                  <NTag type="warning" size="small">
                    {{ (100 - currentStatistics.readRate).toFixed(2) }}%
                  </NTag>
                </template>
              </NStatistic>
            </n-space>
          </n-card>

          <!-- 已读用户列表 -->
          <n-card title="已读用户列表" size="small">
            <n-data-table
              :columns="readUserColumns"
              :data="readUserList"
              :pagination="{ pageSize: 5 }"
              :max-height="300"
              size="small"
            />
          </n-card>

          <!-- 未读用户列表 -->
          <n-card title="未读用户列表" size="small">
            <n-data-table
              :columns="unreadUserColumns"
              :data="unreadUserList"
              :pagination="{ pageSize: 5 }"
              :max-height="300"
              size="small"
            />
          </n-card>
        </n-space>
      </div>
    </n-modal>
  </div>
</template>

<script setup>
import { NStatistic, NTag } from 'naive-ui'
import { computed, h, onMounted, ref } from 'vue'
import { AiCrudPage } from '@/components/ai-form'
import DictTag from '@/components/DictTag.vue'
import { useDict } from '@/composables/useDict'
import { request } from '@/utils'

defineOptions({ name: 'SystemNotice' })

const NOTICE_TYPE_DICT = 'sys_notice_type'
const NOTICE_STATUS_DICT = 'sys_notice_status'
const YES_NO_DICT = 'sys_yes_no'

const crudRef = ref(null)
const showStatisticsModal = ref(false)
const currentStatistics = ref(null)
const readUserList = ref([])
const unreadUserList = ref([])
const orgTreeOptions = ref([])

const { dict } = useDict(NOTICE_TYPE_DICT, NOTICE_STATUS_DICT, YES_NO_DICT)

const noticeTypeOptions = computed(() => dict.value[NOTICE_TYPE_DICT] || [])
const publishStatusOptions = computed(() => toNumberOptions(dict.value[NOTICE_STATUS_DICT]))
const isTopOptions = computed(() => toNumberOptions(dict.value[YES_NO_DICT]))

// 搜索表单配置
const searchSchema = computed(() => [
  {
    field: 'noticeTitle',
    label: '公告标题',
    type: 'input',
    span: 8,
    props: {
      placeholder: '请输入公告标题',
    },
  },
  {
    field: 'noticeType',
    label: '公告类型',
    type: 'select',
    span: 8,
    props: {
      placeholder: '请选择公告类型',
      options: noticeTypeOptions.value,
    },
  },
  {
    field: 'publishStatus',
    label: '发布状态',
    type: 'select',
    props: {
      placeholder: '请选择发布状态',
      options: publishStatusOptions.value,
    },
  },
])

// 表格列配置
const tableColumns = computed(() => [
  {
    prop: 'noticeId',
    label: '公告ID',
    width: 100,
  },
  {
    prop: 'noticeTitle',
    label: '公告标题',
    width: 250,
    render: (row) => {
      return h('div', { class: 'flex items-center' }, [
        row.isTop === 1 ? h(NTag, { type: 'error', size: 'small', style: { marginRight: '8px' } }, { default: () => '置顶' }) : null,
        h('span', row.noticeTitle),
      ])
    },
  },
  {
    prop: 'noticeType',
    label: '公告类型',
    width: 120,
    render: (row) => {
      return h(DictTag, { dictType: NOTICE_TYPE_DICT, value: row.noticeType, size: 'small' })
    },
  },
  {
    prop: 'publishStatus',
    label: '发布状态',
    width: 100,
    render: (row) => {
      return h(DictTag, { dictType: NOTICE_STATUS_DICT, value: row.publishStatus, size: 'small' })
    },
  },
  {
    prop: 'publisherName',
    label: '发布人',
    width: 120,
  },
  {
    prop: 'publishTime',
    label: '发布时间',
    width: 180,
  },
  {
    prop: 'readCount',
    label: '阅读次数',
    width: 100,
  },
  {
    prop: 'effectiveTime',
    label: '生效时间',
    width: 180,
  },
  {
    prop: 'expirationTime',
    label: '失效时间',
    width: 180,
  },
  {
    prop: 'createTime',
    label: '创建时间',
    width: 180,
  },
  {
    prop: 'action',
    label: '操作',
    width: 150,
    fixed: 'right',
    actions: [
      { label: '统计', key: 'statistics', type: 'info', onClick: handleViewStatistics, visible: row => row.publishStatus === 1 },
      { label: '发布', key: 'publish', type: 'success', onClick: handlePublish, visible: row => row.publishStatus === 0 },
      { label: '撤回', key: 'revoke', type: 'warning', onClick: handleRevoke, visible: row => row.publishStatus === 1 },
      { label: '置顶', key: 'top', onClick: handleTop, visible: row => row.isTop !== 1 },
      { label: '取消置顶', key: 'untop', type: 'warning', onClick: handleTop, visible: row => row.isTop === 1 },
      { label: '编辑', key: 'edit', onClick: handleEdit },
      { label: '删除', key: 'delete', type: 'error', onClick: handleDelete },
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
  },
  {
    field: 'noticeTitle',
    label: '公告标题',
    type: 'input',
    rules: [{ required: true, message: '请输入公告标题', trigger: 'blur' }],
    props: {
      placeholder: '请输入公告标题',
    },
  },
  {
    field: 'noticeType',
    label: '公告类型',
    type: 'select',
    defaultValue: 'NOTICE',
    rules: [{ required: true, message: '请选择公告类型', trigger: 'change' }],
    quickCreate: {
      preset: 'dictData',
      dictType: NOTICE_TYPE_DICT,
      linkLabel: '新增类型',
    },
    props: {
      placeholder: '请选择公告类型',
      options: noticeTypeOptions.value,
    },
  },
  {
    field: 'noticeContent',
    label: '公告内容',
    type: 'slot',
    slotName: 'noticeContent',
    span: 24,
    rules: [{ required: true, message: '请输入公告内容', trigger: 'blur' }],
  },
  {
    type: 'divider',
    label: '发布设置',
    props: {
      titlePlacement: 'left',
    },
  },
  {
    field: 'publishScope',
    label: '发布范围',
    type: 'slot',
    slotName: 'publishScope',
    span: 8,
    defaultValue: 0,
    props: {
      placeholder: '请选择发布范围',
    },
  },
  {
    field: 'orgIds',
    label: '指定组织',
    type: 'slot',
    slotName: 'orgIds',
    span: 16,
    vIf: formData => formData.publishScope === 1,
    rules: [
      {
        type: 'array',
        required: true,
        message: '请选择组织',
        trigger: 'change',
      },
    ],
  },
  {
    field: 'attachmentIds',
    label: '附件',
    type: 'fileUpload',
    span: 24,
    props: {
      multiple: true,
      limit: 10,
      fileSize: 50,
      accept: '*',
      businessType: 'notice',
      valueType: 'string',
    },
  },
  {
    field: 'effectiveTime',
    label: '生效时间',
    type: 'datetime',
    span: 8,
    props: {
      placeholder: '请选择生效时间',
      type: 'datetime',
      clearable: true,
    },
  },
  {
    field: 'expirationTime',
    label: '失效时间',
    type: 'datetime',
    span: 8,
    props: {
      placeholder: '请选择失效时间',
      type: 'datetime',
      clearable: true,
    },
  },
  {
    field: 'isTop',
    label: '是否置顶',
    type: 'radio',
    span: 8,
    defaultValue: 0,
    props: {
      options: isTopOptions.value,
    },
  },
  {
    field: 'topSort',
    label: '置顶排序',
    type: 'number',
    span: 8,
    defaultValue: 0,
    props: {
      placeholder: '数字越大越靠前',
      min: 0,
    },
    vIf: formData => formData.isTop === 1,
  },
  {
    field: 'remark',
    label: '备注',
    type: 'textarea',
    props: {
      placeholder: '请输入备注',
      rows: 3,
    },
  },
])

function toNumberOptions(options = []) {
  return options.map(item => ({
    ...item,
    value: Number(item.value),
  }))
}

// 已读用户列表表格列
const readUserColumns = [
  { title: '用户姓名', key: 'userName', width: 120 },
  { title: '组织名称', key: 'orgName', width: 150 },
  { title: '手机号', key: 'phone', width: 120 },
  { title: '阅读时间', key: 'readTime', width: 180 },
]

// 未读用户列表表格列
const unreadUserColumns = [
  { title: '用户姓名', key: 'userName', width: 120 },
  { title: '组织名称', key: 'orgName', width: 150 },
  { title: '手机号', key: 'phone', width: 120 },
  { title: '邮箱', key: 'email', ellipsis: { tooltip: true } },
]

// 加载组织树数据（无组织读取权限的用户静默降级，不阻塞公告浏览）
async function loadOrgTree() {
  try {
    const res = await request.get('/system/org/tree', { needTip: false })
    if (res.code === 200) {
      orgTreeOptions.value = transformOrgTree(res.data)
    }
  }
  catch (error) {
    console.error('加载组织树失败:', error)
  }
}

// 转换组织树数据格式
function transformOrgTree(data) {
  if (!data || data.length === 0)
    return []
  return data.map(item => ({
    key: item.id,
    label: item.orgName,
    children: item.children ? transformOrgTree(item.children) : undefined,
  }))
}

// 查看统计
async function handleViewStatistics(row) {
  try {
    // 加载统计数据
    const statsRes = await request.get(`/system/notice/statistics/${row.noticeId}`)
    if (statsRes.code === 200) {
      currentStatistics.value = statsRes.data
    }

    // 加载已读用户列表
    const readRes = await request.get(`/system/notice/read-users/${row.noticeId}`)
    if (readRes.code === 200) {
      readUserList.value = readRes.data || []
    }

    // 加载未读用户列表
    const unreadRes = await request.get(`/system/notice/unread-users/${row.noticeId}`)
    if (unreadRes.code === 200) {
      unreadUserList.value = unreadRes.data || []
    }

    showStatisticsModal.value = true
  }
  catch {
    window.$message.error('加载统计数据失败')
  }
}

// 编辑
function handleEdit(row) {
  crudRef.value?.showEdit(row)
}

// 删除
function handleDelete(row) {
  window.$dialog.warning({
    title: '确认删除',
    content: '确定要删除该公告吗？删除后将无法恢复！',
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post('/system/notice/remove', null, {
          params: { noticeId: row.noticeId },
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

// 发布公告
function handlePublish(row) {
  window.$dialog.info({
    title: '确认发布',
    content: '确定要发布该公告吗？',
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post('/system/notice/publish', null, {
          params: { noticeId: row.noticeId },
        })
        if (res.code === 200) {
          window.$message.success('发布成功')
          crudRef.value?.refresh()
        }
      }
      catch {
        window.$message.error('发布失败')
      }
    },
  })
}

// 撤回公告
function handleRevoke(row) {
  window.$dialog.warning({
    title: '确认撤回',
    content: '确定要撤回该公告吗？',
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post('/system/notice/revoke', null, {
          params: { noticeId: row.noticeId },
        })
        if (res.code === 200) {
          window.$message.success('撤回成功')
          crudRef.value?.refresh()
        }
      }
      catch {
        window.$message.error('撤回失败')
      }
    },
  })
}

// 置顶/取消置顶
function handleTop(row) {
  const isTop = row.isTop === 1 ? 0 : 1
  const title = isTop === 1 ? '置顶公告' : '取消置顶'

  window.$dialog.info({
    title: `确认${title}`,
    content: `确定要${title}该公告吗？`,
    positiveText: '确定',
    negativeText: '取消',
    onPositiveClick: async () => {
      try {
        const res = await request.post('/system/notice/top', null, {
          params: {
            noticeId: row.noticeId,
            isTop,
            topSort: isTop === 1 ? (row.topSort || 0) : 0,
          },
        })
        if (res.code === 200) {
          window.$message.success(`${title}成功`)
          crudRef.value?.refresh()
        }
      }
      catch {
        window.$message.error(`${title}失败`)
      }
    },
  })
}

onMounted(() => {
  loadOrgTree()
})
</script>

<style scoped>
.system-notice-page {
  height: 100% | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 已读/未读统计 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.notice`，壳层 `SystemPageLayout` 包裹；组件名 `SystemNotice`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：已读/未读统计；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：AiCrud + 统计 Modal。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：notice.vue=603。
- AiCrud `api`：`/system/notice`；具体 list/detail/add 见源码 `api-config`。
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
