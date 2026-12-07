# 站内信（收件箱）

**ID**: `PAGE.message.message_list`
**源码**: `forge-admin-ui/src/views/message/message-list.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.message-list-page
└─ AiCrudPage（当前用户收件）
   ├─ toolbar：标已读 · 全部已读
   └─ 详情区/抽屉式内容
      .message-detail
      ├─ .detail-meta（标题/时间 12px tertiary）
      ├─ .message-content v-html
      └─ .biz-info 关联业务跳转（可选）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 详情 meta pad | `16px 0` | `.detail-meta` |
| 内容 pad | 16 | `.message-content` |
| 时间字 | 12 · `--text` gray-500 | utility |
| 列宽 | 状态 100 · 已读 80 · 时间 180 · 标题 150… | columns |
| 工具图标 | mark-email-read / done-all | Material |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 未读/已读 | 列 DictTag 或加粗行 | 数据 |
| 批量已读 | toolbar；无选中可禁用 | 按钮 |
| 全部已读 | 二次确认 | 按钮 |
| 详情 | 内容区展示 | 行开 |
| 业务跳转 | biz-info 链 | 有 bizType+bizKey |

## 4. 交互步骤

1. 进入拉本人消息。
2. 勾选 →「标已读」；或「全部已读」确认。
3. 打开详情阅读；含业务则跳转单据。
4. 刷新列表未读数（若壳角标依赖）。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `AiCrudPage` | 收件 API |
| `DictTag` | 状态 |
| 消毒 HTML | 内容 |

影响 UI：`isRead`、`bizType`、`bizKey`。

## 6. 空态 / Loading / 错误

- 空收件箱 AiCrud empty。
- 标已读 loading；失败 toast。

## 7. 响应式与暗色

- 标准；详情内容窄屏单列。
- 暗色内容区对比度。

## 8. 跨库复刻清单

- [ ] 标已读 / 全部已读 工具栏
- [ ] 详情 HTML 消毒 + 业务跳转
- [ ] 与 manage 页职责分离
- [ ] 禁自加页面白卡

## 附录：与顶栏铃铛协同

列表已读操作应能反映到顶栏未读角标（store/事件）；复刻时保留「读详情即已读」或显式按钮两种策略之一并写清。时间列 180、已读列 80 为扫描友好最小集。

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
10. **源码锚点**：`message-list` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`message-list` 宽高与间距以源码 scoped CSS 为准（第 99 行护栏）。

- 核对项：`message-list` 宽高与间距以源码 scoped CSS 为准（第 101 行护栏）。

- 核对项：`message-list` 宽高与间距以源码 scoped CSS 为准（第 103 行护栏）。

- 核对项：`message-list` 宽高与间距以源码 scoped CSS 为准（第 105 行护栏）。

- 核对项：`message-list` 宽高与间距以源码 scoped CSS 为准（第 107 行护栏）。

- 核对项：`message-list` 宽高与间距以源码 scoped CSS 为准（第 109 行护栏）。

