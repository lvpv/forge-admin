# 客户端

**ID**: `PAGE.system.client`
**源码**:
- `forge-admin-ui/src/views/system/client.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.client-management-page
└─ AiCrudPage api=/system/client modal≈960px
└─ 弹层: 在线用户
```

> AiCrud + 在线客户端详情 Modal。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑/表单弹宽 | 960px | modal-width |
| 样式字面量（摘录） | 'min(960px, calc(100vw - 24px))' }"
    >
      <div class="mb-16">
        <n-statistic label="当前在线人数" :value="onlineUsers.length" />
      </div>
      <n-data-table
        :columns="onlineTableColumns"
        :data="onlineUsers"
        :scroll-x="ONLINE_TABLE_SCROLL_X"
        :pagination="false"
      />
    </n-modal>
  </div>
</template>

<script setup lang="ts">
import { NButton } from 'naive-ui'
import { computed, h, ref } from 'vue'
import SystemTableCell from '@/components/common/SystemTableCell.vue'
import DictTag from '@/components/DictTag.vue'
import { useDict } from '@/composables/useDict'
import { request } from '@/utils'
import { toBooleanDictOptions, toNumberDictOptions } from '@/utils/dict-options'
import { invalidateClientHomeUrlCache } from '@/utils/sso-target'
import {
  buildSystemClientEditSchema,
  CLIENT_AUTH_METHOD_DICT,
  CLIENT_CAPTCHA_TYPE_DICT,
  CLIENT_ENABLE_DISABLE_DICT,
  CLIENT_LOGIN_AUTH_TYPE_DICT,
  CLIENT_YES_NO_DICT,
  createClientCodeAutoCode,
  resolveClientEditSchemaOptions,
} from '@/views/system/schemas/systemClientEditSchema'

defineOptions({ name: 'SystemClient' })

const message = window.$message
const crudRef = ref()
const clientCodeAuto = createClientCodeAutoCode()
const onlineModalVisible = ref(false)
const onlineUsers = ref([])
/** 当前在线用户弹窗所属客户端，踢出后按此编码刷新 */
const currentOnlineClientCode = ref('')
const { dict } = useDict(
  CLIENT_AUTH_METHOD_DICT,
  CLIENT_ENABLE_DISABLE_DICT,
  CLIENT_YES_NO_DICT,
  CLIENT_LOGIN_AUTH_TYPE_DICT,
  CLIENT_CAPTCHA_TYPE_DICT,
)
const statusOptions = computed(() => toNumberDictOptions(dict.value[CLIENT_ENABLE_DISABLE_DICT]))
const booleanOptions = computed(() => toBooleanDictOptions(dict.value[CLIENT_YES_NO_DICT]))
const authTypeOptions = computed(() => dict.value[CLIENT_LOGIN_AUTH_TYPE_DICT] || [])
const captchaTypeOptions = computed(() => dict.value[CLIENT_CAPTCHA_TYPE_DICT] || [])

// 搜索配置
const searchSchema = computed(() => [
  {
    field: 'clientCode',
    label: '客户端编码',
    type: 'input',
    props: {
      placeholder: '请输入客户端编码',
    },
  },
  {
    field: 'clientName',
    label: '客户端名称',
    type: 'input',
    props: {
      placeholder: '请输入客户端名称',
    },
  },
  {
    field: 'status',
    label: '状态',
    type: 'select',
    props: {
      placeholder: '请选择状态',
      options: statusOptions.value,
    },
  },
])

// 表格列配置
const tableColumns = computed(() => [
  {
    prop: 'clientName',
    label: '客户端',
    minWidth: 190,
    render: row => h(SystemTableCell, {
      title: row.clientName,
      subtitle: row.clientCode,
      interactive: true,
      avatar: true,
      tooltip: `查看客户端：${row.clientName || row.clientCode || '-'}`,
      onActivate: () => crudRef.value?.showDetail(row),
    }),
  },
  {
    prop: 'appId',
    label: 'AppId',
    width: 180,
  },
  {
    prop: 'homeUrl',
    label: '前端入口',
    minWidth: 220,
    render: row => h(SystemTableCell, {
      title: row.homeUrl || '-',
      tooltip: row.homeUrl || '未配置，SSO 将回退环境变量',
    }),
  },
  {
    prop: 'tokenTimeout',
    label: 'Token有效期',
    width: 120,
    render: (row) => {
      const timeout = row.tokenTimeout
      if (timeout >= 86400) {
        return `${(timeout / 86400).toFixed(0)} 天`
      }
      else if (timeout >= 3600) {
        return `${(timeout / 3600).toFixed(0)} 小时`
      }
      else {
        return `${timeout} 秒`
      }
    },
  },
  {
    prop: 'concurrentLogin',
    label: '并发登录',
    width: 100,
    render: row => h(DictTag, { options: booleanOptions.value, value: row.concurrentLogin, forceTag: true }),
  },
  {
    prop: 'authTypes',
    label: '支持的认证方式',
    width: 200,
    render: row => h(SystemTableCell, {
      values: splitTableCellValues(row.authTypes).map(resolveAuthTypeLabel),
    }),
  },
  {
    prop: 'captchaType',
    label: '验证码覆盖',
    width: 120,
    render: row => h(DictTag, { options: captchaTypeOptions.value, value: row.captchaType || '', forceTag: true }),
  },
  {
    prop: 'status',
    label: '状态',
    width: 80,
    render: row => h(DictTag, { options: statusOptions.value, value: row.status, forceTag: true }),
  },
  {
    prop: 'description',
    label: '描述',
    minWidth: 80,
  },
  {
    prop: 'action',
    label: '操作',
    width: 160,
    actions: [
      { label: '编辑', key: 'edit', type: 'primary', onClick: row => crudRef.value?.showEdit(row) },
      { label: '在线用户', key: 'online', type: 'primary', onClick: handleViewOnline },
      { label: '刷新缓存', key: 'reloadCache', type: 'primary', onClick: handleReloadCache },
      {
        label: '删除',
        key: 'delete',
        type: 'error',
        onClick: row => crudRef.value?.handleDelete(row),
        visible: row => !row.builtIn,
      },
    ],
  },
])

// 编辑表单配置（与快捷新增 systemClient 预设共用 schema 工厂）
const editSchema = computed(() => buildSystemClientEditSchema({
  clientCodeAuto,
  ...resolveClientEditSchemaOptions(dict.value),
  withFieldQuickCreate: true,
}))

/** 在线用户列宽合计，避免无 scroll-x 时撑破弹窗 */
const ONLINE_TABLE_SCROLL_X = 860

// 在线用户表格列
const onlineTableColumns = [
  { title: '用户ID', key: 'userId', width: 80 },
  { title: '用户名', key: 'username', width: 120 },
  { title: '真实姓名', key: 'realName', width: 120 },
  { title: '登录时间', key: 'loginTime', width: 180 },
  { title: 'IP地址', key: 'ipAddress', width: 140 },
  { title: '浏览器', key: 'browser', width: 120 },
  {
    title: '操作',
    key: 'actions',
    width: 100,
    render: (row) => {
      return h(NButton, {
        type: 'error',
        size: 'small',
        onClick: () => handleKickoutUser(row),
      }, {
        default: () => '踢出',
      })
    },
  },
]

function splitTableCellValues(value) {
  const rawValues = Array.isArray(value) ? value : [value]
  return rawValues
    .flatMap(item => String(item || '').split(/[、,，]/))
    .map(item => item.trim())
    .filter(Boolean)
}

function resolveAuthTypeLabel(value) {
  return authTypeOptions.value.find(option => String(option.value) === String(value))?.label || value
}

// 详情数据渲染前处理：将字符串转为数组
function beforeRenderDetail(data) {
  // 将authTypes字符串转为数组，供多选select使用
  if (data.authTypes && typeof data.authTypes === 'string') {
    data.authTypes = data.authTypes.split(',').filter(Boolean)
  }

  return data
}

// 提交前处理：将数组转为字符串
function beforeSubmit(formData) {
  // 将authTypes数组转为逗号分隔的字符串
  if (Array.isArray(formData.authTypes)) {
    formData.authTypes = formData.authTypes.join(',')
  }
  if (typeof formData.homeUrl === 'string') {
    formData.homeUrl = formData.homeUrl.trim().replace(/\/+$/, '')
  }
  // 保存后下次 SSO 重新拉取客户端 homeUrl
  invalidateClientHomeUrlCache()

  return formData
}

// 查看在线用户
async function handleViewOnline(row) {
  try {
    const clientCode = row?.clientCode
    if (!clientCode) {
      message.error('客户端编码无效')
      return
    }
    currentOnlineClientCode.value = clientCode
    const res = await request.get(`/system/client/online/${clientCode}`)
    if (res.data) {
      onlineUsers.value = res.data
      onlineModalVisible.value = true
    }
  }
  catch {
    message.error('获取在线用户失败')
  }
}

// 踢出用户（必须使用当前弹窗客户端，禁止写死 pc）
async function handleKickoutUser(row) {
  const clientCode = currentOnlineClientCode.value
  if (!clientCode || !row?.userId) {
    message.error('踢出失败：缺少客户端或用户信息')
    return
  }
  try {
    await request.post(`/system/client/kickout/${row.userId}/${clientCode}`)
    message.success('已踢出该用户')
    handleViewOnline({ clientCode })
  }
  catch {
    message.error('踢出失败')
  }
}

// 刷新缓存
async function handleReloadCache(row) {
  try {
    await request.post(`/system/client/reload-cache/${row.clientCode}`)
    invalidateClientHomeUrlCache()
    message.success('缓存已刷新')
  }
  catch {
    message.error('刷新缓存失败')
  }
}
</script>

<style scoped lang="scss">
.client-management-page {
  display: flex | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 0 | 页内 CSS |
| 样式字面量（摘录） | 100% | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 在线用户 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.client`，壳层 `SystemPageLayout` 包裹；组件名 `SystemClient`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新/新增编辑。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：在线用户；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：AiCrud + 在线客户端详情 Modal。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictTag`、`SystemTableCell`。
- 源码文件行数约：client.vue=360。
- AiCrud `api`：`/system/client`；具体 list/detail/add 见源码 `api-config`。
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
