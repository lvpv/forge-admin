# StartConfig

**ID**: `DESIGNER.flow.panel.StartConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/StartConfig.vue`
**模式/壳**: DESIGNER.flow · nodeType=`start`

## 1. 信息架构与结构树

```text
StartConfig
├─ 提示卡：发起人 = Tag「当前登录用户」
├─ 变量名 code: initiator
└─ 文案：表单请到顶部「更多设置 / 表单配置」
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 提示行 | 两端对齐；行距 8px |
| Tag | size=small type=success bordered=false |
| code | 主色文字 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 发起人 | 只读 Tag | 当前登录用户 | 始终 |
| 变量名 | code | initiator（后端注入） | 始终 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 只读说明 | 无可编辑字段 | 设计如此 |
| readonly | 无差异（本就只读） | prop |

## 5. 交互步骤

1. 选中开始节点 → 抽屉展示说明。
2. 流程表单资产在模型级配置，不在本面板改。

## 6. 子组件与数据依赖

Props：`node`、`readonly`。Emits：`update:config`（占位，当前不发有效 patch）。

## 7. 空态 / Loading / 错误

无额外空态。

## 8. 响应式与暗色

窄抽屉友好。

## 9. 跨库复刻清单

- [ ] 不伪造可编发起人字段
- [ ] 指向全局表单配置入口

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

