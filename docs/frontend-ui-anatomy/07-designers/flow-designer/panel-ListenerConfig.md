# ListenerConfig

**ID**: `DESIGNER.flow.panel.ListenerConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/ListenerConfig.vue`
**模式/壳**: DESIGNER.flow · 扩展 · 开发者向

## 1. 信息架构与结构树

```text
ListenerConfig
├─ 任务监听器列表 taskListeners[]
│  └─ 触发事件 · 实现类型 class|expression|delegateExpression · 值
└─ 执行监听器列表 executionListeners[]（同上结构）
   + 添加 / 删除
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 双列表 | 分区标题 |
| 类型 | Java 类/表达式/代理表达式 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 触发事件 | Select | Flowable 事件名 | 每行 |
| 实现类型 | Select | class | 每行 |
| 实现值 | Input | '' | 每行 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 空列表 | 仅添加按钮 | [] |
| readonly | 禁增删改 | prop |

## 5. 交互步骤

1. 增删改数组 → update:config。属高级能力，不对业务用户主推。

## 6. 子组件与数据依赖

BPMN listener 导出。

## 7. 空态 / Loading / 错误

空列表合法。

## 8. 响应式与暗色

行内字段可折行。

## 9. 跨库复刻清单

- [ ] 与审批办理分区隔离
- [ ] 类型三选一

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

