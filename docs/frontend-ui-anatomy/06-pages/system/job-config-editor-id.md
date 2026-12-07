# 任务编辑器(ID)

**ID**: `PAGE.system.job_config.editor.id`
**源码**:
- `forge-admin-ui/src/views/system/job-config.editor.[id].vue`
- `forge-admin-ui/src/views/system/job-config/components/JobConfigWorkbench.vue`
**模式/壳**: `PATTERN.custom`；用户壳 + `SystemPageLayout`

## 1. 信息架构与结构树

```text
.page
└─ 自定义布局（详见源码 template）
```

> 编辑路由薄页，同 `JobConfigWorkbench`，按 :id 载入。

滚动容器：表体/抽屉正文/自定义 scroll 区在组件内部；页面根通常 `height:100%; overflow:hidden` 或交给壳。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页面容器 | height:100% / 跟随 SystemPageLayout | 壳层 |
| 色板 | 背景/字色/边框 | `--bg-*` `--text-*` `--border-light` `--primary-color` |
| 控件尺寸 | 工具按钮多为 size=small | Naive size |

补充：对照源码 `<style>`；未写死处继承主题与 AiCrud/Naive 默认密度（系统页常用 small）。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 默认列表/主视图 | AiCrud 或自定义主区可见 | 进入路由 |
| Loading | 表格/Spin/按钮 loading | 请求中 |
| 空数据 | 组件内置空态 / n-empty | 无记录 |

## 4. 交互步骤

1. 进入 `PAGE.system.job_config.editor.id`，壳层 `SystemPageLayout` 包裹；组件名 `JobConfigEdit`。
2. 按页面顶栏/分段完成主操作（见源码按钮区）。
3. 行内操作打开详情或编辑；确认类操作走 dialog/message。
4. 提交成功刷新列表；失败保留表单并提示。
5. 无全局页面快捷键时，沿用输入框 Enter 查询、Esc 关弹（Naive 默认）等习惯。
6. 特化：编辑路由薄页，同 `JobConfigWorkbench`，按 :id 载入。

## 5. 子组件与数据依赖

- 主要 UI 依赖：`UserSelectPicker`。
- 源码文件行数约：job-config.editor.[id].vue=10，job-config/components/JobConfigWorkbench.vue=1778。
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
