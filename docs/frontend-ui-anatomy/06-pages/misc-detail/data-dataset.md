# 数据集

**ID**: `PAGE.data.dataset`
**源码**:
- `forge-admin-ui/src/views/data/dataset.vue`
- `forge-admin-ui/src/views/data/dataset-shell.css`
- `forge-admin-ui/src/views/data/dataset-editor.css`
- `forge-admin-ui/src/views/data/dataset-panels.css`
- `forge-admin-ui/src/views/data/composables/useDatasetPage*.js`
- `forge-admin-ui/src/views/data/components/DatasetDefinitionEditor.vue`
- `forge-admin-ui/src/views/data/components/DatasetSourcePanel.vue`
- `forge-admin-ui/src/views/data/components/DatasetQueryPanel.vue`
- `forge-admin-ui/src/views/data/components/DatasetAccessPanel.vue`
- `forge-admin-ui/src/views/data/components/DatasetRuntimePanel.vue`
**模式/壳**: `PATTERN.master-detail` + `PATTERN.aicrud-workbench`；菜谱 `RECIPE.dataset-master`

## 1. 信息架构与结构树

```text
.dataset-page
└─ MasterDetailWorkspace.dataset-workspace
   │  aside-width=260 · min-aside=220
   ├─ #aside .dataset-aside
   │   ├─ header（固定）
   │   ├─ .dataset-aside__scopes 范围切换
   │   ├─ 搜索 input
   │   └─ .dataset-aside__tree（overflow 滚动容器）
   └─ .dataset-main
      ├─ .dataset-toolbar
      │   ├─ 过滤区 + 可展开 .dataset-filters-panel
      │   └─ actions：scope 文案 · 刷新 · 新增
      └─ AiCrudPage.dataset-crud
         编辑弹 min(1120px, 100vw-32) · edit-grid 12
         └─ DatasetDefinitionEditor 多面板
└─ 弹层
   ├─ 字段配置 NModal min(1320px, 100vw-32)
   └─ SQL 预览 NModal min(1000px, 100vw-32)
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | 260（min 220） | MasterDetail props |
| aside 头/树 pad | `10–12`；树滚动 thin | `dataset-shell.css` |
| 搜索 | 宽 `min(100%,240)`；字 12 | aside search |
| 工具过滤 | gap 8；面板动作区 | toolbar |
| 编辑弹 | `min(1120px, calc(100vw - 32px))` | modal-width |
| 字段弹 | `min(1320px, …)`；统计条 + 表 | field-config |
| SQL 弹 | `min(1000px, …)` | preview |
| 过滤器面板 | 展开层；底动作按钮 | `.dataset-filters-panel` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 分类选中 | 树节点 active；右表过滤 | 点分类 |
| scope | scopes 组切换标签 | aside scopes |
| 过滤展开 | filters-panel 显隐 | 过滤按钮 |
| 字段只读 | alert warning + 表禁用 | `fieldConfigReadonly` |
| 定义编辑 | DefinitionEditor 多 Tab/面板 | 编辑弹 |
| 列表刷新 | 刷新图标 | toolbar |

## 4. 交互步骤

1. 进入：MasterDetail 拉分类树 + 列表。
2. 选分类 / scope / 关键字 → 列表 `publicParams` 注入。
3. 展开过滤面板设高级条件 → 查询/重置。
4. 新增/编辑 1120：定义编辑器（源/查询/权限/运行时面板）。
5. 字段配置 1320：改类型/字典等 → 保存；SQL 预览 1000。
6. 左栏可拖宽（220–）；窄屏上下堆叠。

## 5. 子组件与数据依赖

| 组件 | 职责 |
|------|------|
| `MasterDetailWorkspace` | 260 连体 |
| `AiCrudPage` | 列表 CRUD |
| `DatasetDefinitionEditor` | 编辑主壳 |
| `DatasetSource/Query/Access/RuntimePanel` | 分面板 |
| `useDatasetPage*` | 状态机 |

影响 UI：`categoryId`、scope、字段 stats、SQL columns。

## 6. 空态 / Loading / 错误

- 树空 / 列表空：各区域 empty。
- 字段弹 loading 表；只读 alert。
- 错误 toast；禁止整页盖 MasterDetail。

## 7. 响应式与暗色

- MasterDetail ≤960 上下堆叠。
- 暗色：aside/树选中跟系统用户页同类 token。

## 8. 跨库复刻清单

- [ ] 左分类 260 + 右 AiCrud 连体
- [ ] 1120 定义编辑 + 1320 字段 + 1000 SQL
- [ ] scope + 过滤面板
- [ ] 可替换树/表；不可丢分类驱动列表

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
10. **源码锚点**：`data-dataset` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

