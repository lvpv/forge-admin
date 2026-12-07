# 业务数据

**ID**: `PAGE.data.business`
**源码**: `forge-admin-ui/src/views/data/business.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.data-business-page
└─ AiCrudPage api=/data/business
   ├─ 搜索 3 列 · 表 · 分页
   └─ 编辑弹 modal-width=min(1180px, 100vw-32px)
      edit-grid-cols=12 · edit-form-class=data-business-edit-form
      └─ .business-editor
         ├─ section 基础：.business-form-grid--base
         │   三列 minmax(180,1fr) | minmax(220,1fr) | 180 + 状态开关行
         ├─ section 语义：.business-form-grid--semantic 两列
         └─ section 数据集绑定
            ├─ .dataset-binding-toolbar + 添加
            └─ 绑定表（可拖序/删）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `min(1180px, calc(100vw - 32px))` | `modal-width` |
| 基础栅格 | `minmax(180px,1fr) minmax(220px,1fr) 180px` | `--base` |
| 语义栅格 | `repeat(2, minmax(0,1fr))` | `--semantic` |
| 状态开关行 | grid `38px minmax(68px,1fr)`；开关区 min 34 | `.status-switch-row` |
| 全宽字段 | `grid-column: 1 / -1` | `.business-field--full` |
| 列表列 | 编码 100 · 名称 220 · 状态 140 · 时间 170 · 操作 160 | columns |
| 绑定列 | 数据集 280 · 角色 100 · 别名 150 · 说明 360 · 操作 90 | binding |
| ≤900 | 基础/语义改单列 | media |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 编辑只读 | 字段 disabled；绑定制灰 | `isBusinessEditorReadonly` |
| 启用开关 | switch + 文案 | 基础区 |
| 绑定空 | 空表 + 工具栏「添加」 | datasets=[] |
| 保存中 | AiCrud 确定 loading | submit |
| 字典列 | DictTag | 类型/状态 |

## 4. 交互步骤

1. 列表查询（3 列）→ 打开新增/编辑（1180 大弹）。
2. 填基础编码名称状态 → 语义字段 →「添加」数据集绑定行。
3. 绑定表内改角色/别名；可移除行。
4. 保存校验后提交；详情只读同壳。
5. 关闭：取消 / AiCrud 关。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `AiCrudPage` | CRUD |
| `DictTag` / `SystemTableCell` | 列 |
| 自定义 `#` 编辑槽 | `.business-editor` 三段 |

影响 UI：`datasets[]`、`status`、语义字段完整性。

## 6. 空态 / Loading / 错误

- 列表空 AiCrud；绑定空靠工具栏 CTA。
- 提交 loading；错误 toast。
- 禁止整页 spin 盖 Master 壳（本页无 MasterDetail）。

## 7. 响应式与暗色

- `≤900px`：编辑栅格单列；弹宽跟 vw。
- 暗色：section 标题/边跟 token；开关对比度保持。

## 8. 跨库复刻清单

- [ ] 1180 三段编辑（基础/语义/绑定）不可压成单平铺无分区
- [ ] 基础三列与语义两列具体 minmax
- [ ] 绑定表独立工具栏添加
- [ ] 可替换控件库；不可丢只读态与状态开关行

## 附录：绑定表与分区编辑

三段 section 必须有 `.business-section-title` 视觉分隔，避免 1180 大弹变成无层次长表。基础栅格第三列固定约 180 放状态，防止开关被挤到下一行中间。

绑定表操作列 90：仅图标按钮；添加在 toolbar 而非表空态中央大按钮（与 DESIGN 操作密度一致）。只读态 `isBusinessEditorReadonly` 同时锁表单与绑定「添加」。

`≤900px` 单列后，全宽字段（`.business-field--full`）仍 `grid-column:1/-1`。字典列与 SystemTableCell 保持列表扫描效率；更新时间列 170 与系统页对齐。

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
10. **源码锚点**：`data-business` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

