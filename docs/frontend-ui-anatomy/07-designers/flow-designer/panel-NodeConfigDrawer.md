# NodeConfigDrawer

**ID**: `DESIGNER.flow.panel.NodeConfigDrawer`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/NodeConfigDrawer.vue`；壳 `components/flow/FlowPropertyPanelShell.vue`；调度 `config-renderer-map.js`
**模式/壳**: DESIGNER.flow · NDrawer 右滑 · 所有可配节点

## 1. 信息架构与结构树

```text
NDrawer (placement=right, width=drawerWidth)
└─ NDrawerContent.node-config-drawer
   └─ FlowPropertyPanelShell (flat)
      ├─ header：类型图标色 + 标题「{类型}节点」+ description=节点名
      ├─ body（滚动）
      │  ├─ BasicConfig（非 approver 时显示）
      │  └─ CONFIG_RENDERER_MAP[nodeType]（+ configExtraProps）
      └─ footer：取消 / 保存（readonly 隐藏）
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 抽屉宽 | 默认 400；`min(preferred, max(320, vw-16))` |
| 挂载 mountTo | 宽 100%；无 mask / 不 trap-focus（嵌入页内） |
| 图标色 | `getNodePresentation(nodeType).color` |
| 底栏按钮 | 取消 default + 保存 primary |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| visible | v-model Boolean | false | 外层控制 |
| node | Object | null → 空态 | 打开时深拷贝为 draftNode |
| outgoingEdges / nodes | Array | [] | 仅 condition/parallel/inclusive |
| formAssetOptions / formFieldCatalog | Array | [] | 仅 approver（及条件字段目录） |
| focusEdgeId | String | '' | 从分支标签进入时聚焦单边 |
| readonly | Boolean | false | 禁保存、禁 mask 关闭可配 |
| width | Number | 400 | 见尺寸 |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 打开 | 深拷贝 draft；清 draftEdgeUpdates | visible&&node |
| 编辑中 | 改动只写 draft / Map | 子面板 update:config|edge |
| 保存 | emit save(patch, id[, edgeEntries]) 后关 | 点保存 |
| 取消/关 | 丢弃 draft；after-leave 清空 | 取消或 mask |
| 空 | empty-text「请先选择一个节点。」 | !draftNode |
| readonly | 无底栏；maskClosable=false（非 mountTo） | prop |

## 5. 交互步骤

1. 双击节点或「更多设置」→ visible=true，拷贝 draft。
2. 子面板 patch 合并进 draftNode.config（或 draftEdgeUpdates）。
3. 点「保存」→ commitDraft → 外层 useFlowDesigner.updateNode / updateEdge。
4. 点「取消」或关抽屉 → 丢弃；关闭动画结束 clearClosedDraft。
5. approver 内嵌 BasicConfig，外层不再重复名称区。

## 6. 子组件与数据依赖

- 调度：`start→StartConfig` … `approver→ApproverConfig`；`condition|parallel|inclusive→ConditionConfig`；`advanced→AdvancedConfig`。
- Events：`update:visible`、`save(patch, nodeId, edgeEntries?)`。
- expose：`commitDraft()`（宿主可强制提交）。
- 交互语义：**改 draft，保存才入历史/store**（与打印设计器即时入 history 不同）。

## 7. 空态 / Loading / 错误

无 node：壳 empty。关闭动画中保留内容防闪空。

## 8. 响应式与暗色

小屏宽收缩到 ≥320；暗色走 CSS 变量 `--bg-primary` / `--text-*`。

## 9. 跨库复刻清单

- [ ] draft 深拷贝 + 保存才提交
- [ ] 按 nodeType 调度渲染器
- [ ] 网关透传 outgoingEdges/focusEdgeId
- [ ] 业务文案面板优先于裸表达式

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

