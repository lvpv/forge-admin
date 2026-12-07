# 设计器：业务过程

**ID**: `DESIGNER.business-process`  
**源码**:
- `forge-admin-ui/src/components/business-process-designer/BusinessProcessDesigner.vue`
- `BusinessProcessCanvas.vue` / `BusinessProcessNodeRenderer.vue` / `BusinessProcessAddNodeButton.vue`
- `BusinessProcessNodeConfigDrawer.vue` + `StartNodeConfig.vue` / `ActionAndApprovalNodeConfig.vue` / `BusinessProcessConditionConfig.vue` / `BusinessProcessMessageConfig.vue`
- `business-process-node-types.js` / `business-process-schema.js` / `business-process-layout.js` / `node-templates.js` / `useBusinessProcessDesigner.js`
**入口**: `views/app-center/business-process.[processId].vue`  
**模式/壳**: `PATTERN.designer-shell`（左物料 / 中画布 / 右或抽屉属性）

## 1. 信息架构与结构树

```text
BusinessProcessDesigner
├─ 顶栏：过程名 / 保存发布 / 撤销重做（视实现）
├─ 左：节点库（按 TRIGGER / CONTROL / EXECUTION / RESULT 分类）
│     MIME: application/x-forge-business-process-node
├─ 中：BusinessProcessCanvas
│     ├─ NodeRenderer（tone + ports）
│     ├─ 连线与端口标签（继续/审批通过/驳回/…）
│     └─ AddNodeButton（「＋」插入）
└─ BusinessProcessNodeConfigDrawer
      ├─ Start* → StartNodeConfig（可切换手动/事件/定时）
      ├─ ACTION | APPROVAL | SUB_PROCESS → ActionAndApprovalNodeConfig
      ├─ CONDITION → BusinessProcessConditionConfig
      └─ 消息等 → MessageConfig（若挂载）
```

滚动：画布自滚；抽屉内容自滚；左库独立滚。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 |
|------|------------------------|
| 节点卡 | 中性底 + tone 点缀（manual/event/schedule/condition/action/approval…） |
| 端口标签 | 小字；`继续` / `审批通过` / `审批驳回` / `审批取消` / `执行失败` / `条件满足` / `其他情况` |
| 抽屉 | 右滑；与审批流类似的属性壳密度 |
| 添加钮 | 紧邻节点；浮层菜单含节点用途摘要 |

## 3. 节点类型表（`BUSINESS_PROCESS_NODE_TYPE`）

| type | label | category | 默认 ports | 默认 config 要点 |
|------|-------|----------|------------|------------------|
| START_MANUAL | 手动开始 | TRIGGER | NEXT | positions ROW/DETAIL；permission |
| START_EVENT | 事件触发 | TRIGGER | NEXT | eventType=RECORD_CREATED |
| START_SCHEDULE | 定时触发 | TRIGGER | NEXT | dueField；serviceActor |
| CONDITION | 条件分支 | CONTROL | MATCHED, OTHERWISE | branches[] 规则 |
| ACTION | 执行动作 | EXECUTION | NEXT | actionType；fieldMappings 默认一行空 |
| APPROVAL | 审批流程 | EXECUTION | APPROVED/REJECTED/CANCELED/FAILED | versionPolicy 钉住发布版本 |
| SUB_PROCESS | 调用子流程 | EXECUTION | NEXT | 子过程引用 |
| END | 结束 | RESULT | （无） | result=SUCCESS |

## 4. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 拖入节点 | MIME drop 创建模板 | shelf / ＋菜单 |
| 选中 | 高亮 + 开抽屉 | click |
| 配置中 | **改即 persistDraft→emit save**（与审批流「存 draft 点保存」不同） | 子面板 patch |
| readonly | 禁拖禁改 | prop |
| 开始类型切换 | 未改名时跟随模板名 | StartNodeConfig |

## 5. 交互步骤

1. 从左库或「＋」添加节点并连线（端口语义固定）。
2. 点节点打开抽屉；按 type 渲染配置。
3. Start：可在三种触发类型间切换，ports/config 走 `createBusinessProcessNodeTemplate`。
4. ACTION：补全 fieldMappings，避免空动作发布。
5. APPROVAL：选流程模型 / 打开 Flow 设计器（`openFlowDesigner`）；版本策略默认钉发布时版本。
6. CONDITION：编辑 branches，同步 `ports`。
7. 保存过程定义；应用发布时一并校验。

## 6. 配置抽屉字段（按类型摘要）

### StartNodeConfig

| Label | 控件 | 默认 / 校验 | 显隐 |
|-------|------|-------------|------|
| 触发方式 | 分段/Select 手动·事件·定时 | 当前 type | 开始节点 |
| 入口位置 | positions 多选 | ROW, DETAIL | 手动 |
| 权限码 | Input | ai:businessProcess:start | 手动 |
| 事件类型 | Select | RECORD_CREATED | 事件 |
| 到期字段 / 服务账号 | Select | serviceActor 配置键 | 定时 |

### ActionAndApprovalNodeConfig

| Label | 控件 | 默认 / 校验 | 显隐 |
|-------|------|-------------|------|
| 动作类型 | Select | UPDATE_RECORD 等 | ACTION |
| 字段映射 | 动态行 field/valueSource/value | 至少提示补全 | ACTION |
| 业务动作 / 能力 | Select | businessActions/capabilities | ACTION |
| 流程模型 | Select + 打开设计器 | flowModels | APPROVAL |
| 版本策略 | Select | PINNED_AT_APPLICATION_PUBLISH | APPROVAL |
| 子过程 | Select | subProcesses | SUB_PROCESS |
| 表单资产 / 消息模板 | Select | 列表 props | 按能力 |

### BusinessProcessConditionConfig

| Label | 控件 | 默认 / 校验 | 显隐 |
|-------|------|-------------|------|
| 分支列表 | 可编辑 cards | MATCHED + OTHERWISE | CONDITION |
| 条件规则 | 字段+运算符+值 / 表达式 | operator AND | 非默认支 |
| 默认支 | isDefault | OTHERWISE | 默认 |

## 7. 空态 / Loading / 错误

- 空画布：引导添加开始节点（过程通常已有 Start 模板）。
- 动作空映射：设计器提示补全，发布校验拦截。
- 流程模型缺失：审批节点提示去创建/刷新（`refreshFlowModel`）。

## 8. 响应式与暗色

桌面设计器优先；抽屉宽随视口；token 色与应用中心一致。

## 9. 与审批流设计器差异

| 维度 | 业务过程 | 审批流 DingFlow |
|------|----------|-----------------|
| 对象 | 业务对象过程图 | BPMN/flowJson 审批卡 |
| 节点集 | START_* / ACTION / APPROVAL… | start/approver/condition… |
| 配置提交 | 抽屉内改即 save | draft，点保存才写 |
| 审批 | 引用 Flow 模型 + 版本钉扎 | 直接配审批人/会签 |
| 端口 | 业务语义枚举 | 自由锚点连线 |

## 10. 跨库复刻清单

- [ ] 节点类型表 + 默认 config 工厂
- [ ] 端口标签业务文案
- [ ] 抽屉按 type 分发
- [ ] 明确「即时 save」或「draft 保存」并与宿主历史一致
- [ ] APPROVAL 跳出到 Flow 设计器的桥

## 11. 数据依赖 props（抽屉）

`objectId/Code/Name`、`fields`、`objects`、`flowModels`、`formAssets`、`businessActions`、`messageTemplates`、`capabilities`、`subProcesses`、`serviceActors`。

## 12. 源码阅读顺序

`business-process-node-types.js` → `BusinessProcessDesigner.vue` → Canvas/Renderer → `NodeConfigDrawer` → Start/Action/Condition 三配置。
