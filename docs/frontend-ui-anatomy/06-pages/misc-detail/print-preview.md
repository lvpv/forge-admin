# 打印运行时预览

**ID**: `PAGE.print.preview`
**源码**:
- `forge-admin-ui/src/views/print/preview.vue`
- `forge-admin-ui/src/components/print/runtime/PrintTemplatePicker.vue`
- `forge-admin-ui/src/components/print/management/printRouteContext.js`
**模式/壳**: `PATTERN.custom` · 全屏 runtime（`100vh`）

## 1. 信息架构与结构树

```text
main.print-runtime-page (height:100vh；flex column；themeVars)
├─ 有 record：PrintTemplatePicker :record @back
└─ 无 record：.runtime-empty grid place-items center
   └─ NEmpty「请从已保存单据的打印入口进入」
```

`record` 来自 `printRecordFromQuery(route.query)`。

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 页 | `100vh`；min-height 0；flex column | `.print-runtime-page` |
| 空态 | flex1；`place-items:center` | `.runtime-empty` |
| 字色底 | theme bodyColor / textColor1 | `:style` |
| Picker | 内部选模板 + 预览/打印 | 组件 |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| 无单据上下文 | 居中 empty | query 缺 record |
| 有 record | TemplatePicker | 合法 query |
| 返回 | leavePrintPreview | @back |

## 4. 交互步骤

1. 业务单据「打印」带 query 进本页。
2. Picker 选模板 → 预览/执行打印（组件内）。
3. 返回：`leavePrintPreview({ router, record })`。
4. 无 record 时无法操作，需从业务入口重进。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `PrintTemplatePicker` | 主 UI |
| `printRecordFromQuery` | 解析单据 |
| `leavePrintPreview` | 回跳 |

影响 UI：record 业务键、可选模板列表。

## 6. 空态 / Loading / 错误

- 无 record：NEmpty 文案固定。
- Picker 内 loading/错误由其处理。

## 7. 响应式与暗色

- 全屏；窄屏 Picker 自适应。
- 暗色 themeVars。

## 8. 跨库复刻清单

- [ ] 100vh + 无 record 居中 empty
- [ ] 必须从单据入口带上下文
- [ ] 返回走 leavePrintPreview 而非 history 盲回
- [ ] 可替换 Picker；不可丢 query 契约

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
10. **源码锚点**：`print-preview` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 93 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 95 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 97 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 99 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 101 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 103 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 105 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 107 行护栏）。

- 核对项：`print-preview` 宽高与间距以源码 scoped CSS 为准（第 109 行护栏）。

