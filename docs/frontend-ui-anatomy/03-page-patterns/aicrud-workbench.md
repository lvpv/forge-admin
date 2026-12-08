# AiCrud 工作台

**ID**: `PATTERN.aicrud-workbench`

标准管理列表：搜索区 → 工具栏 → 表格/卡片 → 新增/编辑/详情弹窗（或抽屉）。不负责页面外框与背景。

## 结构

```text
AiCrudPage
├─ AiSearch（可折叠，默认最多直显 3 个字段）
├─ 工具栏（主按钮 / 批量 / 溢出菜单 / 列表·卡片切换）
├─ AiTable（或卡片渲染）
│   ├─ 空态：暂无数据 / 无匹配结果
│   └─ 分页
└─ 表单 Modal / Drawer（editSchema）
    └─ 可选 ChildTableEditor（主从表）
```

## 密度与渲染

| 项 | 约定 | 说明 |
|----|------|------|
| `tableSize` | 默认 `medium` | 日志/审计/纯对比可用 `small` |
| `showRenderModeSwitch` | 默认 `false` | 需列表/卡片切换时显式打开；树表、日志页应关闭 |
| `renderMode` | `table` \| `card` | 与 `cardProps` 配合 |
| `searchMaxVisibleFields` | 默认 `3` | 超出折叠 |
| `searchGridCols` | 默认 `4` | 搜索栅格列数 |
| 页面 padding | **禁止** | Layout / SystemPageLayout 已提供边界 |

## 关键状态

| 状态 | 表现 |
|------|------|
| 列表加载 | 表格区域局部 Loading，不遮整张工作台 |
| 空（无筛选） | `emptyTitle` / `emptyDescription` |
| 空（有筛选） | `emptyFilterTitle` / `emptyFilterDescription` |
| 表单 | 优先完整 `editSchema`；无 Schema 只读兜底仅防空弹窗 |
| 批量 | 仅可多选时显示；选中数可见 |

## 交互要点

1. 搜索提交驱动列表刷新；折叠搜索不丢已填条件。
2. 工具栏一个主按钮（通常「新增」）；低频进溢出/更多，项带左侧图标。
3. 行操作：最多两个直显文字操作，其余进「更多」。
4. 详情/编辑弹窗提交成功后刷新列表；主从表走 `childrenConfig`。

## Forge 源码锚点

| 路径 | 职责 |
|------|------|
| `forge-admin-ui/src/components/ai-form/AiCrudPage.vue` | 编排搜索/工具栏/表/表单 |
| `forge-admin-ui/src/components/ai-form/AiCrudPageProps.js` | Props 全集 |
| `forge-admin-ui/src/components/ai-form/AiSearch.vue` | 搜索区 |
| `forge-admin-ui/src/components/ai-form/AiTable.vue` | 表与卡片切换 |
| `forge-admin-ui/src/components/ai-form/AiForm.vue` / `AiFormItem.vue` | 弹窗表单与字段 |
| `forge-admin-ui/DESIGN.md` §4.4、§5 | 密度与列规范 |

组件配方见 [04-components/ai-form](../04-components/ai-form/)。

## 跨库复刻清单

- [ ] 搜索 + 工具栏 + 表体 + 分页四段垂直堆叠，表体 `flex:1; min-height:0; overflow:auto`
- [ ] 默认中等行高；提供显式「列表/卡片」开关，默认关
- [ ] 空态区分「无数据」与「无匹配」
- [ ] 表单弹窗绑定完整 schema，不只靠只读兜底
- [ ] 不在页面根再包一层带大 padding 的白卡
