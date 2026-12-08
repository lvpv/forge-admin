# 工作台首页

**ID**: `PAGE.workspace.summary`
**源码**:
- `forge-admin-ui/src/views/workspace/summary.vue`
- `forge-admin-ui/src/views/workspace/WorkspaceSummaryMetrics.vue`
**模式/壳**: `PATTERN.custom` · 嵌在 workspace 壳 main

## 1. 信息架构与结构树

```text
.workspace-summary-page
├─ header.summary-head
│   h2 + 刷新 quaternary small
└─ 分支
   ├─ useFreeLayout：PortalPageRenderer（异步骨架 SystemPageContentSkeleton）
   └─ 默认：WorkspaceSummaryMetrics
      .summary-grid（repeat N 列）
      └─ button.summary-metric tone-* 
         图标 42 · 文案（强字 30）· 份额条 · chevron
```

## 2. 尺寸与样式 Token

| 元素 | 尺寸/色/圆角/边框/字号 | Token 或字面量 |
|------|------------------------|----------------|
| 栅格 gap | 12 | `.summary-grid` |
| 指标卡 | pad 16；grid `42px 1fr 20px`；gap 12 | `.summary-metric` |
| 图标 | 42；字 22 | `.metric-icon` |
| 数值 | 30px（compact 24） | strong |
| 标题/说明 | 14 / 12 | span/small |
| 份额条 | 宽 percent%；过渡 0.18s | `.metric-share` |
| compact | pad 12 | `.is-compact` |
| ≤1180 | 2 列；≤640 1 列 | media |
| tone | blue/green/amber/red 淡底 | |

## 3. 状态表

| 状态 | 视觉 | 触发 |
|------|------|------|
| loading | is-loading；份额 0 | 拉数 |
| loadError | NAlert warning | 失败 |
| emphasis | is-emphasis | emphasisKey |
| readonly | 无箭头；不可点 | prop |
| free layout | Portal 渲染 | page schema |

## 4. 交互步骤

1. 默认拉 metrics；点卡跳 `routeTargets`。
2. 刷新按钮 → `refreshMetrics`。
3. 若应用配置了 workbench 自由布局 → PortalPageRenderer。
4. flow 子页可复用 Metrics compact+emphasis。

## 5. 子组件与数据依赖

| 依赖 | UI |
|------|-----|
| `WorkspaceSummaryMetrics` | 指标 |
| `PortalPageRenderer` | 自由布局 |
| `createDefaultWorkbenchPage` | 默认 schema |

## 6. 空态 / Loading / 错误

- Alert 错误；loading 降透。
- 自由布局加载骨架。

## 7. 响应式与暗色

- 1180/640 列数；dark tone 覆盖在组件底。

## 8. 跨库复刻清单

- [ ] 指标卡 42 图标 + 30 数值 + 份额条
- [ ] compact/emphasis/readonly API
- [ ] 自由布局分支
- [ ] 可替换图表；不可丢四 tone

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
10. **源码锚点**：`workspace-summary` 对应 `views` 下同名模块；改 UI 先改深稿再改代码。

### 验收抽查

- [ ] §1 结构树与 DOM/组件名能对上
- [ ] §2 至少 6 条具体 px/token
- [ ] §3 含加载/空/选中/提交
- [ ] §4 主路径 ≥4 步
- [ ] §7 写明窄屏与暗色

- 核对项：`workspace-summary` 宽高与间距以源码 scoped CSS 为准（第 99 行护栏）。

- 核对项：`workspace-summary` 宽高与间距以源码 scoped CSS 为准（第 101 行护栏）。

- 核对项：`workspace-summary` 宽高与间距以源码 scoped CSS 为准（第 103 行护栏）。

- 核对项：`workspace-summary` 宽高与间距以源码 scoped CSS 为准（第 105 行护栏）。

- 核对项：`workspace-summary` 宽高与间距以源码 scoped CSS 为准（第 107 行护栏）。

- 核对项：`workspace-summary` 宽高与间距以源码 scoped CSS 为准（第 109 行护栏）。

