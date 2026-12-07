# 字典演示

**ID**: `PAGE.system.dictDemo`
**源码**:
- `forge-admin-ui/src/views/system/dictDemo.vue`
**模式/壳**: `PATTERN.custom`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.dict-demo-page
└─ 自定义布局（详见源码 template）
```

> DictSelect/DictTag 能力演示页，非生产主路径。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 样式字面量（摘录） | 200px"
              />
              <n-text>选中值：{{ formData.yesNo }}</n-text>
            </div>

            <div>
              <n-text strong>
                多选：
              </n-text>
              <DictSelect
                v-model:value="formData.status"
                dict-type="sys_normal_disable"
                multiple
                placeholder="请选择状态"
                style="width: 300px"
              />
              <n-text>选中值：{{ formData.status }}</n-text>
            </div>

            <div>
              <n-text strong>
                禁用状态：
              </n-text>
              <DictSelect
                v-model:value="formData.disabled"
                dict-type="sys_yes_no"
                disabled
                style="width: 200px"
              />
            </div>
          </n-space>
        </n-card>

        <!-- 4. 在表格中使用 -->
        <n-card title="4. 在表格中使用" size="small">
          <n-data-table
            :columns="tableColumns"
            :data="tableData"
            :pagination="false"
          />
        </n-card>

        <!-- 5. 辅助函数 -->
        <n-card title="5. 辅助函数" size="small">
          <n-space vertical>
            <div>
              <n-text strong>
                getLabel('sys_yes_no', 'Y')：
              </n-text>
              <n-text>{{ getLabel('sys_yes_no', 'Y') }}</n-text>
            </div>

            <div>
              <n-text strong>
                getDict('sys_yes_no', 'N')：
              </n-text>
              <pre>{{ JSON.stringify(getDict('sys_yes_no', 'N'), null, 2) }}</pre>
            </div>
          </n-space>
        </n-card>
      </n-space>
    </n-card>
  </div>
</template>

<script setup>
import { h, ref } from 'vue'
import DictSelect from '@/components/DictSelect.vue'
import DictTag from '@/components/DictTag.vue'
import { useDict } from '@/composables/useDict'

defineOptions({ name: 'DictDemo' })

// 加载字典
const { dict, loading, reload, getLabel, getDict } = useDict('sys_yes_no', 'sys_normal_disable')

// 表单数据
const formData = ref({
  yesNo: '',
  status: [],
  disabled: 'Y',
})

// 表格数据
const tableData = ref([
  { id: 1, name: '张三', isActive: 'Y', status: '0' },
  { id: 2, name: '李四', isActive: 'N', status: '1' },
  { id: 3, name: '王五', isActive: 'Y', status: '0' },
])

// 表格列
const tableColumns = [
  { key: 'id', title: 'ID', width: 80 },
  { key: 'name', title: '姓名', width: 120 },
  {
    key: 'isActive',
    title: '是否激活',
    width: 120,
    render: row => h(DictTag, { options: dict.value.sys_yes_no, value: row.isActive }),
  },
  {
    key: 'status',
    title: '状态',
    width: 120,
    render: row => h(DictTag, { options: dict.value.sys_normal_disable, value: row.status }),
  },
]
</script>

<style scoped>
.dict-demo-page {
  padding: 16px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
| 样式字面量（摘录） | 4px | 页内 CSS |
| 样式字面量（摘录） | 12px | 页内 CSS |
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

1. 进入 `PAGE.system.dictDemo`，壳层 `SystemPageLayout` 包裹；组件名 `DictDemo`。
2. 按页面顶栏/分段完成主操作（见源码按钮区）。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：DictSelect/DictTag 能力演示页，非生产主路径。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`DictSelect`、`DictTag`。
- 源码文件行数约：dictDemo.vue=247。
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
