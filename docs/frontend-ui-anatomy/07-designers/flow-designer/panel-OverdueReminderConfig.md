# OverdueReminderConfig

**ID**: `DESIGNER.flow.panel.OverdueReminderConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/OverdueReminderConfig.vue`
**模式/壳**: DESIGNER.flow · Approver「扩展配置」

## 1. 信息架构与结构树

```text
OverdueReminderConfig
├─ 启用逾期提醒 Switch
└─ [enabled] 天数/小时 · 消息模板 · 推送方式 DictSelect
            · 重复策略 once|interval · [interval] 间隔分钟/最大次数
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 禁用态 | 未启用时子字段 disabled |
| 默认模板 | FLOW_TASK_OVERDUE |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 启用 | Switch | false → overdueReminderEnabled | 始终 |
| 天数 | InputNumber | 0；同步 dueDate/dueDateDays | enabled |
| 小时 | InputNumber | 0 dueDateHours | enabled |
| 消息模板 | Select lazy | FLOW_TASK_OVERDUE | enabled |
| 推送方式 | DictSelect 多选 | ['WEB'] | enabled |
| 重复策略 | DictSelect | once | enabled |
| 提醒间隔（分钟） | InputNumber | 1440 | repeat=interval |
| 最大次数 | InputNumber | 1 | repeat=interval |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 模板 loading | spin/禁用 | messageApi.getTemplatePage |
| readonly|!enabled | 子项禁用 | — |

## 5. 交互步骤

1. 开启后配置时限与渠道；模板来自 SYSTEM 消息模板页。

## 6. 子组件与数据依赖

`@/api/message`；`DictSelect`。

## 7. 空态 / Loading / 错误

模板失败 console.error，保留当前 code。

## 8. 响应式与暗色

数字框紧凑。

## 9. 跨库复刻清单

- [ ] 关闭启用即禁用子项
- [ ] 默认 WEB 渠道

## 10. 与外层 store / history

- 本面板所有变更先进入 `NodeConfigDrawer` 的 `draftNode`（或 `draftEdgeUpdates`）。
- 只有抽屉「保存」才 `emit('save')` → `useFlowDesigner.updateNode` / `updateEdge`，并进入设计器撤销栈（历史上限约 50）。
- 「取消」或关闭抽屉丢弃 draft，画布节点保持打开前快照。
- 只读查看器：`readonly=true` 时不渲染底栏，开关/输入 disabled。

## 11. 视觉与文案约束

- 业务人员视角：优先选择/开关/向导文案；`${...}` / SpEL / Java 类放「高级」或独立开发者区块（见 preferences §6）。
- 类型色只用于小图标（`node-presentation.js`），面板强调色跟 `--primary-color`。
- 表单 label 默认 top；控件间距 6–10px；hint 12px `--text-secondary`。

## 12. 校验与发布联动

- 抽屉内多数字段无即时硬校验；发布/保存流程模型时由后端或前端校验器检查必填（审批人、条件表达式、服务实现值等）。
- 条件面板必须把规则同步成 `edge.condition` 字符串，否则 BPMN 导出丢条件。

