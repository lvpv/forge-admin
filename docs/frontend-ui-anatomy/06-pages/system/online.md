# 在线用户

**ID**: `PAGE.system.online`
**源码**:
- `forge-admin-ui/src/views/system/online/index.vue`
**模式/壳**: `PATTERN.aicrud-workbench`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.online-user-page
└─ AiCrudPage api=（见源码）
└─ 弹层: 在线用户详情
```

> 在线会话 AiCrud + 用户详情 Modal（含强退等）。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 800px"
    >
      <div v-if="currentUser" class="user-detail">
        <div class="detail-section">
          <h4 class="section-title">
            用户信息
          </h4>
          <div class="detail-row">
            <span class="label">用户名：</span>
            <span class="value">{{ currentUser.username || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">真实姓名：</span>
            <span class="value">{{ currentUser.realName || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">用户ID：</span>
            <span class="value">{{ currentUser.userId || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">所属部门：</span>
            <span class="value">{{ currentUser.deptName || '-' }}</span>
          </div>
        </div>

        <div class="detail-section">
          <h4 class="section-title">
            登录信息
          </h4>
          <div class="detail-row">
            <span class="label">登录IP：</span>
            <span class="value">{{ currentUser.ipAddress || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">登录地点：</span>
            <span class="value">{{ currentUser.loginLocation || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">浏览器：</span>
            <span class="value">{{ currentUser.browser || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">操作系统：</span>
            <span class="value">{{ currentUser.os || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">登录时间：</span>
            <span class="value">{{ currentUser.loginTime || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">最后活动时间：</span>
            <span class="value">{{ currentUser.lastActivityTime || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">过期时间：</span>
            <span class="value">{{ currentUser.expireTime || '-' }}</span>
          </div>
        </div>

        <div class="detail-section">
          <h4 class="section-title">
            会话信息
          </h4>
          <div class="detail-row">
            <span class="label">会话编号：</span>
            <span class="value code">{{ currentUser.sessionId || '-' }}</span>
          </div>
          <div class="detail-row">
            <span class="label">状态：</span>
            <NTag :type="currentUser.status === 1 ? 'success' : 'default'" size="small">
              {{ currentUser.status === 1 ? '在线' : '离线' }}
            </NTag>
          </div>
          <div class="detail-row">
            <span class="label">封禁状态：</span>
            <NTag :type="currentUser.banned ? 'error' : 'success'" size="small">
              {{ currentUser.banned ? '已封禁' : '正常' }}
            </NTag>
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
import { NTag } from 'naive-ui'
import { computed, h, ref } from 'vue'
import { AiCrudPage } from '@/components/ai-form'
import { request } from '@/utils'

defineOptions({ name: 'SystemOnlineUser' })

const crudRef = ref(null)
const detailVisible = ref(false)
const currentUser = ref(null)

// 搜索配置
const searchSchema = [
  {
    field: 'username',
    label: '用户名',
    type: 'input',
    props: {
      placeholder: '支持用户名 / 真实姓名模糊查询',
    },
  },
]

// 表格列配置
const tableColumns = computed(() => [
  {
    prop: 'username',
    label: '用户名',
    width: 120,
  },
  {
    prop: 'realName',
    label: '真实姓名',
    width: 120,
  },
  {
    prop: 'deptName',
    label: '部门',
    width: 160,
    ellipsis: true,
  },
  {
    prop: 'ipAddress',
    label: '登录IP',
    width: 130,
  },
  {
    prop: 'loginLocation',
    label: '登录地点',
    width: 150,
    ellipsis: true,
  },
  {
    prop: 'browser',
    label: '浏览器',
    width: 120,
    ellipsis: true,
  },
  {
    prop: 'os',
    label: '操作系统',
    width: 120,
    ellipsis: true,
  },
  {
    prop: 'loginTime',
    label: '登录时间',
    width: 160,
  },
  {
    prop: 'lastActivityTime',
    label: '最后活动时间',
    width: 160,
  },
  {
    prop: 'expireTime',
    label: '过期时间',
    width: 160,
  },
  {
    prop: 'status',
    label: '状态',
    width: 90,
    render(row) {
      const type = row.status === 1 ? 'success' : 'default'
      const text = row.status === 1 ? '在线' : '离线'
      return h(NTag, { type, size: 'small' }, { default: () => text })
    },
  },
  {
    prop: 'banned',
    label: '封禁状态',
    width: 100,
    render(row) {
      const banned = row.banned
      const type = banned ? 'error' : 'success'
      const text = banned ? '已封禁' : '正常'
      return h(NTag, { type, size: 'small' }, { default: () => text })
    },
  },
  {
    prop: 'action',
    label: '操作',
    width: 150,
    fixed: 'right',
    actions: [
      { label: '详情', key: 'detail', onClick: handleViewDetail },
      { label: '强制下线', key: 'kickout', type: 'error', onClick: handleKickout },
      { label: '封禁(1小时)', key: 'ban', type: 'warning', onClick: handleBan, visible: row => !row.banned && Number(row.userType) !== 0 },
      { label: '解封', key: 'unban', onClick: handleUnban, visible: row => !!row.banned },
    ],
  },
])

// 查看详情
function handleViewDetail(row) {
  currentUser.value = row
  detailVisible.value = true
}

function handleKickout(row) {
  window.$dialog.warning({
    title: '确认操作',
    content: `确定要强制下线用户 "${row.username}" 吗？`,
    positiveText: '确定',
    negativeText: '取消',
    async onPositiveClick() {
      try {
        const res = await request.post('/auth/online/kickout', null, {
          params: { sessionId: row.sessionId },
        })
        if (res.code === 200) {
          window.$message?.success('已强制下线')
          crudRef.value?.refresh()
        }
        else {
          window.$message?.error(res.message || '操作失败')
        }
      }
      catch (error) {
        console.error('强制下线失败:', error)
        window.$message?.error('操作失败')
      }
    },
  })
}

function handleBan(row) {
  if (Number(row?.userType) === 0) {
    window.$message?.warning('不能封禁系统管理员')
    return
  }
  window.$dialog.warning({
    title: '确认封禁',
    content: `确定要封禁用户 "${row.username}" 1小时并强制下线所有会话吗？`,
    positiveText: '确定',
    negativeText: '取消',
    async onPositiveClick() {
      try {
        const res = await request.post('/auth/online/ban', null, {
          params: {
            userId: row.userId,
            banSeconds: 3600,
            reason: '后台封禁',
          },
        })
        if (res.code === 200) {
          window.$message?.success('封禁成功')
          crudRef.value?.refresh()
        }
        else {
          window.$message?.error(res.message || '操作失败')
        }
      }
      catch (error) {
        console.error('封禁失败:', error)
        window.$message?.error('操作失败')
      }
    },
  })
}

function handleUnban(row) {
  window.$dialog.warning({
    title: '确认解封',
    content: `确定要解封用户 "${row.username}" 吗？`,
    positiveText: '确定',
    negativeText: '取消',
    async onPositiveClick() {
      try {
        const res = await request.post('/auth/online/unban', null, {
          params: { userId: row.userId },
        })
        if (res.code === 200) {
          window.$message?.success('解封成功')
          crudRef.value?.refresh()
        }
        else {
          window.$message?.error(res.message || '操作失败')
        }
      }
      catch (error) {
        console.error('解封失败:', error)
        window.$message?.error('操作失败')
      }
    },
  })
}
</script>

<style scoped lang="scss">
.online-user-page {
  height: 100% | 页内 CSS |
| 样式字面量（摘录） | 14px | 页内 CSS |
| 样式字面量（摘录） | 8px 0 | 页内 CSS |
| 样式字面量（摘录） | 13px | 页内 CSS |
| 样式字面量（摘录） | 120px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 样式字面量（摘录） | 4px 8px | 页内 CSS |
| 样式字面量（摘录） | 4px | 页内 CSS |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |
| 弹层打开 | 在线用户详情 | 行操作或工具栏 |
| 错误 | Alert / Empty 重试 | 接口失败 |

## 4. 交互步骤

1. 进入 `PAGE.system.online`，壳层 `SystemPageLayout` 包裹；组件名 `SystemOnlineUser`。
2. 使用 AiCrud 工具栏完成查询/重置/刷新。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 弹层：在线用户详情；关闭用页脚取消/关闭或遮罩（以 `mask-closable` 为准）。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：在线会话 AiCrud + 用户详情 Modal（含强退等）。

## 5. 子组件与数据依赖

- 源码文件行数约：online/index.vue=375。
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
