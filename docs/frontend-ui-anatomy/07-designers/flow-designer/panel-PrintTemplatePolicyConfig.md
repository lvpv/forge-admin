# PrintTemplatePolicyConfig

**ID**: `DESIGNER.flow.panel.PrintTemplatePolicyConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/PrintTemplatePolicyConfig.vue`
**模式/壳**: DESIGNER.flow · Approver 表单 Tab「节点打印策略」

## 1. 信息架构与结构树

```text
PrintTemplatePolicyConfig
├─ 模板范围 Select（全部 / 指定…）
└─ [指定] 允许的模板多选（按表单资产过滤，可 Spin）
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 区块 | 挂在 form Tab section |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 模板范围 | NSelect | 默认允许全部相关模板 | 始终 |
| 允许的模板 | NSelect multiple | [] | 范围=指定 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 加载模板 | NSpin | 按 formAsset 拉列表 |
| 无资产 | 下拉空+提示 | !formAsset |

## 5. 交互步骤

1. 限制节点可打模板集合 → 运行态打印按钮过滤。

## 6. 子组件与数据依赖

`form-asset` prop；打印模板 API。

## 7. 空态 / Loading / 错误

无模板选项时保留范围=全部。

## 8. 响应式与暗色

多选换行。

## 9. 跨库复刻清单

- [ ] 与节点表单资产联动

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

