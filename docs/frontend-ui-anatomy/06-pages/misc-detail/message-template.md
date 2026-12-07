# 消息模板

**ID**: `PAGE.message.template_list`
**源码**:
- `forge-admin-ui/src/views/message/template-list.vue`
- `forge-admin-ui/src/views/message/template-style.js`
**模式/壳**: `PATTERN.master-detail`；菜谱 `RECIPE.message-template`

## 1. 信息架构与结构树

```text
.template-page
└─ MasterDetailWorkspace aside-width=280
   ├─ #aside .tpl-aside
   │   ├─ head + 新增
   │   └─ spin > scrollbar.tpl-aside-scroll
   │        .tpl-item active · 名称 · meta 启用
   └─ .tpl-main
      ├─ head + actions（保存等）
      └─ n-tabs.tpl-tabs
         ├─ 基础/内容：.tpl-content + .tpl-form
         └─ 设计器：.template-designer
            ├─ aside.template-variable-panel（280 内）
            │   变量搜索 · target switch（标题/正文）
            │   variable-row（used/custom）· empty
            └─ section.template-editor-panel
               标题/正文编辑 + 预览
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| aside | **280**（宽于 biz-type 的 260） | MasterDetail |
| 变量行 | used / custom 态 | `.variable-row` |
| target switch | 标题模板 / 内容模板 active | `.template-target-switch` |
| 表单 hint | field-hint / field-row | |
| 启用标 | is-on / is-off | meta |
| 样式辅助 | `template-style.js` | 预览风格 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 选中模板 | tpl-item.active | 点击 |
| 变量 used | 行高亮 | 已插入 |
| 自定义变量 | custom 行 | 关键字合法 |
| 编辑目标 | title vs content | switch |
| 启用 | meta | 字段 |
| 空变量 | variable-empty | 无匹配 |

## 4. 交互步骤

1. 左栏选模板；右 Tab 改基础字段。
2. 设计器：选变量目标（标题/正文）→ 点变量插入占位符。
3. 搜变量 / 添加自定义 key → 插入。
4. 保存；预览风格走 `template-style`。
5. 新增/删除左栏刷新。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `MasterDetailWorkspace` | 280 |
| 变量面板 | 本地列表 + 插入 |
| `template-style.js` | 预览 |

影响 UI：`titleTemplate`/`contentTemplate`/`enabled`、变量 used。

## 6. 空态 / Loading / 错误

- 左空 / 变量 empty；spin 列表。
- 保存校验占位符；错误 toast。

## 7. 响应式与暗色

- 窄屏：MasterDetail 堆叠；设计器变量板可改上下。
- 暗色：used 行与编辑器底。

## 8. 跨库复刻清单

- [ ] aside **280** + 变量板 + 编辑板
- [ ] 标题/正文 target switch
- [ ] used/custom 变量态
- [ ] 可替换编辑器；不可丢占位符插入

## 附录：占位符格式

`formatPlaceholder(key)` 统一 `{{key}}`（以源码为准）。自定义变量需 `normalizeVariableKey`；非法关键字不出现「可点插入」行。预览与发送通道（站内信/邮件）共享同一模板字段时，注意 HTML vs 纯文本差异在 tip 中说明。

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
10. **源码锚点**：`message-template` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

