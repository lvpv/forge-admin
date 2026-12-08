# 协作映射

**ID**: `PAGE.system.collaboration.mappings`
**源码**:
- `forge-admin-ui/src/views/system/collaboration/mappings.vue`
**模式/壳**: `PATTERN.custom`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.collaboration-mappings-page
└─ 自定义布局（详见源码 template）
   · .h-full
   · .mb-4
   · .text-14px
```

> 先选连接，再 Tabs 维护映射表（非标准 AiCrud 壳）。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 320px"
          @update:value="handleConnectionChange"
        />
        <n-button :disabled="!connectionId" :loading="loading" @click="loadCurrentTab">
          刷新
        </n-button>
      </n-space>

      <n-tabs v-model:value="activeTab" type="line" @update:value="handleTabChange">
        <n-tab-pane name="orgs" tab="部门映射">
          <n-data-table
            :columns="orgColumns"
            :data="tableData.orgs"
            :loading="loading"
            :max-height="tableMaxHeight"
            size="small"
          />
        </n-tab-pane>
        <n-tab-pane name="users" tab="用户绑定">
          <n-data-table
            :columns="userColumns"
            :data="tableData.users"
            :loading="loading"
            :max-height="tableMaxHeight"
            size="small"
          />
        </n-tab-pane>
        <n-tab-pane name="posts" tab="岗位映射">
          <n-data-table
            :columns="postColumns"
            :data="tableData.posts"
            :loading="loading"
            :max-height="tableMaxHeight"
            size="small"
          />
        </n-tab-pane>
        <n-tab-pane name="tags" tab="标签">
          <n-data-table
            :columns="tagColumns"
            :data="tableData.tags"
            :loading="loading"
            :max-height="tableMaxHeight"
            size="small"
          />
        </n-tab-pane>
      </n-tabs>
    </n-card>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { fetchConnectionOptions, listMappings } from '@/api/collaboration'

defineOptions({ name: 'CollaborationMappings' })

const connectionId = ref(null)
const connectionOptions = ref([])
const activeTab = ref('orgs')
const loading = ref(false)
const tableMaxHeight = 560

const tableData = ref({ orgs: [], users: [], posts: [], tags: [] })

onMounted(async () => {
  connectionOptions.value = await fetchConnectionOptions()
  // 默认选中第一个连接并加载
  if (connectionOptions.value.length > 0) {
    connectionId.value = connectionOptions.value[0].value
    await loadCurrentTab()
  }
})

const orgColumns = [
  { key: 'id', title: 'ID', width: 90 },
  { key: 'externalDeptId', title: '外部部门ID', width: 140 },
  { key: 'externalParentId', title: '外部父部门ID', width: 140 },
  { key: 'externalDeptName', title: '外部部门名称', minWidth: 160, ellipsis: { tooltip: true } },
  { key: 'orgId', title: '系统组织ID', width: 130 },
  { key: 'status', title: '状态', width: 90 },
  { key: 'updateTime', title: '更新时间', width: 170 },
]

const userColumns = [
  { key: 'id', title: 'ID', width: 90 },
  { key: 'userId', title: '系统用户ID', width: 120 },
  { key: 'uuid', title: '外部用户ID', minWidth: 160, ellipsis: { tooltip: true } },
  { key: 'username', title: '用户名', width: 130, ellipsis: { tooltip: true } },
  { key: 'nickname', title: '昵称', width: 130, ellipsis: { tooltip: true } },
  { key: 'externalStatus', title: '外部状态', width: 100 },
  {
    key: 'managedBySync',
    title: '同步托管',
    width: 90,
    render: row => (row.managedBySync === 1 ? '是' : '否'),
  },
  { key: 'lastSyncTime', title: '最近同步时间', width: 170 },
]

const postColumns = [
  { key: 'id', title: 'ID', width: 90 },
  { key: 'externalPostCode', title: '外部岗位编码', width: 160, ellipsis: { tooltip: true } },
  { key: 'externalPostName', title: '外部岗位名称', minWidth: 160, ellipsis: { tooltip: true } },
  { key: 'postId', title: '系统岗位ID', width: 130 },
  { key: 'status', title: '状态', width: 90 },
]

const tagColumns = [
  { key: 'id', title: 'ID', width: 90 },
  { key: 'externalTagId', title: '外部标签ID', width: 140 },
  { key: 'tagName', title: '标签名称', minWidth: 160, ellipsis: { tooltip: true } },
  { key: 'status', title: '状态', width: 90 },
]

async function loadCurrentTab() {
  if (!connectionId.value) {
    tableData.value = { orgs: [], users: [], posts: [], tags: [] }
    return
  }
  loading.value = true
  try {
    const res = await listMappings(activeTab.value, connectionId.value)
    if (res.code === 200)
      tableData.value[activeTab.value] = res.data || []
  }
  catch {
    window.$message.error('加载映射数据失败')
  }
  finally {
    loading.value = false
  }
}

function handleConnectionChange() {
  tableData.value = { orgs: [], users: [], posts: [], tags: [] }
  loadCurrentTab()
}

function handleTabChange() {
  loadCurrentTab()
}
</script>

<style scoped>
.collaboration-mappings-page {
  height: 100% | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| Tab 切换 | NTabs 激活 pane | 用户点击 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.collaboration.mappings`，壳层 `SystemPageLayout` 包裹；组件名 `CollaborationMappings`。
2. 按页面顶栏/分段完成主操作（见源码按钮区）。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：先选连接，再 Tabs 维护映射表（非标准 AiCrud 壳）。

## 5. 子组件与数据依赖

- 源码文件行数约：collaboration/mappings.vue=159。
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

- [ ] 保留信息架构（主从/Tabs/顶栏上下文）与无额外页面白卡 padding
- [ ] 保留空态/加载/错误可恢复路径
- [ ] 系统色走 CSS 变量，暗色可切换
- [ ] 可替换 Naive 控件为他库，但操作图标与确认链路对齐 DESIGN
- [ ] 复刻前再读一遍上列源码，核对文案与权限点（`v-hasPermi` / 按钮显隐）
