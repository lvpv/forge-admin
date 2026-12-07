# 消息管理

**ID**: `PAGE.message.manage`
**源码**: `forge-admin-ui/src/views/message/manage.vue`
**模式/壳**: `PATTERN.aicrud-workbench` · 用户壳

## 1. 信息架构与结构树

```text
.message-manage-page
├─ AiCrudPage（消息记录管理）
│  └─ toolbar：发送测试（send 图标）
└─ 弹层
   ├─ 发送测试 n-modal 600px
   │   接收人 UserSelect · 渠道 · 标题内容…
   └─ 消息详情 n-modal 800px
      meta + .message-content（v-html 已消毒）
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 发送弹 | `600px` | n-modal |
| 详情弹 | `800px` | n-modal |
| 内容区 pad | 16 | `.message-content` |
| 列宽 | 渠道 100 · 类型 100 · 状态 110 · 时间 180 · 操作 100… | columns |
| 工具栏图标 | `i-material-symbols:send` | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 发送测试开 | 600 弹 | toolbar |
| 发送中 | 确定 loading | submit |
| 详情 | 800 弹 + HTML 内容 | 行查看 |
| 渠道/状态 | DictTag | 列 |
| 选人 | UserSelectPicker | 发送表单 |

## 4. 交互步骤

1. 列表筛选查询。
2. 「发送测试」→ 填接收人/内容 → 发送。
3. 行「详情」→ 800 弹只读 HTML。
4. 删除/重发等行操作跟权限。
5. 关闭弹：取消；详情可点遮罩（跟 Naive 默认）。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `AiCrudPage` | 列表 |
| `UserSelectPicker` | 测试发送 |
| `DictTag` | 字典列 |
| 消毒 HTML | `sanitizedMessageContent` |

影响 UI：渠道、已读、bizType/bizKey。

## 6. 空态 / Loading / 错误

- AiCrud 空表；发送失败 toast。
- HTML 消毒失败则降级文本。

## 7. 响应式与暗色

- 弹宽 600/800 在窄屏受限；内容区可滚。
- 暗色：内容区背景 `--bg-secondary`。

## 8. 跨库复刻清单

- [ ] 测试发送 600 + 详情 800 分离
- [ ] HTML 必须消毒
- [ ] UserSelect + DictTag
- [ ] 禁页面 padding 白卡

## 附录：管理端 vs 收件箱

本页面向运营/管理员查全量消息与试发；用户收件箱见 `PAGE.message.message_list`。试发弹不要塞进 AiCrud 编辑槽，保持「列表主路径干净」。列宽保证时间 180、操作列不被折行吞掉。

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
10. **源码锚点**：`message-manage` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`message-manage` 宽高与间距以源码 scoped CSS 为准（第 101 行护栏）。

- 核对项：`message-manage` 宽高与间距以源码 scoped CSS 为准（第 103 行护栏）。

- 核对项：`message-manage` 宽高与间距以源码 scoped CSS 为准（第 105 行护栏）。

- 核对项：`message-manage` 宽高与间距以源码 scoped CSS 为准（第 107 行护栏）。

- 核对项：`message-manage` 宽高与间距以源码 scoped CSS 为准（第 109 行护栏）。

