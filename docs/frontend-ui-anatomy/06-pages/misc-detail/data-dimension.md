# 维度

**ID**: `PAGE.data.dimension`
**源码**: `forge-admin-ui/src/views/data/dimension.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.data-dimension-page
└─ AiCrudPage
   ├─ 搜索 3 列 · 表 · 分页
   └─ 编辑弹 min(1120px, 100vw-32) · grid 12
      edit-form-class=data-dimension-edit-form
      ├─ .dimension-guide（eyebrow + title + desc + 3 facts）
      ├─ SqlEditor.dimension-sql-editor
      └─ .dimension-sql-preview-bar（预览触发）
└─ 弹层
   ├─ 维项管理 n-modal min(1180px, …)
   │   toolbar + 表 + footer
   └─ SQL 预览 n-modal min(1180px, …)
      summary + 动态列宽表
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `min(1120px, calc(100vw - 32px))` | modal-width |
| 维项/预览弹 | `min(1180px, calc(100vw - 32px))` | n-modal |
| guide | 全宽 `grid-column:1/-1` | `.dimension-guide` |
| facts | 三枚说明块 | `.guide-fact` |
| 列表列 | 编码 120 · 状态 90 · 同步 170 · 操作 260 | columns |
| 维项列 | 值 220 · 标签 240 · 排序 120 · 操作 90+ | itemColumns |
| SQL 预览列 | 动态 ≈160/列；scrollX max(列*160+400, 920) | preview |
| SqlEditor | 编辑区全宽 | class |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| guide 展示 | eyebrow/title/desc/facts | 编辑槽常显 |
| SQL 预览 | 预览弹动态表头 | preview-bar 按钮 |
| 维项编辑 | 1180 弹增删改 | 行操作 |
| 同步时间 | 列 `lastSyncTime` 或 `-` | 列表 |
| 只读 | 编辑禁用 | 详情 |

## 4. 交互步骤

1. 列表查询 → 新增/编辑 1120。
2. 读 guide → 写 SQL →「预览」开 1180 看列。
3. 维项管理：工具栏添加 → 表内改 value/label/sort → 保存。
4. 保存维度定义；列表可见最近同步。
5. 关闭弹层取消；无快捷键。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `AiCrudPage` | CRUD |
| `SqlEditor` | SQL |
| `DictTag` / `SystemTableCell` | 列 |
| 预览 API | columns → 动态表 |

影响 UI：`valueColumn`/`labelColumn`、预览 columns、维项列表。

## 6. 空态 / Loading / 错误

- 空表；预览无列时空表。
- SQL/提交 loading；错误 toast。
- 预览失败不关编辑弹。

## 7. 响应式与暗色

- 弹宽跟 vw；窄屏 guide facts 可折行。
- 暗色：guide/SQL 背景跟 `--bg-secondary`。

## 8. 跨库复刻清单

- [ ] guide + SqlEditor + preview-bar 同编辑弹
- [ ] 维项与 SQL 预览独立 1180 弹
- [ ] 动态 scrollX 算法可复刻
- [ ] 可替换 SqlEditor 实现

## 附录：SQL 预览列宽算法

预览表 `scrollX = max(columns.length * 160 + 400, 920)`，保证少列时也不至于表格「缩成一条」。值列/标签列默认取 columns[0]/[1]，可被表单覆盖。

guide 区三 facts 用于解释维度用途（值/标签/同步），不要改成营销 banner。维项弹与预览弹同宽 1180，降低用户空间记忆成本。SqlEditor 必须占编辑弹全宽（`grid-column:1/-1`）。

列表「最近同步」空值显示 `-`；操作列 260 容纳「维项 / 预览 / 更多」。错误：SQL 语法失败留在预览弹，不关闭定义编辑。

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
10. **源码锚点**：`data-dimension` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

