# 打印设计器页

**ID**: `PAGE.print.designer`
**源码**:
- `forge-admin-ui/src/views/print/designer.vue`
- `forge-admin-ui/src/components/print/designer/PrintDesigner.vue`
- `forge-admin-ui/src/components/print/management/PrintBindingPanel.vue`
- `forge-admin-ui/src/components/print/management/PrintTemplateVersions.vue`
- `forge-admin-ui/src/components/print/runtime/PrintPreview.vue`
- `forge-admin-ui/src/stores/print/printDesignerStore.js`
- `forge-admin-ui/src/stores/print/printTemplateStore.js`
**模式/壳**: `PATTERN.designer-shell` · 接近全屏（页高 100vh）

## 1. 信息架构与结构树

```text
.print-designer-page (height:100vh；flex column；--bg-primary)
├─ loading：NSpin pad 40
├─ 有 document：.page-editor flex1
│   ├─ 可管理：PrintDesigner page-mode
│   │   绑定/版本/发布/返回事件
│   └─ 只读：PrintPreview（allow-print=false）
├─ 无文档：NEmpty（error 或未载入）
└─ NModal panel
   ├─ bindings：宽 min(560px,94vw) → PrintBindingPanel
   └─ versions：宽 min(720px,94vw) → PrintTemplateVersions
```

路由 `templateId` watch → `store.open`；离页 `canLeave` 脏检查。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页高 | `100vh`；min-height 0 | `.print-designer-page` |
| 加载 pad | 40 | NSpin |
| 绑定弹 | `min(560px, 94vw)` | panel bindings |
| 版本弹 | `min(720px, 94vw)` | panel versions |
| 主题字色 | `useThemeVars` bodyColor/textColor1 | themeStyle |
| 画布 | PrintDesigner 内部（见 07-designers） | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | spin 40 | store.loading |
| 无 templateId | empty 文案 | query 非法 |
| 可管理 | 设计器 | `print:template:manage` |
| 只读 | Preview | 无管理权 |
| panel | bindings/versions modal | 事件 |
| dirty | 离开拦截 | canLeave |
| publishing | 发布 loading | store.saving |

## 4. 交互步骤

1. 从列表带 `templateId` 进入 → open 文档。
2. 设计：改画布/名称 → 保存草稿；发布需 `print:template:publish`。
3. 「场景绑定」→ 560 弹；「版本」→ 720 弹可 restore（先 canLeave）。
4. 返回：`leavePrintDesigner` 带 applicationCode。
5. 路由更新/离开钩子拦脏数据。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `PrintDesigner` | 画布 page-mode |
| `PrintBindingPanel` | 绑定 |
| `PrintTemplateVersions` | 版本恢复 |
| `PrintPreview` | 只读 |
| stores | document/catalog/error/notice |

影响 UI：`designStatus`、`draftRevision`、`nameDirty`。

## 6. 空态 / Loading / 错误

- empty：请从列表选择 / store.error。
- 外部 error/notice 由设计器顶栏展示并 clear。

## 7. 响应式与暗色

- 全屏设计器；弹 94vw。
- 暗色跟 themeVars。

## 8. 跨库复刻清单

- [ ] 100vh 壳 + 权限分支设计/预览
- [ ] 绑定 560 / 版本 720
- [ ] 脏离开与 restore 二次 canLeave
- [ ] 细画面板见 `07-designers/print-designer.md`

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
10. **源码锚点**：`print-designer` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

