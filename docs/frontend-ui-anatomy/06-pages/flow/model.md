# 流程模型

**ID**: `PAGE.flow.model`
**源码**:
- `forge-admin-ui/src/views/flow/model.vue`
- 样式：`flowModel.css`
- `components/FlowModelToolbar.vue`、`FlowModelCard.vue`、`flowModelCard.css`
- 组合：`useFlowModel.js` / `useFlowModelCatalog.js` / `useFlowModelActions.js`
**模式/壳**: `PATTERN.card-asset-grid` · 用户壳；菜谱 `RECIPE.flow-model-cards`

## 1. 信息架构与结构树

```text
.flow-page
├─ FlowModelToolbar
│   名称 · 分类树 · 状态 · 查询/重置
│   排序模式：开始排序 | 保存排序/取消 · 新增
└─ section.model-workbench (aria-busy)
   ├─ .model-list-context：「共|匹配 N 个」+ 排序提示
   ├─ notice：查询失败重试 / 绑定失败重试（列表仍可见）
   ├─ n-spin（有数据刷新时）
   │   .model-list-body
   │     .model-grid → FlowModelCard…
   │     skeleton×6（初载）
   │     n-result 错误（无数据且失败）
   │     IllustratedEmpty artwork=workflow
   └─ pagination 12/24/48（有总数时；排序中 disabled）
Teleport 弹：
├─ 新增/编辑 min(760,100vw-32) mask=false
│   设计器类型二选一卡片（编辑锁定）
│   名称 · Key(+help) · 分类树 · 描述
├─ 发起测试等业务弹（同宽量级）
└─ 版本历史等由 actions 拉起
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 pad | 14；圆角 8（flow-page 变体） | flowModel.css |
| 网格 | `auto-fill, minmax(min(100%,300px),1fr)`；gap 10 | `.model-grid` |
| 卡边/圆 | 1px / 4px | `--border-light` |
| 卡 hover | 主色边 + `0 2px 8px / 4%`；160ms | `--primary-color` |
| 排序态卡 | dashed；cursor grab | sortMode |
| Header pad | `16 16 12`；图标盒 32×36 | flowModelCard |
| 标题/编码 | 14/500 lh20 · 11 mono tertiary | |
| 状态 Tag | min-h 20；pad `0 6`；圆 3；字 11 | designing/deployed/… |
| Body/Footer | pad `0 16 12` / `8 16`；底边分隔 | |
| 骨架卡 | pad 10；min-h 280；圆 4 | |
| Empty | pad `48 0` | IllustratedEmpty |
| 设计器类型选项 | pad 12；圆 8；图标盒 34 | `.designer-type-option` |
| 编辑弹 | `min(760px, calc(100vw - 32px))` | |
| ≤760 | 网格 1 列；类型选项等堆叠 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| designing/deployed/suspended/disabled | 色 Tag | `flow_model_status` |
| publication | 卡上发布态 options | `flow_model_publication_state` |
| sortMode | 虚线卡可拖；分页禁用 | 工具栏排序 |
| busy / deploy-disabled | 操作锁定 | 进行中动作 |
| bindingLoadError | 警告 notice，列表仍在 | 绑定 API 失败 |
| loadError+有数据 | 顶 notice 重试查询 | |
| loadError+空 | n-result | |
| 初载 | skeleton 6 | loading 且无数据 |
| 筛选空 | IllustratedEmpty + 重置 | hasAppliedFilters |
| 真·空 | Empty + 新增 | |

## 4. 交互步骤

1. 工具栏筛名称/分类/状态；看 context「共/匹配 N」。
2. 「新增」：选审批/BPMN 类型（编辑锁定）→ 填名称/Key/分类 → 确定。
3. 卡「设计流程」进 `/flow/design`；「发布」部署；「运行记录」看实例。
4. 更多（左图标）：编辑信息、版本历史、启停等（`getActionOptions`）。
5. 排序：进入 → 拖拽本页 → 保存/取消；保存调顺序 API。
6. 分页改 12/24/48 重查；排序中禁用分页。
7. 查询失败与绑定失败分文案重试。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `FlowModelToolbar` | 筛、排序、新增；v-models |
| `FlowModelCard` | 四段卡；drag 事件；action 下拉 |
| `IllustratedEmpty` | artwork=workflow |
| `useFlowModel*` | 目录、动作锁、排序、弹表单 |
| 字典 | `flow_model_status`、publication_state |

字段：`modelName/modelKey/status/designerType/category/updateTime`；业务绑定摘要。

## 6. 空态 / Loading / 错误

- 初载 skeleton×6；刷新有数据时 spin 包住网格。
- 空：IllustratedEmpty + CTA；筛选空引导重置。
- 错：notice 与 result 分流；绑定失败不挡列表。
- 禁止整页遮罩。

## 7. 响应式与暗色

- ≤760 单列网格；弹宽已 `min(760,100vw-32)`。
- 暗色：卡边/字色变量；hover 主色仍可读。
- 排序虚线在暗色保持对比。

## 8. 跨库复刻清单

- [ ] 四段卡 Header/Tags/Body/Footer（DESIGN §10）；无营销色条/大圆角
- [ ] 发布态以服务端为准；查询失败≠绑定失败
- [ ] 排序仅本页拖拽 + 保存；分页互斥
- [ ] 新增类型选择器；编辑锁类型与已发布 Key
- [ ] 可替换：图标；不可丢：RECIPE.flow-model-cards
- `aria-busy` 绑 workbench，辅助技术感知刷新。
- context 区 `aria-live=polite` 播报数量变化。
- 设计器类型选项 `disabled` 整组在编辑态，不仅是非选中项。
- 卡拖拽仅 sortMode 开启；普通模式点击不触发 HTML5 drag 副作用。

## 卡操作优先级（复刻）

1. 主按钮区：设计流程 → 发布 → 运行记录（以 Card footer 为准）
2. 更多下拉：编辑、版本、启停等（每项左图标，见 DESIGN §6）
3. 排序模式：隐藏常规 CTA 语义，改为拖拽手柄手势
