# 公告列表

**ID**: `PAGE.system.notice_list`
**源码**:
- `forge-admin-ui/src/views/system/notice-list.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.notice-page
└─ AiCrudPage api=（见源码）
```

> 用户侧公告列表 + 详情 Modal（HTML/附件）。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 900px"
      :segmented="{ content: 'soft' }"
    >
      <div v-if="currentNotice" class="notice-detail">
        <div class="detail-header">
          <n-space>
            <DictTag dict-type="sys_notice_type" :value="currentNotice.noticeType" />
            <span class="text-gray-500">发布人：{{ currentNotice.publisherName }}</span>
            <span class="text-gray-500">发布时间：{{ currentNotice.publishTime }}</span>
          </n-space>
        </div>

        <n-divider />

        <div class="detail-content" v-html="sanitizedNoticeContent" />

        <div v-if="currentNotice.attachments && currentNotice.attachments.length > 0" class="detail-attachments">
          <n-divider />
          <div class="attachment-title">
            附件
          </div>
          <n-space vertical>
            <div
              v-for="file in currentNotice.attachments"
              :key="file.fileId"
              class="attachment-item"
              @click="handleDownloadAttachment(file)"
            >
              <i class="i-material-symbols:attach-file" />
              <span>{{ file.fileName }}</span>
              <span class="text-gray-400">{{ formatFileSize(file.fileSize) }}</span>
              <i class="i-material-symbols:download" style="margin-left: auto" />
            </div>
          </n-space>
        </div>
      </div>
    </n-modal>
  </div>
</template>

<script setup>
import { NBadge, NTag } from 'naive-ui'
import { computed, h, onMounted, ref, watch } from 'vue'
import { AiCrudPage } from '@/components/ai-form'
import DictTag from '@/components/DictTag.vue'
import { useDict } from '@/composables/useDict'
import { useNoticeStore } from '@/stores/system/noticeStore'
import { request } from '@/utils'
import { downloadFile } from '@/utils/file'
import { sanitizeHtml } from '@/utils/sanitize-html'

defineOptions({ name: 'NoticeList' })

const NOTICE_TYPE_DICT = 'sys_notice_type'

const crudRef = ref(null)
const showDetailModal = ref(false)
const currentNotice = ref(null)

const noticeStore = useNoticeStore()
const { dict } = useDict(NOTICE_TYPE_DICT)

const noticeTypeOptions = computed(() => dict.value[NOTICE_TYPE_DICT] || [])
const sanitizedNoticeContent = computed(() => sanitizeHtml(currentNotice.value?.noticeContent))

// 搜索表单配置
const searchSchema = computed(() => [
  {
    field: 'noticeTitle',
    label: '标题',
    type: 'input',
    props: {
      placeholder: '请输入标题',
    },
  },
  {
    field: 'noticeType',
    label: '类型',
    type: 'select',
    props: {
      placeholder: '请选择类型',
      options: noticeTypeOptions.value,
    },
  },
])

// 表格列配置
const tableColumns = computed(() => [
  {
    prop: 'noticeTitle',
    label: '标题',
    minWidth: 200,
    render: (row) => {
      return h('div', { class: 'flex items-center gap-8' }, [
        row.isRead === 0 ? h('span', { class: 'unread-dot' }) : null,
        h('span', {
          class: row.isRead === 0 ? 'font-semibold' : '',
          style: row.isRead === 0 ? 'color: #18a058' : '',
        }, row.noticeTitle),
        row.isTop === 1 ? h(NTag, { type: 'error', size: 'small' }, { default: () => '置顶' }) : null,
      ])
    },
  },
  {
    prop: 'noticeType',
    label: '类型',
    width: 100,
    render: (row) => {
      return h(DictTag, { dictType: NOTICE_TYPE_DICT, value: row.noticeType, size: 'small' })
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
    prop: 'action',
    label: '操作',
    width: 80,
    fixed: 'right',
    actions: [
      { label: '查看详情', key: 'view', onClick: handleView },
    ],
  },
])

// 查看详情
async function handleView(row) {
  try {
    const res = await request.get(`/system/notice/user/${encodeURIComponent(row.noticeId)}`)
    if (res.code === 200 && res.data) {
      currentNotice.value = res.data
      showDetailModal.value = true

      // 标记为已读并同步共享状态
      if (row.isRead === 0) {
        await markAsRead(row.noticeId)
      }
    }
  }
  catch {
    window.$message.error('获取详情失败')
  }
}

// 标记为已读并同步共享状态
async function markAsRead(noticeId) {
  try {
    await request.post('/system/notice/markAsRead', null, {
      params: { noticeId },
    })
    // 刷新共享 store 的未读计数
    await noticeStore.refreshCount()
    // 刷新列表
    crudRef.value?.refresh()
  }
  catch (error) {
    console.error('标记已读失败:', error)
  }
}

// 刷新列表并同步共享状态
function refreshList() {
  crudRef.value?.refresh()
  noticeStore.refreshCount()
}

// 监听共享 store 的 contextVersion，当登录状态变化时刷新
watch(() => noticeStore.contextVersion, () => {
  crudRef.value?.refresh()
})

// 格式化文件大小
function formatFileSize(bytes) {
  if (!bytes)
    return '0 B'
  const k = 1024
  const sizes = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(k))
  return `${(bytes / k ** i).toFixed(2)} ${sizes[i]}`
}

// 下载附件
async function handleDownloadAttachment(file) {
  try {
    await downloadFile(file.fileId, file.fileName)
    window.$message.success('开始下载')
  }
  catch (error) {
    console.error('下载失败:', error)
    window.$message.error('下载失败')
  }
}

onMounted(() => {
  noticeStore.refreshCount()
})
</script>

<style scoped>
.notice-page {
  height: 100% | 页内 CSS |
| 样式字面量（摘录） | 8px | 页内 CSS |
| 样式字面量（摘录） | 8px | 页内 CSS |
| 样式字面量（摘录） | 50% | 页内 CSS |
| 样式字面量（摘录） | 16px 0 | 页内 CSS |
| 样式字面量（摘录） | 1.8 | 页内 CSS |
| 样式字面量（摘录） | 200px | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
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

1. 进入 `PAGE.system.notice_list`，壳层 `SystemPageLayout` 包裹；组件名 `NoticeList`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：用户侧公告列表 + 详情 Modal（HTML/附件）。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：notice-list.vue=293。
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
