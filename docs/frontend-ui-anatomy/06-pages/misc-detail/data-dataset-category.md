# 数据集分类

**ID**: `PAGE.data.dataset_category`
**源码**: `forge-admin-ui/src/views/data/dataset-category.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.dataset-category-page
└─ .category-content
   └─ AiCrudPage api=/data/dataset/category
      ├─ toolbar：展开/折叠全部 · 跳转数据集
      ├─ 树表/列表列（名称 200 · 排序 80 · 状态 90 · 时间 170 · 操作 200）
      └─ 编辑弹 modal-width=720px；edit-grid-cols=2
```

与数据集页左树数据同源概念；本页为分类 CRUD 管理入口。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `720px` | `modal-width` |
| 编辑栅格 | 2 列 | `edit-grid-cols` |
| 列宽 | 名称 200 · 排序 80 · 状态 90 · 时间 170 · 操作 200 | columns |
| 工具栏图标 | unfold / dataset-outline | Material Symbols |
| 页容器 | 无额外白卡；内容交给 AiCrud | `.category-content` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 展开全部 | 树节点全开 | `expandAll` toggle |
| 折叠全部 | 全收 | 同上 |
| 启用/停用 | DictTag | 行字段 |
| 跳转数据集 | 工具栏按钮 | `router` → dataset |
| 编辑/新增 | 720 弹 | AiCrud |

## 4. 交互步骤

1. 进入：拉分类树/列表。
2. 工具栏切换展开态；可跳「数据集」页带着分类上下文（若路由支持）。
3. 新增/编辑 720 双列；排序影响左树顺序。
4. 删除确认（需处理子节点约束，错误 toast）。
5. 无快捷键。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `AiCrudPage` | `/data/dataset/category` |
| `DictTag` | 状态 |
| 图标按钮 | 展开、跳转 |

影响 UI：`parentId` 树、`sort`、`status`。

## 6. 空态 / Loading / 错误

- 空表 AiCrud；加载内置。
- 删除失败（有子/被引用）消息提示。

## 7. 响应式与暗色

- 标准 AiCrud 窄屏堆叠搜索。
- 暗色跟壳。

## 8. 跨库复刻清单

- [ ] 720 双列编辑 + 展开工具栏
- [ ] 与数据集 MasterDetail 左树数据一致
- [ ] 可替换表控件；不可丢排序与跳转入口

## 附录：与数据集左树协同

本页是分类主数据维护；数据集页 aside 树消费同一分类 API。排序字段（列宽 80）影响树顺序，复刻时不要隐藏排序。

工具栏「展开/折叠」只影响本页树表展开态；「数据集」跳转用 dataset-outline 图标，避免和「新增分类」主 CTA 抢 primary。编辑弹 720 双列足够承载名称/父级/排序/状态，无需升级到 1000+。

删除前若存在子分类或数据集引用，应阻断并 toast，而不是静默成功。空态走 AiCrud，不在页面再套一层 empty 插画。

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
10. **源码锚点**：`data-dataset-category` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`data-dataset-category` 宽高与间距以源码 scoped CSS 为准（第 103 行护栏）。

- 核对项：`data-dataset-category` 宽高与间距以源码 scoped CSS 为准（第 105 行护栏）。

- 核对项：`data-dataset-category` 宽高与间距以源码 scoped CSS 为准（第 107 行护栏）。

- 核对项：`data-dataset-category` 宽高与间距以源码 scoped CSS 为准（第 109 行护栏）。

