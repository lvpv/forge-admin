# 流程版本

**ID**: `PAGE.flow.version`
**源码**:
- `forge-admin-ui/src/views/flow/version.vue`
- 子组件：`versionCompare.vue`
- 查看器：`DingFlowViewer`；字典 `flow_version_tag`
- API：`@/api/version`；下载走 `managedFetch` + Bearer
**模式/壳**: `PATTERN.custom` · **模态工作台**（由设计页/模型「版本历史」打开，非壳内满页路由主视图）

## 1. 信息架构与结构树

```text
NModal「版本历史」1080px mask-closable=false
├─ .version-toolbar（右对齐）
│   刷新 · 版本对比(primary secondary) · 清理历史(warning secondary, loading)
├─ NDataTable size=small
│   版本号(+当前 Tag) · 名称 · 标记 DictTag · 变更说明 · 发布人 · 时间 · 操作
│   操作：详情 · 回退(非当前) · 更多(对比/标记/下载/删除)
│   当前行 class=current-version-row
└─ 嵌套弹层
   ├─ 详情 920px + NSpin
   │   Descriptions 2 列：版本/名称/标记/人/时间/deployment/定义/变更说明
   │   Tabs：设计图(DingFlowViewer compact h460) | BPMN XML(NCode+复制) | 表单配置 JSON
   ├─ 回退 560px mask=false
   │   warning alert · 变更说明 textarea≥10 ≤500 show-count · 确认回退 warning
   ├─ 标记 420px：版本只读 · NSelect versionTag
   ├─ 清理 480px：保留最近 N(1–100 默认10) · 结果 info alert 扫描/清理/跳过统计
   └─ <VersionCompare v-if> modelId @close
```

props：`modelId` required；`currentVersion` 可空；emit `close` / `refresh`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 主弹 | 1080px；mask 不可关 | |
| 工具栏 | flex end；mb 12 | `.version-toolbar` |
| 版本号列 | width 130；Tag success「当前版本」 | `.version-cell` gap 8 |
| 标记列 | 120 | DictTag |
| 操作列 | 180；actions gap 12 | |
| 当前行底 | `#f0f9ff !important` | `.current-version-row td` |
| 详情弹 | 920；图区高 460；圆角 6；边框 | `--border-light` / `--bg-primary` |
| 代码区 | max-height 420；overflow auto；圆角 6 | `.version-code` |
| 回退/标记/清理 | 560 / 420 / 480 | warning/primary 按钮 |
| 分页 | 10/20/50；默认 pageSize 20 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 当前版本 | 列 Tag + 行底高亮；禁回退/禁删 | `currentVersion` 比对 |
| 列表 loading | table loading | loadVersionList |
| 详情 loading | NSpin | getVersionDetail |
| 无 BPMN | 设计图 Tab Empty | 无 bpmnXml |
| 回退中 | 按钮 loading；成功更新 currentVersionValue | revertVersion |
| 标记中 | tagLoading | updateVersionTag |
| 清理中 | cleanupLoading；结果 alert | cleanupVersions |
| 下载中 | message.loading key + globalLoading download | managedFetch |
| 对比开 | 挂载 VersionCompare | showCompare |

## 4. 交互步骤

1. 父传入 modelId/currentVersion；挂载即 `loadVersionList`。
2. 刷新按钮重拉；分页变更重拉。
3. 「版本对比」→ 子弹（见 versionCompare 深稿）。
4. 「清理历史」→ 设保留数 → 开始清理 → 展示 scanned/deleted/skipped* → 刷新并 emit refresh。
5. 「详情」→ 920；默认可视 Tab 设计图；切 BPMN/表单；复制 XML 走 clipboard。
6. 「回退」：填≥10 字原因 → 基于历史发新版本；运行中实例仍走旧版（alert 说明）。
7. 更多：对比 / 修改标记 / 下载 BPMN（Content-Disposition 文件名）/ 删除（当前禁用；确认后 delete）。
8. 主弹关闭 → emit close；卸载 destroyDetailViewer（no-op 占位）。

## 5. 子组件与数据依赖

| 依赖 | 说明 |
|------|------|
| `VersionCompare` | 条件渲染；`model-id` |
| `DingFlowViewer` | `:bpmn-xml` + `compact` |
| `DictTag` | `flow_version_tag` |
| `useAuthStore` | 下载 Authorization |
| `managedFetch` | 全局下载 loading |
| `versionApi.*` | list/detail/revert/tag/cleanup/delete/download |

UI 字段：`version/versionName/versionTag/changeDescription/publishBy/publishTime/deploymentId/processDefinitionId/bpmnXml/formJson`；清理结果 `scanned/deleted/skippedCurrent/skippedRunning`。

## 6. 空态 / Loading / 错误

- 列表/详情 loading 分离。
- 无图 Empty；无 XML 复制 warning。
- 下载失败 error toast（同 key 覆盖 loading）。
- 删除确认说明「运行中引用不可删」。
- 多数 catch 仅 console；成功路径有 toast。

## 7. 响应式与暗色

- 固定大弹宽；小屏靠 Modal 滚动。
- 当前行高亮 `#f0f9ff` 亮色向；暗色复刻建议改 `color-mix`/`--primary-color` 浅底。
- 图 460 / 代码 420 固定高，内部自滚。

## 8. 跨库复刻清单

- [ ] 1080 历史表 + 详情三 Tab（图/XML/表单）+ 回退/标记/清理/对比
- [ ] 当前版本双通道标识（Tag + 行底）；禁删禁回退
- [ ] 回退=发新版本，不改写运行中实例（文案必须保留）
- [ ] 清理保留数与跳过统计
- [ ] 下载带鉴权头与文件名解析
- [ ] 可替换：高亮色；不可丢：与 VersionCompare 联动卸载

### 实现备注（复刻锚点）

- `currentVersion` 会在回退成功后用返回的 `newVersion` 本地更新，不必等父刷新才高亮。
- 详情 Tab 切回「设计图」时调用 `renderVersionDiagram`（当前 no-op，保留扩展点）。
- 下载文件名优先解析 `filename*=UTF-8''`，再回落 `versionName`/`v{n}.bpmn20.xml`。
- 主弹 `mask-closable=false`，防止误触丢失未完成的回退/清理表单。
- 回退表单 `label-placement=top`，与主列表密度不同，强调风险操作。
- 「更多」删除项颜色 `#d03050`，与分类页 error 变量写法略有差异，复刻可统一。
- 工具栏「清理历史」与结果 alert 同居一弹，便于一次操作看扫描统计。
- 详情 Descriptions `label-placement=left`、`bordered`、`column=2`。
- 行「更多→版本对比」与工具栏入口相同，不预选行内版本对（对比弹自行预选最新俩）。
