# 定时任务编辑器（编辑）

**ID**: `PAGE.system.job_config.editor.id`  
**源码**:
- `forge-admin-ui/src/views/system/job-config.editor.[id].vue`（薄挂载，`name: JobConfigEdit`）
- 主体同 [`job-config-editor.md`](./job-config-editor.md) → `JobConfigWorkbench.vue`
**模式/壳**: 同新建页三栏工作台

## 1. 信息架构与结构树

与新建页完全相同（toolbar + section-nav + form-column + summary-column）。  
差异：路由带 `:id`，Workbench `editing=true`，进页 `loading` 拉已有配置填表；部分字段（如编码类）只读策略见 `JobBasicSection`。

## 2. 尺寸与样式 Token

全部继承新建页 Token 表（grid `196 / minmax(520px,1fr) / 286`、nav 圆角 6、form max 880 等）。无编辑页专用皮肤。

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 详载 loading | workbench-loading | 按 id 请求 |
| editing | 基本信息区只读约束 | prop/路由 |
| 其余 | 同新建：saving / partialSaved / completedSchedule / activeSection | 同 Workbench |

## 4. 交互步骤

1. 任务列表「编辑」→ `/system/job-config/editor/:id`。
2. 加载成功后四分区编辑；保存更新而非创建。
3. 取消回列表；partialSaved 同新建语义。

## 5. 子组件与数据依赖

同 Workbench；id 来自路由 param。勿复制第二套表单实现。

## 6. 空态 / Loading / 错误

id 无效 → loadError Alert；其余同新建。

## 7. 响应式与暗色

同新建断点（1180 / 768）。

## 8. 跨库复刻清单

- [ ] 必须：与新建共用同一 Workbench，仅路由/编辑态分叉
- [ ] 必须：深稿交叉链接新建页，避免双份漂移
- [ ] Never：为 edit 路由再叉一份三栏布局代码
