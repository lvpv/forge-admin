# 抄送

**ID**: `PAGE.flow.cc`
**源码**:
- `forge-admin-ui/src/views/flow/cc.vue`（含大量 scoped：workspace/tabs/detail）
- `FlowTaskCardList`（`embedded`）、`WorkspaceSummaryMetrics`、`FlowBusinessForm`、`FlowTaskBusinessSummary`、`UserAvatar`
**模式/壳**: `PATTERN.task-card-list` · 用户壳；列表外加 **连体工作台** `.cc-workspace`（页签与表同一外框）

## 1. 信息架构与结构树

```text
.flow-page
├─ loadError alert + 重试
├─ WorkspaceSummaryMetrics compact emphasis-key=cc
└─ .cc-workspace
   └─ FlowTaskCardList embedded
      title 随 tab：抄送给我的 | 我发送的
      icon-preset=cc · show-time=false · unread-key=isRead
      selectable 仅 received · empty=暂无抄送记录
      status-title=阅读状态 · node-title=抄送内容
      user-title：发送人 | 抄送人
      #prepend：n-tabs line
        received（inbox + 未读 badge 99+）· sent（outbox）
      #filters：阅读状态(仅收件) · 重置
      #batch-actions：批量已读 · 全部已读（收件）
      #status：pill read|unread（或撤回 status）
      #node：content 或「暂无内容」
      #user：名 + ccTime
      #actions：查看 · [已读?] · [撤回?] · more
└─ n-modal.cc-detail-modal（非 TaskDetailShell）
   header：标题+侧别 meta + read-tag
   body：信息卡网格（人+时间）· 内容面板 · 业务摘要/表单…
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 统计/页 | 同任务页 pad/gap | `.flow-page` |
| 工作台 | 连体外框，避免双卡贴合 | `.cc-workspace` |
| Tab 内容 | icon + 文案 + `.tab-badge` | 未读数 |
| 阅读筛 | `.read-select` | 仅收件 tab |
| 状态 pill | `.read` / `.unread` | isRead |
| 用户列 | `.cc-user-name` + `.cc-user-time` | |
| 详情 header | 标题 + meta + read-tag | |
| 信息卡 | `.cc-info-grid` / `.cc-info-card` | 头像 28 |
| 内容面板 | `.cc-content-panel` / text | |
| 详情 modal | content-style padding 0；segmented | class `cc-detail-modal` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 收件/发件 tab | 标题与列语义切换；发件不可选 | activeTab |
| 未读 badge | tab 上 99+ | unreadCc |
| 未读行 | pill unread；可「已读」 | isRead=0 |
| 已读 | pill read | |
| 撤回（发件） | 行「撤回」；status=1 后不再撤 | handleRevoke |
| 批量/全部已读 | 批操作区按钮 | 仅收件 |
| loadError | 顶 alert | |
| 详情已读标记 | header read-tag | 打开详情可能联动已读（见实现） |

## 4. 交互步骤

1. 默认收件 tab；统计 emphasis=cc；拉列表与未读数。
2. 切「我发送的」：改 title/列/操作；清空多选。
3. 收件可筛阅读状态；批已读/全部已读。
4. 行点击或「查看」→ 专用详情 modal（非审批壳）。
5. 未读点「已读」或批量；发件未撤回可「撤回」确认。
6. 详情展示发送/抄送人、时间、内容、业务摘要/表单。
7. 关闭详情；列表 refresh 阅读态。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `WorkspaceSummaryMetrics` | emphasis-key=cc |
| `FlowTaskCardList` | `embedded`；`unread-key=isRead`；tab prepend |
| `FlowTaskBusinessSummary` | 行摘要 |
| `FlowBusinessForm` | 详情内业务表（若有） |
| `UserAvatar` | 详情人头像 28 |
| 字典 | `flow_read_status` / `flow_cc_status` |

字段：`isRead/status/content/ccTime/sendUserName/ccUserName` 等。

## 6. 空态 / Loading / 错误

- empty「暂无抄送记录」；CardList loading。
- loadError + 重试。
- 内容空：「暂无内容」。
- 撤回/已读失败 toast（以实现为准）。

## 7. 响应式与暗色

- 连体 workspace 与 tabs 在窄屏折行；badge 不换行。
- 详情 modal 小屏满宽滚动；content padding 0 由内部 panel 负责。
- 暗色：read/unread pill、info-card 边走变量（见 cc.vue scoped）。

## 8. 跨库复刻清单

- [ ] 收件/发件双 tab + 未读 badge + 连体 workspace
- [ ] 详情用专用 modal，不复用审批写操作壳
- [ ] 收件已读批处理；发件撤回
- [ ] CardList `embedded` + `unread-key`
- [ ] 可替换：控件；不可丢：双视角列标题切换
### 实现备注
- `embedded` 让 CardList 去掉自身外卡，改由 `.cc-workspace` 统一描边。
- 未读 badge 上限 `99+`，与站内信习惯一致。
- 发件 tab `selectable=false` 隐含（仅 received 为 true）。
- 详情不用 FlowTaskDetailShell，避免露出同意/驳回操作条。
- `show-time=false`，时间改在 user 槽 `ccTime` 展示。
- `status===1` 时 pill 可走 `flow_cc_status`（撤回态），否则走阅读态。
- 详情 header 的侧别 meta 随 tab 切换「抄送给我的/我发送的」。

## 与任务卡页对照

| 点 | 抄送 |
|----|------|
| 外壳 | `.cc-workspace` + CardList `embedded` |
| 详情 | 专用 modal，非 FlowTaskDetailShell |
| 双视角 | received / sent |
| 未读 | badge + unread-key + 批已读 |
