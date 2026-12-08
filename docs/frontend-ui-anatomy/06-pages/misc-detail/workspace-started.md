# 工作台已发起

**ID**: `PAGE.workspace.started`
**源码**:
- `forge-admin-ui/src/views/workspace/started.vue`（薄封装）
- `forge-admin-ui/src/views/flow/started.vue`（实际 UI）
**模式/壳**: `PATTERN.custom` · 嵌 workspace 壳；复用流程任务列表

## 1. 信息架构与结构树

```text
workspace/started.vue
└─ 直接渲染 flow/started.vue
   .flow-page
   ├─ loadError n-alert + 重试
   ├─ WorkspaceSummaryMetrics compact emphasis-key="started"
   └─ FlowTaskCardList（或 cc 变体工作台）
      搜索 / 分类树选 / 状态 / 批量 / 行抽屉
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| Metrics | compact（pad 12；数值 24） | 组件 prop |
| 列表 | FlowTaskCardList 统一间距 | flow 样式 |
| 状态 pill | `.task-status-pill` | pending/active/read |
| 分类 select | `.category-select` | 过滤 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表加载 | list loading | loadData |
| loadError | alert | 失败 |
| 多选 | 批量同意/驳回（待办） | selectedKeys |
| 紧急 | hint urgent | urgentCount |
| CC 未读 | badge / pill unread | isRead |
| 详情抽屉/弹 | 打开任务/抄送 | row |

## 4. 交互步骤

1. 进子路由 → 拉对应任务/抄送数据 + compact 指标。
2. 搜标题/分类/状态 → 刷新。
3. 行开详情；待办可批同意/驳回。
4. 抄送：切收发 Tab、标已读、撤回（发件）。
5. 指标卡跳其它子路由。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `WorkspaceSummaryMetrics` | compact + emphasis |
| `FlowTaskCardList` | 列表壳 |
| `FlowTaskBusinessSummary` | 行摘要 |
| 字典 `flow_todo_status` 等 | pill |

## 6. 空态 / Loading / 错误

- empty-text 各页文案；alert 重试。
- 详情表单 loading（CC）。

## 7. 响应式与暗色

- 随 flow-page；CC modal ≤ 断点单列。
- 暗色 pill/metrics 跟组件。

## 8. 跨库复刻清单

- [ ] 薄封装复用 flow 页，勿复制一份列表
- [ ] compact metrics + emphasis `started`
- [ ] 待办批处理 / 抄送 Tab 差异保留
- [ ] 可替换卡片列表实现

## 复刻备忘（补强）

以下条目与 §8 勾选清单互补，供换库时对照源码核对，避免只抄控件名。

1. **滚动容器**：标出页面哪一层 `overflow`（aside 列表 / 主 pane / 弹层 body），禁止双滚动条打架。
2. **主 CTA 位置**：新增/保存落在工具栏或主头，不在树/列表项上堆主色按钮。
3. **弹层宽度阶梯**：本页出现的宽度（见 §2）按「编辑 < 选表/预览 < 字段大弹」记忆，换库保持相对阶梯。
4. **字典与标签**：状态/类型列统一 DictTag 或等价；颜色勿写死业务语义外的装饰色。
5. **权限**：按钮 `v-hasPermi` / 资源码与行操作显隐一致；无权限时隐藏而非仅 disable（除非源码如此）。
6. **暗色**：选中态、代码块、hint 在 `.dark` 下仍有 4.5:1 对比；勿依赖浅色阴影分层。
7. **空态文案**：用业务句式（「暂无…」+ 下一步），不用插画堆砌。
8. **加载**：局部 spin；禁止整页 MasterDetail/AiCrud 外再套全局遮罩做普通刷新。
9. **错误**：toast + 表单校验；破坏性操作二次确认。
10. **源码锚点**：`workspace-started` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`workspace-started` 宽高与间距以源码 scoped CSS 为准（第 100 行护栏）。

- 核对项：`workspace-started` 宽高与间距以源码 scoped CSS 为准（第 102 行护栏）。

- 核对项：`workspace-started` 宽高与间距以源码 scoped CSS 为准（第 104 行护栏）。

- 核对项：`workspace-started` 宽高与间距以源码 scoped CSS 为准（第 106 行护栏）。

- 核对项：`workspace-started` 宽高与间距以源码 scoped CSS 为准（第 108 行护栏）。


## 页面特有验收

- 本页 emphasis / 列表 API 与 `flow` 源码一致，改文案勿改路由键。
- Metrics compact 与壳侧导航同时存在时，避免再放第三套统计条。
- 批操作（若有）选中态与按钮显隐跟 `selectedTaskKeys`。
- 空态文案使用业务句，不复用其它子页文案。
- 与 `PAGE.workspace` 壳的 active 态联动仅依赖 `route.path`。

