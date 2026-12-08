# 已办

**ID**: `PAGE.flow.done`
**源码**:
- `forge-admin-ui/src/views/flow/done.vue`
- 共用：`FlowTaskCardList`、`FlowTaskDetailShell`、`WorkspaceSummaryMetrics`
- 只读：`FlowReadonlyFormPanel`、`SignatureImage`、`DingFlowViewer`、`FlowPrintAction`
**模式/壳**: `PATTERN.task-card-list` · 用户壳

## 1. 信息架构与结构树

```text
.flow-page
├─ loadError alert + 重试
├─ WorkspaceSummaryMetrics compact emphasis-key=done
└─ FlowTaskCardList
   title=已办 · icon-preset=done · selectable=false
   search 任务名称或编号 · empty=暂无已办任务
   status-title=审批结果 · node-title=处理节点 · user-title=当前处理人
   #filters：分类树 · 审批结果 · 重置
   #status：pill by getStatusTagClass
   #user：处理人 · 申请人 · completeTime
   #summary BusinessSummary
   #actions：详情 · more → 开壳
└─ FlowTaskDetailShell fullscreen
   toolbar：FlowPrintAction scene=FLOW_DONE
   基本信息（节点/结果/分类/发起人头像/部门/完成时间）
   处理结果（意见 · SignatureImage）
   表单内容 FlowReadonlyFormPanel source=flowDone
   collapse「查看流程图」→ DingFlowViewer(:process-instance-id) / empty
```

与待办差异：**无多选批处理、无快批同意/驳回、无签收**；详情以只读+打印+签名为主。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页/统计/卡表 | 同待办 `.flow-page` + CardList 密度 | todo 体系 |
| 分类筛 | `.category-select` 132 | |
| 状态 pill | `getStatusTagClass` 结果色 | 同意/驳回等 |
| 详情壳 | 同 `FlowTaskDetailShell` 1420/全屏 token | |
| 头像 | UserAvatar size 24 | |
| 签名 | SignatureImage 自适应 | |
| 流程图区 | `.approval-diagram` 内嵌 Viewer compact | |
| 打印 | toolbar 槽位按钮 | scene=`FLOW_DONE` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loadError | 顶 alert | 列表失败 |
| 审批结果 pill | 成功/失败等 class | row.status |
| 无多选 | selectable=false | |
| 详情打开 | fullscreen shell | 行点击/详情 |
| 无实例图 | n-empty「暂无流程图」 | 无 processInstanceId |
| 打印可用 | toolbar FlowPrintAction | 有行数据 |
| 意见/签名空 | 文案「-」/空签名组件 | |

## 4. 交互步骤

1. 进入：统计 emphasis=done + 已办 page。
2. 筛分类/审批结果/关键字；重置。
3. 行点击或「详情」→ 全屏壳；拉审批记录。
4. 阅读基本信息、意见、签名、只读表单。
5. 展开 collapse 看流程图。
6. 工具栏打印（FLOW_DONE 场景）。
7. 关闭壳返回列表；无写操作确认链（只读）。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `WorkspaceSummaryMetrics` | emphasis-key=done |
| `FlowTaskCardList` | 不可选卡表 |
| `FlowTaskDetailShell` | status-text/icon/class；record-title=审批记录 |
| `FlowReadonlyFormPanel` | `source=flowDone` |
| `SignatureImage` | `:value=signature` |
| `FlowPrintAction` | scene FLOW_DONE |
| `DingFlowViewer` | processInstanceId + compact |
| `UserAvatar` | 发起人 |

字段：`status/completeTime/comment/signature/startUserName/startDeptName/processInstanceId` 等。

## 6. 空态 / Loading / 错误

- empty-text「暂无已办任务」；列表 loading。
- loadError + 重试。
- 图 empty；表单只读面板自处理空 schema。
- 无快批失败态。

## 7. 响应式与暗色

- 与待办共用页级折行与 shell 全屏策略。
- 暗色：pill/壳变量；签名图注意对比度。
- 打印按钮在窄屏 toolbar 折行（shell header）。

## 8. 跨库复刻清单

- [ ] 只读详情：意见 + 签名 + ReadonlyForm + 打印，无审批写条
- [ ] selectable=false；结果 pill 语义≠待办 pending/active
- [ ] Print scene=`FLOW_DONE` 与发起/待办区分
- [ ] 流程图放 collapse，默认不抢首屏
- [ ] 可替换：Viewer；不可丢：与待办信息架构对齐但操作收敛
### 实现备注
- `source=flowDone` 传给 ReadonlyForm，避免与待办可写态串数据。
- 完成时间用 `completeTime`，列表 user 槽与待办 `createTime` 刻意不同。
- 无批选：不要复用 todo 的 selectedKeys 状态机。
- 状态图标 `getStatusIcon` 同步给 shell 头，保证列表 pill 与详情头一致。
- 详情 `record-title=审批记录` 与待办一致，降低壳切换成本。
- collapse 默认收起流程图，优先展示意见/签名/表单。
- 打印组件放 shell `#toolbar`，不放操作条底部。

## 与待办对照（复刻防混）

| 点 | 待办 | 已办 |
|----|------|------|
| 多选批处理 | 有 | 无 |
| 行主操作 | 同意/驳回/审批 | 详情 |
| 详情写操作 | 有 | 无（只读+打印） |
| 时间字段 | createTime | completeTime |
| Print scene | （审批内） | FLOW_DONE |
