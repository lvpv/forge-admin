# 数据连接

**ID**: `PAGE.data.connection`
**源码**:
- `forge-admin-ui/src/views/data/connection.vue`
- `forge-admin-ui/src/views/data/connection-form.js`
- `forge-admin-ui/src/views/data/__tests__/connection-form.spec.js`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.data-connection-page
└─ AiCrudPage api=/data/connection
   ├─ 搜索 3 列 · 表 · 分页
   ├─ 编辑弹 modal-width=960px；edit-grid-cols=2
   │   edit-form-class=data-connection-edit-form
   │   ├─ 连接基础字段（类型/主机/库…）
   │   ├─ .connection-inline-tip 提示文案
   │   └─ .connection-probe-bar 测试连接条
   └─ 同级弹层
      ├─ n-modal 选表 980px + 内嵌表（搜索宽 260）
      └─ n-modal 字段预览 900px
```

页面滚动交给壳；禁止自加外层白卡 padding。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 编辑弹 | `960px` | `modal-width` |
| 编辑栅格 | 2 列 | `edit-grid-cols` |
| 搜索栅格 | 3 列 | `search-grid-cols` |
| 选表弹 | `980px`；工具条内搜宽 260 | n-modal style |
| 字段弹 | `900px` | n-modal |
| 列宽示例 | 类型 110 · 主机 180 · 操作 168 等 | `tableColumns` |
| 字段列 | 名 200 · 类型 180 · 可空 90 | `fieldColumns` |
| probe 条 | flex/grid 全宽；提示字次要色 | `.connection-probe-bar` |
| 表单 tip | 次要说明字 | `.connection-inline-tip` |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 列表加载 | AiCrud spin | 分页/查询 |
| 测连中 | probe 按钮 loading | 测试连接 |
| 测连成功/失败 | toast / tip 文案 | probe API |
| 选表 | 980 弹 + 表格选中 | 行操作/表单辅助 |
| 字段预览 | 900 弹 | 选表后 |
| 密钥 | 密码框脱敏；详情不回显明文 | 编辑 schema |
| 只读 | 编辑态禁用 | 权限/详情 |

## 4. 交互步骤

1. 进入页：AiCrud 拉列表；字典渲染连接类型等。
2. 查询三列条件 → 刷新表。
3. 新增/编辑：960 双列表单；填主机库账密 →「测试连接」→ 成功后再保存。
4. 辅助：打开选表弹（980）→ 可选字段弹（900）。
5. 删除走 AiCrud 确认；关闭弹：取消 / 遮罩（跟 AiCrud 默认）。
6. 无页面级快捷键。

## 5. 子组件与数据依赖

| 依赖 | UI 相关 |
|------|---------|
| `AiCrudPage` | list/detail/add/update/delete |
| `connection-form.js` | schema / 校验 / probe |
| `DictTag` / `SystemTableCell` | 列渲染 |
| 接口 | `/data/connection` 及 probe/元数据 |

影响 UI：`dbType`、连接状态、表/字段元数据列。

## 6. 空态 / Loading / 错误

- 列表空：AiCrud 空表。
- probe / 提交：按钮 loading。
- 错误：`$message`；测连失败保留在 tip，不整页遮罩。

## 7. 响应式与暗色

- 窄屏：AiCrud 搜索改堆叠；弹宽受 `100vw` 约束由控件处理。
- 暗色：跟壳 token；tip/probe 用 `--text-tertiary`。

## 8. 跨库复刻清单

- [ ] 960 编辑 + 测连条必须同屏可见
- [ ] 选表 980 / 字段 900 独立弹
- [ ] 密钥脱敏；禁页面级白卡 padding
- [ ] 可替换：Naive Modal/Table
- [ ] 不可丢：先测连再依赖元数据的选表流程

## 附录：测连与选表 UX 细则

测连条（`.connection-probe-bar`）应贴在凭证字段下方，避免用户滚出视口后再测。成功后才鼓励打开「选表」；失败时 tip 用次要色保留上次错误摘要。

选表弹 980：顶栏搜索宽 260，表多选/单选跟业务；字段弹 900 只读预览为主。列宽（类型 110 / 主机 180 / 操作 168）保证操作列不被挤没。

`connection-form.js` 负责类型切换时字段显隐（JDBC URL vs 主机端口）；复刻时保留「类型驱动表单项」而不是一张死表单。暗色下 tip 用 `--text-tertiary`，probe 按钮用 secondary/primary 语义区分「测」与「保存」。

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
10. **源码锚点**：`data-connection` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

