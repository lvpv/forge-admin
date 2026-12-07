# ApproverConfig

**ID**: `DESIGNER.flow.panel.ApproverConfig`
**源码**: `forge-admin-ui/src/components/flow-designer/panel/ApproverConfig.vue`
**模式/壳**: DESIGNER.flow · nodeType=`approver` · segment Tabs

## 1. 信息架构与结构树

```text
ApproverConfig
└─ n-tabs type=segment size=small（审批办理 | 表单权限 | 审批权限 | 扩展配置）
   ├─ basic：BasicConfig + ApproverAssigneeForm
   │         + [supportsCountersign] MultiInstanceConfig
   │         + ApprovalDutyConfig
   ├─ form：BusinessFlowFormAssetSelect + 绑定 Tag
   │        + FormPermissionConfig + PrintTemplatePolicyConfig
   ├─ permissions：PermissionConfig
   └─ extensions：OverdueReminderConfig + ListenerConfig
```

滚动：面板主体在抽屉/右栏内自滚；外层壳固定顶栏与底栏（若有）。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| Tabs nav | pad `8 12 6`；无底边 | `--bg-primary` |
| Tabs rail | 宽 100%；pad 3px；圆角 **8**；bg `--bg-secondary` `#f2f3f5` | — |
| 胶囊 | 圆角 **6**；bg `--primary-color`；无 box-shadow | — |
| Tab | 均分 flex；min-h **30**；pad `0 4`；字 **12/600** nowrap | 未选 `--text-secondary`；active **#fff**；hover 主色 |
| Tab 内容 pad | `8px 12px 16px` | — |
| 资产块 | 列 flex；gap 10 | `.node-form-asset-block` |
| hint | mt 8；字 12；行高 18 | `--text-secondary` |
| 区块标题 | `.config-section-title` | 全局设计器 |

## 3. 字段 / 控件表

| Label | 控件 | 默认 / 校验 | 显隐条件 |
|-------|------|-------------|----------|
| （见子面板） | 组合 | — | Tab 切换 |
| 表单资产 | BusinessFlowFormAssetSelect | 未绑定 Tag default / 已绑定 success | form Tab |
| 会签块 | MultiInstanceConfig | — | 仅候选多人 / 发起人自选 / SPEL |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| supportsCountersign=false | 隐藏会签；必要时强制 multiInstanceType=none | taskType/assignee 变化 |
| 外置表单目录失败 | NAlert warning | externalFieldCatalogError |
| readonly | 子控件全禁用 | prop |

## 5. 交互步骤

1. 改任一子块 → emit update:config 增量 patch 到 draft。
2. 切换表单资产 → 重建 formFieldPermissions / child / array。
3. 抽屉保存后统一写回节点。

## 6. 子组件与数据依赖

Props：`node`、`formAssetOptions`、`formFieldCatalog`、`readonly`。
Emits：`update:config`、`update:node`。
外置表单：`loadFlowBusinessFormFieldCatalog(formUrl)`。

## 7. 空态 / Loading / 错误

无 formKey：Tag「未绑定」；权限表依赖字段目录。

## 8. 响应式与暗色

segment 四等分；窄屏字号 12 防换行。

## 9. 跨库复刻清单

- [ ] 业务 Tab 文案非图标
- [ ] 会签显隐与审批人类型联动
- [ ] 表单权限与打印策略同 Tab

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

