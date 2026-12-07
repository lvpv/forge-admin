# 登录日志

**ID**: `PAGE.system.login_log`
**源码**:
- `forge-admin-ui/src/views/system/login-log.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.login-log-page
└─ AiCrudPage api=（见源码）
└─ 弹层: 登录日志详情
```

> 只读 AiCrud + 分组详情 Modal。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 700px"
    >
      <div v-if="currentLog" class="log-detail">
        <div class="detail-section">
          <h4 class="section-title">
            用户信息
          </h4>
          <div class="detail-row">
            <span class="label">用户名：</span>
            <span class="value">{{ currentLog.username || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">用户ID：</span>
            <span class="value">{{ currentLog.userId || '-' }}</span>
          </div>
        </div>

        <div class="detail-section">
          <h4 class="section-title">
            登录信息
          </h4>
          <div class="detail-row">
            <span class="label">登录类型：</span>
            <DictTag :options="loginTypeOptions" :value="currentLog.loginType" size="small" />
          </div>
          <div class="detail-row">
            <span class="label">登录状态：</span>
            <DictTag :options="loginStatusOptions" :value="String(currentLog.loginStatus)" size="small" />
          </div>
          <div class="detail-row">
            <span class="label">登录时间：</span>
            <span class="value">{{ currentLog.loginTime }}</span>
          </div>
          <div class="detail-row">
            <span class="label">客户端：</span>
            <DictTag :options="clientTypeOptions" :value="currentLog.clientCode" size="small" />
          </div>
          <div class="detail-row">
            <span class="label">登录IP：</span>
            <span class="value">{{ currentLog.loginIp || '-' }}</span>
          </div>
        </div>

        <div class="detail-section">
          <h4 class="section-title">
            环境信息
          </h4>
          <div class="detail-row">
            <span class="label">登录地点：</span>
            <span class="value">{{ currentLog.loginLocation || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">浏览器：</span>
            <span class="value">{{ currentLog.browser || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">操作系统：</span>
            <span class="value">{{ currentLog.os || '-' }}</span>
          </div>
          <div class="detail-row full">
            <span class="label">User-Agent：</span>
            <pre class="user-agent">{{ currentLog.userAgent || '-' }}</pre>
          </div>
        </div>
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

defineOptions({ name: 'LoginLog' })

const { dict } = useDict('sys_login_type', 'sys_common_status', 'sys_client_type')

const loginTypeOptions = computed(() => dict.value.sys_login_type || [])
const loginStatusOptions = computed(() => dict.value.sys_common_status || [])
const clientTypeOptions = computed(() => dict.value.sys_client_type || [])

const crudRef = ref(null)
const detailVisible = ref(false)
const currentLog = ref(null)

// 搜索前处理 - 转换时间范围参数
function handleBeforeSearch(params) {
  const result = { ...params }

  // 处理时间范围转换
  if (params.timeRange && params.timeRange.length === 2) {
    result.startTime = formatDateTime(params.timeRange[0])
    result.endTime = formatDateTime(params.timeRange[1])
    delete result.timeRange
  }

  return result
}

// 搜索表单配置
const searchSchema = computed(() => [
  {
    field: 'username',
    label: '用户名',
    type: 'input',
    props: {
      placeholder: '请输入用户名',
    },
  },
  {
    field: 'loginType',
    label: '登录类型',
    type: 'select',
    props: {
      placeholder: '请选择登录类型',
      clearable: true,
      options: loginTypeOptions.value,
    },
  },
  {
    field: 'loginStatus',
    label: '登录状态',
    type: 'select',
    props: {
      placeholder: '请选择状态',
      clearable: true,
      options: loginStatusOptions.value,
    },
  },
  {
    field: 'loginIp',
    label: '登录IP',
    type: 'input',
    props: {
      placeholder: '请输入IP地址',
    },
  },
  {
    field: 'clientCode',
    label: '客户端',
    type: 'select',
    props: {
      placeholder: '请选择客户端',
      clearable: true,
      options: clientTypeOptions.value,
    },
  },
  {
    field: 'timeRange',
    label: '登录时间',
    type: 'daterange',
    startPlaceholder: '开始时间',
    endPlaceholder: '结束时间',
    clearable: true,
    format: 'yyyy-MM-dd HH:mm:ss',
    valueFormat: 'yyyy-MM-dd HH:mm:ss',
    props: {
      type: 'datetimerange',
    },
    transform: (value) => {
      if (value && value.length === 2) {
        return {
          startTime: value[0],
          endTime: value[1],
        }
      }
      return {}
    },
  },
])

// 表格列配置
const tableColumns = computed(() => [
  {
    prop: 'username',
    label: '用户名',
    width: 120,
  },
  {
    prop: 'loginType',
    label: '登录类型',
    width: 100,
    render: (row) => {
      return h(DictTag, {
        options: loginTypeOptions.value,
        value: row.loginType,
        size: 'small',
      })
    },
  },
  {
    prop: 'loginStatus',
    label: '登录状态',
    width: 100,
    render: (row) => {
      return h(DictTag, {
        options: loginStatusOptions.value,
        value: String(row.loginStatus),
        size: 'small',
      })
    },
  },
  {
    prop: 'clientCode',
    label: '客户端',
    width: 100,
    render: (row) => {
      return h(DictTag, {
        options: clientTypeOptions.value,
        value: row.clientCode,
        size: 'small',
      })
    },
  },
  {
    prop: 'loginIp',
    label: '登录IP',
    width: 140,
    ellipsis: { tooltip: true },
  },
  {
    prop: 'loginLocation',
    label: '登录地点',
    width: 150,
    ellipsis: { tooltip: true },
    render: row => row.loginLocation || '-',
  },
  {
    prop: 'browser',
    label: '浏览器',
    width: 120,
    ellipsis: { tooltip: true },
    render: row => row.browser || '-',
  },
  {
    prop: 'os',
    label: '操作系统',
    width: 120,
    ellipsis: { tooltip: true },
    render: row => row.os || '-',
  },
  {
    prop: 'loginTime',
    label: '登录时间',
    width: 160,
  },
  {
    prop: 'loginMessage',
    label: '登录信息',
    minWidth: 150,
    ellipsis: { tooltip: true },
    render: row => row.loginMessage || '-',
  },
  {
    prop: 'action',
    label: '操作',
    width: 80,
    fixed: 'right',
    actions: [
      { label: '详情', key: 'detail', onClick: handleViewDetail },
    ],
  },
])

// 查看详情
async function handleViewDetail(row) {
  try {
    const res = await request.get(`/system/loginLog/${row.id}`)
    if (res.code === 200) {
      currentLog.value = res.data
      detailVisible.value = true
    }
  }
  catch (error) {
    console.error('获取详情失败:', error)
  }
}
</script>

<style scoped>
.login-log-page {
  height: 100% | 页内 CSS |
| 样式字面量（摘录） | 8px 0 | 页内 CSS |
| 样式字面量（摘录） | 14px | 页内 CSS |
| 样式字面量（摘录） | 0 0 16px 0 | 页内 CSS |
| 样式字面量（摘录） | 1.6 | 页内 CSS |
| 样式字面量（摘录） | 100px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 登录日志详情 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.login_log`，壳层 `SystemPageLayout` 包裹；组件名 `LoginLog`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：登录日志详情；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：只读 AiCrud + 分组详情 Modal。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`。
- 源码文件行数约：login-log.vue=375。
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
