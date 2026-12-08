# BasicConfig

**ID**: `DESIGNER.flow.panel.BasicConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/BasicConfig.vue`
**模式/壳**: DESIGNER.flow · 通用基础属性；approver 内嵌于「审批办理」

## 1. 信息架构与结构树

```text
BasicConfig
├─ 节点 ID（只读 code/tag）
├─ n-form-item 节点名称 → n-input
└─ n-form-item 节点描述 → n-input type=textarea
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 表单项 | label-placement=top；show-feedback=false |
| 间距 | space-y / 段间距约 8–12px |
| 字号 | 跟随抽屉 12–13px |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| 节点 ID | 只读文本 | node.id | 始终 |
| 节点名称 | NInput | node.name；非空建议 | 始终；readonly 禁用 |
| 节点描述 | NInput textarea | node.documentation / config | 始终 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| readonly | 输入禁用 | prop |
| approver 集成 | 出现在审批办理 Tab 顶部 | useIntegratedBasicConfig |

## 5. 交互步骤

1. 改名称 → emit update:node 整对象替换 draft。
2. 保存抽屉后写回画布卡片标题。

## 6. 子组件与数据依赖

Props：`node`、`readonly`。Emits：`update:node`。对齐旧 NodePropertiesPanel 基础段。

## 7. 空态 / Loading / 错误

N/A（有 node 才挂载）。

## 8. 响应式与暗色

抽屉内全宽。

## 9. 跨库复刻清单

- [ ] 名称驱动卡片标题
- [ ] ID 只读不可改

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

